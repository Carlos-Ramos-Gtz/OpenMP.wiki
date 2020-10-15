## Unrolled vs Unrolled and Jammed
En esta sección se implementará un código en C. para realizar una multiplicación de matrices con el método _unrolled_ así como el método _unrolled and jammed_. En este caso, las matrices a multiplicar contendrán los mismos valores. Posteriormente se aplicará una multiplicación Matriz x Escalar. 


### Unrolled and Jammed
1. Se declaran las librerías necesarias, y ya que los resultados se mostrarán en un archivo nuevo, se crea el apuntador de dicho archivo.
```
    #include <stdio.h>
    #include <omp.h>
    FILE* MatrixFileJammed;
```

2. Se realiza la declaración de variables dentro del _main_ de acuerdo a las necesidades.
```
    float mat[100][100];
    float C[100][100];
    double t1, t2, tiempo;
    t1 = omp_get_wtime();
    int alpha = 2;
    MatrixFileJammed = fopen("MatrixFileJammed.txt", "w");
```
La matriz _mat_ muestra las matrices a multiplicar.
_C_ es la matriz resultante.
Los tiempos _t1_, _t2_ y _tiempo_ mostrarán el tiempo de ejecución del programa.
_t1_ toma el tiempo de inicio del programa.
_alpha_ será un multiplicador escalar que se aplicará futuramente. 
Se abre el archivo y se coloca en modo escritura. 

3. Se desea crear y llenar las matrices como se indica a continuación.
```
    for (int i = 0; i < 100; i+=2) {
        for (int j = 0; j < 100; j++) {
            mat[i][j] = j;
            mat[i + 1][j] = j;
            C[i][j] = 0;
            C[i + 1][j] = 0;
        }
    }
```
Dicho llenado de matrices ya toma en cuenta el método de _Unrolled and Jammed_

4. Se hace la multiplicación de matrices.
```
    for (int i = 0; i < 100; i++) {
        for (int j = 0; j < 100; j++) {
            for (int k = 0; k < 100; k++) {
                C[i][j] += mat[i][k] * mat[k][j];
            }
        }
    }
```

5. Se hace la multiplicación por el valor escalar.
```
    for (int i = 0; i < 100; i+=2) {
        for (int j = 0; j < 100; j++) {
            C[i][j] *= alpha;
            C[i+1][j] *= alpha;
        }
    }
```

6. Se imprimen los resultados en el archivo.
```
    for (i = 0; i < 100; i++)
        for (j = 0; j < 100; j+=2) {
            fprintf(MatrixFileJammed, "%f ", C[i][j]);
            fprintf(MatrixFileJammed, "%f ", C[i][j+1]);
            if (j * 1 == 98) {
                fprintf(MatrixFileJammed, "\n", C[i][j]);
            }
        }
```
7. Se toma el tiempo, se imprime en consola y se cierra el archivo. 
```
    t2 = omp_get_wtime();
    tiempo = t2 - t1;
    printf("tomo (%lf) segundos \n", tiempo);
    fclose(MatrixFileJammed);
```

### Unrolled
Se siguien los mismos pasos que se utilizaron para el método de _Unrolled and Jammed_, sin embargo, ahora buscamos implementar el nuevo método en el paso 3 y 5.

3.2 Implemetación del método _Unrolled_
```
for (int i = 0; i < 100; i+=2) {
        for (int j = 0; j < 100; j++) {
            mat[i][j] = j;
            C[i][j] = 0;
        for (int j = 0; j < 100; j++) {
            mat[i + 1][j] = j;
            C[i + 1][j] = 0;
        }
        }
    }
```
```
    for (int i = 0; i < 100; i+=2) {
        for (int j = 0; j < 100; j++) {
            C[i][j] *= alpha;
        for (int j = 0; j < 100; j++)
            C[i+1][j] *= alpha;
        }
    }
```

### Paralelización - Multithreading
De acuerdo con lo visto en [la sección anterior](https://github.com/Carlos-Ramos-Gtz/OpenMP/wiki/OpenMP-Basics), se puede realizar la paralelización de la ejecución del programa haciendo uso del método **for**, por ejemplo, para el paso 5 de este tutorial:
```
#pragma omp parallel schedule(guided)
{
#pragma omp for
    for (int i = 0; i < 100; i+=2) {
        for (int j = 0; j < 100; j++) {
            C[i][j] *= alpha;
            C[i+1][j] *= alpha;
        }
    }
}
```

### Resultados
La siguiente tabla muestra los resultados arrojados por el programa que se encuentra en la sección _<>Code_ de este sitio web bajo el nombre "matriz_e_jammed.c". En este ejemplo se utiliza el método de _unrolled and jammed_ sin paralelización.

|               | First column  | Second column | Third column | ... | Hundredth column |
| ------------- | ------------- | ------------- | ------------ | --- | ---------------- |
| First row     | 0.0000000000  | 9900.0000000  | 19800.000000 | ... | 980100.000000000 |
| Second row    | 0.0000000000  | 9900.0000000  | 19800.000000 | ... | 980100.000000000 |
|     ...       |      ...      |      ...      |     ...      | ... |       ...        |
| Hundredth row | 0.0000000000  | 9900.0000000  | 19800.000000 | ... | 980100.000000000 |

