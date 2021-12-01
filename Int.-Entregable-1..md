**Parte1. Las fuentes candidatas analizadas con una descripción corta de las mismas que incluye el proveedor de la fuente, el potencial que ven para la organización al utilizarla y las características generales de la fuente: volumen de datos -filas y columnas-, frecuencia de generación, confiabilidad de la información suministrada.**

### * Fuentes candidatas analizadas:
Al realizar el análisis de las diferentes fuentes de datos disponibles en los recursos de esta entrega, fueron atractivas las fuentes de datos referentes al "Tráfico por equipo" donde, al realizar una exploración de los datos, se encontró información de interés sobre vuelos internacionales, realizados desde y hacia Colombia, que adicionalmente, se ajustan de una forma adecuada a los datos previamente transformados para entregas anteriores.

El proveedor de la fuente es la página oficial de la AERONAÚTICA CIVIL:
[URL Aeronáutica Civil](https://www.aerocivil.gov.co/atencion/estadisticas-de-las-actividades-aeronauticas/bases-de-datos)

Los datos fueron tomados del repositorio "Trafico por equipo":
![Aeronáutica Civil](https://user-images.githubusercontent.com/92928916/144161138-1b6b04db-67ba-4360-b339-565f3e257dc1.png)

Se incluyeron al análisis las medidas previamente disponibles en vuelos nacionales ('vuelos', 'carga_bordo', 'carga_ofrecida', 'sillas', 'pasajeros', para los vuelos internacionales que tienen como origen o destino a Colombia, comprendidos en los periodos de 2010 a 2018, información que no se había tenido disponible desde que se inició con los análisis de Infraestructura Invisible. 


**Parte2. El perfilamiento de datos de la fuente seleccionada, para integrar en esta entrega, dentro de las fuentes candidatas. A nivel del perfilamiento de datos recuerde incluir el número de registros del archivo o tabla a integrar y el periodo de tiempo que reportan los datos. Para cada campo de la fuente, incluir una descripción en texto y estadísticas del mismo. En el caso de columnas numéricas, debe incluir el valor mínimo, máximo, media, mediana, desviación estándar y valores faltantes. En el caso de las columnas categóricas, debe indicar el número de categorías y de valores faltantes y, por cada categoría, el número de registros. Se recomienda incluir histogramas para describir mejor las variables entregadas. Adicionalmente, a nivel de calidad de datos, debe incluir análisis de datos faltantes, datos duplicados, datos inconsistentes. Recuerde acompañar las imágenes de texto explicativo sobre las mismas.**

Se tienen entonces un total de 9 archivos, uno para cada uno de los años comprendidos entre 2010 y 2018, con extensión '.csv'

| Archivo | Filas | Columnas |
|---------|-------|----------|
|2010     | 35533 |  25      |
|2011     |38660  | 25       |
|2012     |41381  | 25       |
|2013     |44431  | 25       |
|2014     |43313  | 25       |
|2015     |37075  | 24       |
|2016     |38975  | 25       |
|2017     |40538  |23        |
|2018     |42183  | 23       |
|---------|-------|----------|
|TOTAL    |724178 |      25  |

Los campos de interés presentes en los datos externos se describen a continuación:


'AÑO', Año en que se realizan los vuelos 
- Se tienen 9 valores únicos, presentados en la tabla anterior, así como la cantidad de datos con los que cuenta cada archivo, distribuidos de la siguiente manera.

![Años](https://user-images.githubusercontent.com/93018336/144177714-526eaf52-7948-42a6-83d9-0ea2feb1b62b.png)

'MES', Mes en que se realizan los vuelos
- Se tienen 12 valores únicos, correspondientes a cada uno de los meses del año
. Los vuelos se distribuyen a través de estos de la siguiente forma

![Meses](https://user-images.githubusercontent.com/93018336/144177882-a8962339-49e0-4793-8076-6ff4016e799c.png)


'Sigla Empresa' : Sigla de la empresa que realiza el vuelo
'Nombre Empresa', Nombre de la empresa que realiza los vuelos

- Se tienen 197 registros únicos distribuidos de la siguiente forma

![Empresa](https://user-images.githubusercontent.com/93018336/144175921-4e9b3634-963f-4e47-a0f0-776e647faf0d.png)

- 1 registros faltantes


'Destino' Sigla de identificación del aeropuertos de destino

'Origen' Sigla de idetificación del eropuerto de origen

- Se tienen 1013 registros únicos de Origen
- Se tiene 1 único registro faltante


'Ciudad Destino', Ciudad donde se ubica el aeropuerto de destino

'Ciudad Origen', Ciudad donde se ubica el aeropuertos de origen

- Se tienen 532 registros únicos distribuidos de la siguiente forma

![Ciudad Origen](https://user-images.githubusercontent.com/93018336/144177054-0fbba249-9093-4326-8b7e-9247d88f1156.png)
- 518 filas faltantes


'Pais Destino', País donde se ubica el aeropuerto de destino

'Pais Origen', País donde se ubica el aeropuertos de origen
- Se tienen 77 registros únicos distribuidos de la siguiente forma, siendo la moda Colombia

![Pais Origen](https://user-images.githubusercontent.com/93018336/144177342-506c0c23-3442-4d83-acb1-328f9295d4e6.png)
- 518 registros faltantes


'Tipo Vuelo', Indica el tipo de vuelo al cual se refiere
- Se tienen 4 categorías posibles
-- C: Chárter
-- R: Regular
-- T: Taxi 
-- A: Adicionales
- Los datos se distribuyen de la siguiente forma

![Tipo Vuelo](https://user-images.githubusercontent.com/93018336/144178537-78abc6bf-89fc-4357-9c8e-1e24ce7cb896.png)


'Trafico' Indica el tipo de tráfico al cual se refiere 
- Se tienen 3 categorías posibles (I: Internacional, N: Nacional o E: Externo),
- Los datos se distribuyen en las categorias de la siguiente forma
![Tráfico](https://user-images.githubusercontent.com/93018336/144178756-06ee7543-dc1c-4853-9c87-8ee12080c346.png)

'Vuelos', Cantidad de vuelos realizados
'Sillas', total de sillas ofrecidas, es decir, disponibilidad de pasajeros
'Carga Ofrecida Kg', sumatoria de carga en KG ofrecidos en los vuelos
'Pasajeros A Bordo', Pasajeros transportados en los vuelos
'Carga a Bordo Kg', Carga total transportada

A continuación se presentan los datos de perfilamiento para las variables numéricas mencionadas

![Numericos](https://user-images.githubusercontent.com/93018336/144179929-91aa3ac7-55f4-44df-bc87-8e47ca974c0b.png)



Adicionalmente se realiza un análisis de registros faltantes, duplicados, e incosnsistentes en la sección de perfilamiento de los datos, información disponible en el proceso de ETL

Los hallazgos relevantes se resumen en la siguiente imagen

![Limpieza](https://user-images.githubusercontent.com/93018336/144180270-fff4b908-20a9-425b-8c6a-6159a3d526b0.png)
