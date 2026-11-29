En el momento I y II ya hable de como iba a implementar el desarrollo de este proyecto final, ahora despues de tener claro las clases que voy a trabajar, ya estan definidas en el diagrama de clases, algo que me falto, aclarar fue lo de las vistas que dije cuales iban a  ser pero no explique como, por esta razon a continuacion voy a hacer mencion de ellas pero mas a profundidad:

**Nivel 1: vista lateral con scroll**

-La camara sigue a Atenea y el escenario se desplaza mientras ella avanza.
-El nivel es un recorrido largo, mas grande que la pantalla. Atenea avanza, salta y se agacha.
-Los obstaculos aparecen por delante: las enredaderas, que se mueven como pendulo.
-El objetivo es llegar a la llave. En la logica, Nivel1 usa scrollx y avanzarScroll().
-La dinamica es de exploracion y avance, sin presion de tiempo.

**Nivel 2: vista lateral fija**

-La camara no se mueve. Todo el escenario cabe en una sola pantalla(la laguna).
-El espacio es pequeño, asi que lo que cambia es lo que pasa dentro: las rocas parabolicas, el remolino circular y la cuenta regresiva.
-Hay un reloj(tiempoRestante) y un agente invisible que lanza rocas.
-La dinamica es de reaccion y supervivencia, no de recorrido.

Decision tecnica simple:

-Dibujo: `QGraphicsScene` + `QGraphicsView`. Cada sprite es un `QGraphicsPixmapItem`. Ya incluye scroll y mover cosas.
-Bucle del juego: un  un `QTimer` cada ~16 ms que llama a `Juego::actualizar(dt)`.
-Teclado: `keyPressEvent` / `keyReleaseEvent` de la ventana.
-Sonido: `QSoundEffect` (efectos) y `QMediaPlayer` (musica de fondo). Pide `Qt Multimedia` en el CMake.
-Capas: la logica (sin Qt) ya esta diseñada; la GUI solo lee sus getters y dibuja.

El dia 30 de octubre he publicado la rama develop con la clase Atenea con valores de prueba que se van implementando a medida del desarrollo:

// Valores de prueba. Se ajustan al probar el juego.
static const float GRAVEDAD = 0.5f;      // cuanto aumenta la velocidad hacia abajo en cada vuelta
static const float FUERZA_SALTO = -10.0f; // negativo = hacia arriba (en pantalla y crece hacia abajo)
static const float SUELO_Y = 300.0f;     // altura del suelo (temporal, luego la dara el nivel)
enum class Estado { DePie, Caminando, Agachada, Saltando };
enum class Direccion { Izquierda, Derecha };.

Hoy tambien estoy preparando los sprites realizando el recorte y quitando fondos, despues de quedar todos los sprites listos continuo con actualizar recibe el tiempo (dt), este cambio lo debo hacer en el diagrama. dt son los segundos que pasaron desde la vuelta anterior. En esta version solo voy a usar los temporalizadores, el salto sigue igual, por la vuelta, porque un QTimer fijo funciona bien y no tengo que reescribir la fisica.

En la clase que habia definido cuando realice el momento I de Atenea cambie recogerObjeto por recogerOro, que esta planteado en el momento II, adicional a esto le agrego recoger llave, estas modificaciones se las agrego al diagrama.

Explicacion de los cambios realizados en el diagrama:
En Atenea cambie el nombre del atributo objetosRcogidos por oroRecogido, añadi el atributo tieneLlave de tipo booleano, añadi el metodo recogerLlave() que marca que ya tiene llave, y añadi el getter getTieneLlave(). En nivel 1 quite el atributo llaveTomada, porque la misma informacion ya vive en Atenea.

Hoy 2 de novimbre realizo commit a dos cambios realizados son los siguientes:

Rama: develop Commit
-Temporalizadores en Atenea: lo que  hice fue actualizar ahora recibe float dt, delta de tiempo que significa cuanto tiempo paso desde la vuelta anterior del juego, en mi juego, el QTimer llama a actualizar cada 16 milisegundos, que son unos 0.016 segundos.
-Atributos nuevos: tiempoOro y tiempoLento, inicializo en 0 en el constructor.
-Constantes nuevas DURACION_ORO = 5.0f y FACTOR_LENTO = 0.5f   recogerOro() ademas de sumar a oroRecogido activa tiempoOro, ralentizar(float segundos) guarda la duracion en tiempoLento, mover() calcula la velocidad "v"  si tiempoLento > 0 vale la mitad de velocidad; si no la velocidad normal, actualizar (dt) descuenta los dos temporalizadores al principio, antes del return de "si no esta saltando", para que corran siempre. Porque tiempoOro es para el rasgo "justa" (el oro la afecta unos segundos). tiempoLento es para cuando una roca golpea a Atenea y la ralentiza dos segundos, el salto sigue calculandose por vuelta, no por (dt), porque el timer es fijo (16 ms) y asi no hay que reescribir la fisica.

Commit 
-Primera version de la vista del juego, aqui hice una clase nueva, VistaJuego (vistajuego.h y vistajuego.cpp), que hereda de QGraphicsView. Es la primera clase de la capa de GUI. 
-Crea una escena (QGraphicsScene ), pone el fondo del nivel 1 escalado a 450 px de alto, y dibuja a Atenea de pie (atenea_de_pie.png a 120 px de alto).
-main.cpp ahora crea una VistaJuego en lugar un QWidget vacio.
-CMakeLists.txt  incluye los archivos nuevos y define RUTA_ASSETS, la ruta de la carpeta assets.
DECISIONES:
-La logica (Atenea) no sabe nada de Qt; la vista solo lee sus getters para saber donde dibujar.
-Las coordenadas de Atenea son las de sus pies, no de la esquina del dibujo. Por eso el dibujo se coloca restando su altura.
-La escena se crea con this como padre, asi Qt la borra solo; Atenea se crea con new y se borra en el destructor de la vista.
-Las imagenes se cargan con una ruta absoluta por ahora. 

Ahora continuo con:

Movimiento con flechas y `QTimer`. Cambiar el sprite según el estado.
Lo primero  suelo y Atenea paso de 300 a 400, para que coincida con la altura del suelo en la pantalla.
-VistaJuego ahora tiene Q_OBJET,  un QTimer de 16 ms (unas 60 vueltas por segundo) y un metodo actulizarJuego() conectado a el.

-Dos metodos que reciben el teclado:
-KeyPressEvent y KeyReleaseEvent.
-Controles : flechas izquierda y derecha para caminar, espacio para saltar, flecha abajo para agacharse.

SU FUNCIONAMIENTO:
-Las teclas de direccion solo anotan si estan pulsadas (`izquierdaPulsada`, `derechaPulsada`). 
Quien mueve a Atenea es el reloj, en cada vuelta.
-Saltar y agacharse  con eventos de una sola vez, y llaman directo a la logica.
-Cada vuelta, actualizarJuego() hace 3 cosas en orden: pide a Atenea que se mueva segun las teclas, llama a atenea->actualizar(0.016f) y coloca el dibujo donde dice getX() Y  getY().
-Se ignora la repeticion automatica del teclado (isAutoRepeat), para que el movimientto no tartamudee al mantener una tecla.
RESULTADO:Atenea camina, salta y cae, probado en pantalla.

CAMBIAR EL SPRITE SEGUN EL ESTADO:
Aqui lo que hice fue:
-Los cinco sprites (de pie, dos de caminar, agachada, saltando) se cargan una sola vez al arrancar, cada uno en su variable.
-Metodo cargarSprite(nombre): carga un sprite y lo escala con el mismo factor ( escalaSprites, calculado para que el sprite de pie mida 120 px de alto). Asi los sprites mantienen sus proporciones relativas y el agachado se ve mas bajo.
-Metodo actualizarSprite(): segun getEstado(), pone el dibujo que corresponde.  Al caminar alterna dos dibujos cada 10 vueltas (unos 0.16s), usando contadorAnimacion.
-Atributo mirandoDerecha: si Atenea camina a la izquierda, el dibujo se voltea con QTransform,
este dato solo es de vista, porque la logica no necesita saber hacia donde mira.

