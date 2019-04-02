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

# Creación de un nuevo objeto

Para crear un nuevo objeto, es necesario crear una clase que lo represente.

En nuestro ejemplo vamos a crear una espada que flote en algun lugar del mapa

Para empezar definimos una clase, en algun lugar del código, que sea una subclase de pygame.sprite.Sprite con su respectivo metodo __init__.
![](http://i.imgur.com/XzbgS8K.png)

Ahora, como lo demanda la clase padre "Sprite", se debe definir la clase en la variable self.Image.

Esta imagen debe ser png y deberá estar ubiada en algun directorio local de la PC, aunque siempre es preferible que se encuentre dentro de la carpeta del juego.

Para nuestro ejemplo utilizaremos la siguiente imagen.

![](http://i.imgur.com/HTqUWpJ.png)

Luego de guardarla de forma local, ya es posible encontrarla desde nuestro programa.

Dentro del inicializador de nuestro objeto, se debe cargar la imagen y guadar en "self.image". Para esto se debe usar la siguiente funcion disponible pmediante el modulo pygame.

`img = pygame.image.load("./Images/Sword.png").convert()`
 
En el ejemplo se utilizo "./Images/Sword.png", que significa que busca la imagen en la carpeta Images, dentro de la carpeta del juego. Si esta imagen se encontrara en "C:/Sword.png"


![](http://i.imgur.com/LbCGLHi.png)
