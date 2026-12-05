# Reporte EDA — Operación Dino Crash

**Analista:** José Luis Trujillo H.

## 1. Problema y dataset (Misión 1)

### P1 — ¿Morirá en el siguiente frame?

* **Variable objetivo (**$Y$**):** `died_next_frame` (Binaria: `0` = sobrevive al siguiente frame, `1` = colisiona/muere en el siguiente frame). Se construye desplazando la columna `died` un paso hacia atrás ($t+1 \rightarrow t$) agrupando por `session_id`.

* **Variables de entrada (**$X$**):**

  1. `dist_obstacle` (numérica): Distancia horizontal en píxeles hacia el obstáculo más cercano; determina la proximidad del impacto.

  2. `speed` (numérica): Velocidad actual de desplazamiento del escenario; define cuántos píxeles avanza el dino por cada frame de 16 ms.

  3. `obstacle_type` (categórica): Clase de obstáculo (`none`, `cactus_small`, `cactus_large`, `bird`), ya que cada uno tiene dimensiones y alturas distintas.

  4. `dino_y` (numérica): Coordenada vertical del dinosaurio respecto al suelo; indica si está en el aire, ascendiendo, cayendo o en tierra.

  5. `ducking` (binaria 0/1): Indica si el jugador mantiene presionada la tecla de agacharse, lo cual reduce la caja de colisión (*hitbox*) vertical para esquivar aves medias.

  6. `jump` (binaria 0/1): Estado de salto activo; si ya está en el aire no puede iniciar un nuevo salto hasta tocar el suelo.

* **Granularidad:** Un registro por frame de juego (aproximadamente cada $16.6\text{ ms}$ a $60\text{ FPS}$).

* **Tamaño mínimo razonable:** Mínimo $200$ a $500$ partidas completas (alrededor de $50{,}000$ a $120{,}000$ frames). Dado que en cada partida solo existe **un único frame** de muerte, se requiere un volumen alto de sesiones para acumular suficientes ejemplos de la clase positiva ($Y=1$) y permitir que el modelo aprenda las distintas combinaciones de velocidad y obstáculos.

* **Riesgo si el dataset está mal definido:** Usar la columna original `died` sin desplazamiento temporal como $Y$. Esto provoca un error de diseño grave: el modelo aprendería a detectar cuándo la colisión *ya ocurrió* en el frame actual en lugar de predecirla un instante antes, volviéndolo inútil para tomar acciones preventivas.

### P2 — ¿Cuántos puntos alcanzará esta partida al morir?

* **Variable objetivo (**$Y$**):** `final_score` (Numérica entera continua $\ge 0$; problema de regresión).

* **Variables de entrada (**$X$**):**

  1. `avg_reaction_time_ms` (numérica): Tiempo promedio que tarda el jugador en presionar salto/agacharse desde que un obstáculo entra en rango crítico en los primeros 15 segundos.

  2. `early_jump_precision_px` (numérica): Distancia promedio al obstáculo al momento de iniciar el salto durante el tramo inicial de la partida (mide si salta demasiado pronto o muy justo).

  3. `jumps_per_10s` (numérica): Frecuencia de saltos en los primeros 10 segundos; detecta jugadores nerviosos que saltan sin obstáculos presentes.

  4. `duck_usage_ratio` (numérica): Proporción de veces que el jugador usa la mecánica de agacharse frente a aves en lugar de intentar saltarlas.

  5. `player_session_count` (numérica entera): Número de partidas jugadas previamente en la misma sesión (captura curva de calentamiento o fatiga).

* **Granularidad:** Resumen agregado a nivel de partida completa (una fila = un `session_id` con métricas extraídas de una ventana inicial fija, p. ej., los primeros 10 segundos).

* **Tamaño mínimo razonable:** Al menos $800$ a $1{,}500$ partidas completas de distintos jugadores. Al tratarse de un fenómeno con alta varianza humana y generación aleatoria de obstáculos, una muestra pequeña provocaría que el modelo memorice el puntaje de unos pocos usuarios sin generalizar.

* **Riesgo si el dataset está mal definido:** Incluir variables acumulativas totales de toda la partida como `total_frames_survived` o `max_speed_reached`. Esto genera *data leakage* (fuga de información) determinista, ya que en Dino Run el puntaje es directamente proporcional al tiempo sobrevivido y a la velocidad alcanzada; el modelo parecería perfecto pero no podría predecir nada al inicio o mitad de una partida.

