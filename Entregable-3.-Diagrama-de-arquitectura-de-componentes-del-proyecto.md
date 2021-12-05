# Diagrama de arquitectura de componentes del proyecto

![ETL ](https://user-images.githubusercontent.com/92928916/144163189-dd21ddab-6431-45dd-91d8-2f7d7ec4291a.png)

En la figura se muestra el proceso de ETL que es el principal componente de la arquitectura del proyecto. Este proceso de ETL carga información de fuentes externas y de las brindadas por el cliente, las procesa, elimina duplicados y valores erróneos. Este paso se incluyo después de realizar el perfilamiento de datos correspondiente y caer en cuenta que existían datos erróneos, como fechas incorrectas o aeropuertos duplicados. Este proceso de limpieza es posterior a la transformación, en donde se homologan los aeropuertos de la fuente externa y se coloca el atributo País. Una vez que la información esté correctamente homologada, se importa a través de una conexión al datamart en SQL Server. 

En SQL Server se ha diseñado un datamart con las dimensiones y tabla de hechos correspondiente para responder las preguntas de negocio planteadas, además de poder ser el insumo para los análisis OLAP y tableros de control. La estructura de la arquitectura resumida se muestra a continuación:

![Arquitectura](https://user-images.githubusercontent.com/92904650/144735973-bd4e8a29-e2da-4dc0-a8c4-8ed2d39c578b.jpg)

Como se puede observar en la imagen, las fuentes externas e internas alimentan al datamart, que cuenta con un modelo dimensional especialmente diseñado para soportar los análisis planteados y solicitados. La información viaja de las fuentes al datamart a través de un proceso ETL descrito anteriormente. Finalmente, el datamart es la fuente principal para realizar los tres análisis descritos: tablero de control de capacidad de carga y pasajeros, tablero de control de principales destinos y orígenes del tráfico aéreo colombiano y el análisis OLAP de cobertura y comportamiento de vuelos y aeropuertos de Colombia.

Con estos análisis se resuelven las preguntas de negocio planteas y permite realizar muchos más análisis que los solicitados inicialmente, lo que le agrega valor al proyecto y al cliente.

El proceso ETL actualmente se encuentra a demanda, sin embargo, se sugiere programar su ejecución automática diariamente para mantener la información actualizada. En base a los análisis y a la cantidad de información, no existe evidencia para soportar un esquema de infraestructura de datos a tiempo real, por lo que tener la información con desfase de un día sería más que suficiente.

A continuación, se presenta la ETL utilizada:

[Proceso ETL](https://github.com/dfborda1373/pruebaRepositorioEntregaETL/blob/main/ETL%20-%20VF%202.0.ipynb)

Finalmente, como metodología, se propone, para la etapa final del proyecto, además de la programación de la ETL para la ejecución diaria, una sesión de entrega de análisis y generación de insigths co el equipo de negocio para que, en base a los análisis actuales (tableros de control y cubos OLAP), se puedan definir nuevos análisis y también, generar acciones específicas de manera que los análisis se transformen en acciones realizables por el equipo de negocio. Finalmente, se sugiere mantener a un miembro del equipo para que pueda dar mantenimiento a los entregables actuales y atender, en caso haya alguna incidencia. Asimismo, se sugiere una capacitación general al equipo de negocio para que ellos puedan interactuar directamente con los análisis brindados sin necesidad de tener el soporte de la consultoría.
