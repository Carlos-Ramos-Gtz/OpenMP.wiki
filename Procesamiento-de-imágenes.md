El procesamiento de imágenes se dividirá en tres secciones:
1. Transformación de imagen a escala de grises.
2. Inversión de imagen (espejo/flip horizontal).
3. Detección de bordes con el operador de Sobel.

En esta sección se analizará la primera transformación: escala de grises 1) Sin malloc 2) Con malloc.

Imagen seleccionada:

<a href="https://i0.wp.com/nypost.com/wp-content/uploads/sites/2/2019/09/tv-scooby-doo-2b.jpg?quality=80&strip=all&ssl=1" align="left"> <img src="https://i0.wp.com/nypost.com/wp-content/uploads/sites/2/2019/09/tv-scooby-doo-2b.jpg?quality=80&strip=all&ssl=1" width=30% url></a>

Consideraciones importantes:
1. Los códigos se encuentran en la sección de <>Code de este proyecto bajo los nombres de "ImageGrises_noMalloc.c" y "ImageGrises.c".
2. El formato de la imagen debe convertirse a ****.bmp****
3. Si se desea utilizar otra imagen, favor de considerar los cambios en las dimensiones: alto y ancho.


### Escala de grises: **Sin Malloc**
1. Declaración de librerías e hilos, ya que este método se llevará a cabo a través de Multithreading. 
```
    #include <stdio.h>
    #include <stdlib.h>
    #include <omp.h>
    #define N 13932000
    #define NUM_THREADS 5
```
> > _N_ es el tamaño total de la imagen tomando en cuenta que cada pixel contiene 3 datos: R, G y B.

2. Dentro de la función _main()_ se declaran las siguientes variables:
```
    omp_set_num_threads(NUM_THREADS);
    FILE* image, * outputImage, * lecturas;
    image = fopen("sample3.bmp", "rb");          //Imagen original a transformar 
    outputImage = fopen("img_dd.bmp", "wb");    //Imagen transformada
    long ancho;
    long alto;
    unsigned char r, g, b;               //Pixel RGB
    unsigned char xx[54];
    static unsigned char arr_in_noMalloc[N];
```

3. El array _xx_ ocupará la cabecera de la imagen:
```   
    for (int i = 0; i < 54; i++) {
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }
```

4. Se define el alto y ancho la imagen de acuerdo a su definición de cabecera:
```
    ancho = (long)xx[21] * 16777216 + (long)xx[20] * 65536 + (long)xx[19] * 256 + (long)xx[18];
    alto = (long)xx[25] * 16777216 + (long)xx[24] * 65536 + (long)xx[23] * 256 + (long)xx[22];
    printf("alto img %li\n", alto);  //2580
    printf("ancho img %li\n", ancho);//1800
```
> > Los valores 16777216, 65536, 256 y 1 (que evidentemente no se muestra) representan la escala de bytes: 2^24,2^16,2^8,2^0.


5. Se copian los valores de la imagen original al arreglo creado:
```
    for (int j = 0; j < 13932000; j++) {
        arr_in_noMalloc[j] = fgetc(image);
    }
```

6. Se realiza la transformación de la imagen:
```
    /* ------ Transformación a escala de grises ------*/
    #pragma omp schedule(guided)
    {
            #pragma omp for
            for (int i = 0; i < N; i += 3) {
                b = arr_in_noMalloc[i];
                g = arr_in_noMalloc[i+1];
                r = arr_in_noMalloc[i+2];
                unsigned char pixel = 0.21 * r + 0.72 * g + 0.07 * b;                
                arr_in_noMalloc[i] = pixel;
                arr_in_noMalloc[i+1] = pixel;
                arr_in_noMalloc[i+2] = pixel;
            }
    }
```
> > Se puede observar la paralelización con el uso de `#pragma omp schedule(guided)` y `#pragma omp for`
> > > En la transformación de la imagen es importante observar algunos puntos. Uno de ellos es el uso de multithreading por `#pragma omp scheduled(guided)` y `#pragma omp for`. Además, se utiliza el estándar de conversión 0.21 * r + 0.72 * g + 0.07 * b para la escala de grises. 
> > > > Explicación de la transformación: En esta transformación de imagen se toma la intensidad de los valores de _r_, _g_ y _b_ (rojo, verde y azul) para transformar el pixel en una intensidad promedio dentro de la escala de grises. Después se coloca esa intensidad (pixel) y se coloca en tres espacios del array. Se coloca el mismo valor ya que cada pixel tiene alojado el formato r, b, g dentro de él.

