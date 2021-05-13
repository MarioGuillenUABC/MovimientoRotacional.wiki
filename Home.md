# Practica movimiento rotacional
## Fórmulas:

Se tiene que implementar la siguiente función para obtener el angulo en cada momento:

![image](https://user-images.githubusercontent.com/81935360/118068036-84b5d300-b356-11eb-80e6-67fa032d3290.png)

## Implementación:

Para realizar esto primero se definió una variable llamada "time", esta servirá como un cronometro que cuente el tiempo que ha transcurrido desde que se inicio el programa, para esto se le suma a esta variable, en cada fotograma, el tiempo que transcurrido entre el fotograma pasado y el actual (este es el valor de Time.deltaTime). 

![image](https://user-images.githubusercontent.com/81935360/118067554-a6fb2100-b355-11eb-83b2-445ebb911191.png)

Una vez definida esta variable tiempo solo se necesito implementar una función que realice directamente el calculo del angulo según lo especificado, como el angulo se encuentra en radianes y el sistema de rotación de unity toma grados, se realiza la conversion antes de agregarlo al objeto.

![image](https://user-images.githubusercontent.com/81935360/118067566-abbfd500-b355-11eb-872d-245406a3350a.png)

Para desplegar las variables en el juego estas simplemente se imprimieron en un objeto tipo UI text. 

![image](https://user-images.githubusercontent.com/81935360/118067652-d7db5600-b355-11eb-9822-b8becce5bf08.png)

## Recursos usados:

Fondo: https://dinvstudio.itch.io/dynamic-space-background-lite-free

Planetas: https://helianthus-games.itch.io/pixel-art-planets
