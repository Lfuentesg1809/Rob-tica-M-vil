# Práctica - Robótica Móvil: Mapeado probabilístico mediante láser

## 1. Introducción

En esta práctica se ha desarrollado un algoritmo de exploración autónoma y construcción de mapas de ocupación para un robot móvil en una nave industrial, utilizando el simulador de Unibotics.

El objetivo principal es conseguir que el robot recorra el entorno sin conocer previamente su distribución y construya un mapa que represente las paredes, las estanterías y los espacios libres de la nave.

Para ello, se utiliza la información proporcionada por el sensor láser mediante `HAL.getLaserData()` y la posición y orientación del robot mediante `HAL.getOdom()`.

El algoritmo se divide en dos partes principales:

- **Exploración del entorno:** el robot avanza en línea recta y, cuando detecta un obstáculo, gira 90 grados hacia la izquierda o hacia la derecha, dando prioridad a las zonas menos exploradas.
- **Construcción del mapa probabilístico:** las medidas del láser permiten estimar la probabilidad de ocupación de las celdas del mapa. Estas probabilidades se actualizan mediante la regla de Bayes y se limitan mediante un mecanismo de saturación.

De esta manera, el robot construye una representación del entorno al mismo tiempo que se desplaza por él.

## 2. Parámetros

Al principio del programa se definen los parámetros utilizados para construir el mapa y controlar el movimiento del robot:

- `ANCHO = 1500` y `ALTO = 970`: dimensiones de la rejilla en píxeles.
- `mapa = np.full((ALTO, ANCHO), 0.5)`: matriz que almacena las probabilidades de ocupación. Inicialmente todas las celdas tienen una probabilidad de 0.5, ya que se desconoce su estado.
- `P_LIBRE = 0.3`: evidencia de ocupación asociada a una celda atravesada por el láser.
- `P_OCUPADO = 0.7`: evidencia de ocupación asociada a una celda en la que se detecta un obstáculo.
- `P_MIN = 0.05` y `P_MAX = 0.95`: límites de saturación de las probabilidades.
- `DISTANCIA_SEGURIDAD = 0.6`: distancia en metros a partir de la cual el robot se detiene ante un obstáculo.
- `FRENTE = 0`: índice utilizado como referencia frontal del láser.
- `estado = "AVANZAR"`: estado inicial del robot.
- `angulo_objetivo = None`: variable que almacena la orientación que debe alcanzar el robot. Se inicializa con la orientación de la primera lectura válida.
- `direccion = 1`: sentido inicial de giro. El valor 1 representa un giro a la izquierda y el valor -1, a la derecha.
- `giros_seguidos = 0`: contador que permite mantener el sentido de giro cuando el robot continúa bloqueado.
- `contador = 0` y `ultima_pose = None`: variables utilizadas para controlar cuándo se actualiza el mapa.

La velocidad lineal de avance es de 0.2 m/s, la velocidad angular está limitada a 0.4 rad/s y la tolerancia del giro es de 0.02 radianes.

## 3. Obtención de información del láser y autolocalización

En cada iteración se obtiene la posición del robot mediante `HAL.getOdom()` y las medidas del sensor láser mediante `HAL.getLaserData()`.

La odometría proporciona las coordenadas `pose.x` y `pose.y`, además de la orientación `pose.yaw`. Esta información permite situar las medidas del láser dentro del mapa global.

El programa espera recibir 360 medidas del láser. Si el número de medidas es diferente, detiene el robot y continúa con la siguiente iteración.

Para detectar obstáculos se utiliza la función `distancia_sector()`, que analiza 51 medidas alrededor de un índice determinado. Se descartan los valores NaN y las distancias negativas y se selecciona la distancia mínima del sector. Si no existen medidas válidas, se devuelve cero.

Se analizan tres sectores:

- **Frente:** alrededor del índice 0.
- **Izquierda:** alrededor del índice 90.
- **Derecha:** alrededor del índice 270.