### P3 — ¿Qué tipo de obstáculo viene próximo?

* **Variable objetivo (**$Y$**):** `next_obstacle_type` (Categórica multiclase con 3 o 4 categorías: `cactus_small`, `cactus_large`, `bird` y opcionalmente `none` si hay pausas largas).

* **Variables de entrada (**$X$**):**

  1. `current_score` (numérica): En la lógica del juego de Chrome, los pterodáctilos (`bird`) están bloqueados hasta alcanzar un umbral mínimo de puntuación ($\approx 400$ puntos).

  2. `current_speed` (numérica): La velocidad del entorno modifica la frecuencia de aparición y el espaciado mínimo entre obstáculos.

  3. `prev_obstacle_type` (categórica): Tipo del obstáculo inmediato anterior (el generador del juego suele limitar repeticiones idénticas consecutivas).

  4. `dist_since_last_obstacle` (numérica): Distancia recorrida en píxeles desde que desapareció el último obstáculo.

  5. `consecutive_ground_obstacles` (numérica entera): Contador de cactus seguidos sin aparición de aves.

* **Granularidad:** Por **evento de aparición** (una fila cada vez que se genera un nuevo obstáculo en pantalla), no por cada frame de 16 ms.

* **Tamaño mínimo razonable:** Entre $3{,}000$ y $5{,}000$ eventos de aparición de obstáculos (equivalente a unas $200$–$300$ partidas que superen los 400 puntos). Es necesario garantizar al menos $300$–$500$ ejemplos de la clase menos frecuente (`bird`, $\approx 11\%$).

* **Riesgo si el dataset está mal definido:** Mantener granularidad de frame ($16\text{ ms}$) en lugar de evento. Como un mismo obstáculo permanece en pantalla durante $30$ a $60$ frames seguidos, el dataset repetiría decenas de veces exactamente la misma predicción con valores casi idénticos, inflando artificialmente el tamaño de muestra y violando la independencia entre filas.

## 2. Diccionario y muestra (Misión 2)

### Patrón observado en la fila donde `died=1` (Frame 82)

Al analizar la secuencia de la Sesión 7 (frames 80, 81 y 82):

* **Frame 80:** Aparece un `cactus_small` a `dist_obstacle = 55 px` con `speed = 6.8` y el jugador activa el salto (`jump = 1`).

* **Frame 81:** El obstáculo se acerca a `38 px` (`55 - 38 = 17 px` recorridos en 16 ms) y el dino sigue saltando (`jump = 1`).

* **Frame 82:** La distancia cae a `12 px`, `jump` cambia a `0` y ocurre la muerte (`died = 1`).

* **Diagnóstico:** El dinosaurio completó su parábola de salto y tocó el suelo demasiado pronto (o saltó con anticipación excesiva) cuando el cactus aún ocupaba su posición horizontal, provocando la colisión en tierra. Además, se observa que en la fila 9 de la muestra (`frame 280`), una muerte con `cactus_large` ocurre a `dist_obstacle = 22 px` debido a que la *hitbox* de un cactus grande es más ancha que la de uno pequeño (`12 px`).

### ¿Es `score` una buena variable para predecir muerte en el siguiente frame?

**No.** `score` es un contador monotónico acumulativo que mide cuánto tiempo lleva viva la partida, pero no tiene relación causal con la física de una colisión instantánea. Un jugador puede chocar con un cactus con `score = 16` o con `score = 120`. Si se incluye `score` como predictor en P1, el modelo puede aprender correlaciones espurias (por ejemplo, asociar puntajes altos con muerte solo porque todas las partidas terminan en su puntaje máximo).

### Columnas críticas que faltan para P1

1. **`dino_y` (numérica):** Altura vertical del dinosaurio. Es indispensable para saber si el dino está lo suficientemente alto para librar el obstáculo o si va cayendo directo sobre él.

2. **`ducking` (binaria 0/1):** Indica si el dino está agachado. Sin esta columna es imposible saber si el jugador esquivará un `bird` que vuela a altura media.

3. **`obstacle_y` o `obstacle_altitude` (numérica/categórica):** En el juego existen aves bajas (hay que saltar), aves medias (se esquivan agachándose) y aves altas (no golpean si se corre normal). Saber solo `obstacle_type = bird` es insuficiente.

