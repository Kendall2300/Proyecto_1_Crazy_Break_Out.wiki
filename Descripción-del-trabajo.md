# Problema

Se desea crear una versión especial del juego "Breakout" el cual fue desarrollado por Steve Wozniak en el año 1976. Dicho juego consiste en una barra ubicada en la parte inferior de la pantalla, la cual es controlada por el jugador, con la cual intenta no dejar que la bola de color blanco salga por la parte inferior de la pantalla; cuando el balón hace contacto con la barra, el balón es rebotado dandole diferente ángulo y velocidad.
  
El objetivo es que la bola haga contacto con los bloques que se encuentran en la parte superior de la pantalla para de esta forma destruirlos, conforme se destruyen los bloques se suman puntos, el color del bloque determina la puntuación que se obtiene. 

# Diferencias

### Se desean implementar las siguientes funciones específicas y algunas diferencias con respecto al juego original:

#### Inicio del juego
La comunicación se realizará mediante la forma de cliente-servidor para ello se realizará mediante sockets. La conexión del cliente con el servidor se realiza indicando la IP y el puerto del servidor y además se debe ingresar un "Username". La lógica del juego estará en el servidor y el cliente es simplemente el despliegue para que el usuario pueda interactuar con el servidor.

#### Bloques
1. Comunes: Estos bloques de color (inserte color aquí) suman 10 puntos al contador.
2. Dobles: Estos bloques de color (inserte color aquí) suman 15 puntos al contador.
3. Triples: Estos bloques de color (inserte color aquí) suman 20 puntos al contador.
4. Internos: Estos bloques de color (inserte color aquí) aportan 30 puntos siempre y cuando se destruyan con la bola en modo profundidad.
5. Profundos: Estos bloques de color (inserte color aquí) no aportan puntos y no se destruyen; cuando se golpean con la bola se obtiene un nivel de profundidad, esta funcionalidad es acumulable. Cuando se activa el modo profundidad en la bola se salta bloques, de esta forma si la bola blanca se 
encuentra en profundidad 2 está no destruye el primer, ni el segundo bloque que toca, si no el 
tercero. Estos bloques aparecen en lugares y cantidades aleatorias.

#### Sorpresas
Aunque se pueden considerar bloques los vamos a tratar y enunciar por aparte como una funcionalidad diferente. Estas se basan en:
1. Aumentar velocidad de la bola.
2. Disminuir la velocidad de la bola.
3. Aumentar el tamaño de la barra del jugador.
4. Disminuir el tamaño de la barra del jugador.

#### Barra de juego
Se iniciará con una barra de tamaño determinado. Durante el transcurso del juego, la barra puede aumentar o disminuir mediante las sorpresas, también puede disminuir si se pierden bolas. La barra puede girar sobre su eje de esta manera se puede disparar una bola en alguna dirección con más potencia.

#### Bolas
Conforme pasa el tiempo las bolas blancas se vuelven más veloces y aparecen más, si el se pierden bolas blancas el tamaño de su barra disminuirá.

#### Fin del juego
 El juego termina cuando pierdes todas las bolas o cuando se pierden suficientes para que la barra desaparezca.
