### Aquí encontraremos una pequeña guía en cómo instalar y ejecutar openmp.
Herramientas utilizadas para esta guía:
* Windows 10
* gcc version 6.3.0 (MinGW.org GCC-6.3.0-1)

Si aun no cuanta con el compilador GCC en su computadora, [esta liga](https://platzi.com/tutoriales/1469-algoritmos/1901-como-instalar-gcc-para-compilar-programas-en-c-desde-la-consola-en-windows/) lo puede **guiar** para instalar el compilador en el sistema operativo Windows, pero se recomienda descargarlo de [aquí](https://sourceforge.net/projects/mingw/files/) para asegurar la compatibilidad con OpenMP.


OpenMP es una herramienta que ya se encuentra incluida en el compilador GCC, por lo que se necesita instalar y habilitar. 
1. En [esta liga](https://www.openmp.org/resources/openmp-compilers-tools/) se observa la compatibilidad de OpenMP con cada compilador.
2. En [esta liga](http://ferestrepoca.github.io/paradigmas-de-programacion/paralela/tutoriales/openmp/index.html#instalacion) se puede observar una guía de instalación para OpenMP. Se requiere [IDE CodeBlocks](http://www.codeblocks.org/downloads/26) y [MinGW](https://sourceforge.net/projects/mingw/files/).
Ya que se verificó la compatibilidad, se debe verificar la funcionalidad del compilador. Para este caso se usará GCC.

Verificar que exista en consola:

```
g++ -v
```

Se debe observar alguna versión del MinGW, también se debe verificar que dicha versión sea compatible con OpenMP.

La paralelización puede ser aplicada de distintas formas, tal que los hilos ejecuten tareas con el mejor rendimiento posible. Los distintos métodos se observan en el paso cuatro del siguiente instructivo.


Posteriormente, se puede comenzar a escribir el código.
1. Incluir la librería adecuada
```
#include <omp.h>
```

2. Se define el número total de hilos a crear
```
#define NUM_THREADS 1
```

3. Se aplica el número total de hilos
```
omp_set_num_threads(NUM_THREADS);
```

4. Se utiliza uno o varios métodos de paralelización dentro de las siguientes opciones
> 1. Parallel
```
#pragma omp parallel{...}
```
> 2. Sections
```
#pragma omp sections{...}
```
> 3. For
```
#pragma omp for
```


Después de completar el programa, se compila y ejecuta el programa desde consola.

Para poder compilar un código usando esta herramienta, los siguientes comandos en consola serán útiles:
```
gcc file_name.c -o exe_name.exe -fopenmp
exe_name
```
