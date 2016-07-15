actuaVenti.py

llamada al script (lagarto/lagarto-swap/actuaVenti.py) desde lagarto/lagarto-swap/swapmanager.py (def registerValueChanged)

este script envía los comandos a un actuador del Output-board para controlar un sistema de extracción de aire destinado a disminuir la humedad de un sótano en verano (cuidando que el sistema no incremente excesivamente la temperatura del local).

Los sensores principales están situados uno en el exterior de donde se introducirá en el local el aire y otro en el interior del sótano.

Además existen sensores adicionales en la entrada del aire y en la salida.

### proceso

0. el proceso se lanza cuando alguno de los sensores implicados cambia su valor. (de momento se lanza des de lagarto sawpmanager registerValueChanged) (Debería lanzarse desde un nuevo cliente swap).

1. lee los últimos datos de los sensores de la base de datos y la diferencia de tiempo con la hora actual (para prevenir fallos en alguno de los sensores)

2. calibra los resultados ( ver [Calibrado](Calibrado) )

3. obtiene las humedades absolutas (hABS) en función de la temperatura (T) y la humedad relativa (hr).

4. decide si encender o apagar el extractor (se muestra el proceso simplificado):

 - Si hr > 90% y diferencia de hABS > 1gr/m3  >> ON
 - Si hr > 85% y diferencia de hABS > 2gr/m3 y diferencia de T < 7ºC >> ON
 - Si hr > 80% y diferencia de hABS > 3gr/m3 y diferencia de T < 4ºC >> ON
 - En el resto de casos >> OFF

5. envía la orden al actuador. 

## paraHacer
- No he conseguido enviar la orden al actuador desde python. Actualmente envía un comando http.
Daniel  >> recomienda ir a pyswap buscar network y dentro de aqui hay funciones get-mote get-device o get-endpoint o algo parecido. y aqui algo como setValues.