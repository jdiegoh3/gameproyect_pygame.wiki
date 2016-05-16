
# Plantilla del documento de dieseño.

Se pretende hacer una descripción de las características que contendrá el juego, como parte del desarrollo (planeación) de dicho software.


## Concepto


### Título : 

Place of dead.

### Estudio/Diseñadores : 

Carolina Jiménez Gómez, Juan Diego Hoyos

### Género : 

Plataforma, aventura, disparos.

### Plataforma : 

Computadora personal.

### Versión : 

v2.0, este juego es una actualización de [**zombies_pygame**](https://github.com/jdiegoh3/zombiesgame_pygame2d)

### Sinopsis de jugabilidad y contenido : 

**Place of dead** es un juego de plataforma, aventura y disparos, donde el objetivo es atravesar un mundo con diferentes obstáculos, zombies que disparan y persiguen al jugador principal.
A medida que se avanza en el juego, aparecen diferentes modificadores, como objetos que el jugador pueda adquirir para incrementar la velocidad, detener el tiempo, incrementar la vida, aumento de puntaje y escudo protector.
El objetivo es **NI PUTA IDEA** para esto, se debe atravesar por todo el nivel sin morir, matando o esquivando los diferentes tipos de zombies. 

**-----Aquí hay que escribir la historia del juego------**

### Categoría : 

Existen muchos juegos de zombies, por ejemplo [Plants VS Zombies](http://www.juegosdeplantsvszombies.biz/), donde se debe cuidar de las plantas sin dejar que los zombies te alcancen y te coman. Nuestro juego difiere de este, inicialmente por ser plataforma, también el objetivo del juego cambia; pueden ser similares en el hecho de que existen diferentes tipos de zombies, cada uno con una "personalidad" diferente, donde cada tipo de zombie ataca a su modo.

Se puede comparar también nuestro juego con el famoso [Super Mario Bros](https://es.wikipedia.org/wiki/Super_Mario_Bros.), por el hecho de que es uno de los juegos más conocidos de plataforma, y es casi imposible no sacar fragmentos de él, como la forma en que se mueve dentro del mundo, **ETC**

**---------------Poner otro ejemplo y compararlo----------------**

### Mecánica : 

El jugador se mueve con los botones que configure a la hora de jugar, para lograr sus objetivos, el jugador tiene diferentes ayudas que va adquiriendo a medida que va avanzando en el juego, además de que puede disparar (con un límite de balas), saltar y moverse en todas las direcciones.

### Tecnología : 

Para la producción del juego se utiliza:

    * Computador

    * Manejador de versiones (git)

    * Plataforma de desarrollo colaborativo [github](https://github.com/)

    * Para modificar las imágenes: [Gimp](https://www.gimp.org/),[Pinta](https://pinta-project.com/pintaproject/pinta/), entre otros.

    * Se utiliza el buscador [Google](www.google.com) para todo tipo de consultas.

    * Para la descarga de sonidos: [OpenGameArt](http://opengameart.org/)

    * El lenguaje de programación utilizado es [Python](https://www.python.org/) con la librería [Pygame](http://www.pygame.org/hifi.html)

 
### Público : 

El juego va dirigido para toda clase de personas, niños, adolescentes, adultos; jugadores casuales.

## Historial de versiones

Se lleva un control de las diferentes versiones del juego con git y github. Cada cambio en escencia se puede admirar en los diferentes commits.


## Visión general del juego 

**Place of dead** es un juego que abarca los diferentes tipos de jugadores, es un juego en el que se debe estar muy activo **-----NO SÉ QUÉ PONER... ACÁ VA COMO EL POR QUÉ LAS PERSONAS DEBERÍAN JUGARLO... ADEMÁS DE PORQUE ES NUESTRO :V OKNO, AUXILIO ------------** 

## Mecánica del juego

### Cámara :

La perspectiva que tiene el jugador frente al juego es una vista en 2D.

### Periféricos : 

Los periféricos que utiliza el jugador para el juego, son los generales del computador, el monitor para la visualización, el teclado para el movimiento del jugador y los disparos, y el mouse para interactuar con los menús.

### Controles : 

Los controles utilizados en el juego son las teclas que el usuario desee configurar, tiene 5 opcines: para el movimeinto a la izquierda, a la derecha, hacia arriba, hacia abajo y el botón con el que debe disparar.

### Puntaje : 

El puntaje es un elemento que estará siempre presente en la pantalla del juego, éste incrementa cuando se matan los enemigos del juego o cuando se adquieren ciertos elementos como **---¿QUÉ ELEMENTO VAMOS A PONER PARA QUE INCREMENTE EL PUNTAJE?-----* . Cuando el puntaje llegue a cierto punto, se le obsequiará más vida al personaje.
No se tendrá un registro de los diferentes puntajes de los jugadores que hayan jugado en él.

### Guardar/Cargar : 

No se tendrá en cuenta almacenamiento de los niveles ni del jugador ni nada por el estilo.

## Estados del juego

Los estados del juego son:
1. Pantalla principal.
2. Pantalla de pausa.
3. Historia del juego.
4. Juego.
5. Gameover.
6. Winner.

Se describen las diferentes pantallas a continuación

    1. **Pantalla de inicio:** 
          En esta pantalla se dispone de las configuraciones básicas del juego, se puede elegir los botones para  el juego. 
          Se cuenta con un tutorial de cómo jugar, donde se describe los objetivos del juego. 
          Existe un botón "Jugar", que envía al jugador directo al campo de juego.
          Existe un botón "Salir", que termina la ejecución del proceso y cierra todas las ventanas.

    2. **Pantalla de pausa:**
        Esta pantalla se ejecuta en cualquier momento en el que se está jugando, está configurado con la tecla "Enter".
        Cuando se acceda a esta pantalla, el jugador podrá cambiar la configuración de teclas con las que está jugando, volver al menú principal, o continuar.

    3. **Historia del juego:**
        En este estado, se muestra una pequeña historia del juego, para que el jugador comprenda mejor cuál es su objetivo y el por qué.

    4. **Juego:**
        Donde el jugador puede jugar.

    5. **Gameover:**
        Esta pantalla se activa si el jugador pierde toda su vida.

    6. **Winner:**
        Esta pantalla se activa si el jugador cumple con los objetivos del juego.

## Interfaces

### Nombre de la pantalla : 

El nombre de todas las pantallas tendrán el siguiente estilo: 

    Place of Dead - Menu principal  
    Place of Dead - Menu pausa
    Place of Dead (Este así solo para cuando esté jugando)

### Descripción de la pantalla : 

Estas interfaces sirven de intermediarios para la interacción con los usuarios.

### Estados del juego : 

    * La pantalla principal puede ser alcanzada por el usuario en el primer momento en que ejecute el juego, o desde el menú de pausa, o cuando gane o pierda, se vuelve al menú principal.
    
    * El alcance de las otras pantallas se describieron anteriormente en **Estados del juego**

### Imágen : 

** Menú principal y Menú de pausa: 
   Puede tener una imagen de este estilo:
   ![](https://www.google.com/search?q=batman+vs+zombies&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiYgPG2s93MAhXFth4KHa8NCt8Q_AUICCgC&biw=1366&bih=623#tbm=isch&q=winner++zombies&imgrc=UVv2VbOtT8BaYM%3A)

** Juego:

  La pantalla del juego puede ser de esta forma:

  ![](https://www.google.com/search?q=batman+vs+zombies&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiYgPG2s93MAhXFth4KHa8NCt8Q_AUICCgC&biw=1366&bih=623#tbm=isch&q=zombies+game+plataforma&imgrc=zwCQzMilVNfCvM%3A)
  
** Pantalla de Gameover:

   Puede tener el siguiente estilo:

   ![](https://www.google.com/search?q=batman+vs+zombies&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiYgPG2s93MAhXFth4KHa8NCt8Q_AUICCgC&biw=1366&bih=623#tbm=isch&q=game+over+zombies&imgrc=1XThDqmNBdSZIM%3A)

** Pantalla de Winner:

   Puede tener el siguiente estilo:

   ![](https://www.google.com/search?q=batman+vs+zombies&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiYgPG2s93MAhXFth4KHa8NCt8Q_AUICCgC&biw=1366&bih=623#tbm=isch&q=winner++zombies&imgrc=UVv2VbOtT8BaYM%3A)

## Niveles

### Título del nivel : 

### Encuentro : 

### Descripción : 

### Objetivos : 

### Progreso : 

### Enemigos : 

### Items : 

### Personajes : 

### Música y efectos de sonido : 

### Referencias de BGM y SFX : 


## Progreso del juego


## Personajes

### Nombre del personaje : 

### Descripción : 

### Imagen : 

### Concepto : 

### Encuentro : 

### Habilidades : 

### Armas : 

### Items : 

### Personaje No-Jugable : 


## Enemigos

### Nombre : 

### Descripción : 

### Encuentro : 

### Imágen : 

### Habilidades : 

### Armas : 

### Items : 


## Habilidades


## Armas


## Items


## Guión


## Logros


## Códigos secretos


## Música y sonidos


## Imágenes de concepto


## Miembros del equipo


## Detalles de producción

### Fecha de inicio : 

### Fecha de terminación : 

### Presupuesto : 