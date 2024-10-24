### Objetivo
La misión de esta práctica es encontrar a las diferentes personas que se encuentran en el mar, primero yendo a la posición en la que se tuvo contacto con ellos por última vez y a partir de ahí, realizar la busqueda e ir notificando de la posición de cada superviviente.

### Comienzo

Para comenzar con esta práctica, lo primero que hice fue tratar de entender como funcionaban las diferentes funciones del dron ya que era la primera vez que lo usabamos. Mi primer programa consistia en hacer despegar al dron y comandarle diferentes velocidades para que fuese a diferentes puntos usando un move parecido al de la anterior práctica.

### Primer intento

Trás entender como funcionaba en primer lugar decidí hacer la busqueda en espiral. En este intento únicamente despegaba a una altura de 20 y comenzaba a aumentar la velocidad cada segundo en 0.1 por lo que se generaba una espiral. El problema de este intento fue que a una determinada velocidad el dron perdia bastante el control por lo que decidí cambiar a hacer cudrados.

### Segundo intento

En el segundo intento, despues de haber cambiado la forma de la exploración, empecé a intentar buscar caras. Para ello, mi primera decision fue eliminar el agua ya que en algunos momentos me detectaban cosas que no eran. Además de esto, hice que en el momento que detectase algo que no es agua, girase la imagen en unos determinados ángulos ya que solo me detectaba a Obama y mis compañeros me dijeron que intentase esto. Tras conseguir detectar las caras intente mezclar esto con el move de la practica anterior, lo que generó un codigo muy difícil ya que buscaba caras mientras giraba y mientras se movia hacía delante. Agrege que solo printease la ubicación si la persona se encontraba fuera de un radio que probé con diferentes valores y me quede con uno de 5m. Me hubiese gustado hacer que,una vez detectada la cara, se posase encima de ella, pero tuve demasiados problemas para implementarlo .Después de esto, intenté que, una vez detectase una cara, comenzase de nuevo la espiral ecima de ella, el problema de esto es que si por algun motivo una persona se encontraba en el otro lado que las demás personas le costaría mucho detectarle. Además de todos estos problemas, se sumaba que solo podía usar contro en posición para descender, por lo que decidí cambiar bastante el código y comenzar la tercera versión.

### Tercer intento y último

En esta versión eliminé mi 'move' entero para que usase velocidades en 'x' e 'y' y posición en 'z'. En este nuevo 'move' únicamente se buscaria llegar a la posicón comandando esta velocidades y comprobando si se ha llegado o no. Además, agrege una maquina de estados que voy a explicar acontinuación

### Máquina de estados final

#### GO_2_LAST_KNOWN_POSITION

Este estado únicamente se encarga del despegue e ir a la posición donde se tuvo contacto con los supervivientes. En este move he puesto un error alto de 5.0 con la posición ya que lo que necesito es que se acerque a esa zona. Además la altura a la que va es de 20m. En el caso de que durante este estado pase el tiempo asignado a la batería, el robot volverá al barco inicial.

#### SEARCH_SOMETHING

En este estado se busca cualquier cosa que no sea agua. La busqueda se realiza haciendo un cuadrado el cual va creciendo y de esta manera encontaría cualquier objeto posible, lo que en un caso real significaría que cerca deben estar los supervivientes (en este caso solo hay personas pero lo he intentado hacer realista). La altura sigue siendo de 20. En el caso de que durante este estado pase el tiempo asignado a la batería, el robot volverá al barco inicial.

#### DESCEND

Este estado solo sirve para descender a una altura de 2 metros y asi detectar las caras con más facilidad y que la posición que envie sea más exacta que con cualquier otro valor testeado. En el caso de que durante este estado pase el tiempo asignado a la batería, el robot volverá al barco inicial.

#### SEARCH_4_PEOPLE

Este estado es el que busca a las personas. En primer lugar realiza el cuadrado de manera que cada vez que lo acaba aumenta un metro. Mientras se va moviendo a su siguiente posición, busca en primer lugar algo que no sea augua y si lo encuentra, busca la cara. En el caso de que la encuentre se publica su posición en utm. Este estado se realiza hasta que se acabe la batería, lo que haria que fuese a la base.

#### GO_2_LAND

Este estado solo busca llegar al barco para aterrizar. Lo hace de manera controlada y lo más exacto posible.

#### RECHARGING

Este estado es ficticio ya que no racarga nada, pero he añadido que muestre las posiciones de las personas encontradas y fotos de cada una.

### Video


https://github.com/user-attachments/assets/19837a08-8bcc-4062-9b39-09b1b32a1b4e

(Esta a velocidad x4 y con bateria del dron de 6 min para no hacerlo muy largo y que se vea que lo hace)


Asi detecte el rengo de colores del agua

![Captura desde 2024-10-20 13-31-02](https://github.com/user-attachments/assets/c6988c59-3190-4673-9f6e-486b8214a633)