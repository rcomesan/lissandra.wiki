Programación defensiva significa programar de forma paranoica asumiendo que todo va a (eventualmente) fallar y ocurrir de forma distinta a la esperada.

En lugar de confiar en la utopía de que el input/estado/contexto que recibe o tiene nuestra aplicación será siempre el requerido y que todo va a salir bien como lo esperamos nos anticipamos a posibles inconsistencias detectando desvíos y los informamos.

### **Cuál es el objetivo?**
Cuidarnos de errores no esperados, facilitar el debugging y revisión del sistema, ganar expresividad y de esta forma ahorrarnos tiempo entre todos.

### **Dónde?**
1. Usar assertions ([explicación en criollo](https://sg.com.mx/content/view/562)) para imponer pre-condiciones en parámetros de funciones (nunca asumir que el input es válido).
2. Informar el alcance a caminos de código que nunca deberían ser alcanzables.
3. Alertar acerca de posibles inconsistencias o situaciones poco probables que pueden terminar en un problema futuro.

### **Cómo?** 
Usando 4 preprocessor macros.

_Disclaimer: Explicar qué es un macro está fuera del scope de este documento (podemos discutirlo luego), pero por temas de simplicidad asumir que son simples funciones es suficiente para entender la idea._

**Parámetros comunes:**

- **_condition** - expresión booleana que expresa lo que **esperamos** que se cumpla.
- **_format** - mensaje (string literal a formatear, funciona exactamente como printf soportando placeholders y demás)
- **...** "elipsis", cantidad variable de argumentos para pasarle a printf y hacer el formateo de nuestro mensaje.

**Macros:**

**CX_INFO**(_format, ...)

_Comportamiento: escribe en [stdout](https://es.wikipedia.org/wiki/Entrada_est%C3%A1ndar) un mensaje formateado._

_Objetivo: Informar qué está ocurriendo. Generalmente es información no muy importante en circunstancias normales, pero en caso de tener que debuggear el sistema tener información extra facilita a poder seguirle el rastro._

**CX_CHECK**(_condition, _format, ...)

_Comportamiento: Si la condición esperada no se cumple: (1) Escribe en stdout un mensaje formateado para informar el desvío. (2) En caso de tener un debugger adjuntado, automáticamente suspende la ejecución para poder investigar ("inserta un breakpoint de forma automática")._

_Objetivo: Imponer pre-condiciones y notificar acerca de condiciones que no se están cumpliendo y deben cumplirse. A diferencia de CX_WARN; CX_CHECK impone una condición que debe respetarse, de forma que reanudar la ejecución del programa ignorando este check no garantiza el correcto funcionamiento del programa (comportamiento indefinido)._

**CX_WARN**(_condition, _format, ...)

_Comportamiento: Si la condición esperada no se cumple: (1) Escribe en stdout un mensaje formateado para alertar del desvío. (2) Continua la ejecución se haya tratado el problema o no._

_Objetivo: Informar situaciones que pueden ser un problema o no (situación recuperable). La ejecución puede continuar porque se controló el error pero puede que el invocador no esté al tanto del mismo. Es importante alertar sobre una posible situación anómala haya sido intencional o no._

**CX_FATAL**(_condition, _format, ...)

_Comportamiento: Si la condición esperada no se cumple: (1) Escribe en stdout un mensaje formateado con el error fatal que dió fin a la aplicación. (2) Termina la ejecución del programa (abort syscall) ._

_Objetivo: Informar de errores fatales que no pueden ser recuperados ni controlados. En este punto no es seguro continuar con la ejecución del programa (aka se rompió todo)._