DECISIONES:
-Se escala con factor unico y no con una altura fija por sprite, para evitar que la pose agachada se vea tan alta como la de pie.
-La direccion en que mira vive en la GUI  y no en atenea, porque es algo puramente visual.

Hoy  3 de noviembre trabaje  en el nivel 1 ahora es mas ancho que la ventana: la escena mide 3000 px de ancho (constante temporal ANCHO_NIVEL) y la ventana 800 px.
-La camara sigue a Atenea con centerOn, y Qt la detiene sola en los bordes de la escena.
-El fondo mide unos 1100 px al escalarlo a 450 px de alto, asi que se repite en la fila. Cada segunda copia va volteada como un espejo, para que los bordes coincidan y no se vea el corte.
-Metodo nuevo en Atenea: limitarX(minimo, maximo), que impide que salga de los bordes  del nivel. Por ahora lo llama vista con 40 px de margen en cada lado.

DECISIONES:
-Truco del espejo en lugar de pedir un fondo que se repita sin costuras, porque funciona con cualquier imagen.
-El limite del movimiento(limitarX) vive en la logica (Atenea), no en la vista, porque es una regla del juego y no algo visual. Mas adelante la llamara Nivel1,  que sabra cuanto mide el nivel.
-ANCHO_NIVEL y los 40 px de margen son valores de prueba y se ajustaran cuando esten los obstaculos y la llave.
RESULTADO:
Atenea queda centrada en la ventana mientras camina, el paisaje se desliza detras de ella y no puede salirse de los bordes del nivel.

Hoy 4 de novimbre estoy trabajando en la clase objeto:
Lo que hice es la clase nueva objeto.h  y objeto.cpp de la capa logica: No usa nada de Qt.
-enum class tipoObjeto {Llave, oro}, como en el diagrama de clases. 
-Atributos: posicion  (x, y), tipo de recogido. Metodos: recoger(), estaRecogido(), getTipo(), y los getters getX () y getY().
-Vista en vistaJuego guardo un  std::vector<objeto*> y creo con new: un oro en x= 700 y la llave en x = 2800, al final del nivel.
-Cada objeto tiene su dibujo (oro.png y llave.png), guardado en un segundo vector,  dibujosObjetos, en el mismo orden. Se pintan en el escenario antes que Atenea, para que ella quede delante.
-El destructor de vistaJuego borra cada objeto, porque cada new necesita su delete.
CMakelists.txt incluye objeto.cpp y objeto.h.
DECISIONES:
-Las coordenadas de un objeto son las de su base(donde toca el suelo), igual que las de Atenea.
-Los objetos se guardan como punteros en vector porque son de tipos distintos y mas adelante seran muchos. Ahora los crea la vista, pero es provicional: Segun lo que tengo en el diagrama, sera Nivel1 quien los cree y los destruya.
-Se agregaron getX() y getY() a objeto, que no estaban en el diagrama del momentoII, porque la vista necesta saber donde dibujarlos. Hay que reflejarlo en el diagrama del momentoIII.
-Los tamaños de los dibujos (100 px la llave, 80 px el oro) y las posiciones son valores de prueba.

Hoy 5 de noviembre empece a trabajar en el metodo nuevo: Recoger el oro y la llave por colision:

Las colisiones son reglas del juego, asi que van en la logica y no en la vista. objeto tiene un metodo colisionaCon(Atenea) que responde si o no. En cada vuelta del reloj, la vista recorre los objetos, y si Atenea toca uno que no ha sido recogido, hace tres cosas: lo marca como recogido, avisa a Atenea (recogerOro o recogerLlave) y esconde su dibujo. Que hace cada parte:

-*atenea es "el objeto al que apunta el puntero", porque colisionaCon recibe una referencia, no un puntero.
-dibujosObjetos[i] es el dibujo del objeto numero i: por eso se guardan los dos vectores en el mismo orden.
-setWindowTitle es provicional: pone el marcador en el titulo de la ventana para comprobar que funciona. Mas adelante lo reemplazo por un marcador de verdad.