4. **`obstacle_width` y `obstacle_height` (numéricas):** La distancia `dist_obstacle` mide el borde frontal, pero el ancho del obstáculo determina cuándo termina el peligro (como se vio entre `12 px` en `cactus_small` y `22 px` en `cactus_large`).

### ¿La columna `died` tal como está definida sirve para P1?

**No sirve directamente.** Tal como está en el CSV (`1` únicamente en el frame terminal donde ya ocurrió el choque), `died` es una etiqueta descriptiva *post-mortem* (del estado presente). Para resolver **P1 ("¿Morirá en el siguiente frame?")**, es obligatorio crear una nueva columna objetivo desplazando los valores un frame hacia atrás dentro de cada partida (`session_id`):

$$
\text{died\_next\_frame}_t = \text{died}_{t+1}
$$


De esta manera, en el frame 81 (donde `dist_obstacle = 38`), la etiqueta será `1`, enseñando al modelo a anticipar el choque un frame antes.

## 3. Checklist EDA (Misión 3)

### Respuestas a 3 preguntas seleccionadas del Checklist

1. **Pregunta 3 — ¿La clase objetivo está balanceada? (P1):**

   * *Hipótesis en el dataset completo:* Si una partida promedio dura entre $240$ y $300$ frames ($\approx 4\text{ a }5$ segundos) y solo tiene $1$ frame de muerte, la clase positiva (`died_next_frame = 1`) representará menos del $0.5\%$ de las observaciones (ratio aproximado de $1:240$).

   * *Acción:* Descartar `accuracy` como métrica principal y aplicar ponderación de clases (`class_weight="balanced"`) o ajuste de umbral de probabilidad.

2. **Pregunta 5 — ¿Variables correlacionadas? (`score` vs `time_ms`):**

   * *Hipótesis en el dataset completo:* Existe una multicolinealidad casi perfecta ($r > 0.98$) entre `frame`, `time_ms` y `score`, ya que el puntaje aumenta de forma determinista con el paso del tiempo y la velocidad.

   * *Acción:* Eliminar al menos dos de ellas antes de entrenar modelos lineales (como Regresión Logística) para evitar inestabilidad en los pesos y redundancia innecesaria.

3. **Pregunta 6 — ¿Distribución de `speed`? (¿Sube siempre o tiene tope?):**

   * *Hipótesis en el dataset completo:* La velocidad inicia en $6.0$ y crece progresivamente conforme avanza la partida hasta alcanzar una velocidad máxima fija (tope del motor del juego en $13.0$), generando una distribución asimétrica sesgada hacia valores bajos/medios (porque la mayoría de las partidas mueren temprano).

   * *Acción:* No asumir crecimiento lineal infinito; aplicar escalado (`StandardScaler` o `MinMaxScaler`) si se usan modelos sensibles a magnitud como Regresión Logística o k-NN.

### Pregunta 8 (Datos i.i.d.): ¿Por qué mezclar frames de la misma partida en train y test es un error?

Los frames consecutivos de una misma sesión (`session_id`) **no son independientes ni idénticamente distribuidos (i.i.d.)**; están fuertemente autocorrelacionados temporalmente (en el frame $t$, `speed`, `obstacle_type` y `dist_obstacle` son casi idénticos al frame $t+1$, variando solo unos pocos píxeles).

Si se hace un `train_test_split` aleatorio por filas sueltas, el frame $80$ de la sesión 7 puede quedar en entrenamiento y el frame $81$ de la misma sesión en prueba. El modelo memorizará el estado exacto de esa partida en particular, produciendo métricas de validación artificialmente altas que se desplomarán al evaluar partidas completamente nuevas. **La partición debe hacerse agrupando por `session_id` (`GroupShuffleSplit`).**

### Ejemplo concreto de Data Leakage en P1 usando `score` o `time_ms`

Supongamos que incluimos `time_ms` (o `score`) en el entrenamiento de P1 y nuestro dataset contiene partidas de jugadores con habilidad similar que suelen morir alrededor de los `1300 ms` (`score = 16`). El modelo aprenderá la regla espuria: *"si `time_ms > 1290`, predecir muerte (`1`)"*.

Esto constituye fuga de información temporal/estructural porque el modelo usa la duración esperada de la sesión para adivinar el final, ignorando si realmente hay un obstáculo enfrente. Si en producción juega un usuario experto que llega a `5000 ms`, el modelo predecirá "muerte inminente" en todos los frames a partir del segundo 1.3 aunque no haya ningún cactus en pantalla.