El operador módulo permite acceder correctamente a los índices cuando se supera el intervalo de 0 a 359. Esta distribución se adoptó tras las pruebas realizadas en el simulador.

## 4. Algoritmo de exploración y navegación

El comportamiento del robot se divide en dos estados: `AVANZAR` y `GIRAR`.

### Estado AVANZAR

Mientras la distancia frontal sea superior a 0.6 metros, el robot avanza con una velocidad lineal de 0.2 m/s y una velocidad angular igual a cero.

Cuando detecta un obstáculo, se detiene y analiza las distancias disponibles a ambos lados. Si únicamente uno de los lados supera la distancia de seguridad, gira hacia ese lado. Si ambos están libres, consulta el mapa para elegir la dirección menos explorada. En caso de empate, selecciona el sentido de giro aleatoriamente.

Si ninguno de los lados supera la distancia de seguridad, elige el que presenta una mayor distancia disponible.

### Exploración de zonas desconocidas

La función `contar_desconocidas()` analiza puntos situados entre 0.5 y 5 metros en la dirección correspondiente, con incrementos de 0.1 metros.

Las coordenadas de estos puntos se convierten a píxeles mediante `WebGUI.poseToMap()`. Si la probabilidad de ocupación se encuentra entre 0.45 y 0.55, el punto se considera desconocido y se incrementa el contador. Si se encuentra una celda con una probabilidad superior a 0.65, se interrumpe la búsqueda para no considerar zonas situadas detrás de un obstáculo conocido.

El robot selecciona el lado con mayor número de muestras desconocidas. Esta estrategia favorece la exploración, aunque no garantiza que se visiten todas las zonas accesibles de la nave.

### Estado GIRAR

El robot permanece detenido linealmente mientras modifica su orientación. El ángulo objetivo se calcula sumando o restando 90 grados al objetivo anterior:

```python
angulo_objetivo = normalizar(angulo_objetivo + direccion * math.pi / 2)
```

La función `normalizar()` mantiene los ángulos dentro del intervalo de -π a π. Después se calcula el error entre la orientación objetivo y la orientación actual.

La velocidad angular es proporcional al error y se limita entre -0.4 y 0.4 rad/s. De esta manera, el robot reduce su velocidad de giro al acercarse a la orientación deseada.

Cuando el error absoluto es inferior a 0.02 radianes, se detiene el giro y se vuelve al estado `AVANZAR`.

Si después de girar sigue existiendo un obstáculo delante, el contador `giros_seguidos` permite conservar el sentido del giro anterior. Así, por ejemplo, puede realizar dos giros consecutivos de 90 grados para salir de un callejón sin salida.

## 5. Construcción del mapa probabilístico

El mapa se representa mediante una matriz de 970 filas y 1500 columnas. Cada celda almacena la probabilidad de que exista un obstáculo en esa posición.

Inicialmente todas las probabilidades son iguales a 0.5. A medida que el robot explora el entorno, estas probabilidades se modifican utilizando las medidas del láser.

### Geometría axial del láser

Para construir el mapa se utiliza una aproximación axial, considerando cada rayo como una línea recta entre la posición del robot y el punto alcanzado por el láser.

El ángulo global del rayo se obtiene sumando la orientación del robot al ángulo correspondiente al índice de la medida:

```python
angulo = pose.yaw + math.radians(i - FRENTE)
```

Las coordenadas del extremo del rayo se calculan mediante:

$$x = x_{robot} + d\cos(\theta)$$

$$y = y_{robot} + d\sin(\theta)$$

Donde `d` es la distancia medida y θ es el ángulo global del rayo.

Si la distancia es inferior al alcance máximo del sensor, se considera que existe un obstáculo en el extremo. Si alcanza o supera ese límite, se interpreta como una observación sin obstáculo detectado y se limita la distancia al alcance máximo. Se descartan las medidas NaN, negativas o que siguen siendo infinitas después de aplicar dicho límite.

### Modelo probabilístico sensorial

