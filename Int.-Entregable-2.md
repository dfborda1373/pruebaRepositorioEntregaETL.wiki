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

En primer lugar aca se encuentra las inserciones realizadas a la base de datos:

![imagen1](https://user-images.githubusercontent.com/92444727/144174982-eca72747-a394-4158-aa60-ed2fce79d941.png)

![imagen2](https://user-images.githubusercontent.com/92444727/144174971-45579741-3805-4727-82a1-923385791d0a.png)

![imagen3](https://user-images.githubusercontent.com/92444727/144174954-3f8fa7a5-edb0-4ce0-8e16-ea1a05278419.png)

![imagen4](https://user-images.githubusercontent.com/92444727/144174944-9986738d-d29a-4f6a-8f02-8954bd6abf1b.png)

Aca se encuentra tambien las pruebas de las imagenes:

![imagen1](https://user-images.githubusercontent.com/92444727/144175512-e3b85b1a-78cc-4a3f-b6ff-79f8cb23650c.png)

![imagen2](https://user-images.githubusercontent.com/92444727/144175482-06ab2d12-7cce-42e0-89c6-e669afb95e86.png)

![imagen3](https://user-images.githubusercontent.com/92444727/144175449-6e011a92-c22d-4ed4-8087-598a75863513.png)

![imagen4](https://user-images.githubusercontent.com/92444727/144175424-19454e38-6e9f-47c2-9062-00b18faef7c0.png)


Finalmente aca se encuentran estadisticos de las tablas:

Aeropuertos historia

![imagen1](https://user-images.githubusercontent.com/92444727/144176438-fc0e8a9a-0b2a-4096-8374-75a568603b58.png)

Tabla de hecho vuelos

![imagen2](https://user-images.githubusercontent.com/92444727/144176602-24689b1c-df97-4cf5-8772-c1a9e6b6c352.png)

Tipo trafico

![imagen3](https://user-images.githubusercontent.com/92444727/144176771-a03ed0c6-3353-4839-9eed-eb1e5aeb066a.png)

Tipo Vuelo

[tipo_vuelo](https://user-images.githubusercontent.com/92444727/144177718-1041383e-5eaf-4405-bd94-781b3612c280.png)

Fecha

![dimension fecha](https://user-images.githubusercontent.com/92444727/144176858-6c5c35c8-6d97-4b10-bdf2-f76e37e25834.png)
