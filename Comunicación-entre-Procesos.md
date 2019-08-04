Lissandra cuenta con 3 tipos de nodos o procesos que interactúan entre sí que cumplen distintos objetivos formando un sistema distribuido y escalable mediante la incorporación de nodos adicionales. Los nombres de los tipos de nodos que vamos a usar en esta implementación serán:

* KER - Nodo Kernel - Recibe requests y distribuye la carga en los distintos procesos MEM que tenga disponibles.

* MEM - Nodo Memory - Mejora la performance de nuestro sistema cacheando/realizando operaciones en memoria RAM en lugar de ir todo el tiempo a leer/escribir al file system. A su vez, mediante la incorporación de nodos MEM adicionales le otorgamos escalabilidad al sistema. Ej: 3 nodos MEM no son suficientes para soportar la carga? agregamos 3 nodos MEM adicionales y listo.

* LFS - Nodo Lissandra FileSystem - Le da persistencia al sistema guardando físicamente en disco la información de nuestra base de datos.

Partiendo de la base de que los 3 nodos funcionan en conjunto y se complementan entre sí nace la necesidad de comunicarlos y de poder enviar información de un nodo a otro según se requiera.

Esa comunicación entre procesos la haremos mediante sockets y específicamente una conexión TCP. La imagen a continuación ilustra parte de la comunicación requerida:

![](https://user-images.githubusercontent.com/48768365/62428016-42b42380-b6d2-11e9-9ebd-0b775b61d476.png)

A simple vista, podemos interpretar que, el proceso KER sólo interactúa con distintos procesos MEM y a su vez cada uno de esos procesos MEM interactúa con el proceso LFS.

Empezando de derecha a izquierda.

**ctx_sv_t g_sv** es un tipo abstracto de datos que define un contexto de servidor. Un servidor es básicamente un proceso que escucha peticiones en un determinado puerto provenientes de distintos clientes y responde a ellas.

Ese contexto (o "variable global que devuelve la lib cx al iniciar un servidor luego de callear al método cx_net_listen con sus argumentos"), nos permite justamente escuchar requests provenientes de los distintos nodos MEM que intervienen en nuestro sistema (ellos serán nuestros clientes, y LFS deberá saber recibir sus peticiones (conocer su "idioma"), procesarlas y contestarle a cada uno de ellos en caso de ser necesario).

**ctx_cl_t g_lfsConn** es un tipo abstracto de datos que define un contexto de cliente conectado al LFS. MEM será un cliente que se conectará a LFS para enviarle peticiones y a su vez, deberá saber qué "idioma" entiende LFS para poder comunicarse con él y que la comunicación sea funcional.

A su vez, cada proceso MEM es un servidor que sirve peticiones de, por ejemplo, el proceso KER. **ctx_sv_t g_sv** es el contexto de servidor que escucha y responde a las peticiones que le llegan de KER. 

Cada instancia de proceso MEM funciona de forma independiente de otro, por lo cual, si nuestro cluster está formado por 4 procesos MEM, eso significa que cada instancia de proceso MEM tenga su:

* `ctx_cl_t g_sv;` para servir peticiones de KER
* `ctx_cl_t g_lfsConn;` para conectarse a LFS y enviarle mensajes/peticiones

Esto implica que a su vez, el proceso KER, conociendo cada uno de los nodos MEM que forman el cluster tenga una conexión de cliente establecida a cada proceso MEM. Por ejemplo, mediante el contexto ctx_cl_t memConn1 estará conectado como cliente al nodo MEM #1.

### Qué es un "idioma"?
En una conexión TCP, un "idioma" es un protocolo de comunicación pre-definido que ambas partes se comprometen a respetar para que la comunicación pueda llevarse a cabo. Esto implica que, por ejemplo, el proceso MEM sepa de antemano que **mensajes** entiende el proceso LFS y viceversa.

### Qué es un mensaje?
Es un conjunto de bytes (o "byte stream") que cumple con una estructura específica, pre-definida y conocida por el emisor y receptor del mensaje en una comunicación.

La estructura de mensajes (tambien llamados packets o paquetes) que vamos a utilizar en nuestra implementación será la siguiente:

![](https://user-images.githubusercontent.com/48768365/62428017-45af1400-b6d2-11e9-853e-4fef48319dcc.png)

A simple vista se puede observar que nuestro mensaje consta de 8 bytes, y está separado en 3 partes.

* Packet Header: Identificador único para nuestro mensaje. Es un entero sin signo de 8-bits (uint8_t) que almacena valores entre 0 y 255 para que el receptor pueda identificar de forma única cada mensaje que enviemos. En base a este identificador decidirá que acción tomar o qué responder.

* Payload Size: Es un entero sin signo de 16-bits (uint16_t) que especifica el tamaño del payload que va a contener nuestro mensaje. El payload es el cuerpo del mensaje (opcional), es información adicional que necesitamos que nuestro mensaje contenga. Por ejemplo, si le estamos pidiendo al proceso LFS que resuelva una suma por nosotros, el payload será los 2 operandos de la suma para que LFS pueda leerlos y realizar la operación.

* Payload: Es el cuerpo de nuestro mensaje (opcional). En el ejemplo de la suma, sería primero los 4 bytes que forman nuestro primer int32_t y a continuación los 4 bytes que forman nuestro segundo int32_t (siendo una suma entre 2 variables del tipo int32_t). En ese caso, nuestro payload size tendría el valor 8.

Un mensaje puede o no tener un payload (puede no siempre ser necesario), por ejemplo, si quiero decirle a LFS que termine su ejecución, con enviarle un mensaje diciendole APAGATE ya sería suficiente. En ese caso, el payload size tendría un valor de 0, haciendo que la longitud total de nuestro mensaje sea de 3 bytes (3 bytes es el tamaño mínimo posible para 1 mensaje en nuestro protocolo: 1 byte de header + 2 bytes de size + 0 bytes para el body/payload).

### Packet Headers
Cada tipo de nodo, tendrá su lista de "mensajes soportados" o packet headers. Es un conjunto de valores uint8_t que conoce y sabe interpretar. 

"Saber interpretar" en térmninos de protocolo significa conocer su estructura para así poder parsear el mensaje y encargarse de él. Ésta tarea la haremos con una funcion "**handler**" para cada tipo de mensaje soportado. Básicamente se encarga de leer la información del payload (parsear el stream de bytes) y hacer algo que necesitemos hacer. Puede ser iniciar una determinada tarea, devolver un valor enviando un request al emisor, etc.

A su vez, el emisor de ese mensaje (el que envía el request, debe saber tambien como empaquetarlo o "armarlo" antes de enviárselo al receptor. Ésta tarea la haremos con una función "**packer**" para cada tipo de mensaje soportado. 

Consideremos el ejemplo de la siguiente imagen. Ni KER ni MEM saben sumar, entonces necesitan de LFS para que les haga la suma. Como KER no conoce a LFS, solo conoce a MEM, va a tener que usarlo de intermediario. El proceso sería mas o menos así:

1) Enviar una petición de suma desde KER a MEM.
2) MEM recibe esa petición y la redirecciona a LFS.
3) LFS recibe ese pedido de suma, la calcula y envía el resultado de nuevo a MEM.
4) MEM recibe ese resultado de LFS, y se lo redirecciona a KER (el que solicitó la operación)
5) KER recibe su resultado y termina la interacción.

