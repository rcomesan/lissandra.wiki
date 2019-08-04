* Los nombres de archivos o directorios sólo pueden contener letras en minúscula y guiones bajos "_" para delimitar palabras. No utilizar mayúsculas, espacios, ni ningún tipo de carácter especial.

* Siempre indentar el código utilizando espacios en lugar de tab's (configurá tu IDE para que inserte 4 espacios al presionar tab). Los archivos makefile están exentos de ésta regla ya que el uso de tab's está impuesto por la herramienta make.

* Todos los headers deben tener #define guards para evitar inclusiones múltiples al incluirlos desde distintos archivos.
    El formato a utilizar será `<PROJECT>_<PATH>_<FILE>_H_` para garantizar la unicidad.

    Ejemplo:
```c
        // project: cx
        // file: src/collections/list.h

        #ifndef CX_COLLECTIONS_LIST_H
        #define CX_COLLECTIONS_LIST_H

        ...

        #endif // CX_COLLECTIONS_LIST_H
```

* Ante la falta de namespaces en C, siempre anteponer nombres de FUNCIONES con el nombre del módulo al que 
    pertenecen para evitar posibles colisiones con otras bibliotecas o módulos.

    Ejemplo:
```c
        // file: math.h

        int32_t math_sum(int32_t _a, int32_t _b);
        int32_t math_max(int32_t _a, int32_t _b);
        int32_t math_min(int32_t _a, int32_t _b);
```

* Siempre nombrar FUNCIONES utilizando letras en minúsculas y delimitando palabras con guiones bajos.

    Ejemplo:
```c
        void underscore_lower_case()
        {
            return;
        }
```

* Siempre nombrar VARIABLES LOCALES comenzando el identificador con la primer letra en minúscula y delimitando
    palabras con su correspondiente letra inicial en mayúscula.
    
    Ejemplo:
```c
        int main(int _argc, char** _argv)
        {
            char* lowerCamelCase;
            int32_t localVariable;
        }
```

* Siempre nombrar VARIABLES GLOBALES prefijandolas con "g_" y utilizando la misma convención utilizada para variables
    locales (lower camel case).
    
    Ejemplo:
```c
        int32_t g_argumentCount;

        int main(int _argc, char** _argv)
        {
            g_argumentCount = _argc;
        }
```

* Siempre nombrar CONSTANTES GLOBALES en mayúsculas delimitando palabras con guiones bajos.

    Ejemplo:
```c
        const uint16_t MAX_FILE_PATH_LENGTH = 4096;
```

* Siempre nombrar ESTRUCTURAS en minúsculas, delimitando palabras con guiones bajos y añadiendo el sufijo "_t".

    Ejemplo:
```c
         typedef struct color_rgba_t
         {
            uint8_t r;
            uint8_t g;
            uint8_t b;
            uint8_t a;
        } color_rgba_t;
```

* Siempre prefijar PARÁMETROS DE FUNCIONES con "_" para diferenciarlos de variables locales con facilidad.
    
    Ejemplo:
```c
        void math_sum(int32_t _a, int32_t _b, int32_t* _result)
        {
            int32_t result = _a + _b;
            *_result = result;
        }
```

* No romper el const-correctness. Siempre usar el calificador CONST en PARÁMETROS DE FUNCIONES pasados por referencia (*) 
    donde la función no  modifica ni libera el bloque de memoria apuntado. Esto funciona como una garantía al invocador de 
    que el argumento que está pasando a una función no va a ser mutado por ella.

    Ejemplo:
```c
        char* string_copy(const char* _src)
        {
            // _src will never be modified by this function
            // it's a read-only parameter

            uint32_t srcLen = strlen(_src) + 1;
            char* newStr = malloc(srcLen);
            memcpy(newStr, _src, srcLen);
            return newStr;
        }
```

* Siempre ubicar el token * para declarar punteros próximo al tipo que contiene y no al identificador de la variable.

    Ejemplo:
```c
        char** strArray;    // preferred
        char **strArray;    // avoid
        char ** strArray;   // avoid
        char * * strArray;  // avoid
```

* Dejar espacios entre operadores para facilitar la lectura.

    Ejemplo:
```c
        uint32_t step = ((_a + _b) * MATH_PI) / levelOfDetail;     // preferred
        uint32_t step = ((_a+_b)*k_PI)/levelOfDetail;              // avoid
```

* Siempre ubicar llaves de scopes (condicionales, bucles, funciones, etc) en una linea nueva.

    Ejemplo:
```c
        if (NULL != someVariable)
        {
            // do stuff...
        }
        else
        {
            // do some other stuff...
        }
```

* No utilizar números mágicos. Por favor, siempre explicitar las intenciones mediante el uso de constantes, enumeraciones o macros.
    