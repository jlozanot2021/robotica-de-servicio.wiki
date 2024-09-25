# Localized Vacuum Cleaner

Esta práctica busca generar un algotirmo para una aspiradora robótica, buscando en todo momento la maxima eficiencia de la acción.

### Fase de Registro

En primero lugar hay que crear el mapa sobre el que bamos a navegar. Para sacar la relacion entre el mapa y el mundo real moví el robot a 4 esquinas y usando diferentes metodos (buscando, por ejemplo, la primera celda que no fuese 0) para ver a que celdilla pertenecia estas esquinas obtuve una relación. Estos fueron los puntos:
* [68,48] = 5.13, -3.28, 0 (estaba mirando hacia el oeste del mapa) 
* [68,389] = 2.03, -3.28, -1.57 (estaba mirando hacia el norte del mapa) 
* [996,850] = -2.52, 5.56, 1.57 (estaba mirando hacia el este del mapa) 
* [996,48] = 5.13, 5.556, 3.14 (estaba mirando hacia el sur del mapa) 

con esto saque que en el mapa 'y' crece hacia el este del mapa y 'x' crece hacia el sur. En cuanto al mundo de gazebo, 'x' crece hacia el oeste e 'y' hacia el sur.
con esto sacamos una relación.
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

##### Problemas:
El primer problema ha sido elegir un numeor para las celdillas. Primero elegí que el mapa fuese de 41x41 pero se quedaba muy achatado, asi que cambie a un 49x41. Tambien, los calculos anteriores no son perfectos, así que esto probando diferentes valores para la configuración perfecta