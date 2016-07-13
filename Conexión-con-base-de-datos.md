## Conexión de lagarto con base de datos ( aDb.py )
en lagarto/lagarto-swap/swapmanager.py:  llamada a lagarto/lagarto-swap/aDb.py en def registerValueChanged
(esto es una solución provisional, lo que se pretende es crear un nuevo cliente de swap mediante pyswap desde el que se realice la llamada a aDb.py)

### creación de la tabla
orden sql (ejemplo para mysql):

> CREATE TABLE lagarto10 (
>   datetime datetime NOT NULL,
>   coment varchar(45) CHARACTER SET latin1 DEFAULT NULL,
>   PRIMARY KEY (datetime)
> ) ENGINE=MyISAM DEFAULT CHARSET=utf8;

el resto de columnas son generadas automáticamente por el script




### paraHacer
* separar los datos de conexión (usuario y passw) en otro archivo para seguridad. (En aDB.py y en actuaVenti.py)
* trabajar con def main() ¿?
* crear nuevo cliente de swap (como lo son swapdmt-cmd o lagarto)