Objeto::colisionaCon(const Atenea&), de la logica, devuelve verdadero si Atenea esta a menos de 40px en horizontal y a menos de 60px en vertical del objeto (MARGEN_X_, MARGEN_Y).
-En cada vuelta del reloj, VistaJuego::actualizarJuego() recorre los objetos; si Atenea toca uno que no esta recogido: lo marca con recoger(), vista a Atenea (recogerOro() o recogerLlave()
-Provicional: el marcador se muestra en el titulo de la ventana (Oro: N  Llave: si/no). 

DECISIONES:
-La colision es una regla del juego, asi que vive en la logica(objeto) y no en la vista; la vista solo decide el resultado.
-Objeto depende de Atenea solo en el metodo de colision: se usa una declaracion adelantada (class Atenea; ) en el .h y el  #include va en el .cpp.
-Los objetos no se borran del vector al recogerse: se marcan y su dibujo se esconde, para que los indices de objetos y dibujosObjetos sigan coincidiendo.
-Como las alturas son las de los pies, si Atenea salta muy alto pasa por encima sin recoger el objeto.
Hoy 6 de noviembre continuo con Obstaculo, donde voy a plicar herencia por primera vez, voy a ir dejando documentado y explicado el virtual mientras lo voy desarrollando:

Con obstaculo aplico por primera vez la herencia propia, asi que voy explicando cada pieza mientras la escribo, la clase abstracta Obstaculo, su hija enredadera con el pendulo, y verla balancearse colgando del arbol. La colision con Atenea va en el paso siguiente.

LA IDEA:
Obstaculo es el padre: guarda todo lo que todos los obstaculos comparten (posicion y tamaño) y obliga a cada hijo a decir como se mueve (actualizar (t) ). Enredadera es la hija: implementa esa funcion con la ecuacion del pendulo, `x = x0 + A·sen(ω·t)`.  Mas adelante Roca y Remolino haran lo mismo con sus ecuaciones, y el nivel recorrera a todos sin saber de que tipo es cada uno.

LO NUEVO AQUI, PIEZA POR PIEZA:
-Protected: los hijos pueden usar x, y, ancho y alto directamente (como hace actualizar en Enredadera), pero desde fuera siguen siendo privados.
-class Enredadera : public obstaculo : herencia publica. Una Enredadera es un obstaculo.
-virtual void actualizar(float t) = 0;  :virtual puro. Obstaculo no sabe como se mueve un obstaculo generico, asi que obliga, a cada hija a implementarla. por eso obstaculo es abstracta: no se puede crear un obstaculo suelto.
-override en enredadera: le dice al compilador "esto reemplaza la de mi padre". Si escribo mal el nombre o los parametros, me avisa.
-virtual ~Obstaculo() :destructor virtual, para que al hacer delete con un puntero al padre se destruya la hija completa.
-: Obstaculo(x0, yAnclaje + longitud, 30.0f) en la lista de inicializacion: asi el constructor de la hija llama primero al padre. El padre guarda la posicion de la punta de la liana (y = anclaje + longitud) y un tamaño de 30x 30, que usare para la colision.
-La liana cuelga de un punto fijo (x0, yAnclaje) y su punta se mueve en horizontal con sen.
Dibujada como una linea desde el anclaje hasta la punta, se ve como un pendulo.
-Liana es solo otro nombre para el mismo objeto que esta en el vector, asi que no se borra aparte (se borraria dos veces).
-Los numeros de Enredadera(1500, 150, 150, 120, 2.0) son: posicion x del arbol, altura del anclaje, largo de la liana(la punta queda en y = 300), cuanto se balancea hacia cada lado (120 px) y rapidez (2 radianes por segundo, un ciclo cada 3 segundos). Todos son valores de prueba.

Nota: aqui la liana ya no cuelga del arbol.

POLIMORFISMO:
En el for de actualizarJuego: obstaculo->actualizar(tiempo) se llama atraves de un puntero al padre, y se ejecuta la version de la hija real. Hoy solo hay una enredadera, pero cuando agregue Roca y Remolino a ese mismo vector, ese for no cambia: cada una se movera con su ecuacion. Y el destructor, delete obstaculo funciona bien gracias al destrutor virtual.

LO QUE SE VE:
Camina hasta la mitad del nivel(cerca de x = 1500): hay un arbol grande y una liana verde que se balancea de lado a lado desde su copa. Todavia no pasa nada al tocarla; Atenea la atraviesa. 
NOTA: Esta parte decido cambiarla la decision es la siguiente

CAMBIOS Y DECISIONES EN ESTA MISMA PARTE

OBSTACULO, ENREDADERA Y LA LIANA (NIVEL1)
Como lo mencione anteriormente, aqui cree la primera clase con herencia propia del proyecto:
-Obstaculo:clase abstracta. Guarda x, y, ancho, alto como protected, y tiene actualizar(float t) = 0 (virtual pura).
-Enredadera : public Obstaculo: la liana del nivel 1. Guarda x0, y anclaje, amplitud y frecuencia. Su actualizar(t) calcula el pendulo:  x = x0 + amplitud . sen(frecuencia.t).
-En vistaJuego guardo los obstaculos en un std::vector<Obstaculo*> y en cada vuelta del temporalizador llamo a obstaculo->actualizar(tiempo). Esa llamada es polimorfica: El programa decide en ejecucion cual actualizar usar segun  el tipo real del objeto.

CONCEPTOS APLICADOS:
-Herencia publica: en enredadera es un obstaculo.
-Clase abstracta y metodo virtual puro: no existe un obstaculo "generico", cada hijo debe definir su propio movimiento. Roca(parabolico) y Remolino(circular) haran lo mismo con otra ecuacion.
-Override: el compilador me avisa si escribo mal el metodo.
-Destructor virtual: para que delete sobre un obstaculo* destruya  tambien la parte de la hija.
-Protected: los hijos acceden a x e y sin que quede publico.
-Upcast: un Enredadera*  se guarda como Obstaculo* en el vector (obstaculos.push_back(liana)).
-STL: std::vector de punteros. El dueño de vistaJuego (por ahora) y es quien hace delete de cada uno. liana es solo un alias, no se borra aparte.

LA LIANA EN LA PANTALLA:
-Primero la dibuje como una linea verde (QGraphicsLineItem). Se veia poco real.
-La cambie por un sprite (liana.png, en assets/sprites/nivel-1/) que se rota alrededor del extremo de arriba. El angulo sale de la misma ecuacion del pendulo con asin(dx / largo), asi la punta del dibujo coincide con la x logica.
-Ancla en y = 0 (borde de arriba del fondo, no de la franja gris) y la longitud 300.

DECISIONES TOMADAS:

| Decisión                                              | Por qué                                                                                                                    |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| La liana golpea a Atenea **solo si no está agachada** | Una liana colgando en el camino no se puede cruzar de pie: hay que pasar por su misma `x`. Agacharse es la forma de pasar. |
| Agachada **sí puede caminar** por debajo              | Es lo más simple.                                                                                                          |
| Valores del péndulo sin cambiar                       | Se ajustan al probar con la colisión ya hecha.                                                                             |
| Quité `<QPen>` y `<QColor>`                           | Ya no se usaban, solo servían para la línea verde.                                                                         |

Hoy 7 de noviembre empece a trabajar en colision de la liana y empuje:

Lo que hice:
-Obstaculo::colisionaCon(const Atenea&) const: metodo de la clase base. Dise si atenea toca el obstaculo.
-Atenea::empujar(float dx) : suma dx a su x.
-En VistaJuego::actualizarJuego() agregue un for que recorre los obstaculos y, si hay choque, empuja a Atenea hacia el lado de donde venia.

COMO FUNCIONA COLISIONACON:
-Si Atenea esta agachada, devuelve false: pasa por debajo.
-Si no revisa dos cosas:
-Horizontal: la distancia entre las x es menor que ancho/2 + MEDIO_ANCHO_ATENEA (20px).
-Vertical: la caja de la punta de la liana se cruza con el cuerpo de Atenea, que va de y- 120 (cabeza ) a y (pies).
-Solo se revisa la punta de la liana, no toda la cuerda, es una simplificacion suficiente para este nivel.
-Es un metodo de obstaculo y no es virtual: Enredadera, Roca y Remolino lo heredan y lo usan igual, porque todos tienen x, y, ancho y alto.
-Obstaculo solo conoce a Atenea por declaracion adelantada (class Atenea;), y  #include "atenea.h" va en el .cpp. Asi los dos headers no se incluyen entre si.

ORDEN DENTRO DE ACTUALIZARJUEGO()
-Movimiento por teclas
-atenea->actualizar(0.016f) y limitarX
-Recoger objetos
-Actualizar obstaculos y rotar la liana
-Revisar choques (nuevo)
-ContadorAnimacion++ y actualizarSprite()
-Posicion de Atenea y camara

El choque va despues de mover la liana para usar su posicion de este mismo cuadro.

Decisión: ralentizar vs. empujar

|Opción|Resultado|
|---|---|
|`ralentizar(1.0f)`|Casi no se notaba. Y de pie podía cruzar lento, así que la liana no cambiaba nada.|
|**`empujar` (elegida)**|La liana detiene a Atenea y solo la agachada pasa. Concuerda con la decisión de que obstáculos se pasan agachándose o saltando.|

`ralentizar` queda en `Atenea` para las **rocas** del nivel 2 (2 s según el diseño).

-Por qué el empuje es `8.0f`

Atenea avanza 5.0f por vuelta. Si el empuje fuera menor que 5, podria atravesar la liana empujando contra ella. Con 8 se queda frenada en el borde.

PRUEBAS HECHAS:
-De pie contra la liana: no pasa.
-Agachada: pasa por debajo.
-Lejos de la liana: sin efecto.
-La liana se viene encima estando quieta: la empuja hacia atras.

## Nivel y Nivel1

**Fecha:** 9 nov 2026 · **Rama:** `develop`

### Qué hice

Cree dos clases nuevas y conecte vistaJuego con ellas:
-NIVEL: La logica comun de cualquier nivel.
-NIVEL1: nivel publico , arma el nivel 1 y define como se actualiza.
-VISTAJUEGO: dejo de manejar objetos, obstaculos y reglas y ahora solo dibuja lo que el nivel le entrega.
 El nivel  se ve igual que antes. El cambio es de arquitectura, la logica salio de la ventana y quedo en el nivel, que es donde dice el diagrama del momento II.
LO QUE HACE CADA CLASE:
NIVEL:
Guarda vector<obstaculo*> obstaculos, vector<Objetos*> objetos, el puntero a Atenea, el ancho del nivel y completado.
-actualizar(float dt) es virtual pura: cada nivel decide como se actualiza.
-revisarObjetos(): si  Atenea  toca un objeto, lo recoge y llama a recogerOro() o recogerLlave().
-revisarColisiones(): si un obstaculo la toca, la empuja hacia atras.
-Getters para que la vista pueda dibujar: getObjetos(), getObstaculos(), getAncho(), estaCompletado().

NIVEL1 (clase abstracta)
En el constructor crea el oro, la llave y la enredadera.
-actualizar(dt):mueve los obstaculos, mantiene a Atenea dentro del nivel(limitarX), revisa objetos y colisiones, marca completado si tiene la llave, y calcula scrollX.
-scrollX y avanzarScroll(): la logica calcula la camara segun la posicion de Atenea.  vistaJuego solo lee getScroll() y centra la vista ahi.
-getLiana(): la vista necesita la liana para dibujarla y rotarla.

ORDEN DENTRO DE vistaJuego::actualizarJuego()

-Movimiento por teclas
-atenea->actualizar(0.016f)
-nivel->actualizar(0.016f) (obstaculos, limites, objetos, colisiones,scroll)
-Esconder los dibujos de lo ya recogido y actualizar el titulo
-Rotar el sprite de la liana
-Animacion, posicion de Atenea y CenterOn(nivel->getScrollX) + 400,225

CONCEPTOS APLICADOS:
-Clase abstracta y metodo vrtual puro: esto aqui lo que quiere decir es que no existe un nivel generico cada nivel define su actualizar.
Herencia publica: nivel1 es un nivel. nivel 2 va a heredar igual.
-constructor de la base en la lista de inicializacion: 
Nivel1::Nivel1(Atenea *atenea)
    : Nivel(atenea, 3000.0f), liana(nullptr), tiempo(0.0f), scrollX(0.0f)

-Destructor virtual: delete nivel destruye bien al hijo(nivel1) auque el puntero sea del tipo base.
-Composicion: nivel es el dueño de sus objetos y obstaculos, los crea y los destruye, anteriormente los tenia para destruir vistaJuego.
-Asociacion. Nivel usa a Atenea pero no la destruye. Atenea la crea y la destruye vistaJuego, y luego sera juego.
-protected: obstaculos, objetos, atenea, ancho y completado los ve la clase hija pero no el exterior.
STL: std::vector de punteros, ahora dentro de nivel.
-Getters que devuelven const std::vector<...>&: la vista puede leer la lista sin copiarla ni modificarla.
-separacion logica /GUI: la logica (nivel, nivel1, Atenea, objeto, obstaculo) no usa Qt. La vista (vistaJuego) lee getters y dibuja.
### Problemas que tuve (y cómo los resolví)

|Problema|Causa|Solución|
|---|---|---|
|Errores en cascada en `nivel1.h`|Un paréntesis de más en `avanzarScroll)()`|Quitar el paréntesis|
|El juego no abría (sin error al compilar)|Usaba `nivel->getObjetos()` **antes** de crear `nivel` con `new` (puntero sin valor)|Crear `atenea` y `nivel` al inicio del constructor, antes de cualquier uso|

DECISION :
scrollX y avanzarScroll() se quedan en el nivel1, como en el momentoII. Asi el scroll queda decidido por la logica y la vista solo lo muestra.

## Paso: Nivel completado y sonido

Hoy 10/noviembre :
trabaje en el nivel completado:
-Cuando Atenea toma la llave, nivel1 marca completado, y VistaJuego detiene el reloj y muestra "nivel1 completado!"
-sonido musica de fondo en bucle y dos efectos (recoger oro y golpe de la liana).

Aqui en nivel completado, la logica ya marcaba completado en Nivel1::actualizar cuando atenea->getTieneLlave() era verdadero. La vista ahora lee con nivel->estaCompletado().
-Al final de actualizar juego(), si el nivel esta completado: se detiene el temporalizador (el juego se congela ), se detiene la musica y aparece un texto en la escena.
-El texto se coloca con nivel->getScrollX() + 220, para que quede en el centro de lo que se ve, aunque la camara este lejos del inicio.
-Es una solucion temporal: cuando exista juego en vez de detener todo se pasara al nivel 2.

SONIDO:

Aqui mi decision de sonido y por que.

El sonido va en vistaJuego, no en la logica, la logica no usa Qt. Ella decide que paso y la vista reproduce el sonido.
QSoundEffect para efectos y QMediaPlayer + QAudioOuput para la musica, los efectos son cortos y se disparan al instante. La musica es una pista que se repite. Sonidos generados con codigo (python) asi no hay problemas de derechos de autor.
Musica en wav Evita depender de otro programa para convertir a ogg, pesa menos de 3.5 MB.

COMO FUNCIONA CADA SONIDO:

-Musica se crea con new QMediaPLayer(this) y new QAudioOutput(this), se carga fondo.wav, se activa setLoops(QMediaPlayer::infinite) y se llama a play(). 
-Oro. en cada vuelta se compara atenea->getOroRecogido() con el valor anterior (oroAnterior) si subio, suena oro.wav.
-Golpe. Nivel tiene un bool golpe que se pone en true en revisarColisiones() cuando un obstaculo toca a Atenea, y se lee con huboGolpe(). La vista reproduce golpe.wav cuando hay golpe.

Aqui me encontre con un problema del sonido como ametralladora, lo que paso el golpe sonaba muchas veces por segundo, la causa fue al caminar contra la liana, Atenea avanza 5 px, entra en la zona de choque y el empuje la devuelve 8 px. Asi el contactose alterna entre verdadero y falso en cada pocas vueltas, y mi primera solucion comparar con valor anterior, golpeAnterior lo tomaba como un golpe nuevo cada vez.
La solucion un enfriamiento (enfriamientoGolpe ) despues de sonar, durante 20 vueltas unos 0.33 s no vuelve a  sonar, aunque el contacto siga parpadeando.

MIS CONCEPTOS FINALES:
Memoria en Qt (padre e hijo):
new QSoundEffect(this), newQMediaplayer(this) y newQAudioOutput(this) reciben a vistaJuego como padre, y Qt los destruye al destruirse el padre, asi que no necesitan delete a mano. con Atenea y nivel que no son de Qt, si hay delete en el destructor.
Tambien la separacion logica y GUI. La logica expone un dato (huboGolpe()), estaCompletado() y la vista lo traduce a sonido o dibujo.


### Resumen: del Nivel 1 solo a dos niveles jugables

Esto es en lo ultimo que he trabajado despues del commit anterior del 12 de noviembre y hoy 13 de noviembre subo los siguientes cambios.

PASO 1: LA LOGICA DE LOS OBSTACULOS NUEVOS

-Archivos: Obstaculo.h/.cpp, enredadera, roca, remolino, atenea.
-Que hice: Obstaculo gano aplicarEfecto(Atenea&), virtual puro. se crearon  (Roca  movimiento parabolico) y Remolino (circular).  Atenea recibio empujar y ralentizar.
-Porque: cada obstaculo hace algo distinto al chocar. con un metodo virtual, NIvel no necesita saber que obstaculo es .
-Polimorfismo: actualizar(t) y aplicarEfecto.


PASO 2: NIVEL2 Y JUEGO

-Archivos: nivel2.h/.cpp, juego.h/.cpp, nivel.h/.cpp, atenea.h/.cpp.
-Lo que hice: Nivel2 tiene el remolino, oro, llave y 60 s de tiempo. Juego guarda a Atenea, el `vector<Nivel*>` y el nivel actual, con siguienteNivel() y prepararParaNivel() conserva el oro, quieta la llave.
-por que: la logica no debe depender de la ventana, y Atenea tiene que sobrevivir al cambio de nivel.
-Polimorfismo: niveles[nivelActual]->actualizar(dt) y nivel::getScrollX() virtual.

PASO 3: LA VISTA DEJA DE SER SOLO DEL NIVEL 1

-Archivos: vistaJuego.h/.cpp, nivel.h,  nivel1.h
-Lo que hice: nivel paso de nivel1*  a nivel*. La liana se obtiene con dynamic_cast<Nivel1*>`   
y la rotacion se proteje con if (liana != nullptr).
-Por que: getLiana() es exclusiva del nivel1; el dinamic_cast es seguro porque devuelve nullptr si el nivel no es 1.
-Errores resueltos: nombre repetido nivel1, y el tipo de variable local (Nivel1*, no Nivel*).

PASO 4: DIBUJAR EL NIVEL2 Y CAMBIAR DE NIVEL

-Archivo: vistaJuego.h/.cpp.
-Lo que hice: cargarNivel2() limpia la escena y dibuja fondo, objetos, remolino y Atenea.
dibujosObstaculos mueve el dibujo del remolino cada vuelta. Al completar un nivel con otro siguiente, se llama a siguienteNivel() y cargarNivel2().
-Por que: escena->clear() destruye todos los dibujos, asi que hay que vaciar los vectores y recrear a Atenea; el vector paralelo da acceso directo por indice.
-Resultado: probado, el nivel 2 aparece con la laguna y el remolino.

NOTA DE LO QUE QUEDO EN ESTE COMMIT: 
El commit  quedo hecho y subido a develop: 19 archivos, 317 lineas nuevas y 15 borradas, aqui cierro la parte de los niveles jugables.

RESUMEN: 
QUE ENTRA: Roca, remolino, Nivel2, Juego, aplicarEfecto virtual puro en Obstaculo, getScrollX() virtual en nivel, empujar y prepararParaNivel en Atenea, y vistaJuego trabajando con Nivel* y Juego.
LO QUE PROBE: el cambio de nivel 1 al nivel 2 con la laguna, el remolino girando y Atenea reubicada.

Hoy 15 de noviembre despues de realizado el commit, continuo con este siguiente bloque que me falta:
## Pendiente de este bloque
-Mensaje final segun el nivel("Juego completado!) al terminar por que al dia de hoy esta el mismo mensaje que habia puesto en el nivel 1.
-Mostrar tiempo restante del Nivel 2 (dynamic_cast<Nivel2*>`).
-Derrota cuando tiempoAgotado() sea true (para timer y musica, mostrar "tiempo agotado).
-Opcional cambiar la vista (scale) para que el juego no se vea tan pequeño.
-Mejoras menores: ANCHO_NIVEL = 300 duplicado en vistaJuego.cpp y nivel1 (usar nivel->getAncho()), tiempo repetido en Nivel1 y Nivel2 (subir a Nivel), sobran un;  tras getScrollX en nivel.cpp.

-Siguiente paso: Tiempo en la pantalla y derrota del nivel 2, todo en vista del juego sin tocar lo que ya funciona, agregando junto a los otros #include, #include "nivel2.h", luego en actualizarJuego(), justo despues del bloque setwindowTitle, agrego este bloque: Nivel2 *nivelDos = dynamic_cast<Nivel2*>(nivel); 
Que hace? En el nivel 1, dynamic_cast da nullptr y el bloque no se ejecuta. En el nivel2 muestra el tiempo restante como entero en el titulo.
Si el timpo llega a 0, se detiene el timer y la musica, aparece el mensaje y el return evita seguir actualizando.
El titulo windowTitle() es el que ya arme con el oro y llave, y le añade el timpo, asi no se repite el codigo. 
Esta es la justificacion de por que static_cast< int > esto es por que el tiempo es float en pantalla solo interesan los segundos enteros, sin decimales usar dynamic_cast en cada vuelta es barato con pocas clases. Si luego se vuelve incomodo, la alternativa es guardar un puntero Nivel2* al cargar el nivel, como se hace con liana. 
Aqui no hay polimorfismo, es el mismo caso de dynamic_cast de la liana: pedir algo que solo existe es una clase hija.

RESUMEN: 
----------------------------------------------------------------------------------------------------------------------------------------------------
Mensaje final: el texto paso de "Nivel1 completado" a "¡Juego completado". solo basto con cambiar el texto porque este bloque solo se ejecuta cuando ya no hay nivel siguiente (el return anterior sale antes).
Tiempo en el titulo: se lee getTiempoRestante() con dynamic_cast<  Nivel2* > y se muestra como entero (static_cast< int >) junto al oro y la llave. En el nivel 1 el dynamic_cast da nullptr y no se ejecuta.
Derrota por tiempo: si tiempoAgotado() es verdadero, se detiene el timer y la musica, se muestra "¡tiempo agotado!"  con el mismo estilo del otro mensaje y se hace return.
Justificacion: dynamic_cast(seguro) y no static_cast, porque getTiempoRestante() solo existe en Nivel2. La logica expone el estado (tiempoAgotado()) y la vista decide como mostrarlo, asi la logica no depende de la GUI. Exceptions: aqui no aplican, porque no hay una operacion que pueda fallar.
Polimorfismo: ninguno en este paso; es la herramienta complementaria (dynamic_cast).

A continuacion voy a realizar los siguientes 2 cambios: 
1. Nivel 2 mas grande: fitInView.
-La escena del nivel 2 mide 800x 450, pero la ventana es mas grande, y por eso queda pequeña con margen gris. Hay una linea de Qt que ajusta a la escena al tamaño de la vista sin calcular pixeles.
Este cambio lo hago en cargarNivel2(), justo debajo de escena->setSceneRect agrego:
fitInView(escena->sceneRect(), Qt::KeepAspectRatio);
fitInView= escala la vista para que la escena quepa completa en la ventana.
Qt::keepAspectRatio mantiene la proporcion 16:9 y evita que la margen se estire.
Las coordenadas del juego no cambian (suelo en y=400, colisiones, posiciones), porque solo se amplia lo que se dibuja.
Es una sola linea y solo afecta al NIvel 1 queda como esta.

2. Mensaje "¡Tiempo agotado!"
Aqui voy a cambiar la letra del mensaje el color de blanco a negro y el tamaño, porque QGraphicsTextItem no tiene fuente ni color propios: Qt usa los del tema del sistema, que es un escritorio oscuro es blanco.

En esta parte realice nuevamente commit de estos dos cambios ahora voy a continuar con los rasgos de Atenea (justa y estrategica). 

El commit de esta parte 16 noviembre

RESUMEN (RASGOS Y CORRECCION DE MOVER):

Archivos: include/atenea.h y src/atenea.cpp.
Error corregido: mover calculaba la velocidad con el factor lento (v), pero sumaba velocidad al mover. Por eso ralentizar no tenia efecto. Ahora usa v.
-Justa (oro): mientras tiempoOro > 0 (5 s), Atenea se mueve mas lenta. Es la ofrenda: carga el peso del oro.
-Estrategica: tiempoQuieta sube con dt mientras Atenea esta de pie. Si al empezar a moverse lleva al menos 1.5 s quieta, se activa tiempoImpulso (2 s) y la velocidad se multiplica por 1.5. OJO
AQUI FALTAN ALGUNAS MODIFICACIONES.
-Atributos nuevos: tiempoQuieta y tiempoImpulso (float, igual que tiempoLento).
constantes static const: FACTOR_QUIETA, DURACION_IMPULSO, FACTOR_IMPULSO.
-Fisica: sigue siendo movimiento uniforme (MRU), con un factor que multiplica la velocidad segun el estado (x 1.5, x0.5 o ambos).
Justificaciones: 
-contadores float descontados con dt, el mismo patron que tiempoLento.
-Quieta se detecta con el estado == DePie, sin atributos extra.
-LOs rasgos son atributos y reglas dentro de Atenea, no clases hijas: una jerarquia de rasgos con polimorfismo seria excesiva para cambiar un factor de velocidad.
-Constante static const para ajustar jugando.
-POlimorfismo: ninguno en este paso.
-Cambio de diseño: En el momento II cada rasgo estaba asociado a un nivel; ahora vive en Atenea
y valen para los dos niveles, porque separarlos me complicaba el codigo sin aportar nada.
OBSERVACION IMPORTANTE:
El nivel 2 recorre 600 px en unos 2 s, por lo que el limite de 60 s casi no pesa. La tension llegara con las rocas del agente y con la dificultad (limite de tiempo menor).

HOY 17 DE NOVIEMBRE ME ENCUENTRO TRABAJANDO: 
Lo primero es que reduje el sprite del remolino de 80 a 50 px y su caja a 50 X50 para que el dibujo coincida con la zona de choque y dar mas espacio en una vista fija de 800px.
Nota: el sprite decido reducir el tamaño para que no ocupe mucho espacio en la vista ya que se torna pequeño.
De aqui continuo con el diseño , en el diagrama del momento II ya tengo la estructura (AgenteRocas) con percepcion, Razonamiento, Accion y aprendizaje, aqui voy a aterrizar esta parte:
Primero, cada cierto tiempo el agente observa a Atenea, calcula donde estara cuando una roca llegue al suelo, lanza la roca hacia ese punto y cuando la roca cae, aprende si acerto para apuntar mejor la proxima vez.

QUE PASA CON UNA ROCA:
1. Nivel2::actualizar(dt) le da tiempo al agente. Cuando pasa el intervalo(por ejemplo 2.5 s), decide lanzar.
2. percepcion: lee la posicion de atenea y calcula su velocidad horizontal comparando con su posicion anterior. devuelve una observacion.
3. Razonamiento: calcula xObjetivo = xAtenea + velocidadX . T .adelanto, con el T tiempode caida de la roca.
4. Accion: crea una roca (fisica parabolica) que sale desde arriba y cae en xObjetivo. Nivel2 la guarda en su lista de obstaculos.
5. Cuando la roca toca el suelo (haImpactado()), Nivel2 avisa al agentey corrige el adelanto.

LAS 4 PARTES:
PARTE: Percepcion
RESPONSABILIDAD: Solo mira, no decide
RECIBE->DEVUELVE:Atenea->Observacion

PARTE:Razonamiento
RESPONSABILIDAD:Decide a donde apuntar
RECIBE->DEVUELVE: Observacio + Adelanto -> xObjetivo

PARTE: Accion
RESPONSABILIDAD:Ejecuta, crea la roca
RECIBE->DEVUELVE: xObjetivo->Roca*

PARTE: Aprendizaje
RESPONSABILIDAD: Guarda intentos y corrije
RECIBE->DEVUELVE: Intento -> nuevo adelanto

Fisica:
Con la roca cayendo desde y0 (arriba de la pantalla ) hasta el suelo, sin velocidad vertical inicial, el tiempo de caida sale de y = y0 + ½·g·t².
T = T = √(2·(ySuelo − y0) / g).
Con g ≈ 800 px/s² y unos 450 px de caida,  T ≈ 1 s. La velocidad horizontal de la roca es vx  (xObjetivo - x0) / T, lo que da la trayectoria parabolica diagonal. Atenea corre unos 312 px/s, o sea que en 1 s se mueve mas de 300 px: por eso apuntar a donde esta no basta, y de ahi viene la utilidad de la inteligencia.
AQUI ESTA COMO SE CONECTA CON LA DIFICULTAD:

FACIL: 
Razonamiento:
Apunta a donde esta ahora (adelante = 0)
Aprendizaje:
No aprende
Rocas:
intervalo largo

NORMAL:
Razonamiento:
Anticipa con adelanto fijo
Aprendizaje: 
aprende despacio
Rocas:
Medio

DIFICIL:
Razonamiento:
Anticipa con el adelanto aprendido
Aprendizaje: 
Aprende rapido
Rocas:
corto
Cambios respecto al diagrama de momento II
-Observacion usara una velocidad con signo en vez de direccion + velocidad. El signo ya indica hacia donde corre, asi percepcion no necesita que Atenea exponga nada nuevo.
-Las rocas que ya cayeron se retitran del nivel, para que Atenea no siga siendo golpeada por una roca tirada en el suelo.

ORDEN:
1 Observacion, Intento, y percepcion
2 Razonamiento
3 Accion
4 Aprendizaje
5 AgenteRocas y conectarlo a Nivel2
6 Dibujar las rocas en la vista
7 Atar la dificultad al agente

-Observacion es un struct porque solo agrupa datos, sin comportamiento. Una clase tendria sentido si tuviera reglas propias.
-= 0.0f en cada atributo hace que nunca quede con basura si no se iniciliza.
-la velocidad lleva signo: asi no hace falta un direccion aparte (cambio respecto a momento II)
En intento.h hago un cambio en momento II: ahi habia xImpacto, pero la roca esta diseñada para caer exactamente en xObjetivo, asi que seria el mismo dato. Lo util para aprender es donde estaba Atenea al caer la roca.
En percepcion.h: se llama percibir cada vuelta y getObservacion solo cuando el agente decide lanzar. La velocidad se calcula con el cambio de posicion de una vuelta a otra, asi que percepcion tiene que estar "mirando" todo el tiempo, no solo cada 2.5 s.
const Atenea&: puede leer a Atenea pero no modificarla, y no la copia.
getObservacion devuelve por valor porque son solo dos float; copiar es mas barato que manejar una referencia.

EN RESUMEN :
Que se hizo: Observacion e intento (structs), y percepcion, primera parte del  Agente. 
JUstifiaciones: 
structpara datos puros; velocidad con signo (menos atributos que direccion + velocidad); percepcion en cada vuelta porque la velocidad depende de dos posiciones consecutivas; const& para leer sin modificar; retorno por valor para una estructura pequeña.
Cambios respecto a momento II: Observacion pasa de direccion + velocidad a una velocidad con signo; Intento cambia xImpacto por xAtenea (la roca cae donde se apunta, asi que lo util es donde estaba ella).

De aqui continuo con razonamiento, esta es la parte que decide: recibe lo que vio la percepcion y responde a que punto del suelo apuntar, Aqui aparece tambien la primera excepcion del proyecto.

-razonamiento.h, aqui los datos se guardan una sola vez y tiempoCaida se calcula en el constructor. Asi no se repite la raiz cuadrada en cada lanzamiento.
-calcularObjetivo es const porque decide sin cambiar nada del objeto.
-obs va por const&: se lee sin copiar ni modificar nada.

razonamiento.cpp: 
como leer calcularObjetivo:
obs.velocidadX * tiempoCaida es cuantos pixeles se movera Atenea mientras la roca cae.
con adelanto = 0, el agente apunta a donde esta ahora, y casi siempre falla si ella corre.
con adelanto = 1, apunta donde estara, y casi siempre acierta.
Un valor intermedio es una anticipacion parcial. Aprendizaje sera el que vaya ajustando ese numero.
El limite entre xMin y xMax evita apuntar afuera de la pantalla.

Sobre la excepcion si alguien crea un Razonamiento con valores imposibles (gravedad cero, suelo por encima del lanzamiento), no tiene sentido seguir: La raiz cuadrada daria un numero invalido. POr eso lanza std::invalid_argument. La lanza el constructor, no en calcularObjetivo, porque ese metodo correra varias veces durante el juego y una excepcion ahi podria cerrar la ventana. Despues de que el constructor valida todo, el metodo ya no puede fallar. La atraparemos en el main.

RESUMEN:
Lo que hice: clase razonamiento, segunda parte del agente. 
fORMULAS: T = √(2·(ySuelo − y0)/g)  y - `xObjetivo = xAtenea + velocidadX · T · adelanto`.

JUSTIFICACIONES:
tiempoCaida se calcula una vez en el constructor, no en cada lanzamiento.
Metodo const y parametro const& porque solo lee.
-Los limites xMin / xMax evitan apuntar fuera de la pantalla.
-std::invalid_argument es la excepcion estandar adecuada para argumentos con valores no validos, y se lanza en el constructor para que el metodo que corre cada vuelta no pueda fallar.
-Excepciones: primera del proyecto. Pendiente atraparla en el main.
-polimorfismo: ninguno.

CONTINUO CON:
ACCION: Es la parte que ejecuta, recibe  a donde apuntar y crea la roca.
accion.h lo que hace es lanzar: 
La roca tiene que caer en xObjetivo justo cuando termine su caida (tiempoCaida). Como avanza de lado a velocidadHorizontal, sale desplazada: x0 = xObjetivo - signo . velocidadHorizontal . tiempoCaida.
-El signo alterna (izquierda, derecha, izquierda...) para que las rocas lleguen en diagonal desde los lados y se vea mas variado.
-vy inicial es 0: la roca cae por gravedad, sin impulso vertical. Con eso la parabola queda definida: x= x0 + vx.t, y = y0 + ½·g·t² .
-tiempoNivel es el momento del nivel en que se lanza: la roca lo guarda como tInicio para saber cuanto lleva cayendo.
-DEvuelve un Roca* creando un new: quien lo reciba (nivel2) se vuelve su dueño y lo libera. ahi se dara el upcast a Obstaculo* al guardarlo en el vector.
-TiempoCaida entra como parametro, y no vuelve a calcular aqui, para no repetir la formula: ya la calcula razonamiento una sola vez.

Nota: Upcast es tratar un objeto de una clase hijacomo sifuera de su clase base. Se llama Up (hacia arriba) porque en el diagrama de herencia la base esta arriba y la hija abajo: Obstaculo arriba; Enredadera, Remolino y Roca abajo.
En el proyecto:
Accion::lanzar devuelve un Roca*, un puntero a una roca. pero el vector de nivel guarda punteros a obstaculo:
vector< Obstaculo *  >  obstaculos;
cuando nivel2 hace:
obstaculos.push_back(accion.lanzar(...)); //Roca entra donde se espera obstaculo*
el Roca* se convierte automaticamente en un obstaculo*. Eso es el upcast. No tengo que escribir ningun operador ni conversion: Ctt lo hace solo, porque una roca es un obstaculo(herencia publica).

En accion.cpp como se lee: 
Si vx es positiva, la roca se mueve hacia la derecha, por lo que sale a la izquierda del objetivo (x0 = Objetivo - vx.T). Si es negativa, sale a la derecha.
0.0f es el vy inicial: la roca no sale con empuje vertical, solo cae por gravedad.
TiempoNivel va como tInicio, que es lo que Roca necesita para calcular cuanto lleva cayendo.
-El orden de los argumentos de new Roca(...) sigue exactamente el constructor.
-El orden de la lista de inicializacion coincide con el de accion.h(gravedad, yLanzamiento, ySuelo, velocidadHorizontal, desdeIzquierda).

RESUMEN:
Lo que hice: clase Accion, tercera parte del agente: crea la roca con la parabola que cae en el punto decidido.
-FORMULA: x0 = xObjetivo - vx . T, con vy = 0 y T el tiempo de caida que calculo Razonamiento.
Justificaciones: 
desdeIzquierda alterna el lado para dar variedad con un solo bool, sin numeros aleatorios.
-tiempoCaida llega como parametro para no repetir la formula.
-Devuelve Roca* con new: el dueño pasa a ser Nivel2 al guardarla en el vector, y despues actualizar y aplicarEfecto se resuelven de forma polimorfica.
-Excepciones: ninguna aqui; los parametros fisicos ya los valida Razonamiento.

CONTINUO CON APRENDIZAJE: 
La parte que hace inteligente al agente.
aprendizaje.h: 
corregir es privada: solo usa registrar, asi nadie puede cambiar el adelanto sin dejar el intento registrado.
historial guarda los de intento por valor: son structs pequeños, no hay punteros y no hay que liberar memoria.

aprendizaje.cpp:

Funciona igual hacia la izquierda: El signo de la velocidad y el del error se compensan.
Por que ignora los intentos con Atenea quieta: si ella estaba parada al lanzar, desplazamiento seria casi 0 (dividir por casi 0 seria un desastre) y, ademas, ese intento no enseña nada sobre anticipar movimiento.
Por que tasa: controla que tan rapido aprende. Con tasa = 0 el agente no aprende nunca. Esto es lo que voy a usar para atarlo a la dificultad: facil, tasa = 0; normal, adelanto fijo sin aprender; dificil, tasa alta.

RESUMEN:

Que hice: Clase Aprendizaje, cuarta parte del agente.
Regla de aprendizaje: ideal = adelantoUsado + error/desplazamiento, y adelanto + =  tasa.(ideal - adelanto).
Justificaciones:
vector < Intento > por valor: structs pequeños, sin punteros ni memoria que liberar; se agregan al final y se conserva en orden . Una std::deque o ventana fija solo se justificaria si el historial creciera mucho (aqui son 25 rocas por partida).
-corregir privada, para que el adelanto solo cambie al registrar un intento.
-tasa como parametros: asi la dificultad regula la "inteligencia" sin tocar la logica.
-se ignoran los intentos con velocidad menor a 50 px/s para evitar dividir por casi cero.
-Adelanto limitado entre 0 y 1.5, para que no se dispare.

CAMBIOS FRENTE A MOMENTO II: corregir() paso de publica a privada y el constructor recibe tiempoCaida.
Excepciones: std::invalid_argument en el constructor si la tasa esta fuera de [0,1].
polimorfismo: ninguno

CONTINUO CON: 
AgenteRocas: Une las 4 partes . Todavia no se conecta a nivel2(eso es el siguiente paso)
Aqui las cuatro partes son atributos por valor (composicion): el agente esta formado por ellas, y viven y mueren con el. No hace falta new ni delete.
-rocaEnVuelo es un puntero que solo observa: la roca pertenece al nivel, y el agente no la libera.
-Para guardar los datos del lanzamiento en curso reutilizo Intento: al lanzar se llenan xObjetivo, velocidadX y adelanto, y al caer la roca se completan  xAtenea y acerto.

-agenterocas.cpp:
Este es el orden de la lista de inicilizacion: aprendizaje usa razonamiento.getTiempoCaida().ESo funciona porque los atributos se construyen en el orden en que estan declarados en el .h (percepcion, razonamiento, accion y aprendizaje), y razonamiento ya existe cuando se construye aprendizaje. Si cambiara ese orden en el header, se romperia.

Y_SUELO = 380: es el centro de la roca (caja de 40) cuando toca el suelo en y= 400. Lo usanRazonamiento y accion con el mismo valor, para que el tiempo de caida que calcula el agente coincida con el de la roca.

La validacion intervalo > tiempoCaida: garantiza que una roca cae antes de lanzar la siguiente. Asi el agente solo sigue una roca a la vez, y por eso un solo Intento en curso basta.

RESUMEN:
Lo que hice: clase AgenteRocas, que une percepcion, Razonamiento, Accion y aprendizaje.
Flujo: percibe en cada vuelta, aprende cuando cae la roca, y cada intervalo segundos razona y lanza.
Justificaciones:
-Composicion por valor de las 4 partes (sin new): el agente las posee y no necesita memoria dinamica.
rocaEnVuelo es un puntero observador: la propiedad de la rocaqueda en nivel, y asi no se libera dos veces.
Reuso de intentopara el lanzamiento en curso: un solo tipo de dato.
Constantes fisicas static const definidas una vez y compartidas entre las partes, para que coincidan.
Se lanza solo una roca a la vez , forzando por la validacion del intervalo.
Excepciones: std::invalid_argument si la velocidad horizontal es negativa o el intervalo no supera el tiempo de caida.
Polimorfismo: ninguno dentro del agente.

18-noviembre: apartir de aqui voy a hacer 5 cambios pequeños para conectar el agente a nivel 2 y aqui aparece polimorfismo: 

La idea:
Nivel2 crea el agente, lo llama en cada vuelta y guarda en su lista de obstaculos las rocas que este lanza.
-Cuando una roca cae, hay que retirarla, si no, Atenea seguiria golpeada por una roca tirada en el suelo y la lista creceria sin parar.
-Para retirarla sin que Nivel tenga que saber que es una roca, agrego un metodo virtual estaActivo(): los objetos normales siempre estan activos, y la roca deja de estarlo al caer.
Polimorfismo:Obstaculo define el comportamiento por defecto y Roca los sobrescribe (override). en Enredadera y remolino no se tocan:  heredan el true.
Polimorfismo: Nivel pregunta estaActivo() a traves de Obstaculo* y se ejecuta la version de cada hijo, sin saber cual es. y como el destructor es virtual, delete destruye la roca completa.
Porque uso while y no for: al borrar un elemento,  los siguientes se corren una posicion. Si el indice avanzara siiempre, se saltaria el elemento que ocupo ese lugar. POr eso solo se incrementa i cuando no se borra nada.

RESUMEN: 
Lo que hice en este orden:
1. primero se mueven los obstaculos, y la roca puede marcar que cayo.
2. Luego el agente mira si la roca cayo para aprender, antes de que se borre.
3. Al final se retiran las inactivas. Si se borran antes, el agente tendria un puntero a una roca que ya no existe.
Entonces nivel2 posee un agente; metodo virtual estadoActivo() y Nivel::retirarInactivos().
-Polimorfismo (nuevo): estaActivo() virtual con un comportamiento por defecto y sobrescritura en Roca. Ademas, el upcast al guardar la roca y el destructor virtual al borrarla.
JUSTIFICACION:
Un metodo virtual evita que nivel use dynamic_cast o if por tipo; el borrado con while evita saltar elementos al desplazarse el vector; el orden en actualizar garantiza que el agente vea la roca antes de que se elimine; Nivel2 posee el agente (new y delete) porque nace y muere muere con el nivel.
-Cambio frente a momento II: Obstaculo gana estaActivo().

CONTINUO CON:
Paso de vista (GUI): dibujar las rocas que aparecen y desaparecen. AQui si voy a usar std::map.

Por que cambia el vector de dibujos:
Hasta ahora dibujosObstaculos era un vector paralelo al de obstaculos: el dibujo i correspondia al obstaculo i. Con las rocas eso se rompe: cada vez que Nivel retira una roca, los vectores sincronizados, se relaciona cada obstaculo con su dibujo: std::map< const Obstaculo*, QGraphicsPixmapItem>.
auto hace que el compilador deduzca el tipo de iterador, que es largo de escribir. find devuelve end() cuando la clave no esta.
Tamaños: roca 40 (igual que la caja de choque) y remolino 50, como lo deje.

RESUMEN:
 Lo que hice: la vista dibuja obstaculos dinamicos con sincronizarObstaculos() y crearDibujo().
 Justificacion del std::map:
 -La clave es el puntero al obstaculo y el valor en su dibujo: se busca y se quita por obstaculo, sin depender del orden.
 -El vector paralelo se desalinea al retirar rocas de la mitad, y la vista tendria que copiar la logica de borrado de nivel.
 -con menos de 10 obstaculos, la busqueda O (log n ) no cuesta nada.
Por que  dynamic_cast en crearDibujo: decidir el sprite es un asunto solo de la GUI.
Agregar un tipo (enum) a las clases logicas solo para dibujar mezclaria capas. Con dos tipos de obstaculo, el cast es claro y queda en un solo lugar.
Limitacion: la clave es una direccion de memoria; si un obstaculo se borray otro nuevo reutiliza esa direccion antes que se limpie el mapa, se confundirian. Aqui no pasa porque la sincronizacion corre en cada vuelta, justo despues del borrado
polimorfismo: ninguno nuevo; es la herramienta complementaria(dynamic_cast).

21-noviembre realizo el commit de los cambios mencionados anteriormente y continuo con dificultad donde se muestra el proceso de abstraccion.

¿Que hace dificil al Nivel2?  que las rocas alcancen a Atenea y la frenen, y que el remolino le cierre el paso.
¿ Que variables controlan eso? que tan seguido caen las rocas, que tan rapido avanzan de lado, que tan bien apunta el agente (anticipa o no ), que tan rapido aprende, y que tan rapido gira el remolino.
Aqui se descartan soluciones triviales que prohibe el enunciado: cambio de tiempo limite y la cantidad de items.
Se agrupan estas variables en una sola configuracion.

ORDEN:
1. L a estructura de datos y la tabla 
2. Conecta a nivel2 pasando por juego y vistaJuego.
3. El selector al arrancar (un QInputDialog, que ya viene en Qt widgets).
4. Opcional: leer la tabla desde un archivo, que sumaria manejo de archivos y exepciones.

Aqui creo los archivos dificultad y tabla de dificultad

RESUMEN:
Lo que hice: Dificultad(enum), ConfiguracionDificultad (struct) y tablaDificultad (tabla de perfiles)
Abstraccion: se identificaron las variables del modelo que producen la dificultad (intervalo, velocidad lateral, inteligencia y aprendizaje del agente, velocidad del remolino).

Justificaciones:
-Un struct que agrupa todos los parametros evita pasar 6 valores sueltos por varias clases, y agregar uno nuevo no cambia las firmas.
-enum class como clave no se puede escribir mal (con un texto, Facil vs facil)
fallaria en silencio, y como std::map ordena por clave, queda en el orden facil, normal, dificil, que es lo que se muestra al jugador.
std::map en vez de un switch o un arreglo: se busca por clave y agrega una dificultad no obliga a tocar codigo de las demas clases. con tres perfiles el costo es nulo.
-at() en vez de [] al leer: si la calve no existe, lanza std::out of range y no inserta un perfil vacio por accidente.
-exepciones: out_of_range en obtener.
-Polimorfismo ninguno.

El siguiente paso con el que continuo es pasar la configuracion hasta Nivel2
El camino que recorre la configuracion es: main->videoJuego->juego->NIvel2. Es un cambio en 4 lugares.

Lo que hice: La configuracion de dificultad viaja desde el main hasta nivel2, que construye el agente y remolino con esos valores.
Justificaciones:
Se pasa por referencia constante (const&): evita copiar el std::string y garantiza que nadie la modifique en el camino.
-Es seguro que la referencia apunte a un elemento de la tabla de main, porque solo se usa durante la construccion: Los valores numericos se copian dentro del agente y del remolino. No se guarda la referencia
-Se usa una declaracion adelantada (struct ConfiguracionDificultad; ) en los .h y el include solo en los.cpp, como el resto del proyecto.
-la dificultad se aplica a un solo nivel en el 2
-Los cambios frente a lo anterior: Los constructores del nivel2, juego y vista del juego reciben la configuracion.
-Polimorfismo: ninguno.Excepciones: obtener puede lanzar out_of_range y se atrapara en main.

AHORA EN EL main.cpp
-Lo que hice: la dificultad del Nivel 2 se elige al arrancar y cambia el comportamiento del agente y el remolino.
-Que cambia entre perfiles: el intervalo entre las rocas, su velocidad lateral, el adelanto inicia del agente, su tasa de aprendizaje y la velocidad angular del remolino. No uso el tiempo limite ni la cantidad de Items, como exige el enunciado.
-Flujo: main crea la tabla, muestra el selector, y pasa la configuracion elegida a VistaJuego, juego y nivel2.
Justificaciones: struct que agrupa los aparametros; enum class como clave del std::map (ordenado por dificultad y sin errores de texto); .at() en lugar [] al leer; configuracion por referencia constante, usada solo al construir; QInputDialog en vez de una ventana propia; claves en un vector paralelo en lugar de un static_cast.
Errores resueltos: las tres filas de la tabla le puse el mismo nombre de clave (facil) y la sobreescribian, por lo que .at(Normal ) lanzo std::out_of_range.
Limitacion conocida: al empezar el nivel 2, atenea puede quedar ralentizada por el oro.
Polimorfismo: ninguno.

Aqui continuo con el paso atrapar excepcion (por ejemplo el map::at de antes), nadie la atrapa. El programa se cierra de golpe sin decir nada. La idea es atraparlas en un solo lugar, main, y mostrar un mensaje claro.
-QAplication va fuera del try porque  QMensageBox necesita que ya exista. Si no, el mensaje de error  no se podria mostrar.
-Se atrapa const std::exception& (por referencia constante, sin copiar).
invalid_argument, out_of_range y runtime_error heredan de std::exception, asi que un solo catch cubre todas. e.what() da el texto que se escribe en cada throw.
-Solo se lanza en constructores y en la carga de recursos, nunca dentro del ciclo de 16 ms ni en  eventos de Qt. Una excepcion que sale de un evento de Qt puede dejar la aplicacion en estado indefinido, y por eso no se usa ahi.
-El return 1 indica al sistema que el programa termino con error, return 0 ya lo uso cuando cancelo el selector.
-Polimorfismo aqui: si hay un caso sutil. El catch (const std::exception&) atrapa por referencia a la clase base, y e.what() es un metodo virtual. Por eso, aunque lo lanzado sea un invalid_argument, se ejecuta el what() de esa clase derivada. Es el mismo mecanismo que obstaculo::actualizar, pero en la jerarquia de excepciones de la STL.
EN RESUMEN:
-std::invalid_argument en los constructores de Razonamiento, Aprendizaje y agenteRocas (parametros invalidos).
-std::out_of_range que lanza map::at en TablaDificultad::obtener.
-Un solo try/catch en main que muetra el mensaje al jugador .
Lo que hice: main ahora envuelve la creacion de VistaJuego en un try/catch (const std::exception&) y muestra un QMessageBox::critical  con e.what(). Devuelve 1 si falla.

Justificaciones: QAplication va fuera del try porque el cuadro de mensaje lo necesita. Se atrapa la clase la clase base std::exception por referencia constante, asi un solo catch cubre invalid_argument y out_of_range. Solo se lanza en constructores, nunca en el ciclo de ms ni en eventos de Qt.
-Polimorfismo:e.what() es virtual, asi que se ejecuta la version de la clase derivada que se lanzo.  


NOTA FINAL:  
Al hacer la verficacion del archivo ejecutable me doy por enterada que lo que tengo solo se va a ejecutar desde mi computadora si alguien mas lo quiere abrir desde su computadora no va ser posible asi que procedo a realizar el cambio en el CMakeLists.txt.

RESUMEN:
Que cambio: RUTA_ASSETS paso de ruta absoluta a aplicationDirpath() + "/assets"   2 lineas en vistaJuego.cpp, CMakeLists.txt copia assets/ junto al ejecutable despues de compilar.
por que: el juegodebe abrir desde cualquier computador.
Lo probe de la siguiente manera, copie el ejecutable con assets/ a otra carpeta, con la del proyecto renombrada, y el juego cargo los recursos desde ahi.
Las limitacione serian que no se verifica si falta un archivo, y en otro computador faltarian las librerias de Qt.
Importante: de momento solo es ejecutable para linux, porque para que funcionara con windows se necesita empaquetar con la herramienta windeployqt, que copia las DLLnecesarias junto al .exe. Tendria que entregar carpetas separadas y por temas te tiempo de momento solo esta permitido para sistemas operativos linux. 

---


enlace del trailer:   https://www.youtube.com/@natalyorozco2758/shorts
enlace video:     https://www.youtube.com/watch?v=yzVsDorsUUI 

