### Objetivo de la práctica

El objetivo de esta práctica es aparcar el coche entre uno o dos vehículos. La práctica la he dividido en una serie de fases, las cuales explicaré a continuación, detallando cómo las he llevado a cabo.

### Sacar medidas del vehículo

En primer lugar, he obtenido la posición inicial del coche y luego le he dado velocidad lineal para que, al llegar al coche de delante, registre la posición. Realizando una resta entre estas dos posiciones obtengo la longitud del coche. Para la anchura he realizado el mismo procedimiento.

![Captura desde 2024-11-04 11-18-48](https://github.com/user-attachments/assets/02797502-235c-4e6d-b226-5c30f632eddf)

### Acercarse a los coches y alinearse con ellos

En esta fase, busco acercarme lo máximo posible a los vehículos situados a mi derecha, de modo que sea más fácil aparcar después. Para ello, lo primero que se me ocurrió fue girar hacia la derecha y avanzar hacia los coches. Una vez a 0.5 metros de un obstáculo, el coche gira hacia afuera para alinearse.

**Problema**: No me permitía acercarme a menos de 0.7 metros, así que decidí que el máximo acercamiento fuese a 1 metro (dejando un margen de seguridad). 

Una vez a 1 metro de los coches, tuve que alinear el coche con la dirección de los demás. Al principio, pensé en usar únicamente el sensor derecho (donde se encuentran la mayoría de los coches), pero luego decidí sumar las medidas de los sensores delantero, derecho y trasero para obtener más precisión en la alineación. Para calcular la posición de cada punto detectado por el sensor, copié la función `parse_laser_data` de la práctica de VFF. A esta función le añadí un filtro para ignorar las medidas superiores a 20 (que suelen ser "inf"), ya que interferían con el cálculo de la alineación. 

**Problema**: Las medidas estaban referidas al sensor, y por tanto, las medidas del sensor delantero eran opuestas a las del trasero y diferentes a las del lateral. Para solucionar esto, ajusté las coordenadas de la siguiente manera: 
- Medidas delanteras: `(x + largo_coche/2, -y)`
- Medidas laterales: `(y, x + ancho_coche/2)`
- Medidas traseras: `(-x - largo_coche/2, y)`

También ajusté las medidas para que todas partieran desde el centro del coche. Con las coordenadas ajustadas, usé la función `polyfit` para generar una recta y obtener la pendiente. Como el objetivo es que la pendiente sea cero para alinear el coche, solo es necesario añadir la siguiente línea de código:

```python
if m is not None:
    if abs(m) > 0.1:
        HAL.setW(-m * 10)
    else:  # para que lo haga más suavemente
        HAL.setW(-m)
else:
    HAL.setW(0)
```

### Encontrar hueco

Este caso solo se activa cuando el coche está alineado con la dirección de los otros coches y se encuentra cerca de ellos.

Para encontrar un hueco, calculé el rango de ángulos donde no debería haber nada, y si no había obstáculos en estas medidas del láser, significaba que ahí podría aparcar. Sin embargo, esto no era exacto, ya que podía haber un árbol o una pared. Por eso, definí un rectángulo imaginario de 6.4 metros de largo (más que la longitud del coche para mayor seguridad) entre el coche y 3.5 metros donde, si no se detecta nada, el coche podría aparcar. Al principio, solo usé esta detección, pero cuando no había coches atrás, no detectaba el hueco correctamente por estar demasiado cerca del coche de delante. Así que añadí una revisión tanto al este como al sureste del coche para detectar un hueco aunque se hubiera pasado.

### Adelantarse

Este caso hace que el coche avance hasta que se encuentre con uno de estos tres escenarios:

- **Caso de coche delante**: Este caso se activa cuando el sensor trasero, en el ángulo 158, detecta un valor menor a un determinado umbral, indicando un vehículo a la derecha en esa posición.
- **Caso de coche trasero**: Este caso se activa cuando el sensor trasero detecta un valor que está a más del doble de la longitud del coche (indica que hay espacio para entrar), y como máximo a esa distancia más 0.5 metros (para no detectar otros vehículos).
- **Caso especial**: Este caso está diseñado para cuando es necesario ajustar el aparcamiento y se activa cuando el láser delantero detecta un obstáculo a menos de 0.75 metros, evitando una colisión.

### Meterse en el hueco

Este paso consiste en dar marcha atrás para entrar en el hueco. El coche realiza esta maniobra hasta que se da uno de estos tres casos:

- **Detecta coche detrás muy cerca**
- **Detecta coche detrás en un ángulo determinado**: si detecta el coche de atrás en un determinado ángulo, significa que ya ha girado lo suficiente. En este caso, establezco un límite para evitar detectar coches lejanos.
- **Detecta coche delante en un ángulo determinado**: igual que el caso anterior, pero se activa solo después de haber detectado el coche delantero.

### Encajarse en el hueco

La función de este estado es retroceder en el sentido contrario angular al anterior paso. Este caso solo finaliza cuando el coche está aparcado o muy cerca del vehículo trasero, lo que activa el caso de adelantar. En este caso, se reduce la distancia de desplazamiento al 40% para evitar que el coche se aleje demasiado.

### Aparcado

Una vez paralelo a la calle, con un coche delante o detrás (ya que no contemplamos el caso sin coches) y sin obstáculos al este del coche, el programa finaliza.

### Videos

Están a x4

##### Caso estandar

https://github.com/user-attachments/assets/ce9eea54-e66e-4031-b939-507a06bc28fc


##### Caso estandar más dificil


https://github.com/user-attachments/assets/d38c2e84-d0eb-4802-b54b-996b9eeaa2db


##### Caso sin coches delante


https://github.com/user-attachments/assets/0054ecd0-bdb1-4aab-8f4f-dbd5bf90642b


##### Caso sin coches atrás 


https://github.com/user-attachments/assets/bc4f7621-fba0-40be-bd09-46d59bc54526


##### Otro mapa


https://github.com/user-attachments/assets/7f88aeed-ffda-4b60-99d8-bb0195767edd



