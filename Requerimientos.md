# Requerimientos

|Código|Descripción|Usuario funcional|
|-|-|-|
|RQ01|El sistema deberá permitir iniciar una partida desde la consola y mostrar una breve introducción sobre la historia del juego ambientado en una catedral en ruinas dominada por el culto "Silencio Infinito".
|RQ02|El sistema deberá solicitar al jugador su nombre de pila al comenzar una partida y utilizarlo durante todo el desarrollo del juego.
|RQ03|El sistema deberá permitir al jugador seleccionar una obra musical clásica disponible para la partida. La obra seleccionada determinará los fragmentos musicales que el jugador deberá completar para alcanzar la victoria.
|RQ04|Al comenzar la partida, el sistema deberá inicializar: <br> - Las vidas del jugador.<br> - La puntuación.<br> - La racha de respuestas correctas.<br> - El tiempo de partida.<br> - La posición inicial del jugador en coordenadas cartesianas 2D.<br> - La obra musical seleccionada.<br> - El número de fragmentos completados.<br> - El primer nivel del laberinto.<br> - La obra musical seleccionada.<br> - El número de fragmentos completados.<br> - El primer nivel del laberinto.
|RQ05|El sistema deberá representar el laberinto mediante una matriz 2D en la consola. La matriz deberá permitir representar elementos como pared, camino, jugador, puerta y meta.
|RQ06|El sistema modelará el desplazamiento del jugador mediante un sistema dinámico discreto dado por comandos de consola donde la posición del jugador se restringe a un espacio acotado bidimensional. Debido a que las paredes actúan como obstáculos, el área de viaje válida constituye un conjunto no convexo impidiendo que el jugador digite trayectorias quienes exceden las fronteras del mapa.
|RQ07|El sistema deberá reutilizar la matriz del laberinto para generar nuevos mapas durante la partida. Cuando el jugador complete un nivel o tarea asignada, el sistema deberá: <br>- Limpiar el mapa actual. <br>- Generar o cargar un nuevo diseño. <br>- Reiniciar la posición del jugador. <br>- Incrementar el nivel correspondiente. <br>- Continuar la partida. De esta manera, el juego podrá presentar una cantidad progresiva de niveles sin necesidad de crear una matriz independiente para cada uno.
|RQ08|El sistema deberá permitir al jugador explorar el mapa hasta encontrar puertas, retos, pistas y metas relacionadas con la reconstrucción de la obra musical.
|RQ09|El sistema deberá permitir al jugador interactuar con las puertas encontradas durante la exploración. Una puerta podrá permanecer cerrada hasta que el jugador complete correctamente el desafío matemático asociado.
|RQ10|El sistema deberá presentar al jugador desafíos matemáticos necesarios para continuar avanzando por el laberinto. Deberá ajustar progresivamente la dificultad de los desafíos matemáticos de acuerdo con el avance del jugador en la partida. Los ejercicios iniciales deberán presentar operaciones de menor complejidad y, conforme el reproductor completo fragmentos de la obra musical y disminuya la cantidad de fragmentos pendientes, el sistema deberá seleccionar desafíos de mayor dificultad. La dificultad podrá aumentar desde operaciones básicas con fracciones hasta ecuaciones, matrices y, como niveles avanzados, límites, derivadas e integrales.
|RQ11|El sistema deberá permitir resolver desafíos relacionados con la duración de las notas musicales mediante operaciones con fracciones. Deberá calcular la duración de las notas musicales utilizadas en los desafíos matemáticos, teniendo en cuenta su figura musical y las modificaciones aplicables, como el puntillo.
|RQ12|El sistema deberá adaptar los desafíos matemático-musicales de acuerdo con el compás asociado a la obra musical seleccionada. La capacidad de cada compás se determinará mediante su numerador y denominador, mientras que las notas conservarán sus valores de duración correspondientes. El sistema deberá asociar a cada obra musical sus características principales de interpretación, incluyendo compás, instrumento, clave musical, tempo y demás parámetros definidos para la partida.
|RQ13|El sistema deberá permitir representar características de las notas como alteraciones, octava, articulaciones y adornos, de acuerdo con las características definidas para la obra seleccionada. El sistema deberá permitir representar elementos de dirección musical como repeticiones, codas y otros símbolos necesarios para establecer el orden de interpretación de los fragmentos musicales.
|RQ15|El sistema deberá verificar si la respuesta proporcionada por el jugador coincide con la solución correcta del desafío. Si la respuesta es correcta, el jugador podrá continuar. Si es incorrecto se aplicarán las consecuencias correspondientes.
|RQ16|El sistema deberá actualizar la puntuación del jugador de acuerdo con su desempeño durante la partida. Las respuestas correctas podrán aumentar la puntuación, mientras que los errores generarán una penalización definida por las reglas del juego.
|RQ17|El sistema deberá mantener una racha de respuestas correctas consecutivas. La racha podrá utilizarse posteriormente como elemento adicional del sistema de puntuación.
|RQ19|
|RQ20|
|RQ21|
|RQ22|
|RQ23|
|RQ24|
|RQ25|