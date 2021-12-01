### Parte1. Avance del proceso de ETL. Notebook del ETL y descripción del mismo utilizando una imagen del proceso como la siguiente:

![ETL ](https://user-images.githubusercontent.com/92928916/144163189-dd21ddab-6431-45dd-91d8-2f7d7ec4291a.png)

En la figura se muestra el proceso ETL planteado. En primer lugar, se busca conectarse directamente a las fuentes de datos de GitHub de la tercera etapa que fueron entregadas por el cliente. Asimismo, después de lograr la conexión, se propone un perfilamiento de datos para revisar la completitud y correctitud de las fuentes de datos entregadas por el clientes. De la misma manera, una vez identificados los valores nulos, duplicados y erróneos, se propone eliminarlos  debido a que no se cuenta con información para poder realizar una corrección. Después, se propone realizar un proceso que permita añadir cambios históricos en las dimensiones de aeropuertos; todo esto con el fin de mantener información histórica y la información actualizada en las dimensiones. Finalmente, se propone una inserción haciendo uso de la librería PYODBC de PYTHON directamente a una base de datos SQL Server, que sería la fuente de los análisis OLAP y tableros de control.

### Parte2. Avance de la implementación de los análisis. Una imagen del desarrollo que tienen actualmente.

De acuerdo a lo anterior, en la implementación se ha venido avanzando de manera acelerada. Por lo mismo, acá está una imagen de como quedó el cubo OLAP y la base de datos con el cual se está haciendo uno de los análisis. Vale aclarar que en la base de datos se encuentran mas tablas de las del cubo dado que ahí quedaron guardadas las tablas de aeropuertos y vuelos de las anteriores etapas.

![ImagenBase](https://user-images.githubusercontent.com/92444727/144155208-0f2c43af-7ad8-4ce0-854b-65927e4cebdd.png)

![Imagen 1](https://user-images.githubusercontent.com/92444727/144155102-2bf4913a-29ac-49c8-985a-09b1cebbd525.png)

Asi mismo aca se puede ver todas las opciones que se tiene en el cubo OLAP en excel:

![imagen2](https://user-images.githubusercontent.com/92444727/144156302-61212419-a68d-4ee3-b4f2-85b0d97bffd1.png)

Los análisis en este caso ya los tenemos avanzados. Es por esto que no hay diferencia entre los mockups (pues no hubo necesidad de ese paso intermedio). Por ende aca se pondrán las imagenes de los análisis tanto de Power BI y de Análisis OLAP que se están haciendo):


![Analisis 1](https://user-images.githubusercontent.com/92444727/144141000-2dc842fb-2720-444e-89c6-527b1e4c981c.png)


![Analisis 2](https://user-images.githubusercontent.com/92444727/144140979-be22aee7-51f4-4f32-9022-d4524842c676.png)

