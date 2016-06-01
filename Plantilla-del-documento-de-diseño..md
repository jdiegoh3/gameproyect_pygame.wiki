
# Plantilla del documento de diseño.

Se pretende hacer una descripción de las características que contendrá el juego, como parte del desarrollo (planeación) de dicho software.


## Concepto


### Título : 

Place of dead.

### Estudio/Diseñadores : 

Carolina Jiménez Gómez, Juan Diego Hoyos Monroy

### Género : 

Plataforma, aventura, disparos, lucha.

### Plataforma : 

Computadora personal.

### Versión : 

v2.0, este juego es una actualización de [**zombies_pygame**](https://github.com/jdiegoh3/zombiesgame_pygame2d)

### Sinopsis de jugabilidad y contenido : 

**Place of dead** es un juego de plataforma, aventura y disparos, donde el objetivo es atravesar un lugar con diferentes obstáculos, zombies con diversas difucultades y caracteristicas que pueden ser disparar e intentar comerse al jugador principal.
A medida que se avanza en el juego, aparecen diferentes modificadores, como objetos que el jugador pueda adquirir para incrementar la velocidad, detener el tiempo, incrementar la vida, aumento de puntaje y escudo protector.
El objetivo es acabar con el BOSS, para esto, se debe atravesar por todo el nivel sin morir, matando o esquivando los diferentes tipos de zombies. 

**Historia del juego:**
Lord Evil ha conformado un imperio malvado a su beneficio aprovechandose de la apocalipsis zombie y de sus poderes telequinéticos para controlarlos. Redujo las demas razas a cenizas, solo los magos con la capacidad de resistir ante el crecimiento de este imperio se han defendido y han intentado restablecer el orden.Lord Evil, al enterarse, dispuso todo su ejercito contra los magos y masacró a todo aquel mago que se cruzara en su camino; creyó haber terminado con toda la raza de los magos pero uno llamado Maximus escapó y ahora va en busca de venganza. 
¿ Podrá Maximus vengar a su raza ?

### Categoría : 

Existen muchos juegos de zombies, por ejemplo [Plants VS Zombies](http://www.popcap.com/es/plants-vs-zombies-2), donde se debe cuidar de la casa , para ello se emplean plantas con diferentes poderes y caracteristicas. Nuestro juego difiere de este, inicialmente por ser plataforma, también el objetivo del juego cambia; pueden ser similares en el hecho de que existen diferentes tipos de zombies, cada uno con una "personalidad" diferente, donde cada tipo de zombie ataca a su modo.

Se puede comparar también nuestro juego con el famoso [Call of Duty: Black Ops 3](https://www.callofduty.com/es/blackops3), por ser un juego de disparos y contener una seccion de él en la que se proyecta hacia los zombies , en la cual pusee 3 historias diferentes , siendo un juego militar e intentando seguir esta modalidad todas las historias tratan sobre defender ciudades o exterminarlos ; en nuestro juego se busca algo mas ficticio y mas vengativo respecto a la historia del mago con su raza exterminada.


### Mecánica : 

El jugador se mueve con los botones que configure a la hora de jugar por defecto W arriba, S abajo, A izquierda, D derecha; para lograr sus objetivos, el jugador tiene diferentes ayudas que va adquiriendo a medida que va avanzando en el juego, además de que puede disparar (con un límite de energia), saltar y moverse en todas las direcciones.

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

## Historial de versiones :
 
Se lleva un control de las diferentes versiones del juego con git y github. Cada cambio en escencia se puede admirar en los diferentes commits.


## Visión general del juego :

**Place of dead** es un juego que abarca los diferentes tipos de jugadores no se proyecta especificamente a ningun publico en especial, por el contrario su historia con diversos personaje y una jugabilidad razonable. 

## Mecánica del juego 

### Cámara :

La perspectiva que tiene el jugador frente al juego es una vista en 2D.

### Periféricos : 

Los periféricos que utiliza el jugador para el juego, son los generales del computador, el monitor para la visualización, el teclado para el movimiento del jugador y los disparos, y el mouse para interactuar con los menús.

### Controles : 

Los controles utilizados en el juego son las teclas que el usuario desee configurar, tiene 5 opcines: para el movimiento a la izquierda, a la derecha, hacia arriba, hacia abajo y el botón con el que debe disparar.

Controles por defecto:

**Movimientos:**
     
-W arriba
     
-S abajo
     
-A izquierda
     
-D derecha
    
**Disparo:**
      
-Tecla enter

*Menu de pausa:**

 -Tecla P
      
**Saltar:**
 
-Tecla espacio


### Puntaje : 

El puntaje es un elemento que estará siempre presente en la pantalla del juego, éste incrementa cuando se matan los enemigos del juego o cuando se adquieren ciertos elementos como municion, pavos de energia. Cuando el puntaje llegue a cierto punto, se le obsequiará más velocidad por cierto periodo de tiempo.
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
Existe un boton "Configuracion" que permite la configuracion de teclado

2. **Pantalla de pausa:**
        
Esta pantalla se ejecuta en cualquier momento en el que se está jugando, está configurado con la tecla "P".
Cuando se acceda a esta pantalla, el jugador podrá cambiar la configuración de teclas con las que está jugando, volver al menú principal, o continuar.

3. **Historia del juego:**

En esta pantalla se muestra al jugador una introduccion a la historia del juego y el por qué de las situaciones a las cuales se debe enfrentar.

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

* Menú principal:
                                                                          
El menu principal puede tener una imagen de este estilo:

[Video](https://www.youtube.com/watch?v=7Zm99J4ydGw)    
            
* Menú de Pausa:     
                                          
El menu pausa puede tener una imagen de este estilo:

[Imagen](http://www.wallpaperup.com/97146/Dead_Island_Zombies_Storm_Lightning_Machete_dark_horror.html)

 
* Juego:

La pantalla del juego puede ser de esta forma:

[Ver enlace](https://www.google.com/search?q=batman+vs+zombies&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiYgPG2s93MAhXFth4KHa8NCt8Q_AUICCgC&biw=1366&bih=623#tbm=isch&q=zombies+game+plataforma&imgrc=zwCQzMilVNfCvM%3A)

  
* Pantalla de Gameover:

Puede tener el siguiente estilo:

[Ver enlace](https://www.google.com/search?q=batman+vs+zombies&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiYgPG2s93MAhXFth4KHa8NCt8Q_AUICCgC&biw=1366&bih=623#tbm=isch&q=game+over+zombies&imgrc=1XThDqmNBdSZIM%3A)


* Pantalla de Winner:

Puede tener el siguiente estilo:

[Ver enlace](https://www.google.com/search?q=batman+vs+zombies&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiYgPG2s93MAhXFth4KHa8NCt8Q_AUICCgC&biw=1366&bih=623#tbm=isch&q=winner++zombies&imgrc=UVv2VbOtT8BaYM%3A)


## Niveles

Esta versión del juego contiene un solo nivel con dos subniveles, donde, el primer subnivel consiste en esquivar y matar todos los enemigos y obstáculos que se presenten; el segundo subnivel consiste en superar pruebas mas dificiles y un encuentro a muerte con el Boss del juego, que es el objetivo final del juego, si él muere, se derroca el imperio zombie y retorna la paz al planeta. 

### Título del nivel : 

* Subnivel1: Hunting rabbits
* Subnivel2: Sake of revenge

### Encuentro : 

Al primer subnivel se accede con el simple hecho de comenzar el juego.
El segundo subnivel se accede cuando se atraviesa por todo el subnivel1 sin morir.

### Descripción : 

* **Subnivel1:**
        
En este subnivel aparecen zombies de diversas caracteristicas que hacen que la dificultad para pasar por algunos lugares se torne compleja.
Existen diferentes plataformas en las que puede saltar el jugador.

* **Subnivel2:**
       
En este subnivel aparecen secuaces con mayor velocidad, alcance y persistencia para evitar que su lider sea alcanzado por el mago, finalmente al derrotar a toda la fuerza, él lider se presenta y dan una lucha a muerte.

### Objetivos : 

El juego se gana si el jugador logra vencer al lider enemigo.

### Progreso : 

La transición del subnivel1 al subnivel2 se nota por el cambio de escenario, por el cambio de sonido, y por el cambio de enemigos en relacion a sus caracteristicas (imagen, movimientos).

### Enemigos : 

* Zombie1: 

**Imágen**: [Source](http://www.rpgmakercentral.com/topic/1940-kazzadors-sprites/)

**Daño:** _Normal_

**Vida:** _100_

**Velocidad:** _Normal_

**Ataque Especial:** _Ninguno_

        
* Zombie2: 

**Imágen**: [Source](http://www.rpgmakercentral.com/topic/1940-kazzadors-sprites/)

**Daño:** _Normal_

**Vida:** _80_

**Velocidad:** _Rápido_

**Ataque Especial:** _Tacleada_

* Zombie3: 

**Imágen**: [Source](http://www.rpgmakercentral.com/topic/1940-kazzadors-sprites/)

**Daño:** _Muy alto_

**Vida:** _150_

**Velocidad:** _Lento_

**Ataque Especial:** _Super nova_

* Zombie4: 

**Imágen**: [Source](http://www.rpgmakercentral.com/topic/1940-kazzadors-sprites/)

**Daño:** _Bajo_

**Vida:** _100_

**Velocidad:** _Normal_

**Ataque Especial:** _Lanza ratas_

* Zombie5: 

**Imágen**: [Source](http://www.rpgmakercentral.com/topic/1940-kazzadors-sprites/)

**Daño:** _Muy alto_

**Vida:** _200_

**Velocidad:** _Normal_

**Ataque Especial:** _Ninguno_


### Items : 

* Pavo(Salud):

Imagen: [Source](http://www.seriouseats.com/images/2016/04/20160424-video-game-food-cooked-food-courtesy-klei-entertainment.jpg)

Característica: Otorga vida al jugador al ser tomado por él

* Energía(Munición):

Imagen: [Source](http://es.ristar-the-shooting-star.wikia.com/wiki/Personajes_Jefes?file=Planet_Flora_Sprite.png)

Característica: Otorga cierta cantidad de municiones al jugador.

* Zapatos(Velocidad):

Imágen: [Source](https://www.google.com/search?q=shoes+sprites&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiS4Zqt0efMAhVG9x4KHQqZBj8Q_AUIBygB#imgdii=MR1CRrG-XGOfhM%3A%3BMR1CRrG-XGOfhM%3A%3BgLtiytd5IeUV7M%3A&imgrc=MR1CRrG-XGOfhM%3A)

Característica: Otorga cierta velocidad al jugador.

* Wisp(Mascota protectora):

Imágen: [Source](http://www.spriters-resource.com/psp/lunarsilverstarharmony/sheet/58141/)

Característica: Mascota que acompaña al mago, protegiéndolo y ayudándolo a alcanzar sus objetivos.

* Reloj de Arena(Tiempo):

Imágen: [Source](https://www.google.com/search?q=sprites+zombies&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjxgvrXzOfMAhXCbR4KHQxOBiAQ_AUIBygB&biw=1366&bih=623#tbm=isch&q=sprites+sand+clock&imgrc=YM-qb7tMHFZsuM%3A)

Característica: Detiene el tiempo del juego durante unos instantes.

### Música y efectos de sonido : 

La música de fondo cambia según el subnivel en que se encuentre.

Para el subnivel1, la música de fondo es la siguiente: [ver enlace](http://opengameart.org/content/mystical-enigmatic-background-music)

Para el subnivel2, la múscia de fondo es la siguiente: [ver enlace]()

Para el menú de pausa: [ver enlace](http://opengameart.org/content/menu-song-time-to-think)

Para el menú principal: [ver enlace](http://opengameart.org/content/dream-raid-cinematic-action-soundtrack)

Para los disparos, se utiliza el siguiente sonido: [ver enlace](https://github.com/jdiegoh3/zombiesgame_pygame2d/blob/master/sources/sounds/shot.wav)

Para Gameover: [ver enlace](http://opengameart.org/content/death-is-just-another-path)

Para Winner: [ver enlace](http://opengameart.org/content/desperation-sets-in)

### Referencias de BGM y SFX : 

Los sonidos se descargaron de la página [OpenGameArt](http://opengameart.org/)

## Progreso del juego

Subnivel1  ---> Subnivel2

Esta es la única dirección en la que se puede acceder al subnivel2.

## Personajes

1. Maximus

**Descripción:** __El redentor de los magos__

**Imágen:** [Source](http://vignette4.wikia.nocookie.net/mario-fanon/images/9/9a/Jake_el_mago_sprites_RPG.png/revision/latest?cb=20131004020637&path-prefix=es)

**Concepto:** __Protagonista del juego, quiere salvar a su raza__

**Encuentro:** __Todo el juego__

**Habilidades:** __Dispara bolas de energía__


## Enemigos

1. Lord Evil

**Descripción:** __El lider de los zombies__

**Imágen:** [Source](http://www.rpgmakercentral.com/topic/1940-kazzadors-sprites/)

**Concepto:** __Enemigo principal__

**Encuentro:** __Subnivel2__

**Habilidades:** __Enojo, tacleada, bolas de energía__

Los otros enemigos fueron descritos en la sección "ENEMIGOS", junto con sus características y respectivas imágenes.

## Guión

Unicamente los que cuentan la historia del juego.

## Logros

* 20 zombies asesesinados: Medalla Novicio
* 50 zombies asesinados:   Medalla Mago  (Wisp protector)
* 70 zombies asesinados:   Medalla Gran mago  (+20 puntos de combate)
* 100 zombies asesinados:  Medalla Archimago (+200 puntos de combate, Wisp protector nivel 2)


## Códigos secretos

No se tendrán en cuenta códigos secretos para la versión de este juego.

## Música y sonidos

La música y los sonidos utilizados en el juego se describieron anteriormente en "Música y efectos de sonido".

## Imágenes de concepto

Fueron descritas a lo largo de éste documento.

## Miembros del equipo

* Carolina Jiménez Gómez.

      Estudiante de ingeniería en sistemas y computación.

      Role: diseño y desarrollo del juego.

      Contacto: krito_j_g@utp.edu.co

      Github: https://github.com/carolinajimenez26

* Juan Diego Hoyos Monroy.

      Estudiante de ingeniería en sistemas y computación.

      Role: diseño y desarrollo del juego.

      Contacto: juandiegoh@utp.edu.co

      Github: https://github.com/jdiegoh3

## Detalles de producción

### Fecha de inicio : 

Mayo 09 del 2016

### Fecha de terminación : 

Entre 01 y 10 de Junio del 2016.

### Presupuesto : 

0 pesos.