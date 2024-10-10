# Localized Vacuum Cleaner

Esta práctica busca generar un algotirmo para una aspiradora robótica, buscando en todo momento la maxima eficiencia de la acción.

### Fase de Registro

En primero lugar hay que crear el mapa sobre el que bamos a navegar. Para sacar la relacion entre el mapa y el mundo real moví el robot a 4 esquinas y usando diferentes metodos (buscando, por ejemplo, la primera celda que no fuese 0) para ver a que celdilla pertenecia estas esquinas obtuve una relación. Estos fueron los puntos:
* [68,48] = 5.13, -3.28, 0 (estaba mirando hacia el oeste del mapa) 
* [68,389] = 2.03, -3.28, -1.57 (estaba mirando hacia el norte del mapa) 
* [996,850] = -2.52, 5.56, 1.57 (estaba mirando hacia el este del mapa) 
* [996,48] = 5.13, 5.556, 3.14 (estaba mirando hacia el sur del mapa) 

con esto saque que en el mapa 'y' crece hacia el este del mapa y 'x' crece hacia el sur. En cuanto al mundo de gazebo, 'x' crece hacia el oeste e 'y' hacia el sur.
con esto sacamos una relación.https://github.com/jlozanot2021/robotica-de-servicio/wiki/Localized-Vacuum-Cleaner/_edit
```
(2.03-5.13)/(389-48) = -0.009 
```
Lo que significa que por cada celdilla, x del mapa disminuye 0.009, por lo que podemos sacar:
```
incognita - 0.009*48 = 5.13 → 0.009*48 + 5.13 = 5.56666 que corresponde a la celdilla 0.
```
Asi que si dividimos el mapa en celdillas de 25 celdillas anteriores queda esta funcion para sacar la x de gazebo según la y del mapa.
```
i = 5.5666 - 0.00909*12.5 - 0.00909*25*y 
```
de la misma manera para sacar la 'y' de gazebo. Con todo esto tenemos la relacion entre el mapa nuevo y el mundo de gazebo.

Para rellenar la array decidi hacer que si en el mapa habia una casilla con 0, las 24 vecinas tambien tendrian 0 y estas 21 x 25 formarian una celda en el mapa final

##### Problemas:
El primer problema ha sido elegir un numeor para las celdillas. Primero elegí que el mapa fuese de 41x41 pero se quedaba muy achatado, asi que cambie a un 49x41. Tambien, los calculos anteriores no son perfectos, así que esto probando diferentes valores para la configuración perfecta.

##### Cambios:
Para verificar si todo estaba correcto fui moviendo el robot y comprobando si tras hacer un world2map y un map2world daban valores similares. Esto no sucedia, asi que probe con diferentes estrategias hasta que decidí agregar más puntos. Ademas de agregar más puntos, lo que hice fue añadirles unos cuantos pixeles ya que el pixel de la esquina no correspondia exactamente con las coordenadas que me daba gazebo. Asi que usando las formulas de antes de la misma manera, generé un nuevo world2map y un map2world los cuales funcionaban como yo quería.
Al final, las casillas fueron de 16x16 para que pudiese limpiar bien la aspiradora y ademas de esto hice un erode para evitar que el robot se metiese en lugares que luego le costaría salir o se chocase con los objetos (este problema lo tuve en la parte de locomoción).


### Fase de planificación

Esta fase es la mas sencilla ya que he usado el algoritmo de BSA de tal manera que mi robot comienza yendo al Oeste (en el caso de que esto sea posible) y continua hasta que encuentre un obstáculo o una casilla por la que ya ha pasado. DEspues del Oeste mirará si puede ir hacía el Norte y hará lo mismo que lo dicho anteriormente, a continuación, mirará el Este y hara igual y por último el Sur. Mientras va realizando estos desplazamientos, se va marcando en el mapa los vecinos como puntos de retorno por si entra en una zona crítica. En el caso de que entre en una zona crítica, buscará el punto de retorno mas cercano e irá a él.

[Ver video](https://github.com/jlozanot2021/robotica-de-servicio/tree/main/media/algoritmo.mp4)

##### Problemas:

En esta fase el único problema ha sido el hacer las espirales de manera correcta, pero ha sido sencillo al añadir whiles.

### Fase de Locomoción

En esta fase la intención era llegar a las casillas indicadas por el algoritmo anterior. Cabe recalcar que la casilla que se mete en la función move() para ir a ella, es la última casilla a la que se puede ir antes de encontrar un obstáculo o una casilla ya visitada.

En move en primer lugar lo que hago es sacar la casilla en la que me encuentro segun el world2map y las coordenadas de gazebo. A partir de ahí, saco la posición del centro de la casilla a la que quiero ir, con map2world, y sumandole una cierta cantidad para que sea el centro. Con las siguientes lineas de código saco el ángulo que debe tener el robot para ir a la casilla y espero a que llegue a este ángulo (si esta mas lejos gira más rápido y si esta cerca del angulo más lento para ser más preciso).

```
        alpha = math.atan2(dy, dx)

        error_angulo = alpha - yaw_actual
        error_angulo = (error_angulo + math.pi) % (2 * math.pi) - math.pi
```

Una vez obtenido el angulo, solo queda darle velocidad lineal al robot hasta que llegue al rango que he marcado para que pare. Durante esto también se esta reconfigurando el ámgulo ya que a veces se desvia un poco.

Otro caso de locomoción es cuando quiere ir a un punto de retorno y aqui hay dos opciones al trazar una linea recta entre el robot y el objetivo: si hay obstaculo o si no.

En el caso de no haber obstaculo, simplemente sigue la linea recta hasta su destino con la función move de antes. 
El problema viene cuando si hay obtaculo. Aqui tras mucho pensarlo me quede con el algoritmo de descenso de gradiente para encontrar la mejor ruta y como los obtaculos ya estaban agrandados, no me resultó complejo conseguirlo.
Una vez llega a el punto de retorno , continua haciendo el BSA de manera normal


[![Video](https://www.4webs.es/blog/wp-content/uploads/2017/12/video-marketing-para-ecommerce.jpg)](https://github.com/jlozanot2021/robotica-de-servicio/tree/main/media/videofinal.mp4)


##### Problemas: 

EL primero problema que tuve fue con el move ya que no me giraba el angulo que yo queria hasta que agregé la linea de código que he puesto anteriormente. Otro problema fue el tema del rango de error que ponerle tanto a la posicón como al del angulo del robot, ya que en algunos casos no se quedaba cerca de la posición deseada y en otros comenzaba a hacer espirales. Tuve también el problema de chocarse con los obstaculos que solucione con un erode y por último el descenso por gradiente me costó conseguilo aunque con mucha prueba y error lo logré.