En cada actualización se crean dos matrices auxiliares, `libres` y `ocupadas`, que permiten clasificar las celdas observadas durante un barrido.

Mediante `cv2.line()` se marcan las celdas atravesadas por cada rayo como libres. Si existe un obstáculo, se utiliza `cv2.circle()` con un radio de dos píxeles para marcar su extremo como ocupado.

El modelo sensorial asigna las siguientes evidencias:

- **Celda libre:** probabilidad de ocupación de 0.3.
- **Celda ocupada:** probabilidad de ocupación de 0.7.
- **Celda no observada:** no se modifica su probabilidad anterior.

Antes de actualizar el mapa, se eliminan de la máscara de espacio libre las celdas marcadas como ocupadas. Así se evita aplicar evidencias contradictorias a una misma celda durante el mismo barrido.

## 6. Regla de Bayes y saturación

La función `bayes()` combina la probabilidad anterior de una celda con la nueva evidencia obtenida del láser.

Con una probabilidad inicial de 0.5, la actualización bayesiana utilizada en el programa se expresa de la siguiente manera:

$$P_{nueva} = \frac{P_{anterior}\cdot P_{sensor}}{P_{anterior}\cdot P_{sensor}+(1-P_{anterior})(1-P_{sensor})}$$

Por ejemplo, si una celda inicialmente desconocida se detecta como ocupada, su probabilidad pasa de 0.5 a 0.7. Si vuelve a recibir la misma evidencia, aumenta aproximadamente a 0.845. Por el contrario, si recibe evidencias de espacio libre, su probabilidad de ocupación disminuye.

### Saturación de probabilidades

Para evitar que las probabilidades se aproximen excesivamente a cero o a uno, se utiliza la función:

```python
np.clip(nueva_p, P_MIN, P_MAX)
```

De esta manera, todas las probabilidades permanecen entre 0.05 y 0.95. Esto reduce la inercia probabilística y permite corregir las estimaciones anteriores cuando se reciben nuevas observaciones.

### Visualización y frecuencia de actualización

El mapa se convierte a una imagen en escala de grises mediante la expresión `((1 - mapa) * 255).astype(np.uint8)` y se muestra con `WebGUI.setUserMap()`.

Las celdas con probabilidades bajas aparecen claras, las celdas con probabilidades altas aparecen oscuras y las desconocidas aparecen grises.

Para reducir la carga computacional, se comprueba cada 20 iteraciones si es necesario actualizar el mapa. Se realiza una actualización si es la primera observación o si el robot se ha desplazado más de 0.1 metros o ha girado más de 0.1 radianes desde la última actualización.

## 7. Ejecución del algoritmo

El programa funciona mediante un bucle continuo que realiza las siguientes operaciones:

1. Se ejecuta `Frequency.tick()` para regular la frecuencia del bucle.
2. Se obtiene la posición y orientación del robot y las medidas del láser.
3. Se comprueba que el láser proporciona 360 medidas.
4. Se calculan las distancias frontal, izquierda y derecha.
5. Se decide si el robot debe avanzar o girar.
6. Si debe girar y ambos lados están libres, se consulta el mapa para elegir la zona menos explorada.
7. Cada 20 iteraciones se comprueba si ha habido suficiente desplazamiento o giro para actualizar el mapa.
8. Se proyectan los rayos del láser sobre la rejilla y se clasifican las celdas observadas.
9. Se actualizan las probabilidades mediante Bayes y se aplica la saturación.
10. Se muestra el mapa actualizado.

## 8. Problemas encontrados durante el desarrollo

Durante las primeras pruebas se produjeron varios problemas relacionados tanto con la navegación como con la construcción del mapa.

![Figura 1. Mapa obtenido en las primeras pruebas](capturas/01_mapa_inicial.png)

*Figura 1. Mapa obtenido en las primeras pruebas.* En la ventana derecha se aprecia una pequeña región clara rodeada de espacio desconocido. Todavía no se distinguen las paredes ni las estanterías de la nave.