## 4. Interpretación de resúmenes (Misión 4)

### Cuantificación del desbalance en P1

Con un total de $N = 12{,}000$ frames y exactamente $50$ eventos de muerte (`died = 1`, uno por cada una de las $50$ partidas):

$$
\text{Proporción clase positiva } (Y=1) = \frac{50}{12{,}000} \approx 0.00417 \quad (\mathbf{0.42\%})
$$

$$
\text{Proporción clase negativa } (Y=0) = \frac{11{,}950}{12{,}000} \approx 0.99583 \quad (\mathbf{99.58\%})
$$


Existe un **desbalance extremo** con una razón aproximada de **1 ejemplo positivo por cada 239 negativos** ($1:239$).

### Implicaciones para las métricas de evaluación

* **Inutilidad del `Accuracy`:** Un modelo trivial o "tonto" que siempre prediga `0` ("no muere") obtendrá un $99.58\%$ **de accuracy** sin haber detectado jamás una sola colisión.

* **Métricas adecuadas:** Se debe evaluar mediante **Precision, Recall y F1-Score** sobre la clase positiva ($Y=1$), además del área bajo la curva Precision-Recall (**PR-AUC**). En este dominio, el **Recall** es especialmente crítico: un Falso Negativo (no predecir una muerte real) implica perder la partida, mientras que un Falso Positivo (alertar peligro un frame antes de lo debido) tiene un costo mucho menor.

### Utilidad de `dist_obstacle` como predictor

**Sí, es altamente útil y discriminativa.** Mientras que en el conjunto general la mediana de `dist_obstacle` es de $88\text{ px}$ (y la media $95\text{ px}$), el análisis del analista previo indica que **las muertes se concentran cuando `dist_obstacle < 20 px`** (llegando a un mínimo de $5\text{ px}$).

Esto demuestra que existe una separación clara en el espacio de características: cuando `dist_obstacle > 30 px` la probabilidad de muerte en el siguiente frame es prácticamente nula, mientras que por debajo de $20\text{ px}$ (combinado con `jump = 0` y `dino_y` bajo) la probabilidad de colisión se dispara.

### Distribución de `score` y estrategia de modelado (P2)

La variable `score` presenta una **media (**$28$**) significativamente mayor que su mediana (**$18$**)**, con un mínimo de $0$ y un máximo de $120$. Esto confirma una **asimetría positiva marcada (cola larga hacia la derecha)**: la gran mayoría de las partidas terminan rápido con puntajes bajos, mientras que unas pocas partidas largas alcanzan puntajes muy altos.

* **Implicación para P2:** Una regresión lineal simple sobre el `score` crudo sufrirá distorsión en sus coeficientes y errores cuadráticos (MSE) dominados por los pocos valores extremos de $100$–$120$ puntos (violando el supuesto de normalidad de residuos). Antes de entrenar, conviene aplicar una **transformación logarítmica** como $Y' = \log(1 + \text{score})$ o utilizar modelos basados en árboles (como **Árbol Regresor** o **Random Forest Regressor**) que son robustos ante asimetrías y valores extremos.

## 5. Elección de modelo (Misiones 5–6)

### Tabla de decisión por escenario (Misión 5)

| Escenario | Tras tu EDA, ¿qué fila de la guía aplica? | Modelo que propondrías | 2 condiciones del dataset que deben cumplirse | 
| ----- | ----- | ----- | ----- | 
| **P1** *(Muerte en* $t+1$*)* | **Y binaria muy desbalanceada** *(y secuencia de frames por sesión)* | **Random Forest Classifier** (con `class_weight="balanced"` y ajuste de umbral) o **Regresión Logística** ponderada tras ingeniería de variables temporales. | 1\. La variable objetivo debe estar desplazada por sesión (`died_next_frame`) sin fugas de `score`/`time_ms`.  2\. La partición `train/test` debe realizarse estrictamente por `session_id` (no por filas aleatorias). | 
| **P2** *(Score final)* | **Y numérica (score final)** | **Árbol de Decisión Regresor** (con `max_depth` acotado) o **Regresión Lineal** sobre $\log(1 + \text{final\_score})$. | 1\. Granularidad agregada a una fila por partida completa, usando solo variables observables en los primeros segundos (sin leakage).  2\. Suficientes partidas completas ($N \ge 500$) y ausencia de valores atípicos corruptos en el puntaje. | 
| **P3** *(Próximo obstáculo)* | **Y categórica multiclase (tipo obstáculo)** | **Árbol de Decisión Clasificador** o **Regresión Logística Multinomial** (con One-Hot Encoding para el obstáculo previo). | 1\. Granularidad a nivel de **evento de aparición** (eliminando frames redundantes donde `obstacle_type == none`).  2\. Suficiente representación de la clase minoritaria (`bird`, $\approx 11\%$) asegurando partidas que superen el umbral de aparición. | 

