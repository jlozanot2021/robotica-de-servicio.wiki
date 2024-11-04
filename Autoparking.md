### Objetivo de la práctica

El objetivo de esta práctica es aparcar el coche entre uno o dos vehículos. La práctica la he dividido en una serie de fases las cuales explicaré ahora como las he llevado a cabo.

### Sacar medidas del vehículo

En primer lugar he obtenido la posición inicial del coche y luego le dado velocidad lineal al coche para así, cuando llege al coche de delante, me diga la posición y realizando una resta entre estas dos me de la altura del coche. Para la anchora he realizado lo mismo. 

![Captura desde 2024-11-04 11-18-48](https://github.com/user-attachments/assets/02797502-235c-4e6d-b226-5c30f632eddf)


### Acercarse a los coches y alinearse con ellos

En esta fase buscaba acercarme lo máximo a los vihículos que se encontrasen a mi derecha de tal manera que sea mas fácil a la hora de aparcar. Para ello lo primero que se me ocurrió fué que girase hacía la derecha y fuese hacía los coches y una vez se encontrase a 0.5 metros de un obstáculo girase hacía fuera de ellos y se alinease. 

**Problema** : no me dejaba acercarme a más de 0.7 asi que decidí que lo máximo a lo que se acercase a los coches sea a 1 metro (ya que he preferido dejar un margen de seguridad). 

Una vez estando a 1 metro de los coches tenía que alinear el coche con la dirección de los demas coches y para ello pense en únicamente usar el sensor de la derecha, ya que es donde se encuentra la mayoría de los coches, pero, tras pensarlo mejor, decidí hacer un sumatorio de todas las medidas de los sensores delantero, derecho y trasero para así tener mas medidas y que sea más probable conseguir esa recta. Para sacar la posición de cada punto detectado por el sensor, copié la función ```parse_laser_data``` la cual se encontraba en la práctica de VFF. A esta función le agregé que no detectase las medidas superiores a 20 ya que solían ser inf y por tanto, hacían que fuese imposible conseguir la recta. Una vez tenida las coordenadas relativas de los obstáculos a cada sensor probé en sacar la recta sumando todas ellas y usando polyfit. 


**Problema**: las medidas esataban respecto al sensor y por tanto, las medidas que daba el sensor delantero eran inversas al trasero y diferentes que el lateral. Para solucionar esto cambie las medidas: medidas delanteras = (x + largo_coche/2, -y), medidas laterales = (y, x + ancho_coche/2) y medidas traseras = (-x - largo_coche/2, y). He agregado tambien las medidas del coche para que todas partan desde el centro del coche. 

Con las coordenadas conseguidas, he usado la función polyfit para generar una recta y sacar la pendiente. Como buscamos la pendiente 0 para que sean paralelos los coches, únicamente habría que añadir esta linea de código.

```
        if m is not None:
          if(abs(m) > 0.1):
            HAL.setW(-m * 10)
          else: # para que lo haga mas suave
            HAL.setW(-m)
        else:
          HAL.setW(0)
```

### Encontrar hueco

Para encontrar hueco lo que hice fue calcular entre que ángulos no debería haber nada y si no encontraba nada en estas medidas del laser significaría que ahí puede entrar. Par ello he usado la arcotangente de largo de coche / (ancho de coche + distancia + un margen de seguridad). En el margen de seguridad he puesto 0.6 ya que normalmente no se posiciona exactamente a 1 metro si no a 1.2 mas o menos y los otros 0.4 son para dar un margen extra donde puede entrar el coche.


### Adelantarse

Este caso hace que el coche se adelante hasta que se encuentre con uno de estos tres casos:

**Caso de coche de delante**: Este caso se actica cuando en el sensor trasero, en el angulo 158, encuentre un valor menor a un valor determinado. Esto quiere decir que tiene un vehículo a la derecha a una determinada posición.

**Caso de coche trasero**: Este caso se activa cuando el sensor trasero detecte un valor que se encuentra a más de el doble del largo del coche, lo que significa que puede entrar, y como máximo a ese valor más 0.5 (para no detectar otros vehiculos).

**Caso especial**: Este caso esta pensado mayormente para cuando tiene que ajustar el aparcamiento y lo que hace es activarse cuando se encuentra un obstaculo en el laser delantero a menos de 0.75, para no chocarse con él.

###  