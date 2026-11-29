# Diagrama de clases — Momento III (versión final)

## 1. Las dos capas

```mermaid
flowchart LR
  subgraph GUI["Capa GUI - usa Qt"]
    M["main<br/>(selector + try/catch)"]
    VJ["VistaJuego<br/>(QGraphicsView)"]
  end
  subgraph LOG["Capa lógica - C++ estándar, sin Qt"]
    J["Juego"]
    N["Nivel / Nivel1 / Nivel2"]
    A["Atenea"]
    O["Obstaculo / Enredadera / Roca / Remolino"]
    OB["Objeto"]
    AG["AgenteRocas<br/>(Percepcion, Razonamiento,<br/>Accion, Aprendizaje)"]
    D["Dificultad, ConfiguracionDificultad,<br/>TablaDificultad"]
  end
  M --> D
  M -->|"config elegida"| VJ
  VJ --> J
  J --> N
  J --> A
  N --> O
  N --> OB
  N --> AG
  AG -->|"crea"| O
```


Nota: Las flechas van de la GUI hacia la logica, no al reves. La logica no incluye ningun archivo de Qt. Porque la responsabilidad unica es. 
1.Atenea, los niveles, las rocas y el agente solo guardan numeros y aplican reglas, como posicion, velocidad, tiempo y colisiones. Dibujar, leer el teclado o sonar es otro trabajo, y eso lo hace VistaJuego. Cada clase hace una cosa.
2.La logica se puede cambiar o probar sin la interfaz. Como no depende de Qt, se podria compilar sola y probarla con main de consola.
Si Atenea  incluyera QPixmap o QTimer, cualquier cambio en la parte grafica podria romper las reglas, y al reves. Con la regla "las flechas van de GUI a la logica, la logica no sabe que existe una ventana. Solo expone datos con getters,  y la vista los lee y los traduce a dibujos o sonidos. "

![Diagrama de clases](img/diagrama-1.png)

---

## 2. Versión resumida 

```mermaid
classDiagram
direction TB

class QGraphicsView { <<Qt>> }
class Nivel { <<abstract>> }
class Obstaculo { <<abstract>> }

QGraphicsView <|-- VistaJuego
VistaJuego *-- Juego
VistaJuego ..> Nivel : dibuja el nivel actual
Juego *-- Atenea
Juego *-- "2" Nivel
Nivel <|-- Nivel1
Nivel <|-- Nivel2
Nivel --> Atenea : usa
Nivel *-- Obstaculo
Nivel *-- Objeto
Obstaculo <|-- Enredadera
Obstaculo <|-- Roca
Obstaculo <|-- Remolino
Nivel2 *-- AgenteRocas
AgenteRocas *-- Percepcion
AgenteRocas *-- Razonamiento
AgenteRocas *-- Accion
AgenteRocas *-- Aprendizaje
Accion ..> Roca : crea
Percepcion ..> Atenea : lee
Percepcion --> Observacion
Aprendizaje o-- Intento
TablaDificultad *-- ConfiguracionDificultad
ConfiguracionDificultad ..> Nivel2 : configura
```

![Diagrama de clases](img/diagrama-2.png)


Aqui las flechas triangulo vacio = herencia en triangulo vacio va pegado a la clase padre las otras son las hijas; rombo lleno composicion (el todo crea y destruye la parte);  rombo vacio = agregacion aprendizaje agrega o junta intentos; flecha simple = asociacion; punteada=dependencia.

---

## 3. Diagramas detallados 

### 3.1 Núcleo: GUI, juego, niveles y obstáculos