7. Se colocan los valores guardados en la imagen de salida.
```
    for (int i = 0; i < N; i++) {
        fputc(arr_in_noMalloc[i], outputImage);
    }

    fclose(image);
    fclose(outputImage);
    return 0;
```

### Escala de grises: **Con Malloc**
1. Declaración de librerías e hilos, ya que este método se llevará a cabo a través de Multithreading. 
```
    #include <stdio.h>
    #include <stdlib.h>
    #include <omp.h>
    #define NUM_THREADS 5
```

2. Dentro de la función _main()_ se declaran las siguientes variables:
```
    omp_set_num_threads(NUM_THREADS);
    FILE* image, * outputImage, * lecturas;
    image = fopen("sample3.bmp", "rb");          //Imagen original a transformar 
    outputImage = fopen("img_dd.bmp", "wb");    //Imagen transformada
    long ancho;
    long alto;
    long space;
    unsigned char r, g, b;               //Pixel RGB
    unsigned char xx[54];
```

3. El array _xx_ ocupará la cabecera de la imagen:
```
    for (int i = 0; i < 54; i++) {
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }
```

4. Se define el alto, ancho y tamaño total (space) de la imagen de acuerdo a su definición de cabecera:
```
    ancho = (long)xx[21] * 16777216 + (long)xx[20] * 65536 + (long)xx[19] * 256 + (long)xx[18];
    alto = (long)xx[25] * 16777216 + (long)xx[24] * 65536 + (long)xx[23] * 256 + (long)xx[22];
    space = alto * ancho * 3; //Precálculo del tamaño de la imagen rgb

    printf("alto img %li\n", alto);  //2580
    printf("ancho img %li\n", ancho);//1800
```
> > Los valores 16777216, 65536, 256 y 1 (que evidentemente no se muestra) representan la escala de bytes: 2^24,2^16,2^8,2^0.

5. Se declara el espacio de memoria para la imagen y se coloca la imagen original en este espacio:
```
    unsigned char* arr_in = (unsigned char*)malloc(space * sizeof(unsigned char));

    int j = 0;
    while (!feof(image)) {
        *(arr_in + j) = fgetc(image);
        j++;
    }
    printf("Ciclos: %d\n", j); //Tamaño total de imagen
    printf("Space:  %d\n", space); //Tamaño total precalculado
```

6. Se realiza la transformación de la imagen:
```
 /* ------ Transformación a escala de grises ------*/
    int count = 0;
    #pragma omp schedule(guided)
    {
            #pragma omp for
            for (int i = 0; i < space; i += 3) {
                b = *(arr_in + i);
                g = *(arr_in + i + 1);
                r = *(arr_in + i + 2);
                unsigned char pixel = 0.21 * r + 0.72 * g + 0.07 * b;
                *(arr_in + i) = pixel;
                *(arr_in + i + 1) = pixel;
                *(arr_in + i + 2) = pixel;
                count += 3;
                if (count == ancho * 3) {
                    i += 2;
                    count = 0;
                }
            }
    }
```
> > En la transformación de la imagen es importante observar algunos puntos. Uno de ellos es el uso de multithreading por `#pragma omp scheduled(guided)` y `#pragma omp for`. Además, se utiliza el estándar de conversión 0.21 * r + 0.72 * g + 0.07 * b para la escala de grises. 
> > > Explicación de la transformación: En esta transformación de imagen se toma la intensidad de los valores de _r_, _g_ y _b_ (rojo, verde y azul) para transformar el pixel en una intensidad promedio dentro de la escala de grises. Después se coloca esa intensidad (pixel) y se coloca en tres espacios de memoria consecutivos, ya que cada pixel tiene alojado el formato r, b, g dentro de él. Finalmente, cada fin de línea (cuando count == ancho*3) se reinicia el conteo para proseguir con la siguiente fila de pixeles a transformar. 

7. Se colocan los valores guardados en la imagen de salida.
```
    for (int i = 0; i < space; i++) {
        fputc(*(arr_in + i), outputImage);
    }

    fclose(image);
    fclose(outputImage);
    return 0;
```


### Resultados
Después de correr el código, se genera una imagen nueva con el nombre "img_dd.bmp" como se muestra a continuación:

<a align="left"> <img src="https://user-images.githubusercontent.com/71909072/96181843-3c3a5200-0efa-11eb-86fc-948e358bfe76.png" width=30% url></a>