**Parte1. La imagen de la nueva versión del modelo dimensional propuesto, la descripción de los elementos nuevos del mismo, los scripts de creación de las tablas si cambiaron.**

En primer lugar aca vemos la tabla de dimension que tiene la misma estructura que se venia manejando antes, es decir se mantiene la tabla de hechos y las dimensiones. Por un lado internamente lo que ocurre es que se agregaron vuelos internacionales que antes no estabana mapeados en las tablas existentes. Por otro lado, en la dimensiones de aeropuertos(origen y destino) se incluyó el país, que antes no se estaba considerando.

![imagen1](https://user-images.githubusercontent.com/92444727/144171593-84de751d-4d20-49f5-bce7-f18a5551afda.png)

**Parte2. El código asociado al proceso ETL que toma los datos de la nueva fuente a incorporar.**

Acá vemos, de acuerdo a lo mencionado en el entregable 1, los archivos seleccionados, los cuales fueron subidos al respositorio de Github.

![imagen1](https://user-images.githubusercontent.com/92444727/144172747-e871910e-95fe-4842-8554-672ae9fd771d.png)

Posterior a subirlos, aca se continuó y comenzó el perfilamiento de los archivos. En primer lugar se hizo una agregación de las diferentes fuentes de datos de cada mes.

![imagen2](https://user-images.githubusercontent.com/92444727/144172716-478e73a0-ddaa-455f-a9c8-305b424300ba.png)

![imagen3](https://user-images.githubusercontent.com/92444727/144172706-1b50ca34-9f7c-4a84-b1b6-3f122dad0ff9.png)

De este listado de información de aeropuertos que venia en vuelos, obtuvimos la información a partir de las siglas de nuevos aeropuertos.

![imagen4](https://user-images.githubusercontent.com/92444727/144172694-68b3edc0-79ef-40bb-8cc2-ff1aa08ae1a9.png)

Aqui se ve la continuacion del perfilamiento donde se extraen nulos, se hacen modificaciones del nombre de las columnas entre otros:
![imagen5](https://user-images.githubusercontent.com/92444727/144174012-9ef86c6d-01fd-4dd8-830e-db25b2d34b5d.png)

**Parte3. El resultado del estado final de la base de datos, con estadísticas sobre filas y columnas de las dimensiones y tablas de hecho y, con ejemplos de los registros insertados en las dimensiones y tablas de hecho que cambiaron por la incorporación de la nueva fuente de datos.**