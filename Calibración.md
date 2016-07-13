en realidad se debería llamar armonización :) . 

Aunque el error teórico del sensor [Si7021-A20](https://www.silabs.com/Support%20Documents/TechnicalDocs/Si7021-A20.pdf) es de 3% para la humedad y de 0,4ºC para la temperatura, al ponerlos a prueba se detectan diferencias entre ellos superiores al 10% de humedad y a 1ºC de temperatura.

El valor de los datos originales no se altera. Se calibra en dos puntos que realizan la misma operación:

 - antes de mostrar la monitorización en pantalla (php)

 - antes de evaluar los datos para tomar decisiones. (python)

Esto permite calibrar y recalibrar en cualquier momento incluso de forma retroactiva.

#### proceso
1. se sitúan los sensores en un medio homogéneo de temperatura y humedad. Aislado y permeable al vapor de agua.Curiosamente un sistema idóneo es el que nos proporciona la propia caja de transporte de los panstamps: una pequeña caja de cartón dentro de otra grande con el aislante que viene junto con los módulos.
![calibracion calder](http://climatiza.me/img/caja_calibracion1.jpg)
![calibracion calder](http://climatiza.me/img/caja_calibracion2.jpg)

2. se monitoriza durante un tiempo

3. se deducen los datos para la calibración.
Parece una aproximación adecuada un calibrado mediante una transformación lineal (y= Ax+B). Por lo tanto tenemos que obtener dos puntos para cada línea. Por ejemplo para la temperatura del sensor t23 sería: a 19º disminuir 0,3º y a 28º aumentar 0,2.
Aunque estos datos se pueden deducir con tablas de datos y funciones matemáticas parece que es mas práctico deducirlos de la observación de los gráficos.

4. estos dos pares de datos por línea se trasladan al fichero de configuración 

5. resultado antes y después de la calibración:
![calibracion calder](http://climatiza.me/img/calibracion-calder.gif)
![calibracion senia](http://climatiza.me/img/calibracion-senia.gif)