Índice

* [Calibración](Calibración)
* [Conexión con Base de Datos](Conexión con Base de Datos)

## Conexión de lagarto con base de datos ( aDb.py )
en lagarto/lagarto-swap/swapmanager.py:  llamada a lagarto/lagarto-swap/aDb.py en def registerValueChanged


### creación de la tabla
orden sql (ejemplo para mysql):

> CREATE TABLE lagarto10 (
>   datetime datetime NOT NULL,
>   coment varchar(45) CHARACTER SET latin1 DEFAULT NULL,
>   PRIMARY KEY (datetime)
> ) ENGINE=MyISAM DEFAULT CHARSET=utf8;

el resto de columnas son generadas automáticamente por el script




### paraHAcer
* separar los datos de conexión (usuario y passw) en otro archivo para seguridad.
* trabajar con def main() ¿?
* fichero ejemplo de creación de tabla en DB.

