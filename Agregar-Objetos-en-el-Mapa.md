# Introducción

Esta pequeña pagina tiene la intención de ser una guía, MUY resumida de como agregar objetos al juego. 
Si bien es algo pequaña, creo que sirve como para dar una idea, a groso modo, de la estructura que le da orden al juego.

# Mapa

Actualmente todo lo que apareca y ocurra en el juego esta contenido en los distintos Mapas (o Escenas) que se definen en el juego.

En esta version de desarrollo, solo hemos definido un tipo de mapa, que utilizamos como prueba, que se define como la clase "Map"

![](http://i.imgur.com/5fMcqdV.png)

Al momento de definir clases para representar mapas, es necesario obligatoriamente, que estas cuenten con dos metodos fundamentales, el método "draw" y el método "update".
Estos motodos serán llamados en cada iteración del bucle principal del juego (El bucle que se ejecuta infinitamente)

![](http://i.imgur.com/mcO1Tsn.png)

En la imagen anterior se puede apreciar que en 1) se crea un objeto del tipo Map que definimos anteriormente y en 2) se llaman a los metodos enunciados anteriormente para actualizar lo que pase en el mapa y luego renderizarlo en pantalla.