### Contraejemplos y análisis crítico (Misión 6)

#### 1. Escenario donde un árbol profundo parecería buena idea pero el EDA lo desaconseja

En **P1**, un analista sin EDA podría entrenar un `DecisionTreeClassifier` sin límite de profundidad (`max_depth=None`) argumentando que las reglas de colisión del juego son deterministas. Sin embargo, el EDA muestra que solo hay $50$ **ejemplos positivos (`died=1`) entre** $12{,}000$ **frames (**$0.42\%$**)** y que existen variables continuas como `speed` y `dist_obstacle`. Un árbol profundo memorizará las combinaciones exactas de píxeles y velocidades de esas $50$ muertes (overfitting severo), logrando $100\%$ en entrenamiento pero fallando al generalizar cuando en prueba aparezca una muerte con `speed = 7.3` y `dist_obstacle = 14` que no estaba exactamente en el entrenamiento.

#### 2. Escenario donde una red neuronal tendría sentido y qué debería verse en el EDA

Una **red neuronal** (como un MLP denso o una red recurrente LSTM/GRU) tendría sentido en **P1** si el objetivo evoluciona a predecir la muerte o la acción óptima del jugador a partir de **secuencias crudas de los últimos 15–20 frames** (incluyendo coordenadas continuas $x, y$, velocidades y estados) o directamente desde los píxeles de pantalla.

Para justificarla en el EDA deberíamos observar:

1. Un volumen masivo de datos (cientos de miles de frames provenientes de miles de sesiones distintas).

2. Fronteras de decisión altamente no lineales entre múltiples variables continuas simultáneas (parábola de gravedad, velocidad variable y altura de obstáculos).

3. Dependencia temporal fuerte donde el historial inmediato de movimiento importa más que un solo frame aislado.

#### 3. Reglas fijas vs. Modelo aprendido en P1

* **Regla fija:** `SI dist_obstacle < 20 Y jump == 0 Y ducking == 0 ENTONCES muerte = 1`.

  * *Ventajas:* $100\%$ interpretable, latencia casi nula ($O(1)$), no requiere datos históricos para funcionar y nunca sufre sobreajuste.

  * *Límites:* Es rígida y no se adapta a cambios de velocidad (`speed = 13.0` requiere mayor margen de distancia que `speed = 6.0`), ignora el ancho distinto entre `cactus_small` y `cactus_large`, y falla ante aves altas (`bird`) donde `jump == 0` no provoca muerte.

* **Modelo aprendido (ej. Random Forest / Regresión Logística):**

  * *Ventajas:* Aprende automáticamente fronteras dinámicas combinando `dist_obstacle`, `speed`, `obstacle_type` y `dino_y`, ajustando el margen de peligro según qué tan rápido va el juego.

  * *Límites:* Requiere un dataset limpio, balanceado/ponderado y sin *data leakage*; además, si se entrena con pocos ejemplos positivos ($< 50$ muertes), puede ser menos confiable que una buena heurística física.

## Síntesis

1. Pediría primero un dataset tabular con granularidad de frame ($16\text{ ms}$) que incluya `session_id`, `frame`, `speed`, `obstacle_type`, `dist_obstacle`, `jump`, `dino_y`, `ducking` y `died` a lo largo de al menos $300$ partidas.

2. En el preprocesamiento y EDA verificaría el desbalance extremo de muertes ($0.42\%$), construiría `died_next_frame` desplazando `died` por sesión y eliminaría `score` y `time_ms` para evitar *data leakage*.

3. Aplicaría una división `train/test` agrupada estrictamente por `session_id` para respetar la dependencia temporal entre frames consecutivos.

4. **Solo después del EDA**, elegiría un **Random Forest con `class_weight="balanced"`** (o Regresión Logística ponderada) evaluado con **F1-Score y Recall** en lugar de `accuracy`.

5. Para P2 y P3 cambiaría la granularidad (por partida y por evento, respectivamente) antes de ajustar modelos de regresión o clasificación multiclase.