### 8.1. El robot chocaba contra los obstáculos y se quedaba bloqueado

En las primeras versiones, el robot avanzaba correctamente en línea recta, pero al llegar a una pared o estantería no se detenía a tiempo y acababa chocando contra ella.

Una posible causa era la interpretación incorrecta de los ángulos del láser. Inicialmente se utilizaban `laser.minAngle` y `laser.maxAngle` para calcular los sectores, pero el comportamiento observado indicaba que la detección frontal no funcionaba correctamente.

Como la terminal de Unibotics no cargaba, se realizó una prueba alternativa utilizando la propia ventana del mapa. Se dibujaron los rayos del láser y sus extremos para visualizar las medidas sin necesidad de imprimirlas en la consola.

![Figura 2. Prueba de diagnóstico del láser](capturas/02_diagnostico_laser.png)

*Figura 2. Prueba de diagnóstico del láser.* La representación de las medidas junto a las referencias de 0, 90, 180 y 270 grados permitió estudiar la orientación del sensor sin utilizar la terminal.

A partir de esta prueba se modificó el programa para trabajar directamente con los índices del láser, utilizando el índice 0 como referencia frontal. Con esta modificación se consiguió que el robot detectara los obstáculos y girara antes de chocar. No se pudo confirmar de forma aislada cuál era la causa exacta del fallo inicial.

También se incorporó el contador `giros_seguidos` para evitar que el robot deshiciera repetidamente un giro cuando continuaba bloqueado.

### 8.2. El robot giraba demasiado lejos de los obstáculos

Una vez corregida la detección frontal, se observó que el robot cambiaba de dirección cuando todavía se encontraba bastante lejos de las paredes y estanterías.

La distancia de seguridad se había establecido inicialmente en 1.2 metros para evitar las colisiones. Sin embargo, este valor limitaba la exploración de los pasillos y hacía que el robot girara demasiado pronto.

Para solucionarlo, se redujo la distancia de seguridad a 0.6 metros. Con este cambio se consiguió que el robot se acercara más a los obstáculos y aprovechara mejor el espacio disponible.

![Figura 3. Exploración durante las pruebas intermedias](capturas/03_exploracion_inicial.png)

*Figura 3. Exploración durante las pruebas intermedias.* Ya se distinguen varias estanterías y parte del contorno de la nave, aunque quedan zonas sin explorar. La captura muestra el progreso del mapeado, pero no permite medir por sí sola la distancia de giro.

### 8.3. Las trayectorias no eran completamente rectas respecto a las paredes

En las primeras pruebas con giros de 90 grados se observó que algunos desplazamientos eran diagonales respecto a las paredes de la nave.

El ángulo objetivo se calculaba a partir de la orientación real del robot en cada giro y se permitía un error de 0.08 radianes, aproximadamente 4.58 grados. Por tanto, los pequeños errores podían acumularse con cada cambio de dirección.

![Figura 4. Trayectoria durante las pruebas de navegación](capturas/04_trayectoria.png)

*Figura 4. Trayectoria durante las pruebas de navegación.* En el mapa de referencia de la izquierda se observan tramos de la trayectoria que no mantienen una alineación perfecta con las paredes. El mapa generado todavía presenta regiones sin definir.

Para reducir este problema, se modificó el cálculo del ángulo objetivo para utilizar el objetivo anterior en lugar de la orientación real. Además, se redujo la tolerancia a 0.02 radianes, aproximadamente 1.15 grados, y se sustituyó la velocidad angular constante por una velocidad proporcional al error.

En las pruebas posteriores se observaron trayectorias más rectas y giros más próximos a los 90 grados. No obstante, el programa no corrige continuamente la orientación durante el avance, por lo que pueden seguir apareciendo pequeñas desviaciones.

### 8.4. Construcción inicial del mapa y coste computacional

En las primeras versiones, el mapa presentaba principalmente una mancha blanca alrededor del robot y no se distinguían correctamente las paredes. Esto coincidía con los problemas de navegación que impedían explorar el entorno.