Para poder realizar esta comunicación necesitamos definir 4 tipos de mensajes o packet headers:

![](https://user-images.githubusercontent.com/48768365/62428020-49429b00-b6d2-11e9-913a-63657316d18d.png)

Como se puede ver en la imagen, cada tipo de nodo tiene su archivo correspondiente donde define los mensajes que conoce. 

Nótese el prefijo usado: KERP_, MEMP_ y LFSP_ para definir "KER Packets", "MEM Packets" y "LFS Packets" respectivamente; estos son por definición mensajes que cada nodo conoce.

Por ejemplo, el nodo MEM, conoce el mensaje MEMP_SUM_REQUEST, que se encarga de recibir una solicitud de suma (en este caso del proceso KER). Y también conoce el mensaje MEMP_SUM_RESULT, que se encarga de recibir un resultado de suma (en este caso enviado por el proceso LFS).

A su vez, KER conoce el mensaje KERP_SUM_COMPLETE y lo usa para recibir resultados de suma completada que le envía MEM una vez que tiene el resultado.

Nuestro set de mensajes estaría más o menos definido, nos faltaría implementar **handlers** y **packers** para cada uno de esos mensajes.

### Handlers
Cada mensaje, tendrá su handler definido en el archivo **[ker/mem/lfs]_protocol.c**. Su handler es la función que implementa el bloque de código que se encarga de cada mensaje recibido.

![](https://user-images.githubusercontent.com/48768365/62428021-4d6eb880-b6d2-11e9-846d-6be31aa14503.png)

Un ejemplo de implementación de un handler es el siguiente:

![](https://user-images.githubusercontent.com/48768365/62428022-5069a900-b6d2-11e9-8abf-1ae4af702295.png)

Como podemos notar, lo primero que hacemos es leer el payload del mensaje. Lo hacemos usando la utilidad binary reader de la lib cx. La función cx_binr_int32, se encarga de leer un int32_t (4 bytes) del stream, devolverlo en su parámetro de salida, y a su vez incrementar la posición en el stream para poder continuar leyendo luego del valor consumido del stream.
Es decir, en la primera llamada a cx_binr_int32, leemos 4 bytes y avanzamos 4 posiciones, en la segunda leemos también 4 bytes pero desde la posición donde termino la llamada anterior y avanzamos 4 bytes. Terminaríamos en la posición 8, que es el final de nuestro payload (contiene 2 int32_t).

Luego se realiza la operación, se arma el mensaje de respuesta a MEM y luego se lo envía.

### Packers
Antes de enviar un mensaje, debemos empaquetar su cuerpo o payload con la información adicional necesaria. Ese proceso lo haremos mediante la implementación de un packer. 

Por ejemplo, una implementación de un packer para el mensaje MEMP_SUM_REQUEST que conoce el proceso MEM podría ser la siguiente:

![](https://user-images.githubusercontent.com/48768365/62428023-52cc0300-b6d2-11e9-8925-c938346811d1.png)

El packer recibe un buffer pre-allocado y usando la utilidad binary writer de la lib cx, le pedimos que escriba en ese buffer contiguamente nuestros 2 operandos. En este caso, nuestro payload sería de 8 bytes, los primeros 4 bytes tendrían el contenido del primer int32_t (parámetro _a) y a continuación los siguientes 4 bytes el del segundo int32_t (parámetro _b).

Al finalizar, devolvemos la posición (8), que no es ni más ni menos que el tamaño final de nuestro payload en bytes (necesario para que al momento de hacer un send la lib cx sepa que tamaño tiene el payload y a su vez el receptor pueda parsearlo y leer la cantidad necesaria de bytes.

De esta forma, si algún proceso quiere hablarle a MEM, deberá hacerlo mediante alguno de los mensajes que MEM conoce y utilizando su correspondiente packer para agrupar la información y construir el payload o body del mensaje. A su vez, MEM al recibirlo, usará su handler definido para dicho mensaje: leerá su información y actuará según sea necesario.
