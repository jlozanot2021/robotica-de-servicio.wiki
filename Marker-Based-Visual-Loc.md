### Objetivo
El objetivo de esta práctica era localizarse en el mapa usando balizas apriltags.

### Comienzo

Lo primero que había que hacer era detectar la baliza usando `pyapriltags.Detector(searchpath=["apriltags"], families="tag36h11")`.
Teniendo las balizas ya detectadas, hay que sacar el id de la que estamos viendo para así sacar la posición y orientación de esta en el mapa.

### Matrices

Para sacar la posición del robot en el mundo, al inicio unicamente contamos con el dato de donde se encuentra el centro del robot respecto a la camara y donde se encuentra la baliza en el mundo, por lo que nos falta la relación entre la camara y la baliza.

La matriz del robot respecto a la cámara es:
```
RT_camera_robot = np.array(
    [[1, 0, 0, 0.069], [0, 1, 0, -0.047], [0, 0, 1, -0.107], [0, 0, 0, 1]],
    dtype="double",
)
```
Estos valores los extraemos de este [SDF](https://github.com/JdeRobot/RoboticsInfrastructure/blob/humble-devel/CustomRobots/turtlebot3/models/turtlebot3_waffle/model.sdf) 

La matriz de la baliza respecto al mundo es             
```
[1, 0, 0, baliza_x]                 [math.cos(baliza_yaw), -math.sin(baliza_yaw), 0, 0]
[0, 1, 0, baliza_y]       \/        [math.sin(baliza_yaw),  math.cos(baliza_yaw), 0, 0]
[0, 0, 1, baliza_z]       /\        [                   0,                     0, 1, 0]
[0, 0, 0, 1       ]                 [                   0,                     0, 0, 1] 
```

Para conseguir la matriz de la cámara respecto a la baliza primero hay que usar solvePnP con el flag cv2.SOLVEPNP_IPPE_SQUARE.
Después, con la matriz `rvec` hay que hacer `cv2.Rodrigues(rvec)`. Con este resultado hay que generar una matriz de rotación 4x4 y otra de translación con la tvec de 4x4 también. Multiplicamos ambas y obtenemos la matriz de la caliza respecto a la camara. Como queremos lo contrario, hacemos la inversa de esta.

Para ajustar correctamente esta matriz a nuestro gazebo, multimplicamos ademas una matriz de rotación en x y otra en z, ambas de -90 grados.

Tras esto ya tendriamos todas las matrices, así que solo faltaría multiplicarlas todas.

Para sacar la posición del robot y su yaw habría que hacer esto

```
posicion_robot = T_robot_world[:3, 3]  # Coordenadas (x, y, z)
pitch = math.atan2(-T_robot_world[2, 0], math.sqrt(T_robot_world[0, 0] * T_robot_world[0, 0] + T_robot_world[1, 0] * T_robot_world[1, 0]))
yaw = math.atan2(T_robot_world[1, 0] / math.cos(pitch), T_robot_world[0, 0] / math.cos(pitch)) + math.pi/2
```

### Varias balizas a la vez

En el caso de detectar varias balizas a la vez lo que he hecho es que, segun a la distancia que se encuentren de la baliza, se guarden con mayor o menor peso. Este peso es inversamente proporcional a la distancia, es decir, a mayor distancia, menor peso. Esto se debe a que cuanto mas lejos se encontraba la camara de la baliza, mas error había. Una vez tengamos las posiciones y los pesos, solo hay que multiplicarlos y sumar todos de tal manera que obtenemos una posición estimada de viendo varias balizas, pero teniendo mas encuenta las mas cercanas.

### Sin baliza

En el caso de que no se va baliza, lo que se hace es calcular cuanto se ha movido desede la última iteración y esto se le suma a la última posición. Siempre guardo estas utimas posiciones, ya sea viendo baliza o no, ya que puede dejar de verlas en cualquier momento y necesitaria saber, mas o menos, donde se encuentra.

### Movimiento

El movimiento es recto y de vez en cuando hace giros 

### Videos

[Grabación de pantalla desde 05-01-25 17:38:23.webm](https://github.com/user-attachments/assets/ae3e2047-053c-411d-ac43-6dff33d2c42a)


[Grabación de pantalla desde 05-01-25 17:46:12.webm](https://github.com/user-attachments/assets/5398ba1a-b546-414c-a453-429aaba7033b)
