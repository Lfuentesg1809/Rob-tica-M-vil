# Práctica 2 - Robótica Móvil
## Localización mediante Monte Carlo

## 1. Introducción

En esta práctica se ha desarrollado un algoritmo de localización para un robot móvil utilizando el método de Monte Carlo (MCL, *Monte Carlo Localization*).

El objetivo es conseguir que el robot estime su posición y orientación dentro de un mapa conocido, utilizando la información de la odometría y del sensor láser.

Para ello, se utiliza un conjunto de partículas que representan distintas posiciones posibles del robot. Cada partícula tiene unas coordenadas, una orientación y un peso que indica la probabilidad de que esa posición sea correcta.

El algoritmo se basa principalmente en cuatro etapas:

- **Predicción:** actualiza las partículas según el movimiento del robot.
- **Medición:** compara las lecturas reales del láser con las distancias calculadas desde cada partícula.
- **Remuestreo:** selecciona las partículas más probables y descarta las menos adecuadas.
- **Estimación:** calcula la posición y orientación del robot a partir de las partículas.

Además, se ha incorporado un sistema de movimiento autónomo para que el robot pueda avanzar y evitar los obstáculos del entorno.

## 2. Parámetros

Los principales parámetros utilizados son:

- `MIN_PARTICLES = 100`: número mínimo de partículas.
- `MAX_PARTICLES = 500`: número máximo de partículas.
- `INITIAL_PARTICLES = 300`: población inicial.
- `X_LIMITS` y `Y_LIMITS`: límites del mapa donde se generan las partículas.
- `NOISE_X = 0.02`: ruido del movimiento en el eje X.
- `NOISE_Y = 0.02`: ruido del movimiento en el eje Y.
- `NOISE_THETA = 0.03`: ruido añadido a la orientación.
- `LASER_ERROR = 0.20`: error utilizado al comparar las distancias del láser.
- `MAX_DISTANCE = 8.0`: distancia máxima considerada para el sensor.
- `BEAMS`: nueve ángulos utilizados para comparar las lecturas del láser.
- `RANDOM_PARTICLES = 0.05`: porcentaje de partículas aleatorias introducidas en cada remuestreo.
- `SPEED_V = 0.3`: velocidad lineal del robot.
- `SPEED_W = 0.4`: velocidad angular.
- `FRONT_DISTANCE = 0.5`: distancia mínima para detectar un obstáculo frontal.

Estos valores permiten controlar la precisión de la localización, la cantidad de partículas y el movimiento del robot.

## 3. Inicialización del mapa y de las partículas

Al comenzar, se carga el mapa mediante `WebGUI.getMap()`, que permite conocer las zonas libres y ocupadas del entorno.

Para trabajar con el mapa, se utiliza la función `pixel_coordinates()`, que transforma las coordenadas del mundo a píxeles.

También se utiliza `occupied()` para comprobar si una posición está dentro de una pared o fuera del mapa.

La función `random_pose()` genera posiciones y orientaciones aleatorias, asegurándose de que las partículas se encuentren en zonas libres.

Cada partícula contiene cuatro valores:

- `x` e `y`: posición.
- `theta`: orientación.
- `weight`: peso o probabilidad.

Inicialmente, todas las partículas tienen el mismo peso y se distribuyen por el mapa.

## 4. Predicción del movimiento mediante odometría

Para actualizar las partículas se utiliza la información proporcionada por `HAL.getOdom()`.

En cada iteración se calcula el desplazamiento del robot en los ejes X e Y y el cambio de orientación.

A partir de estos valores, se calcula cuánto ha avanzado el robot hacia delante, teniendo en cuenta su orientación anterior.

Después, se actualizan las coordenadas y la orientación de cada partícula según su propia dirección.

Además, se añade un pequeño ruido aleatorio mediante `random.gauss()` para representar las posibles imprecisiones del movimiento.

De esta manera, las partículas siguen el desplazamiento estimado del robot sin depender de un movimiento completamente exacto.

## 5. Actualización mediante el sensor láser

Una vez actualizadas las partículas, se utilizan las lecturas del sensor láser obtenidas mediante `HAL.getLaserData().values`.

Se seleccionan nueve rayos distribuidos entre -90 y 90 grados para comparar las medidas reales con las distancias esperadas.

Para calcular estas distancias se utiliza `simulate_beam()`, que simula el recorrido de cada rayo hasta encontrar una pared o alcanzar la distancia máxima.

Después, se calcula la diferencia entre la distancia observada y la simulada.

Cuanto menor sea esta diferencia, mejor coincide la partícula con la información del sensor y mayor será su peso.

También se descartan las partículas que se encuentran dentro de paredes o fuera del mapa.