```mermaid
classDiagram
direction TB

class VistaJuego {
  -QGraphicsScene* escena
  -QTimer* temporalizador
  -Juego* juego
  -Nivel* nivel
  -Enredadera* liana
  -map~const Obstaculo*, QGraphicsPixmapItem*~ dibujosObstaculos
  -vector~QGraphicsPixmapItem*~ dibujosObjetos
  #keyPressEvent(QKeyEvent* e)
  #keyReleaseEvent(QKeyEvent* e)
  -actualizarJuego()
  -actualizarSprite()
  -cargarNivel2()
  -sincronizarObstaculos()
  -crearDibujo(const Obstaculo*) QPixmap
}
class Juego {
  -Atenea* atenea
  -vector~Nivel*~ niveles
  -int indiceNivel
  +getNivelActual() Nivel*
  +hayNivelSiguiente() bool
  +siguienteNivel()
  +~Juego()
}
class Atenea {
  -float x
  -float y
  -float velocidad
  -float velocidadY
  -Estado estado
  -int oroRecogido
  -bool tieneLlave
  -float tiempoOro
  -float tiempoLento
  -float tiempoQuieta
  -float tiempoImpulso
  +mover(Direccion d)
  +saltar()
  +agacharse()
  +levantarse()
  +ralentizar(float s)
  +empujar(float dx)
  +limitarX(float min, float max)
  +prepararParaNivel()
  +actualizar(float dt)
}
class Nivel {
  <<abstract>>
  #vector~Obstaculo*~ obstaculos
  #vector~Objeto*~ objetos
  #Atenea* atenea
  #float ancho
  #bool completado
  #bool golpe
  +actualizar(float dt)*
  +getScrollX() float
  +estaCompletado() bool
  #revisarObjetos()
  #revisarColisiones()
  #retirarInactivos()
  +~Nivel()
}
class Nivel1 {
  -Enredadera* liana
  -float tiempo
  +actualizar(float dt)
  +getScrollX() float
}
class Nivel2 {
  -float tiempo
  -float tiempoRestante
  -AgenteRocas* agente
  +actualizar(float dt)
  +tiempoAgotado() bool
  +~Nivel2()
}
class Obstaculo {
  <<abstract>>
  #float x
  #float y
  #float ancho
  #float alto
  +actualizar(float t)*
  +aplicarEfecto(Atenea& a)*
  +estaActivo() bool
  +colisionaCon(const Atenea& a) bool
  +~Obstaculo()
}
class Enredadera {
  -float x0
  -float yAnclaje
  -float amplitud
  -float frecuencia
}
class Roca {
  -float x0
  -float y0
  -float vx
  -float vy
  -float g
  -float tInicio
  -float ySuelo
  -bool impacto
  +estaActivo() bool
}
class Remolino {
  -float cx
  -float cy
  -float radio
  -float omega
}
class Objeto {
  -TipoObjeto tipo
  -bool recogido
  +colisionaCon(const Atenea& a) bool
}

QGraphicsView <|-- VistaJuego
VistaJuego *-- Juego
VistaJuego ..> Nivel2 : dynamic_cast para el HUD
Juego *-- Atenea
Juego *-- "2" Nivel
Nivel <|-- Nivel1
Nivel <|-- Nivel2
Nivel --> Atenea : usa
Nivel *-- "0..*" Obstaculo
Nivel *-- "0..*" Objeto
Obstaculo <|-- Enredadera
Obstaculo <|-- Roca
Obstaculo <|-- Remolino
Nivel1 --> Enredadera : liana (alias)
```


aplicarEfecto es virtual puro y estaActivo es vitual con valor por defecto true. Confirma la firma exacta de aplicarEfecto en Obstaculo.h

### 3.2 El agente de rocas

```mermaid
classDiagram
direction LR

class Nivel2
class AgenteRocas {
  -Percepcion percepcion
  -Razonamiento razonamiento
  -Accion accion
  -Aprendizaje aprendizaje
  -float intervalo
  -float espera
  -const Roca* rocaEnVuelo
  -Intento lanzamiento
  +actualizar(const Atenea&, float dt, float tNivel) Roca*
  +getAdelanto() float
}
class Percepcion {
  -Observacion observacion
  +percibir(const Atenea&, float dt)
  +getObservacion() Observacion
}
class Razonamiento {
  +calcularObjetivo(Observacion, float adelanto) float
  +getTiempoCaida() float
}
class Accion {
  +lanzar(float xObjetivo, float tCaida, float tNivel) Roca*
}
class Aprendizaje {
  -float adelanto
  -float tasa
  -vector~Intento~ historial
  +registrar(Intento)
  +getAdelanto() float
  -corregir(Intento)
}
class Observacion {
  <<struct>>
  float xAtenea
  float velocidadX
}
class Intento {
  <<struct>>
  float xObjetivo
  float xAtenea
  float velocidadX
  float adelanto
  bool acerto
}
class Roca

Nivel2 *-- AgenteRocas : crea y destruye
AgenteRocas *-- Percepcion
AgenteRocas *-- Razonamiento
AgenteRocas *-- Accion
AgenteRocas *-- Aprendizaje
AgenteRocas --> Roca : observa la roca en vuelo (no es dueño)
Percepcion --> Observacion
Aprendizaje o-- Intento
Accion ..> Roca : crea
```



Confirma la firma de calcularObjetivo en razonamiento.h; aqui es orientativa. Lo importante: el agente crea la roca, pero quien la guarda y destruye es NIvel2 vector obstaculos.
### 3.3 Dificultad

