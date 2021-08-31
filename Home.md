Este código permite resolver cualquier integral definida a través de un método numérico (siempre y cuando sea integrable en ese intervalo), usando paralelización con un número de threads óptimo para mi equipo personal. Dicho número de hilos puede variar dependiendo el equipo, el procesador y la memoria RAM.
Hay que insertar la función en el código y también los límites (tanto superior como inferior) para poder integrar la función adecuadamente. También pueden variar los números pasos para la aproximación.

Como futuras mejoras se podría introducir en terminal tanto la petición de limites superiores como inferiores, como la función a integrar, y no tener que recompilar para ejecutar cada vez.

En esta ocasión se fue específico en la función y el intervalo a integrar, especificados en la descripción del código. También se adjunta la foto del resultado.

Para compilar y correr el programa (una vez instalado openMP), son las siguientes líneas de código en terminal
gcc-11 -fopenmp IntegralMetNum.c -o test
./test