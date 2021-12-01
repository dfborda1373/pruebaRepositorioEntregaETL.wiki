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


'MES', Mes en que se realizan los vuelos

'Sigla Empresa' : Sigla de la empresa que realiza el vuelo
'Nombre Empresa', Nombre de la empresa que realiza los vuelos

'Origen' Sigla de idetificación del eropuerto de origen
'Ciudad Origen', Ciudad donde se ubica el aeropuertos de origen
'Pais Origen', País donde se ubica el aeropuertos de origen

'Destino' Sigla de identificación del aeropuertos de destino
'Ciudad Destino', Ciudad donde se ubica el aeropuerto de destino
'Pais Destino', País donde se ubica el aeropuerto de destino

'Vuelos', Cantidad de vuelos realizados
'Sillas', total de sillas ofrecidas, es decir, disponibilidad de pasajeros
'Carga Ofrecida Kg', sumatoria de carga en KG ofrecidos en los vuelos
'Pasajeros A Bordo', Pasajeros transportados en los vuelos
'Tipo Vuelo', Tipo de vuelo I: Internacional N: Nacional E: Extranjero
'Carga a Bordo Kg', Carga total transportada