```mermaid
classDiagram
direction LR

class Dificultad {
  <<enumeration>>
  Facil
  Normal
  Dificil
}
class ConfiguracionDificultad {
  <<struct>>
  string nombre
  float intervaloRocas
  float velocidadRocas
  float adelantoInicial
  float tasaAprendizaje
  float omegaRemolino
}
class TablaDificultad {
  -map~Dificultad, ConfiguracionDificultad~ tabla
  +obtener(Dificultad) ConfiguracionDificultad
  +getTabla() map
}

TablaDificultad *-- "3" ConfiguracionDificultad
TablaDificultad ..> Dificultad : clave
ConfiguracionDificultad ..> Nivel2 : se pasa por const&
main ..> TablaDificultad : crea y consulta
main ..> VistaJuego : le pasa la config
```

---

## 4. Justificación 

### Herencia y polimorfismo

Nivel1 y Nivel2 heredan de nivel; Enredadera, Roca y Remolino heredan de Obstaculo.  Es una relacion y la clase base trae lo comun.
-Polimorfismo: Obstaculo::actualizar, aplicarEfecto, estaActivo (virtual con valor por defecto, solo Roca lo define), Nivel::getScrollX  y los destructores virtuales. Nivel recorre un vector                        < Obstaculo*> y llama el metodo de cada clase real sin saber cual es.
-Upcast: Roca* -> Obstaculo* al hacer push_back. dynamic_cast solo en la vista, para leer el tiempo de Nivel2; es un downcast, no es polimorfismo.
-ColisionaCon no es virtual: todos los obstaculos comparten x,y, ancho y alto.

### Quién es dueño de qué

| Dato                  | Lo crea                                                 | Lo destruye                                   |
| --------------------- | ------------------------------------------------------- | --------------------------------------------- |
| `Atenea`, los niveles | `Juego`                                                 | `~Juego()`                                    |
| Obstáculos y objetos  | el nivel (las rocas, `Nivel2` al recibirlas del agente) | `~Nivel()` o `retirarInactivos()`             |
| `AgenteRocas`         | `Nivel2`                                                | `~Nivel2()`                                   |
| Partes del agente     | `AgenteRocas`, por valor                                | automático                                    |
| Dibujos de la escena  | `VistaJuego`                                            | `escena->clear()` y `sincronizarObstaculos()` |

### Contenedores

-vector< obstaculo*> / vector< Objeto*>: se recorren completos cada frame y se agregan al final. punteros por el polimorfismo.
-map< const Obstaculo*, QGraphicsPixmapItem*>: las rocas aparecen, asi que no sirve el indice compartido; la clave es el obstaculo.
-map< Dificultad, ConfiguracionDificultad>:busqueda por clave con enum class;  .at() para que una clave inexistente falle con excepcion y no cree una entrada vacia.
-vector< Intento> en Aprendizaje:historial que solo crece.
### Excepciones

Se lanzan solo en constructores (invalid_argumen en Razonamiento, Aprendizaje y AgenteRocas; out_of_range  desde map::at) y se atrapan en un unico try/catch (const std::exception&) en main. Nunca dentro del ciclo 16 ms.

---

## 5. Cambios frente al Momento II

|Clase|Qué cambió|Por qué|
|---|---|---|
|`Juego`|Nueva: dueña de `Atenea` y de los niveles|`VistaJuego` ya no crea el nivel directamente; permite pasar de nivel|
|`Nivel2`|Nueva, con tiempo límite y agente|Segundo nivel del enunciado|
|`Roca`, `Remolino`|Nuevas, hijas de `Obstaculo`|Movimiento parabólico y circular|
|`Obstaculo`|Se agregan `aplicarEfecto` y `estaActivo`|Cada obstáculo define su efecto; solo la roca desaparece al impactar|
|`Nivel`|`retirarInactivos`, `getScrollX` virtual|Borrar rocas ya usadas; cámara distinta por nivel|
|`Atenea`|`tiempoQuieta`, `tiempoImpulso`, `prepararParaNivel`|Rasgos (impulso al estar quieta) y reinicio entre niveles|
|Agente|`AgenteRocas` con cuatro partes y las estructuras `Observacion` e `Intento`|Arquitectura percepción-razonamiento-acción-aprendizaje|
|Dificultad|`Dificultad`, `ConfiguracionDificultad`, `TablaDificultad`|Perfiles que cambian parámetros sin tocar tiempo ni cantidad de ítems|
|`VistaJuego`|`Juego*`, mapa de dibujos de obstáculos, `cargarNivel2`, `sincronizarObstaculos`|Dibujar obstáculos que aparecen y desaparecen|