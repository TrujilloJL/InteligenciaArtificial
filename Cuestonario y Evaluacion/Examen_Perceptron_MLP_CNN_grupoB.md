# EXAMEN TEÓRICO — PERCEPTRÓN, MLP Y CNN (GRUPO B)

**Docente:** Eduardo Alcaraz

## 1. Datos del alumno

* **Nombre:** José Luis Trujillo Huape

* **Grupo:** B

* **Fecha:** 04/12/2026

## 2. Pregunta 1 — Por qué no basta “una sola neurona”

1. **Funcionamiento:**
   Toma varias entradas numéricas, les asigna una importancia (peso) a cada una, suma todo junto con un sesgo y, si el resultado rebasa cierto umbral, se activa (dice "sí" o 1); si no, dice "no" (0).

2. **Noción de *frontera lineal* sin fórmulas:** 

   Es literalmente una línea recta que divide el espacio en dos mitades exactas: todo lo que cae de un lado pertenece a una clase y todo lo que cae del otro lado pertenece a la otra.

3. **Ejemplo:** 

   Si quiero clasificar correos como urgentes solo cuando vienen de mi jefe **o** cuando son de un cliente, pero **no** cuando ambos están en el mismo correo, no puedo trazar una sola línea recta que separe los casos urgentes de los normales.

## 3. Pregunta 2 — CNN: de píxeles a mapas

1. **Problema de *estructura espacial* que ignora un MLP al aplanar la foto:**
   Al convertir la imagen en una sola fila larga de números, se pierde la noción de vecindad; el modelo ya no sabe qué píxeles estaban arriba, abajo o al lado de otros para formar bordes o figuras.

2. **Significado de que un mismo filtro se aplique en toda la imagen:** 

   Que la red usa los mismos pesos deslizándose por toda la foto. Esto significa que si aprende a detectar una oreja o un borde en una esquina, también lo podrá reconocer si aparece en el centro o en otro lado.

3. **Dos usos donde la CNN encaja bien (además de clasificación):**

   * Detección de objetos en tiempo real (por ejemplo, ubicar peatones y señales en autos autónomos).

   * Segmentación de imágenes médicas (marcar píxel por píxel dónde hay un tumor en una radiografía o resonancia).

## 4. Pregunta 3 — Softmax, clases y decisiones

1. **Diferencia entre problema *binario* y *multiclase* en la salida:**
   En un problema binario basta con **1 neurona** de salida que da la probabilidad de pertenecer a la clase positiva. En uno multiclase necesito **una neurona por cada clase** para repartir la probabilidad entre todas.

2. **Lectura de las probabilidades que produce un softmax:**
   Nos da la confianza relativa del modelo para cada categoría en valores entre $0$ y $1$, donde la suma de todas las salidas siempre da $1$ ($100\%$). La clase con el valor más alto es la predicción elegida.

3. **Arquitectura de *salida* para tres carpetas de imágenes y por qué:**
   Usaría una capa `Dense(3)` con función de activación **Softmax**, porque son tres categorías mutuamente excluyentes y necesito que la red me entregue una distribución de probabilidad limpia para saber a cuál de las tres carpetas pertenece cada foto.

## 5. Pregunta 4 — MLP: profundidad con sentido

1. **Qué se gana al apilar capas densas con activaciones no lineales:**
   Permite que la red deje de hacer solo cortes rectos y pueda doblar el espacio para aprender fronteras curvas, complejas y combinaciones de características que una sola capa jamás podría separar.

2. **Riesgo si la red es *demasiado* grande para los datos:**
   Cae en sobreajuste (*overfitting*): tiene tanta capacidad que termina memorizando el ruido y los ejemplos exactos de entrenamiento en lugar de aprender patrones generales, fallando con datos nuevos.

3. **Relación entre “capa oculta” y aprender representaciones intermedias:**
   Es como armar un rompecabezas por etapas: las primeras capas ocultas juntan datos crudos para formar conceptos básicos, y las siguientes capas combinan esos conceptos para entender ideas más abstractas antes de dar la respuesta final.

## 6. Pregunta 5 — Entrenamiento sin magia

1. **Qué es una *época* a nivel intuitivo:**
   Es una vuelta completa en la que la red ya vio, evaluó y ajustó sus pesos con absolutamente todos los ejemplos de nuestro conjunto de entrenamiento una vez.

2. **Hacia qué “objetivo” se mueven los pesos al minimizar el error:** 

   Se mueven en dirección contraria a donde crece el error, buscando el punto más bajo de la función de pérdida donde las predicciones se parezcan más a las etiquetas reales.

3. **Síntomas conceptuales de un *learning rate* absurdo:**

   * El modelo da pasos gigantes, rebota de un lado a otro sin estabilizarse y el error oscila o se dispara hacia infinito (diverge).

   * Avanza a paso de tortuga, tarda una eternidad en entrenar y corre el riesgo de quedarse atascado en una solución mediocre sin mejorar.

