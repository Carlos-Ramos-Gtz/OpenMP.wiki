En esta sección se analizará la segunda transformación: **Inversión de imágenes**.

Imagen seleccionada:

<a href="https://i0.wp.com/nypost.com/wp-content/uploads/sites/2/2019/09/tv-scooby-doo-2b.jpg?quality=80&strip=all&ssl=1" align="left"> <img src="https://i0.wp.com/nypost.com/wp-content/uploads/sites/2/2019/09/tv-scooby-doo-2b.jpg?quality=80&strip=all&ssl=1" width=30% url></a>

Consideraciones importantes:
1. El procesamiento de esta imagen también tomará en cuenta el procesamiento anterior **transformación a blanco y negro** con el objetivo de que la misma imagen sea reutilizada para futuros proyectos.
2. El código se encuentra en la sección de <>Code de este proyecto bajo el nombre de "bmp_headers_v2.c".
3. El formato de la imagen debe convertirse a ****.bmp****
4. Si se desea utilizar otra imagen, favor de considerar los cambios en las dimensiones: alto y ancho.

### Inversión de imagen

1. Considerar los pasos 1-5 de la transformación anterior para transformar la imagen a blanco y negro. Añadir la siguiente variable donde colocaremos la imagen de salida:
`unsigned char* arr_out = (unsigned char*)malloc(space * sizeof(unsigned char));`

2. Considerar el paso 6 de la transformación anterior para transformar la imagen a blanco y negro. Cambiar el uso de la paralelización por una en secciones como se muestra a continuación:
```
/* ------ Transformación a escala de grises ------*/
    int count = 0;
    #pragma omp parallel 
    {
    #pragma omp sections
        {
    #pragma omp section 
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

3. Se realiza el proceso de inversión dentro de la estructura de paralelización:
```
   #pragma omp sections
        {
   #pragma omp section
            for (int i = 0; i < alto; i++) {
                for (int j = 0; j < (ancho * 3); j += 3) {
                    *(arr_out + (i * ((ancho * 3))/*+2 mario image*/) + j) = *(arr_in + (i * ((ancho * 3))) + (ancho * 3) - j);
                    *(arr_out + (i * ((ancho * 3))) + j + 1) = *(arr_in + (i * ((ancho * 3))) + (ancho * 3) - j - 1);
                    *(arr_out + (i * ((ancho * 3))) + j + 2) = *(arr_in + (i * ((ancho * 3))) + (ancho * 3) - j - 2);
                }
            }
        }
    }
```

4. Se colocan los valores guardados en la imagen de salida.
```
    for (int i = 0; i < space; i++) {
        fputc(*(arr_out + i), outputImage);
    }

    fclose(image);
    fclose(outputImage);
    return 0;
```

### Resultados previos

<a align="left"> <img src="https://user-images.githubusercontent.com/71909072/96181843-3c3a5200-0efa-11eb-86fc-948e358bfe76.png" width=30% url></a>

### Resultados

<a align="left"> <img src="https://user-images.githubusercontent.com/71909072/96180136-9e458800-0ef7-11eb-9f17-1ab49f7f4cfd.png" width=30% url></a>
