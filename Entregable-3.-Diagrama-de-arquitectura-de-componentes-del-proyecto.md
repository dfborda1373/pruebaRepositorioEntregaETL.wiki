# Diagrama de arquitectura de componentes del proyecto

![ETL ](https://user-images.githubusercontent.com/92928916/144163189-dd21ddab-6431-45dd-91d8-2f7d7ec4291a.png)

En la figura se muestra el proceso de ETL que es el principal componente de la arquitectura del proyecto. Este proceso de ETL carga información de fuentes externas y de las brindadas por el cliente, las procesa, elimina duplicados y valores erróneos. Este paso se incluyo después de realizar el perfilamiento de datos correspondiente y caer en cuenta que existían datos erróneos, como fechas incorrectas o aeropuertos duplicados. Este proceso de limpieza es posterior a la transformación, en donde se homologan los aeropuertos de la fuente externa y se coloca el atributo País. Una vez que la información esté correctamente homologada, se importa a través de una conexión al datamart en SQL Server. 

En SQL Server se ha diseñado un datamart con las dimensiones y tabla de hechos correspondiente para responder las preguntas de negocio planteadas, además de poder ser el insumo para los análisis OLAP y tableros de control. La estructura de la arquitectura resumida se muestra a continuación: