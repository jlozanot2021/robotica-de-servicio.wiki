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



### Videos

[Grabación de pantalla desde 05-01-25 17:38:23.webm](https://github.com/user-attachments/assets/ae3e2047-053c-411d-ac43-6dff33d2c42a)


[Grabación de pantalla desde 05-01-25 17:46:12.webm](https://github.com/user-attachments/assets/5398ba1a-b546-414c-a453-429aaba7033b)