Además, inicialmente se recorrían los píxeles de cada rayo mediante bucles de Python. Para simplificar este procesamiento y reducir su coste, se sustituyó por `cv2.line()` y `cv2.circle()`. También se redujo la frecuencia de actualización del mapa y se añadió una comprobación del desplazamiento y del giro del robot.

Con el conjunto de modificaciones se consiguió obtener un mapa en el que se reconocen las paredes y las estanterías. No se realizaron mediciones de tiempo de ejecución para cuantificar la mejora de rendimiento.

## 9. Resultados

Durante las pruebas realizadas en Unibotics se consiguió que el robot recorriera distintas zonas de la nave de forma autónoma y construyera simultáneamente su mapa de ocupación.

En la última captura obtenida se reconoce la forma de L de la nave industrial, gran parte de las paredes exteriores y las seis estanterías del entorno. También se aprecia una mejora en la trayectoria del robot respecto a las primeras pruebas.

![Figura 5. Resultado final del mapeado probabilístico](capturas/05_mapa_final.png)

*Figura 5. Resultado final del mapeado probabilístico.* Se aprecia una representación mucho más completa de la nave en forma de L, con las estanterías y gran parte de los límites exteriores. Todavía quedan pequeñas zonas desconocidas.

Sin embargo, todavía aparecen algunas zonas grises entre las estanterías y pequeñas irregularidades en los contornos de las paredes. Las zonas grises representan espacios desconocidos o con evidencias poco concluyentes, mientras que las irregularidades pueden estar relacionadas con la discretización de la rejilla, el modelo sensorial o los errores de localización.

El resultado permite comprobar visualmente que la construcción del mapa probabilístico funciona, aunque no se ha calculado un porcentaje de cobertura ni se ha demostrado que se explore la totalidad de la nave.

### Pruebas con odometrías ruidosas

El enunciado propone repetir el experimento utilizando `HAL.getOdom2()` y `HAL.getOdom3()`, que presentan un mayor nivel de ruido en la localización.

Estas pruebas quedan pendientes. Para realizarlas se debe reiniciar el mapa en cada experimento y seleccionar la fuente de odometría correspondiente, si está disponible en la versión del simulador utilizada.

Se espera que, al aumentar el ruido, las paredes y los obstáculos aparezcan menos definidos, ya que las medidas del láser se proyectarán desde posiciones y orientaciones menos precisas. Como la odometría también interviene en la navegación, el ruido podría afectar a los giros y a la trayectoria del robot.

Estos efectos son resultados esperados y no observaciones experimentales confirmadas.

## 10. Conclusión

En esta práctica se ha desarrollado un algoritmo de exploración autónoma y mapeado probabilístico para un robot móvil equipado con un sensor láser y un sistema de autolocalización.

El robot utiliza una estrategia de navegación sencilla basada en desplazamientos rectos y giros de 90 grados. Además, consulta el mapa para favorecer las zonas menos exploradas cuando debe elegir entre dos direcciones libres.

La construcción del mapa se realiza mediante un modelo probabilístico sensorial basado en la geometría axial del láser. Las evidencias se combinan utilizando la regla de Bayes y se aplica un mecanismo de saturación para evitar una inercia probabilística excesiva.

Durante el desarrollo fue necesario corregir varios problemas relacionados con la detección de obstáculos, la distancia de seguridad y la precisión de los giros. Tras estos cambios, se consiguió una representación reconocible de la nave industrial.

Como posibles mejoras, sería interesante incorporar una corrección de la orientación durante el avance y una estrategia de exploración que permita abandonar recorridos repetitivos y alcanzar las zonas que todavía permanecen desconocidas. También sería conveniente completar las pruebas con las odometrías ruidosas para analizar experimentalmente la influencia de la localización sobre la calidad del mapa.

En general, el algoritmo permite construir un mapa de ocupación probabilístico utilizando una solución sencilla, sin necesidad de incorporar algoritmos complejos de planificación de trayectorias.
