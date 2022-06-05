## INTRODUCCIÓN
PREPÁRESE PROFE PARA LA MEJOR PRESENTACIÓN DE UN JUEGO QUE JAMÁS HAYA VISTO, POR EL PODER DE LA AMISTAD, EL AMOR Y TODAS LAS COSAS BONITAS, ESTE VA A SER EL SUPER TRABAJO QUE LE DEJARÁ ANONADADO. (esperemos que para bien...) 

## DISEÑO IMPLEMENTADO
En nuestro juego controlas a una bruja, enviada por Lilith para recuperar a 4 de sus hijos demonios, deberás usar el poder que Lilith te ha otorgado para abrirte paso entre los salvajes lobos y conseguir liberar a los demonios de sus celdas malditas. En esta demo, se finaliza el juego al coleccionar 4 de los demonios, en el juego final se coleccionarían hasta 7, siendo diferentes _bosses_ que te otorgan habilidades nuevas.

## PARTES MAS RELEVANTES DE LA IMPLEMENTACIÓN
Las partes más relevantes vendrían a ser el focus de la bruja, el cual consiste en una animación en la que da varias vueltas (al pulsar la Q), esta habilidad de por sí sola no hace nada, pero al hacerse estando en contacto con un demonio lo liberarás para que pueda volver con Lilith. Que daría paso al segundo punto importante de implementar, la liberación desde el punto de vista de los demonios, estos te saludan cuando entras en su rango de colisión, para dar a entender al jugador que puede interactuar con ellos, y al hacerles el focus desaparecen, sumando un punto de demonio al jugador.
Otra parte relevante sería el final del juego, al conseguir 4 demonios, Lilith te dirá que puedes volver donde está su estatua (el inicio del juego) y al entrar en contacto con su plataforma, teniendo los 4 puntos de demonio, se terminará la partida.

## CONCLUSIONES Y PROBLEMAS ENCONTRADOS
### CONCLUSIONES
Este trabajo nos ha resultado una montaña rusa, el ver que algo funciona era pura felicidad y orgullo, pero al fallar una pequeña cosa empezaba a fallar todo cuál domino, terminando en lloradas nocturnas y desesperación, de golpe este fallo se arreglaba solo siendo inspiración divina con norma de mejor no toques más
### PROBLEMAS 
Nos hemos encontrado con varios problemas a lo largo del desarrollo del videojuego, uno de ellos, siendo el que no hemos sido capaces de solucionar, sería conseguir que el personaje colisione con los tilemaps creados desde otro programa. Intentamos de diferentes maneras añadir estas colisiones, pero tras muchos intentos fallidos decidimos dejar el mapa sin estas.
En resumen, todo phaser, y en específico JavaScript, nos ha resultado un problema    ✧･ﾟ:*  º(UwU)º  *:･ﾟ✧

Otro problema encontrado son los enemigos, los cuales nos han dado mucha, mucha guerra durante todo el desarrollo, su máquina de estados nos provocaba fallos constantes, y cuando creíamos que lo habíamos conseguido arreglar todo y funcionaba correctamente, dejo de hacer la animación de muerte, cosa que se quedó así al vernos incapaces de entender el motivo de esta repentina desaparición.

El menú de pausa también nos ha traído muchos problemas, el intentar que este realmente pausara el juego, nos ha costado hacer que el juego parase completamente al abrir el menú.

El problema que nos ha preocupado mas, es el hecho de que el gitHub pages no nos funciona, hemos cambiado los links tal como nos indicó pero sigue sin encontrar las páginas al pulsar cualquier opción del índice.

## ENLACE GITHUB PAGES
[LINK HABELAS HAILAS](https://habelashailas.github.io/HabelasHailas/)

## MANUAL DE USUARIO DEL JUEGO
Empiezas el juego encima de la plataforma de Lilith, para moverte puedes usar "WASD", si por tu camino te encuentras con un lobo deberás esquivarlo, ya que si chocas con él te restará vida, para poder atacarlo deberás estar mirando hacia su dirección y pulsar la tecla E, ten en cuenta que tarda unos segundos en cargar en los cuales el lobo podría llegar a atacarte antes.

Si por tu camino consigues encontrar los demonios podrás pulsar la letra Q, estando a su alcance (dentro de la plataforma) para realizar el focus y liberarlo.

Cuando tengas 4 demonios aparecerá un mensaje de Lilith indicando que vuelvas a la plataforma central, si por algún casual eres más rápido en llegar que el texto en desaparecer, no pasaras de escena hasta que este desaparezca (esto es para dar tiempo a leer a todos).

Si quieres guardar partida, puedes pulsar el botón inferior izquierdo, este guardará las condiciones de la partida, haciendo que si vuelves al menú y seguidamente vuelves a iniciar el juego, los demonios liberados y la vida seguirán igual, pero empezarás desde el punto de inicio y con todos los enemigos de vuelta, ¡ten cuidado!

En el menú principal, si pulsas start empiezas una partida nueva, en cambio si pulsas load (en caso que tengas una partida guardada) te cargará esta.
El botón de controles es meramente decorativo