## 7. Pregunta 6 — Bloques de una CNN

1. **Kernel / filtro convolucional:** 

   Es una pequeña lupa o plantilla que recorre toda la imagen buscando un patrón visual específico.

2. **Función de activación después de conv:**
   Introduce no linealidad filtrando las señales negativas o irrelevantes y dejando pasar solo las zonas donde el filtro realmente encontró algo interesante.

3. **Max pooling:**
   Resume y encoge el mapa de características quedándose solo con el valor más fuerte de cada pequeña región, lo que ahorra cómputo y hace que la red tolere pequeños desplazamientos del objeto.

4. **Capa densa + softmax al final de un clasificador:**
   Toma todas las características visuales que ya extrajeron las convoluciones, las combina globalmente y traduce esa evidencia en probabilidades finales para decidir qué clase es.

## 8. Pregunta 7 — XOR y la historia del aprendizaje

1. **Por qué XOR se volvió un “contraejemplo” famoso:**
   Porque demostró matemáticamente que un perceptrón simple es incapaz de resolver problemas que no sean linealmente separables, lo que frenó temporalmente el interés en las redes neuronales hasta que llegaron las arquitecturas multicapa.

2. **Elemento de un MLP que permite patrones que no son una sola línea:**
   La combinación de **capas ocultas** junto con **funciones de activación no lineales** (como ReLU o sigmoide); sin activaciones no lineales, apilar capas equivaldría a tener una sola línea.

3. **Problema del mundo real donde seguiría usando un perceptrón o modelo lineal:**
   Para predecir el precio aproximado de una casa en función de sus metros cuadrados, o filtrar correos spam simples basados en palabras clave, donde la relación es directa, hay pocos datos o necesito explicar fácilmente por qué el modelo tomó esa decisión.

## 9. Pregunta 8 — De lo simple a lo abstracto en visión

1. **Capas tempranas vs capas profundas en una CNN:** 

   Las capas tempranas detectan detalles muy básicos y locales, mientras que las capas profundas combinan eso para reconocer partes complejas y conceptos completos.

2. **Intuición para *transfer learning*:**
   Como las primeras capas aprenden a ver cosas universales (bordes y texturas que sirven para cualquier foto), puedo tomar una red ya entrenada por alguien más, congelar esas primeras capas y reentrenar solo las últimas para mi problema específico con pocos datos.

3. **Cuándo sospechar que la CNN es “profunda de más” para el dataset del curso:**
   Cuando veo que la precisión en entrenamiento llega casi al $100\%$ muy rápido, pero la precisión en validación se estanca o empieza a empeorar, además de que el entrenamiento se vuelve lentísimo para el tamaño pequeño de nuestras imágenes.

## 10. Pregunta 9 — Análisis: matching problema → modelo

1. **Predecir “compra / no compra” con edad, ingreso y visitas a la web (columnas numéricas):**

   * **Modelo:** **MLP** (o Perceptrón/lineal si la relación es muy directa).

   * **Justificación:** Son datos tabulares con pocas columnas numéricas donde importa capturar interacciones no lineales entre variables (como ingreso y frecuencia de visitas) sin estructura espacial de imagen.

2. **Detectar si hay un gato en una foto:**

   * **Modelo:** **CNN**.

   * **Justificación:** Es un problema de visión donde necesito aprovechar la cercanía espacial entre píxeles e identificar rasgos visuales del gato sin importar en qué parte de la foto aparezca.

3. **Aproximar una frontera “curva” o a trozos en datos 2D tabulares:**

   * **Modelo:** **MLP**.

   * **Justificación:** Un perceptrón simple solo traza una línea recta, mientras que un MLP con capas ocultas y activaciones no lineales puede doblar la frontera para adaptarse a formas curvas o regiones cerradas.

4. **¿CNN es la herramienta natural para predecir la siguiente palabra de un párrafo?:**

   * **Respuesta:** No es la herramienta natural porque el texto es una secuencia ordenada donde importa mucho el contexto previo y la memoria a largo plazo, no una cuadrícula espacial 2D; para esto son mucho más adecuadas las familias **RNN** (redes recurrentes) o los **Transformers**.

## 11. Pregunta 10 — Análisis: auditoría de un equipo

1. **Diagnósticos conceptuales *antes* de tocar hiperparámetros al azar:**
   Revisaría si hubo fuga de datos (*data leakage*), si el conjunto de prueba realmente se separó antes de hacer cualquier limpieza o normalización, si las clases están desbalanceadas y si los datos nuevos tienen una distribución distinta a los de entrenamiento.

2. **Dos evidencias que pediría mostrar en la defensa:**

   * Las gráficas de curvas de aprendizaje (*loss* y métrica) comparando entrenamiento vs. validación a lo largo de las épocas para detectar *overfitting*.

   * Una matriz de confusión junto con ejemplos concretos de los casos en los que el modelo se equivocó con datos nuevos.