Finalmente, los pesos se normalizan para poder compararlos entre sí.

## 6. Estimación de la posición y orientación

Una vez actualizados los pesos, se calcula la posición estimada del robot mediante `get_pose()`.

Las coordenadas X e Y se obtienen realizando una media ponderada de las posiciones de todas las partículas.

Esto significa que las partículas con mayor peso tienen más influencia en el resultado.

Para calcular la orientación se utilizan las funciones seno y coseno, evitando problemas al trabajar con ángulos cercanos a los límites de `-π` y `π`.

Finalmente, se obtiene la pose estimada formada por las coordenadas X, Y y el ángulo `theta`.

## 7. Adaptación del número de partículas y remuestreo

Para mejorar la localización, el algoritmo adapta el número de partículas según cómo estén distribuidas.

Para ello, utiliza dos medidas:

- `effective_size()`: indica cuántas partículas tienen realmente importancia según sus pesos.
- `spread()`: calcula cuánto se separan las partículas entre sí.

En función de estos valores, se decide utilizar 100, 300 o 500 partículas.

Después, se realiza el remuestreo mediante el método de la ruleta, implementado en `roulette()`.

Las partículas con mayor peso tienen más posibilidades de ser seleccionadas, mientras que las menos probables tienden a desaparecer.

Además, se introduce un 5 % de partículas nuevas generadas aleatoriamente. Esto permite explorar otras zonas del mapa y ayuda a recuperar la localización si el algoritmo se concentra en una posición incorrecta.

También se incluye `recover()`, que permite crear una nueva población cuando no se pueden obtener pesos válidos.

## 8. Movimiento autónomo del robot

Además de la localización, se ha implementado un sistema básico de navegación mediante la función `move()`.

El robot utiliza las lecturas del láser para comprobar si tiene obstáculos delante.

Se consideran tres situaciones:

- **Camino libre:** si la distancia frontal es superior a 0.5 metros, el robot avanza.
- **Obstáculo delante:** detiene el movimiento lineal.
- **Evasión:** compara el espacio disponible a izquierda y derecha y gira hacia el lado más despejado.

Para ello, se utilizan las velocidades `SPEED_V` y `SPEED_W`.

De esta forma, el robot puede desplazarse por el entorno evitando los obstáculos que encuentra durante el recorrido.

## 9. Visualización y ejecución

Para representar los resultados se utilizan dos funciones:

- `WebGUI.showParticles()`: muestra la distribución de las partículas sobre el mapa.
- `WebGUI.showPosition()`: representa la posición y orientación estimadas del robot.

El programa funciona mediante un bucle infinito que repite continuamente los siguientes pasos:

1. Obtiene las lecturas del láser.
2. Controla el movimiento del robot.
3. Actualiza las partículas mediante la odometría.
4. Compara las medidas del láser y actualiza los pesos.
5. Calcula la posición estimada.
6. Ajusta el número de partículas.
7. Realiza el remuestreo.
8. Actualiza la visualización.
9. Muestra información de la posición cada 20 iteraciones.

Entre cada iteración se introduce una espera de 0.05 segundos.

## 10. Resultados

Durante las pruebas en el simulador, se busca comprobar cómo evoluciona la distribución de las partículas a medida que el robot se desplaza.

Al principio, las partículas aparecen repartidas por las zonas libres del mapa. Conforme se reciben nuevas medidas de odometría y del láser, se actualizan sus posiciones y pesos, haciendo que las más probables tengan mayor presencia.

La introducción de partículas aleatorias permite seguir explorando otras zonas y ayuda a evitar que el localizador se quede atrapado en una posición incorrecta.

Por otra parte, el sistema de movimiento permite avanzar y girar cuando se detectan obstáculos cercanos.

La precisión final depende de la calidad de las lecturas del láser, de la odometría y de la distribución de las partículas.

## 11. Conclusión

En esta práctica se ha desarrollado un sistema de localización para un robot móvil mediante el algoritmo Monte Carlo.

Se han implementado las etapas principales del algoritmo: inicialización, predicción, actualización de pesos, estimación de la pose y remuestreo.

También se ha añadido una adaptación del número de partículas y un sistema de recuperación mediante partículas aleatorias.

Por último, se ha incorporado un movimiento autónomo básico para que el robot pueda avanzar y evitar obstáculos.

Como posibles mejoras, sería interesante ajustar los parámetros del algoritmo, mejorar la precisión de la odometría y optimizar el sistema de recuperación de la localización.

En definitiva, esta práctica permite comprender cómo se puede estimar la posición de un robot móvil utilizando métodos probabilísticos y combinando la información de distintos sensores.
