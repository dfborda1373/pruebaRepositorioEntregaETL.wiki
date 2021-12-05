## Primer análisis propuesto

De acuerdo a la entrega anterior y al mock up propuesto, se desarrolló un tablero de control que permite analizar el porcentaje de capacidad de carga y de pasajeros a través del tiempo y por cada aeropuerto de destino o de origen. Asimismo, permite saber la proporción de vuelos nacionales e internacionales. Esto permite tener una visión clara acerca del estado de los vuelos y la capacidad de los mismos, asimismo, la eficiencia en la asignación de sillas y de capacidad de carga.

Mockup del dashboard:

[Mockup](https://github.com/dfborda1373/pruebaRepositorioEntregaETL/wiki/Entregable2.-Mockups-asociados-a-los-an%C3%A1lisis-propuestos.-Recuerden-que-los-mockups-son-ejemplos-de-la-visualizaci%C3%B3n-propuesta-para-los-an%C3%A1lisis.)

Se puede ver el análisis en el siguiente link:

[Tablero de control: capacidad de carga y pasajeros](https://app.powerbi.com/view?r=eyJrIjoiMmMwMzU4ODQtYjEwNC00YTQ5LWJkNDgtMGY5MTRjZDQ5ODhiIiwidCI6ImZhYmQwNDdjLWZmNDgtNDkyYS04YmJiLThmOThiOWZiOWNjYSIsImMiOjR9)

## Segundo análisis propuesto

Con la información de la fuente externa acerca de vuelos internacionales, se propone realizar un análisis de la cantidad de vuelos a cada uno de los países. Esto permitirá saber cuáles son los destinos más frecuentes y las rutas más utilizadas. Asimismo, permitirá tener visibilidad acerca de las rutas que, a priori, parecerían que no existen. Esto también permitirá tomar decisiones con respecto a estas rutas y a mejorar la asignación de recursos.

Se puede ver el análisis en el siguiente link:

[Tablero de control: Principales destinos y orígenes del tráfico aéreo colombiano](https://app.powerbi.com/view?r=eyJrIjoiOWFhZDJjOWQtMGNjNy00YThkLWE4NDYtOGYxZGUxZWY4ZjcwIiwidCI6ImZhYmQwNDdjLWZmNDgtNDkyYS04YmJiLThmOThiOWZiOWNjYSIsImMiOjR9)

## Tercer análisis propuesto

EL tercer análisis que se contruyó tenía como objetivo _**Comparar el comportamiento de los vuelos en un rango de fechas y para un aeropuerto seleccionado**_. Para ello, se contruyó un análisis OLAP en el cual se pudiera escoger el aeropuerto o aeropuertos deseados así como el rango de fechas donde se desea ver el número de vuelos realizados. AL tener los dos enfoques, donde puede que se esté mirando es el aeropuerto origen o por otro lado el aeropuerto destino, se tienen dos ventanas desplegables para poder contrastar los vuelos que existen de una u otra manera.

En el siguiente archivo se puede ver el resultado del análisis:

[AnalisisOLAP](https://github.com/dfborda1373/pruebaRepositorioEntregaETL/issues/24#issue-1071510503)