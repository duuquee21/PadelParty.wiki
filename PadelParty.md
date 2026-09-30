# PadelParty
Plataforma: PC
Motor: Unity (C#)
Género: Deportes Arcade / Acción
Cámara: Perspectiva en tercera persona elevada (estilo Mario Tennis Aces o Virtua Tennis).
## Sobre el proyecto
 Padel Party es un juego de padel arcade 2v2 que busca replicar la esencia y las reglas del pádel: rebotes en las paredes, voleas... pero añadiendole un poco mas de frenetismo con poderes especiales y animaciones atractivas estilo Mario Tenis. Este juego ha sido pensado para suplir la excased y poca calidad de los juegos de pádel en la industria. 
## Objetivos
 Desarrollar un sistema de fisicas de pelota en Unity que permita rebotes predecibles en  las paredes de cristal, pero con toque arcade.

Crear un gameplay para todo tipo de jugadores como en juegos como Mario tenis donde hasta un niño puede adaptarse a la jugabilidad. Aun asi, conseguir masterizar las mecanicas dara una ventaja para ganar. 

Tecnicamente sera bastante exigente crear un controlador de personaje en tercera persona fluido y una IA que entienda el posicionamiento en pareja.
## Origen de la idea
La idea nace de la excased de juegos de calidad que simulen el pádel de forma entretenida, Ademas, a este deporte le funcionara mejor una estetica arcade, ya que aun con la fama del pádel en estos ultimos tiempos, todos los juegos son bastante "toscos". Mario Tenis ya es una formula que funciona y demustra que con este deporte se podria hacer lo mismo.
## Principales referencias
Mario Tennis Aces: 

Este juego sera la principal referencia para el proyecto. Aplicaremos barias mecanicas como el sistema de barra de energuia. Esta servira para poder usar el golpe especial y se recargara en peloteos largos o en salvadas dificiles. 

Aun asi, en este deporte un globo mal ejecutado se penaliza mucho, por ello aunque no tengas la barra de energia al completo, si el rival te tira un lob y estas dentro de la zona de remate que estara marcada en el suelo, podras ejecutar un golpe poderoso.

Para contrarestrar esto tambien se utilizara el boton de bloqueo, donde el jugador afectado por el supergolpe podra timear el bloqueo para contrarrestarlo.

<img width="420" height="220" alt="image" src="https://github.com/user-attachments/assets/57f861db-8fb9-4af8-9bd9-fea487d61f48" />

Virtual Tennis

Virtual Tennis tiene una muy buena camara en la que se basara nuestro juego, ya que la camara tiene una mecanica de seguimiento suave en el eje Z  que ayuda a encuadrar la pista. 

<img width="421" height="236" alt="image" src="https://github.com/user-attachments/assets/708bc1ad-e9ae-45a0-aeae-0c95518d3ca9" />

## Project Pillars
Arcade: 

En vez de usar el realismo, se usara un mundo de fantasia. El game feel de los golpes se sentiran satisfactorios gracias a las animaciones, vibraciones, etc...Las fisicas exageradas buscan generar peloteos frenticos, potenciados gracias a las habilidades.

Las Paredes: 

Los cristales y mallas no seran limites si no otra herramienta para plantear tu punto, ofensivamente o defensivamente. El sistema resaltara las paredes impactadas para ayudar visualmente al jugador, pero dominar esta mecanica sera el gran diferenciador de buenos y malos jugadores.

2V2: 

Al ser un juego de 2v2, se debera gestionar el espacio y la colocacion en la pista. La IA estara programada para reaccionar a todos los movimientos, cubrir huecos...
## Project Flow

## Features y Sistemas

Feature 1: Mecánicas de Pista y "Hype Meter"
El núcleo jugable se basa en la gestión del Hype Meter (Barra de Energía), que premia el riesgo y la espectacularidad.

Carga de Energía: El medidor se llena realizando peloteos largos, apurando el timing al golpear (golpes cargados) y, especialmente, devolviendo la bola tras un rebote en el cristal.

Zonas de Smash: Si el rival ejecuta un mal globo (lob) o deja la bola "vendida", aparece una marca holográfica en la pista. Si el jugador se sitúa sobre ella y tiene suficiente Hype, la cámara hace un zoom-in dinámico permitiendo ejecutar un "Súper Remate" dirigido con un objetivo en pantalla.

Bloqueos y Rotura de Pala: Para defender un Súper Remate, el jugador debe hacer un Dash defensivo y pulsar el botón en el frame exacto del impacto. Un "Bloqueo Perfecto" salva el punto; un fallo en el timing resta "Durabilidad" a la pala. Si la pala se rompe, el punto se pierde automáticamente.

Ayudas 3D: Para compensar la perspectiva en tercera persona, una estela predictiva holográfica se dibujará en las paredes de cristal mostrando dónde va a rebotar la bola, facilitando la lectura espacial.

Feature 2: Modo Torneo y Entornos Dinámicos
La experiencia de un jugador (PVE) se estructura en una escalada de torneos arcade clásicos, donde la dificultad de la IA y el entorno van aumentando.

Estructura de Cuadro: Torneos de eliminación directa (Cuartos, Semifinales, Final) contra parejas controladas por la IA, que irán aplicando tácticas más complejas (subidas en bloque, hacer "la nevera").

Jefes de Torneo: La final siempre es contra una pareja de "Bosses" que tienen Habilidades Definitivas únicas o palas trucadas.

Pistas Modificadas: El entorno afecta al gameplay. Habrá pistas estándar (césped artificial), pero también pistas de hielo (donde los personajes resbalan al frenar), o pistas de neón/cemento (donde la velocidad de la bola y el rebote en la pared aumentan drásticamente).

Feature 3: Economía de Partido y Tienda de Palas
El sistema de recompensas para mantener la rejugabilidad a largo plazo. Sustituye la antigua idea del "Garaje" por una tienda deportiva underground.

Ganancia de Monedas: Se obtienen monedas por ganar partidos, con multiplicadores adicionales por hacer jugadas espectaculares (ganar el punto con un Súper Remate, no recibir puntos en contra, lograr varios bloqueos perfectos).

Stats de las Palas: En la tienda, el jugador podrá invertir sus monedas en comprar nuevas palas. Cada pala modifica visualmente al personaje y altera un sistema de atributos de 4 ejes:

Potencia: Velocidad máxima a la que sale la bola.

Efecto: Capacidad para curvar la bola (Slice/Topspin) en el aire.

Agilidad: Velocidad de desplazamiento y recuperación tras golpear.

Carisma: Multiplicador que hace que el Hype Meter se llene más rápido.

## Tutorializacion + Accesibilidad

## Objetivos usuario

## Controles 

