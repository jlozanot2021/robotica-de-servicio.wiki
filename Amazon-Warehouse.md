### Objetivo

El objetivo de esta practica es planificar (con OMPL) una ruta del robot al palet y una ruta de vuelta cargando dicho palet y ejecutarla en ambos casos.


### Comienzo

Lo primero que hize fue intentar entender el codigo de [OMPL](https://ompl.kavrakilab.org/) que se nos proporcionaba como ejemplo. Saque las dimensiones del mapa descargando la imagen del repositorio y de esta manera ya podia comenzar a trazar diferentes rutas y visualizarlas teniendo un isvalidState muy simple en el que unicamente se comprobaba si el pixel que daba el State esta 0 o 127. Para ello creé una función world2map y map2world.

[](https://es.wallapop.com/item/camara-digital-sony-cybershot-1073182881)