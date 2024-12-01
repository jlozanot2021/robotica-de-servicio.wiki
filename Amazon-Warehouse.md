### Objetivo

El objetivo de esta práctica es planificar (con OMPL) una ruta del robot al palet y una ruta de vuelta cargando dicho palet y ejecutarla en ambos casos.

---

### Comienzo

Lo primero que hice fue intentar entender el código de [OMPL](https://ompl.kavrakilab.org/) que se nos proporcionaba como ejemplo. Saqué las dimensiones del mapa descargando la imagen del repositorio y, de esta manera, ya podía comenzar a trazar diferentes rutas y visualizarlas teniendo un `isValidState` muy simple en el que únicamente se comprobaba si el píxel que daba el estado estaba en 0 o 127. Para ello, creé una función `world2map` y `map2world`.

![map](https://github.com/user-attachments/assets/9125a0e4-0618-49dd-a333-901a53075fb5)
![Captura desde 2024-12-01 21-18-30](https://github.com/user-attachments/assets/d9f05de1-f93e-4983-8913-49ea33bc0455)

---

### Primer Intento

Para el primer intento se me ocurrió engordar los obstáculos del mapa según el radio del robot y un poco de seguridad. Reciclé la función `move`, similar a las anteriores prácticas, y conseguí que el coche fuese hacia la balda. Me di cuenta de que el plan que solía dar no era el más corto posible, sino que daba muchas vueltas. Por lo que investigué diferentes planificadores, de los cuales me quedé con `RRStar`, ya que era el que daba el path más corto, aunque era el que más tardaba en generarlo.

- **RRTConnect**  
<p align="center">
  <img src="https://github.com/user-attachments/assets/3a044c4c-3c7d-433d-ae8f-509db775d09a" alt="RRTConnect" width="300">
</p>

---

- **PRM**  
<p align="center">
  <img src="https://github.com/user-attachments/assets/f09a5d40-9000-45cf-8f92-6915e39ed5ef" alt="PRM" width="300">
</p>

---

- **RRT**  
<p align="center">
  <img src="https://github.com/user-attachments/assets/8a845abc-7909-45cc-b81d-81b78254e6b4" alt="RRT" width="300">
</p>

---

- **KPIECE1**  
<p align="center">
  <img src="https://github.com/user-attachments/assets/3e05e91b-0252-4a77-8a0e-2868ae780b66" alt="KPIECE1" width="300">
</p>

---

- **RRStar**  
<p align="center">
  <img src="https://github.com/user-attachments/assets/8e49e980-6850-4f3c-9dae-0d91ab74ce88" alt="RRStar" width="300">
</p>

---

El problema lo tuve cuando, una vez en medio del palet, lo recogía, ya que ahora las dimensiones del robot eran diferentes. La primera idea que descarté fue aumentar los obstáculos según el nuevo radio del robot. Esta idea fue descartada ya que no tenía ningún sentido realizar esto. La mejor idea que tuve fue cambiar el `isValidState` según si el robot llevaba el palet o no. A partir de aquí, tengo dos estados: uno para ir al palet y otro de vuelta, los cuales son similares.

---

### Segundo Intento

Una vez ya con un `isStateValid` diferente para cada situación y con el mapa como en el comienzo, tenía un problema ya que el `State.yaw` que devuelve el plan es extraño, y tenía que realizar la comprobación de si alguna parte de todo el robot estaba en contacto con un obstáculo. Aquí, con ayuda de la Inteligencia Artificial, generé un trozo de código el cual rotaba el robot y comprobaba en esos ángulos con la función de rotación del enunciado. Adjunto código por si alguien también ha tenido este problema.


```python

    cos_yaw = np.cos(yaw)
    sin_yaw = np.sin(yaw)

    transformation_matrix = np.array([
        [cos_yaw, -sin_yaw, x_px],
        [sin_yaw,  cos_yaw, y_px],
        [0,        0,       1]
    ])

    # Transformar las esquinas del coche al sistema de coordenadas del mapa
    ones = np.ones((corners.shape[0], 1))
    homogeneous_corners = np.hstack((corners, ones))
    transformed_corners = (transformation_matrix @ homogeneous_corners.T).T

    # Crear un polígono a partir de las esquinas transformadas
    polygon = transformed_corners[:, :2].astype(int)

    # Dibujar el rectángulo orientado según el yaw
    polygon_points = polygon.reshape((-1, 1, 2))  # Convertir a la forma requerida por cv2.polylines

    # Validar si todas las celdas dentro del polígono están libres
    min_x, min_y = polygon.min(axis=0)
    max_x, max_y = polygon.max(axis=0)
```
Como la vuelta del robot teniendo encima el palet comenzaba dentro de las cuatro patas, tuve que borrar estas y luego, donde lo dejase, pintarlas. Hice una función para que eliminase las patas y las imprimiese exactamente de la misma manera donde dejaba el palet.

Ya tenía bien la ida y la vuelta. Cuando fui a poner al robot, me di cuenta de que, mientras cargaba el palet, este no se pegaba correctamente al robot, por lo que no acababa como yo tenía esperado. Hice que fuese más lento tanto lineal como angularmente, pero aun así no conseguí nada.

### Cambios de última hora

Grabando el video para enseñar cómo funcionaba el `isValidState`, me di cuenta de que, aunque no encontrase el plan idóneo para ir al destino, devolvía cualquier plan e iba hacia cualquier punto de destino, ya que devuelve el que encuentra en 15 segundos. Para evitar esto, comprobaba la última posición del path con la deseada y, de esta manera, si no eran cercanas, buscaba otro path.

En este video se puede ver cómo se usa el `isValidState` y cómo, si no encuentra plan, busca otro.

https://github.com/user-attachments/assets/26bd1ff9-2808-4cc5-98dc-9f36504d2f76

### Vídeos 

(Vídeos a x4)

https://github.com/user-attachments/assets/f137f713-2e52-4007-aff0-6f85e89c5542

https://github.com/user-attachments/assets/95e5258c-f486-4a5e-8d2f-accd43cdb5ee

