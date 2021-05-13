# Practica movimiento rotacional
## Fórmulas:

Se tiene que implementar la siguiente función para obtener el angulo en cada momento:

## Implementación:

Para realizar esto primero se definió una variable llamada "time", esta servirá como un cronometro que cuente el tiempo que ha transcurrido desde que se inicio el programa, para esto se le suma a esta variable, en cada fotograma, el tiempo que transcurrido entre el fotograma pasado y el actual (este es el valor de Time.deltaTime). 

Una vez definida esta variable tiempo solo se necesito implementar una función que realice directamente el calculo del angulo según lo especificado, como el angulo se encuentra en radianes y el sistema de rotación de unity toma grados, se realiza la conversion antes de agregarlo al objeto.

Para desplegar las variables en el juego estas simplemente se imprimieron en un objeto tipo UI text. 