# Localized Vacuum Cleaner

Esta práctica busca generar un algoritmo para una aspiradora robótica, buscando en todo momento la máxima eficiencia de la acción.

### Fase de Registro

En primer lugar, hay que crear el mapa sobre el que vamos a navegar. Para establecer la relación entre el mapa y el mundo real, moví el robot a 4 esquinas y, usando diferentes métodos (buscando, por ejemplo, la primera celda que no fuese 0) para ver a qué celda pertenecían estas esquinas, obtuve una relación. Estos fueron los puntos:
* [68,48] = 5.13, -3.28, 0 (estaba mirando hacia el oeste del mapa)
* [68,389] = 2.03, -3.28, -1.57 (estaba mirando hacia el norte del mapa)
* [996,850] = -2.52, 5.56, 1.57 (estaba mirando hacia el este del mapa)
* [996,48] = 5.13, 5.556, 3.14 (estaba mirando hacia el sur del mapa)

Con esto saqué que en el mapa 'y' crece hacia el este del mapa y 'x' crece hacia el sur. En cuanto al mundo de Gazebo, 'x' crece hacia el oeste e 'y' hacia el sur.
Con esto sacamos una relación.

```
(2.03-5.13)/(389-48) = -0.009 
```
Lo que significa que por cada celda, 'x' del mapa disminuye 0.009, por lo que podemos sacar:

```
incognita - 0.009*48 = 5.13 → 0.009*48 + 5.13 = 5.56666 que corresponde a la celdilla 0.
```
Así que si dividimos el mapa en celdas de 25 celdas anteriores, queda esta función para sacar la 'x' de Gazebo según la 'y' del mapa:

```
i = 5.5666 - 0.00909*12.5 - 0.00909*25*y 
```
De la misma manera para sacar la 'y' de Gazebo. Con todo esto tenemos la relación entre el mapa nuevo y el mundo de Gazebo.

Para rellenar la array decidí hacer que si en el mapa había una casilla con 0, las 24 vecinas también tendrían 0 y estas 21 x 25 formarían una celda en el mapa final.

##### Problemas:
El primer problema ha sido elegir un número para las celdas. Primero elegí que el mapa fuese de 41x41, pero se quedaba muy achatado, así que cambié a un 49x41. También, los cálculos anteriores no son perfectos, así que estoy probando diferentes valores para la configuración perfecta.

##### Cambios:
Para verificar si todo estaba correcto, fui moviendo el robot y comprobando si tras hacer un `world2map` y un `map2world` daban valores similares. Esto no sucedía, así que probé con diferentes estrategias hasta que decidí agregar más puntos. Además de agregar más puntos, lo que hice fue añadirles unos cuantos píxeles ya que el píxel de la esquina no correspondía exactamente con las coordenadas que me daba Gazebo. Así que, usando las fórmulas de antes de la misma manera, generé un nuevo `world2map` y un `map2world`, los cuales funcionaban como yo quería.
Al final, las casillas fueron de 16x16 para que pudiese limpiar bien la aspiradora y además de esto, hice un erode para evitar que el robot se metiese en lugares que luego le costaría salir o se chocase con los objetos (este problema lo tuve en la parte de locomoción).




### Fase de planificación

Esta fase es la más sencilla ya que he usado el algoritmo de BSA de tal manera que mi robot comienza yendo al oeste (en el caso de que esto sea posible) y continúa hasta que encuentre un obstáculo o una casilla por la que ya ha pasado. Después del oeste, mirará si puede ir hacia el norte y hará lo mismo que lo dicho anteriormente, a continuación, mirará al este y hará igual y por último, al sur. Mientras va realizando estos desplazamientos, se va marcando en el mapa a los vecinos como puntos de retorno por si entra en una zona crítica. En el caso de que entre en una zona crítica, buscará el punto de retorno más cercano e irá a él.


https://github.com/user-attachments/assets/547573bb-156f-484a-8282-6146d0a47d48


##### Problemas:

En esta fase, el único problema ha sido hacer las espirales de manera correcta, pero ha sido sencillo al añadir whiles.

### Fase de Locomoción

En esta fase, la intención era llegar a las casillas indicadas por el algoritmo anterior. Cabe recalcar que la casilla que se mete en la función `move()` para ir a ella, es la última casilla a la que se puede ir antes de encontrar un obstáculo o una casilla ya visitada.

En `move`, en primer lugar lo que hago es sacar la casilla en la que me encuentro según el `world2map` y las coordenadas de Gazebo. A partir de ahí, saco la posición del centro de la casilla a la que quiero ir, con `map2world`, y sumándole una cierta cantidad para que sea el centro. Con las siguientes líneas de código saco el ángulo que debe tener el robot para ir a la casilla y espero a que llegue a este ángulo (si está más lejos gira más rápido y si está cerca del ángulo, más lento para ser más preciso).
```python
        alpha = math.atan2(dy, dx)

        error_angulo = alpha - yaw_actual
        error_angulo = (error_angulo + math.pi) % (2 * math.pi) - math.pi

```
Una vez obtenido el ángulo, solo queda darle velocidad lineal al robot hasta que llegue al rango que he marcado para que pare. Durante esto también se está reconfigurando el ángulo ya que a veces se desvía un poco.

Otro caso de locomoción es cuando quiere ir a un punto de retorno, y aquí hay dos opciones al trazar una línea recta entre el robot y el objetivo: si hay obstáculo o no.

En el caso de no haber obstáculo, simplemente sigue la línea recta hasta su destino con la función move de antes. El problema viene cuando sí hay obstáculo. Aquí, tras mucho pensarlo, me quedé con el algoritmo de descenso de gradiente para encontrar la mejor ruta, y como los obstáculos ya estaban agrandados, no me resultó complejo conseguirlo. Una vez llega al punto de retorno, continúa haciendo el BSA de manera normal

https://github.com/user-attachments/assets/3c313d8f-51a2-48e7-888b-d932885fd198

##### Problemas: 

El primer problema que tuve fue con el move, ya que no me giraba el ángulo que yo quería hasta que agregué la línea de código que he puesto anteriormente. Otro problema fue el tema del rango de error que ponerle tanto a la posición como al del ángulo del robot, ya que en algunos casos no se quedaba cerca de la posición deseada y en otros comenzaba a hacer espirales. También tuve el problema de chocarse con los obstáculos, que solucioné con un erode, y por último, el descenso por gradiente me costó conseguirlo aunque, con mucha prueba y error, lo logré.