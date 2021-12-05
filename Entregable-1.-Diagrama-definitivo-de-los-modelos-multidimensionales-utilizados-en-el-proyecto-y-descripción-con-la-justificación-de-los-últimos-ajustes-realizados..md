En base a la retroalimentación, a los análisis propuestos y al nivel de detalle que se desea llegar y a las nuevas fuentes de datos, se propone que el modelo dimensional sea el siguiente:

![imagen1](https://user-images.githubusercontent.com/92444727/144171593-84de751d-4d20-49f5-bce7-f18a5551afda.png)

En primer lugar, se han considerado las dimensiones solicitadas por el cliente (tipo Tráfico y tipo Vuelo), además, la fuente externa agrega datos directamente a la tabla de hechos debido a que considera vuelos internacionales. En ese sentido, se ha agregado en la tabla de hechos y en las dimensiones de AeropuertoHistoriaOrigen y AeropuertoHistoriDestino el campo país, para determinar si es que el vuelo proviene o se dirige a un aeropuerto nacional o internacional. Finalmente, en estas dimensiones, para considerar los cambios históricos, se han considerado los campos de fecha inicio, fecha fin y el estado actual.

Las otras dimensiones del modelo se mantienen debido a que han demostrado ser suficientes y útiles al momento de realizar los análisis solicitados y proponer nuevos análisis.