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