# Introducción

Esta pequeña pagina tiene la intención de ser una guía, MUY resumida de como agregar objetos al juego. 
Si bien es algo pequeña, creo que sirve como para dar una idea, a groso modo, de la estructura que le da orden al juego.

# Mapa

Actualmente todo lo que apareca y ocurra en el juego esta contenido en los distintos Mapas (o Escenas) que se definen en el juego.

En esta version de desarrollo, solo hemos definido un tipo de mapa, que utilizamos como prueba, que se define como la clase "Map"

![](http://i.imgur.com/5fMcqdV.png)

Al momento de definir clases para representar mapas, es necesario obligatoriamente, que estas cuenten con dos metodos fundamentales, el método "draw" y el método "update".
Estos motodos serán llamados en cada iteración del bucle principal del juego (El bucle que se ejecuta infinitamente)

![](http://i.imgur.com/mcO1Tsn.png)

En la imagen anterior se puede apreciar que en 1) se crea un objeto del tipo Map que definimos anteriormente y en 2) se llaman a los metodos enunciados anteriormente para actualizar lo que pase en el mapa y luego renderizarlo en pantalla.

# Creación de un nuevo objeto

Para crear un nuevo objeto, es necesario crear una clase que lo represente.

En nuestro ejemplo vamos a crear una espada que flote en algun lugar del mapa

Para empezar definimos una clase, en algun lugar del código, que sea una subclase de pygame.sprite.Sprite con su respectivo metodo __init__.
![](http://i.imgur.com/EPRdQeJ.png)

Ahora, como lo demanda la clase padre "Sprite", se debe definir la clase en la variable self.Image.

Esta imagen debe ser png y deberá estar ubiada en algun directorio local de la PC, aunque siempre es preferible que se encuentre dentro de la carpeta del juego.

Para nuestro ejemplo utilizaremos la siguiente imagen.

![](http://i.imgur.com/HTqUWpJ.png)

Luego de guardarla de forma local, ya es posible encontrarla desde nuestro programa.

Dentro del inicializador de nuestro objeto, se debe cargar la imagen y guadar en "self.image". Para esto se debe usar la siguiente funcion disponible pmediante el modulo pygame.

`img = pygame.image.load("./Images/Sword.png").convert()`
 
En el ejemplo se utilizo "./Images/Sword.png", que significa que busca la imagen en la carpeta Images, dentro de la carpeta del juego. Si esta imagen se encontrara en "C:/Sword.png"

`img = pygame.image.load("C:/Sword.png").convert()`

Luego puede ser necesario realizar algunas llamadas extra para ajustar la imagen, por ejemplo, para hacer trasparente un determinado color y lograr el efecto de "fondo transparente". 

![](http://i.imgur.com/6Qiw8OT.png)

Por ultimo, es necesario indicar cual va a ser el rectangulo de colision del nuestro objeto.
Esto se hace definiendo un objeto Rect de pygame en una variable llamada "self.rect" dentro de la clase.

Lo que se hace normalmente es pedir el rectangulo de la imagen del objeto, como se muestra a continuacíon.

![](http://i.imgur.com/e62KbKj.png)

La posicion del objeto se encuentra dentro del rectangulo de colision, es decir en "self.rect".
Los objetos Rect de pygame tienen dos variables de posicion.

self.rect.x

self.rect.y

Cambiando estas variables a lo largo del loop del juego, conseguiremos que el mismo se mueva por toda la pantalla.


# Agregar el objeto al mapa

Para indicarle al mapa que debe existir un nuevo objeto, es necesario dos cosas.

* Crear el objeto en la inicializacion del mapa
* Agregar el objeto a la lista de objetos del mapa

Adicionalmente a estos pasos, se indicara la posicion X e Y del rectangulo de colision, para que se posicione el objeto en el mapa.

![](http://i.imgur.com/Kkoj2P2.png)

# Pruebas

En este punto, ya deberiamos poder encontrar nuestro objeto en el mapa si ejecutamos el programa. 
![](http://i.imgur.com/0qMbdI1.png) 

La primera prueba muestra que la imagen es demasiado grande para el escenario actual del juego. Esto podría solucionarse escalando la imagen al momento de cargarla en el objeto. 

![](http://i.imgur.com/ahy6fKB.png) 

Adicionalmente se cambia la posicion del objeto para ubicarlo mejor en el mapa. 

![](http://i.imgur.com/NjsXL6x.png) 

![](http://i.imgur.com/2KtykTE.png)

# Corrección de colisiones con Player

La implementación actual del objeto Player no discrimina el tipo de objeto al momento de evaluar la colisión. Para corregir esto, podemos agregar un chequeo dentro del personaje donde se tenga en cuenta el tipo de objeto con el cual esta
colisionando.

![](http://i.imgur.com/IS5XS1J.png) 

![](http://i.imgur.com/MxdHziW.png)

# Agregando blingbling

En esta sección agregaremos movimiento a la espada, para que esta flote en el mapa.

Para que esta actualice su posición en el mapa, es necesario que cada vez que se actualice el mapa, se actualice también la espada.

Para esto, es necesario guardar la Espada dentro del mapa como variable tipo "self.". Al momento de incluir la espada dentro del mapa habiamos daclarado la variable sin "self." por lo que es importante corregirlo en este momento.

![](http://i.imgur.com/ADPd0Ki.png)

Con esto se puede acceder a la espada dentro de otro metodo perteneciente al mapa, como ser el método "update".

![](http://i.imgur.com/7EM8yWi.png)

Ahora es tiempo de trabajar en el método update de la espada. 

![](http://i.imgur.com/GnQl8TO.png)

Para utilizar el módulo "math", es necesario importarlo al comienzo del programa.

![](http://i.imgur.com/vfjkfEM.png)

Realizando estos cambios, queda la siguiente animación.

![](https://media.giphy.com/media/1oHkKqRDY65rhzll1A/giphy.gif)

TO BE CONTINUED