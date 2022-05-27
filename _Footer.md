#  ESCAPEFROMSUSPENSO
Bienvenidos al un Scape Room que será un autentico quebradero de cabeza. En este programa el objetivo es salir de una sala por una serie de pistas y juegos, que harán que se te quiten las ganas de volver a jugar por la complejidad de dichas pistas y juegos.

En primer lugar tenemos un fichero en el cual el jugador deberá registrase para poder jugar y además tendrá que seleccionar la dificultad que desea jugar (fácil, medio o difícil).

Una vez haya elegido la dificultad accederá al menú del juego, que es una consola con un cursor el cual se ira moviendo por la pantalla al pulsar las teclas 'w' (arriba), 's' (abajo), 'a' (izquierda) y 'd' (derecha). Esta consola ha sido creada por una función llamada int pantalla(punto xy, int dificultad). Dentro del menú hay distintos símbolos los cuales te redirigirán a cada juego o pista.

Los juegos son el mítico juego 'Ahorcado', el juego del casino 'Blackjack' y un juego actualmente de moda 'Wordle'. Cada juego esta basado en funciones que hemos añadido en unos ficheros para que su uso sea más sencillo y no tan largo. Los juegos tienen una puntuación basada en el número de fallos que se añaden al terminar el juego en el fichero.
## FUNCIONAMIENTO
-Diagrama de flujo
![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/79968665/170772629-c25d476c-0c0b-44ea-b778-b546af7e7ed7.png)

***




ahorcado.h

![image](https://user-images.githubusercontent.com/79968665/170769587-8349b775-cc4c-4bab-9c9d-c0edb36471fb.png)
en este minijuego la puntuacion viene dada en función a la dificultad que  se desee jugar, tambión hay un numero finito de intentos empezando por el 9 hasta llegar a 0, en caso de llegar con los 9 intentos y completar el minijuego se obtendró la máxima puntuación y según vayas gastando intentos esa puntuación decrecerá.


blackjack.h
![image](https://user-images.githubusercontent.com/79968665/170770166-a78f417a-6567-4306-8df8-0f15e1a13b2f.png)
en este código la dificultad viene dada por el numero de intentos del jugador, teniendo mas intentos si se ha elegido la dificultad mas sencilla, siendo el maximo numero de intentos 
 

wordle.h 




![image](https://user-images.githubusercontent.com/79968665/170771894-b2531b7d-5776-45a9-820f-9e0fe7690bf9.png)

la puntuacion en este juego viene dada en funcion del numero de aciertos necesitados para resolver el minijuego


scaperoom.c

revela la coordenada del personaje al programador a la hora de programar, esta funcion ira omitida en el codigo final.
![image](https://user-images.githubusercontent.com/79968665/170770714-86ce63a6-20a2-4874-9ec9-4c3be0924b14.png)

logo


![logo](https://user-images.githubusercontent.com/79968665/170777613-00c9076e-9a0d-486e-b949-742919802c6e.png)



