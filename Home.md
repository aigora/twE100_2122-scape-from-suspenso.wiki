# Scape from suspenso
Bienvenidos al un Scape Room que será un autentico quebradero de cabeza. En este programa el objetivo es salir de una sala por una serie de pistas y juegos, que harán que se te quiten las ganas de volver a jugar por la complejidad de dichas pistas y juegos.

En primer lugar tenemos un fichero en el cual el jugador deberá registrase para poder jugar y además tendrá que seleccionar la dificultad que desea jugar (fácil, medio o difícil). 

Una vez haya elegido la dificultad accederá al menú del juego, que es una consola con un cursor el cual se ira moviendo por la pantalla al pulsar las teclas 'w' (arriba), 's' (abajo), 'a' (izquierda) y 'd' (derecha). Esta consola ha sido creada por una función llamada `int pantalla(punto xy, int dificultad)`. Dentro del menú hay distintos símbolos los cuales te redirigirán a cada juego o pista.

Los juegos son el  mítico juego 'Ahorcado', el juego del casino 'Blackjack' y un juego actualmente de moda 'Wordle'. Cada juego esta basado en funciones que hemos añadido en unos ficheros para que su uso sea más sencillo y no tan largo. Los juegos tienen una puntuación basada en el número de fallos que se añaden al terminar el juego en el fichero.