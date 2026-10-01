## Objetivos técnicos

Desarrollar un sistema de físicas predictivas capaz de calcular y renderizar la trayectoria de la pelota tras impactar en el cristal de la pista.

Implementar un controlador de personaje en tercera persona fluido que responda de forma ágil a los inputs del teclado o mando.

Diseñar un árbol de comportamientos (para las decisiones de la IA enemiga.

## Riesgos técnicos


Riesgo: Que calcular la trayectoria del rebote en tiempo real para dibujar el indicador visual en el suelo o sea impreciso.

Solución: Usar fórmulas matemáticas de tiro parabólico para la predicción visual en lugar de simular las físicas de Unity de forma anticipada.

Riesgo: Que la cámara, al seguir al jugador en tercera persona, atraviese las paredes de cristal y tape la visión.

Solución: Configurar las colisiones en Unity para que la cámara ignore los cristales transparentes pero colisiones con la parte exterior del estadio.

Riesgo: Que en los partidos 2v2 la IA aliada y tú vayáis a por la misma bola, dejando el resto de la pista vacía o chocando entre vosotros.

Solución: Programar un sistema de prioridades en el árbol de comportamientos donde el personaje que esté más cerca o mejor posicionado asuma el estado de receptor, obligando al otro a pasar al estado de cobertura.

## Guías de estilo
Nomenclatura: Las clases y los métodos se escribirán usando mayusculas en las primeras letras de las palabras (ej. CalcularRebote). Las variables privadasse escribiran con la primera palabra en minusculas y la siguiente en mayusculas con una barra baja al inicio (ej. _velocidadBola).   

Variables:  Para enseñar variables en el inspector de Unity y poder ajustarlas sin tocar el código, usaremos  [SerializeField] en lugar de declarar todo como público.   

Bucles (Loops): uso de for y foreach para recorrer arrays de jugadores o palas.   

Clases y Structs: Usaremos clases heredadas de MonoBehaviour para los scripts principales del juego, y structs para agrupar bloques de datos simples que no necesitan ejecutar código, como las estadísticas numéricas de cada pala en la tienda. 

## Librerias externas

Por determinar

## Organización de código (UML)
DIAGRAMA
## Política de ramas (git)

Aunque el proyecto se desarrolle de forma individual, se utilizara GitKraken para garantizar el control de versiones y evitar pérdidas de progreso.

Ramas principales: El repositorio contará con una rama master  y una rama develop la rama principal donde se irá juntando el trabajo diario.   

Ramas de trabajo: Para mantener el orden y aislar los errores, cada nueva mecánica grande se programará en una rama feature  que saldrá de develop. Una vez terminada y comprobado que compila en Unity, se hará un merge a develop.   

Ramas de corrección: Si se detecta un bug crítico en una versión ya estable de master, se creará una rama hotfix directa desde master para arreglarlo.

Commits: Los commits se realizarán de forma frecuente al terminar pequeñas tareas , acompañados de mensajes descriptivos, evitando acumular cambios en un solo commit.

## Presupuesto de performance.

Framerate: Al ser un juego deportivo arcade , es importante mantener una tasa  de 60 FPS. Las caídas de frames arruinarían el timing para hacer los bloqueos o calcular el rebote.   

Tiempos de carga: El paso del menú principal al partido no debería superar los 3-5 segundos.   

Para lograr esto, usaremos modelos 3D low-poly o de estilo cartoon , evitando saturar la memoria para que la CPU pueda centrarse en el cálculo de físicas.

## Método de entrega de builds
Al ser un desarrollo individual, las entregas de las builds las gestionaré yo mismo de cara a los hitos (Milestones) marcados por la asignatura.

Se compilará siempre un archivo ejecutable (.exe) para Windows.

## Versionado

v0.1 : Movimiento del personaje por la pista, inputs básicos, golpeo plano y físicas de la pelota pasando la red.

v0.5 : Implementación de las físicas de rebote en los cristales, cálculo visual en el suelo y una IA muy básica que devuelva la pelota.

v1.0 : Implementación del Hype Meter, los remates especiales, los bloqueos, la tienda funcional y la IA configurada para partidos de 2v2.

## Plataforma y requisitos

Plataforma principal: PC (Windows).  

 Requisitos mínimos: Como no busca un fotorrealismo extremo, el juego deberá funcionar en ordenadores de gama media. Se pedirá un procesador estándar (tipo Intel i5), 8 GB de RAM y una tarjeta gráfica dedicada que soporte DirectX 11 para que el motor de físicas y las partículas no den tirones.  
  
## Engine 

El motor escogido para desarrollar el proyecto es Unity.

## Secciones especificas de proyecto
 Sistema Predictivo de Físicas: 

En esta sección documentaremos las fórmulas matemáticas que usaremos para calcular de forma anticipada la trayectoria de la bola al chocar contra la pared, necesario para proyectar el holograma visual en el suelo antes de que ocurra el rebote físico real.   

IA de Posicionamiento y Coberturas (2v2):

 Documentaremos cómo estructurar el Behavior Tree (Árbol de comportamientos) para que la IA entienda el pádel. El compañero y los rivales deberán evaluar en tiempo real la posición de la pelota para decidir si hacen una transición al estado de "subida a la red" o si pasan al estado de "replegarse al fondo" para defender un globo.