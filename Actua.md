actuaVenti.py

llamada al script (lagarto/lagarto-swap/actuaVenti.py) desde lagarto/lagarto-swap/swapmanager.py (def registerValueChanged)

este script envía los comandos a un actuador del Output-board para controlar un sistema de extracción de aire destinado a disminuir la humedad de un sótano en verano (cuidando que el sistema no incremente excesivamente la temperatura del local).

Los sensores principales están situados uno en el exterior de donde se introducirá en el local el aire y otro en el interior del sótano.

Además existen sensores adicionales en la entrada del aire y en la salida.

### proceso

1. lee los últimos datos de los sensores de la base de datos

2. calibra los resultados ( ver [Calibrado](Calibrado) )

3. obtiene las humedades absolutas (hABS) en función de la temperatura (T) y la humedad relativa (hr).

3. decide si encender o apagar el extractor (se muestra el proceso simplificado):

 - Si hr > 90% y diferencia de hABS > 1gr/m3  >> ON
 - Si hr > 85% y diferencia de hABS > 2gr/m3 y diferencia de T < 7ºC >> ON
 - Si hr > 80% y diferencia de hABS > 3gr/m3 y diferencia de T < 4ºC >> ON
 - En el resto de casos >> OFF

## paraHacer
- No he conseguido enviar la orden al actuador desde python. Actualmente envía un comando http.
- Debe llamarse cuando algún sensor implicado envié un dato. De momento el script es independiente y es llamado por cron.