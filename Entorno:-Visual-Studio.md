1. Descargar y crear máquina virtual **ubuntu-server** desde [acá](https://www.utnso.com/recursos/maquinas-virtuales/).

2. Descargar e instalar Visual Studio 15.8.9 desde [acá](https://aka.ms/AA369qm) (única versión estable y funcional para trabajar con proyectos makefile en linux - otras versiones introducen problemas que no vamos a querer tener). 

3. En VirtualBox ir a la configuración de la VM ubuntu-server, y en la parte de Network > Seleccionar "NAT" y en advanced clickear "Port Forwarding". La idea es escuchar el tráfico SSH en el puerto 127.0.0.1 y puerto 6622 en la PC host (Windows) y redireccionarlo a la VM guest (Linux) en el puerto 22. Debería quedar mas o menos así:

![](https://user-images.githubusercontent.com/48768365/62428002-18fafc80-b6d2-11e9-9ad3-74574248920e.png)

La dirección de IP de la VM guest no se puede saber con anterioridad, tienen que obtenerla desde la consola de linux y una forma de hacerlo es mediante el comando:

```bash
$ ifconfig |  grep 10.0.
          inet addr:10.0.2.4  Bcast:10.0.2.255  Mask:255.255.255.0
```

4. En Visual Studio, vamos a Tools > Options > Cross Platform > Add y completamos los datos para agregar una conexión a la VM que nos va a permitir buildear nuestro source de forma remota y a su vez interactuar con gdb para poder debuggear en tiempo real desde Visual Studio.

![](https://user-images.githubusercontent.com/48768365/62428010-3203ad80-b6d2-11e9-949c-675317afccd5.png)

5. Vamos a Remote Headers y le damos a update como muestra la imagen. Básicamente esto es necesario cada vez que se actualiza/instala una lib nueva (por ejemplo, luego de instalar so-commons-library de la cátedra) para que el intellisense de Visual Studio sincronice los headers y funcione todo como esperamos.

![](https://user-images.githubusercontent.com/48768365/62428004-257f5500-b6d2-11e9-9d4d-229c8ed34647.png)

6. Abrir la solución (lissandra.sln) y disfrutar. Tanto las builds como la ejecución y depuración de los ejecutables se harán en el servidor remoto que configuramos (ubuntu-server).

![](https://user-images.githubusercontent.com/48768365/62428008-2a440900-b6d2-11e9-9456-30badcf5e933.png)

Seleccionar target Debug y comenzar. (Por supuesto que la VM ubuntu-server tiene que estar corriendo de fondo para que la build pueda realizarse)

***

### Opcional 1 (consola decente)
Descargar e instalar cmder full desde [acá](https://cmder.net/) (consola moderna para trabajar con comodidad).

***

### Opcional 2 (sincronización 'manual' de archivos)
1. Descargar e instalar [cygwin64](https://cygwin.com/setup-x86_64.exe) en C:\cygwin64. Es una especie de port de herramientas de Unix para que funcionen en Windows. Específicamente necesitamos la herramienta rsync, pero es buena idea instalar también wget, curl, libssh y las que gusten (se elijen al momento de instalar)

2. Agregar la carpeta C:\cygwin64\bin\ a la variable de entorno PATH. Inicio > Editar Variables de Entorno del sistema > Variables de Entorno > Variables del Sistema > Seleccionar PATH y agregar C:\cygwin64\bin\

3. Descargar e instalar [Visual Commander](https://marketplace.visualstudio.com/items?itemName=SergeyVlasov.VisualCommander) para Visual Studio. Nos va a permitir crear un comando que automáticamente sincronice los archivos de nuestra solución con los archivos existentes en la máquina virtual (esto lo hace Visual Studio de fondo al momento de buildear, pero hay veces que es útil asegurarse que todo esté perfectamente sincronizado o bien hacerlo de forma manual)

4. Importar el archivo scripts\rsync-on-save.vcmd haciendo click en VCmd > Import.

5. Agregar una External Tool a Visual Studio, haciendo click en Tools > External Tools > Add como muestra la imagen:

![](https://user-images.githubusercontent.com/48768365/62428013-35973480-b6d2-11e9-8aed-0a13021adc3d.png)

**Importante**: Mover el comando haciendo click en Move Up de forma que quede primero en la lista, de lo contrario habrá que modificar el script rsync-on-save.vcmd para que ejecute otro comando, por ejemplo "Tools.ExternalCommand4" en lugar del comando 1 por default. 

6. Al hacer CTRL+SHIFT+S (Save All), Visual Studio ejecutará nuestro script de sincronización, asegurándonos que toda nuestra solución se copie exactamente a nuestra VM.

![](https://user-images.githubusercontent.com/48768365/62428009-2ca66300-b6d2-11e9-9b87-306bcd310015.png)


