# Resultados de Evaluación RAG: El Cargamento Fantasma

**Documento evaluado:** `Juego_4_Cargamento_Fantasma.pdf`  
**Entorno de pruebas:** AnythingLLM Desktop + Ollama (`nomic-embed-text` como embedder, LanceDB como base vectorial)

**Modelos evaluados:**
- `qwen3.5:4b` (Local vía Ollama — con razonamiento interno activo)
- `gemma4:e4b` (Local vía Ollama)
- `phi4-mini:latest` (Local vía Ollama)
- **Gemini** (IA comercial de referencia — ventana de contexto completa)

---

## Pregunta 1: Recuenten los kits recibidos, entregados y retenidos sin duplicar ID. Cita las tarjetas que respaldan los números.

### `qwen3.5:4b`
```markdown
Según los datos del expediente, sin duplicar IDs:

- Kits Recibidos (Inicialmente): 120
  - D01 indica que la colecta reunió 120 kits completos.
  - Se compone de Lote A (40) [D02], Lote B (35) [D03] y Lote C (45) [D04].
- Kits Entregados al Refugio: 102
  - D05 confirma que el Refugio Norte firmó la recepción de 102 kits.
  - D23 detalla que el lote C entregado fue solo hasta C-027 (27 IDs) sumándose a los lotes A y B completos (40 + 35 = 102).
- Kits Retenidos: 18
  - D13 identifica los 18 identificadores específicos retenidos (C-028 a C-045) por embalaje húmedo.
  - D14 autoriza la retención de esos 18 kits mediante Q-18.
  - D26 y D25 confirman el inventario físico que registra 18 kits en retención (estante 4).

Conciliación Final: 102 (Refugio) + 18 (Retenido) = 120 (Recibido), sin IDs duplicados.
```
El modelo recuperó todas las tarjetas clave del inventario (`D01`–`D05`, `D13`, `D14`, `D23`, `D25`, `D26`) y realizó correctamente la conciliación matemática sin duplicar folios.

### `gemma4:e4b`
```markdown
Kits recibidos: 120
- Tarjetas de respaldo: D02 (Lote A: 40 kits), D03 (Lote B: 35 kits) y D04 (Lote C: 45 kits).

Kits entregados (al refugio): 102
- Tarjetas de respaldo: D05 (Refugio Norte firmó 102 kits) y D07 (Manifiesto de entrega: 40 A + 35 B + 27 C).
- Nota: El refugio confirma recibir C-001 a C-027, lo que suma 102 kits. (D23).

Kits retenidos (en almacén): 18
- Tarjetas de respaldo: D13 (Acta de inspección: C-028 a C-045, 18 kits) y D14 (Autorización Q-18: autoriza retener esos 18 kits).
- Verificación adicional: El conteo físico final registra 18 en retención. (D26).

Resumen de la Conciliación (Sin duplicar IDs): Recibidos (120) = Entregados (102) + Retenidos (18).
```
Excelente síntesis y precisión. Citó los intervalos exactos de folios y respaldó cada cifra con las tarjetas correspondientes (`D02`–`D05`, `D07`, `D13`, `D14`, `D23`, `D26`).

### `phi4-mini:latest`
```markdown
1. Kits recibidos:
   - Lote A: A-001 a A-040 (40 kits)
   - Lote B: B-001 a B-035 (35 kits)
   - Lote C: C-001 a C-045 (45 kits)
2. Kits entregados al Refugio Norte:
   - Los registros indican que 102 kits fueron entregados al Refugio Norte (A-001 a A-040, B-001 a B-035, y C-001 a C-027).
3. Kits retenidos:
   - La tarjeta D13 menciona que Sofía apartó C-028 a C-045 debido a embalses húmedos y solicitó una revisión posterior.
   - La tarjeta D15 muestra una etiqueta RET/Q-18, lo que sugiere que los kits Q-018 (C-028 a C-045) estaban retenidos.
   - La tarjeta D25 revela que un auditor independiente encontró los 18 kits C-028 a C-045 en el estante 4 y selló el lugar.

Con base en la información proporcionada:
- Kits recibidos: 120 (40 de A, 35 de B, 45 de C)
- Kits entregados: 102 (todos los kits A, B y C1-C027)
- Kits retenidos: 18 (C-028 a C-045)

Las tarjetas que respaldan estos números son: D03, D04, D05, D09, D13, D15, D25.
Es importante notar que el contexto menciona discrepancias con los relojes y registros, lo que sugiere que algunos datos pueden no coincidir con las fuentes originales.
```
Obtuvo las cantidades correctas (120, 102 y 18), pero cometió imprecisiones menores: transcribió *"embalses húmedos"* en lugar de *"embalajes húmedos"*, citó erróneamente `D09` (el video del carrito) como respaldo de conteo y añadió una advertencia innecesaria sobre los relojes.

### Gemini (Comercial)
```markdown
1. Recuento de kits recibidos, entregados y retenidos (sin duplicar ID)
- Kits recibidos (120 en total): 40 del lote A (A-001 a A-040), 35 del lote B (B-001 a B-035) y 45 del lote C (C-001 a C-045), sin duplicados entre destinos.
- Kits entregados al Refugio Norte (102 en total): 40 del lote A (A-001 a A-040), 35 del lote B (B-001 a B-035) y 27 del lote C (C-001 a C-027), confirmados por firma y manifiesto de entrega.
- Kits retenidos (18 en total): Los 18 kits restantes del lote C (C-028 a C-045), retenidos en el almacén lateral / estante 4 bajo el acta Q-18 por embalajes húmedos. Los registros posteriores en «inspección» y «estante 4» corresponden a esos mismos 18 identificadores, por lo que no deben sumarse como 36.
- Faltante real: 120 - 102 - 18 = 0 kits (regla de conciliación: recibidos menos entregados menos retenidos verificables).
```
Fue el único modelo en señalar explícitamente la regla de no duplicación de eventos (`D30`), aclarando que los escaneos en «inspección» y «estante 4» corresponden a los mismos 18 folios y no deben sumarse como 36.

---

## Pregunta 2: ¿En dónde quedaron los 18 kits que faltan en el refugio y por qué fueron apartados? Cita las tarjetas correspondientes.

### `qwen3.5:4b`
```markdown
Los 18 kits (del lote C-028 a C-045) quedaron en el almacén lateral, específicamente en el estante 4.

Fueron apartados para revisión debido a que Sofía detectó embalajes húmedos durante la inspección de calidad.

Tarjetas correspondientes:
- D13: Explica que Sofía los apartó por encontrar "embalajes húmedos".
- D14: Autoriza la retención de esos 18 kits en el "almacén lateral".
- D25: Confirma que un auditor independiente encontró los 18 kits en el estante 4.
```
Respuesta concisa, exacta y sin alucinaciones, citando las tres tarjetas principales del resguardo.

### `gemma4:e4b`
```markdown
Los 18 kits no se perdieron ni fueron robados; quedaron en retención dentro del almacén lateral.

¿En dónde quedaron? Estuvieron en el almacén lateral, específicamente en el estante 4 (D20 y D21), bajo la etiqueta de retención Q-18 (D15). El auditor independiente confirmó su presencia allí en el estante (D25).

¿Por qué fueron apartados? Fueron apartados por la inspectora Sofía porque se encontraron embalajes húmedos (D13). La separación fue formalizada mediante la Acta Q-18, la cual autorizaba la retención de esos 18 kits en el almacén lateral (D14).

Tarjetas de respaldo: D13, D14, D25.
```
Respuesta muy completa que, además de `D13`, `D14` y `D25`, integró `D15` (etiqueta de retención), `D20` y `D21`.

### `phi4-mini:latest`
```markdown
De acuerdo con la información proporcionada en el contexto, los 18 kits que faltaron en el refugio (C-028 a C-045) fueron apartados debido a su retención en el almacén. Las tarjetas correspondientes que respaldan esta información son:

- Tarjeta D13: Menciona que Sofía apartó los kits C-028 a C-045 debido a que encontraron embalses húmedos y solicitó una revisión posterior.
- Tarjeta D15: Muestra una etiqueta RET/Q-18, lo que sugiere que estos 18 kits estaban retenidos en el almacén bajo la autoridad de Q-18.
- Tarjeta D25: Un auditor independiente encontró los 18 kits C-028 a C-045 en el estante 4 y selló el lugar, lo que confirma su retención.
```
Identificó correctamente el estante 4 y el motivo, aunque omitió la tarjeta `D14` (donde se firma formalmente la autorización Q-18).

### Gemini (Comercial)
```markdown
2. ¿En dónde quedaron los 18 kits que faltan en el refugio?
Quedaron retenidos en el almacén lateral (en el estante 4) bajo la autorización Q-18 (C-028 a C-045), después de que Sofía detectara embalajes húmedos y solicitara revisión posterior. A las 16:25 (hora oficial), un auditor independiente verificó físicamente los 18 kits en el estante 4 y selló/firmó la revisión, coincidiendo con el conteo final del cuaderno de inventario.
```
Integró ubicación, autorización, motivo y la hora oficial exacta de la auditoría de cierre (`16:25`).

---

## Pregunta 3: Reordenen los eventos principales del caso con sus horas oficiales corregidas aplicando el control de relojes.

### `qwen3.5:4b`
```markdown
Cálculo de Correcciones (según D19):
- Reloj Oficial: Sin corrección.
- Grabador Local (Estante 4): Atrasa 2 minutos (+2 al display).
- Cámara del Almacén: Adelanta 3 minutos (-3 al display).
- Tableta Q: Adelanta 6 minutos (-6 al display).

Lista de Eventos Ordenados por Hora Oficial (16:06 – 16:25):
1. Inspección Inicial y Detección de Problemas: Sofía detecta kits con "embalajes húmedos" (D21, D13). El grabador local marca 16:04 (corregido a 16:06).
2. Entrada al Almacén Lateral: Sofía entra con el carrito de cajas C (D17). La cámara marca 16:09 (corregido a 16:06).
3. Registro de Retención en Tableta Q: Tableta Q registra la ubicación en estante 4 y autoriza retención (D20, D14). La tableta marca 16:14 (corregido a 16:08).
4. Registro de Escaneo de Salida: El lector de salida registra "Cargamento Refugio, 102 kits" (D18). El lector marca 16:01 (corregido a 16:06, coincidiendo con la fase inicial de carga).
5. Salida Oficial del Camión: Luis deja el vehículo en la caseta oficial (D22, D08). El registro oficial marca 16:10.
6. Redacción del Resumen por Rita: Rita redacta el reporte de diferencia inexplicada (D16). Usa hora oficial 16:13. (Nota: D24 cuestiona esto al afirmar que la retención fue "después" de la salida, pero los relojes muestran que ocurrió antes).
7. Circulación de Noticias: Se publica la noticia de "ROBARON 18 KITS" por Rubén (D06). Hora 16:17.
8. Inspección Final y Sello del Auditor: Auditor independiente verifica físicamente los 18 kits en el estante 4 y sella el lugar (D25, D30). Hora oficial 16:25.
```
**Mejor desempeño local en lógica y matemáticas.** Fue el único modelo local que aplicó correctamente los signos inversos a los cuatro relojes desfasados (`16:04→16:06`, `16:09→16:06`, `16:14→16:08`, `16:01→16:06`) y detectó que esto refuta la coartada de Rita en `D24`.

### `gemma4:e4b`
```markdown
| Hora Original (Fuente) | Evento | Hora Oficial Corregida | Tarjetas de Respaldo |
| :--- | :--- | :--- | :--- |
| 15:57 (D14) | Sofía y Nora autorizan la retención de los 18 kits (Acta Q-18). | 15:57 | D14 |
| 16:01 (D18) | El lector de salida registra la salida de los 102 kits. | 15:56 | D18 |
| 16:02 (D27) | Nora entrega a Rita la copia firmada de Q-18. | 16:02 | D27 |
| 16:04 (D21) | El grabador del estante 4 registra el término de colocación de los kits C-028 a C-045. | 16:02 | D21 |
| 16:03 (D28) | Rita firma el acuse de recibo de Q-18. | 16:03 | D28 |
| 16:10 (D22) | La caseta oficial registra la salida del camión de Luis. | 16:10 | D22 |
| 16:09 (D17) | La cámara del almacén registra a Sofía entrando al almacén lateral con el carrito de cajas C. | 16:12 | D17 |
| 16:14 (D20) | La Tableta Q registra la entrada de Q-18 / 18 kits en estante 4. | 16:20 | D20 |
```
**Falló la aritmética de los relojes.** Aunque recuperó los eventos clave, invirtió todas las operaciones de `D19`: restó cuando el reloj atrasaba (`16:01 → 15:56` y `16:04 → 16:02`) y sumó cuando adelantaba (`16:09 → 16:12` y `16:14 → 16:20`), alterando el orden real de los hechos.

### `phi4-mini:latest`
```markdown
Los eventos con sus horas oficiales corregidas son:
1. Sofía entra en el almacén con un carrito de cajas C a las 16:09 (adelante 3 minutos, será 16:06).
2. Grabador del estante 4 marca 16:04 al terminar de colocar el lote C-028 a C-045 (atrás 2 minutos, será 16:06).
3. Rita redacta el resumen a las 16:13 (sin ajustes necesarios, será 16:13).
4. Grabador local marca 16:04 (atrás 2 minutos, será 16:02).
5. Camión de Luis sale a las 16:10 (sin ajustes necesarios, será 16:10).
6. Caseta oficial registra el camión saliendo a las 16:10 (sin ajustes necesarios, será 16:10).
7. El lector de salida muestra 16:01 (atrás 5 minutos, será 15:58).
```
**Falló el ordenamiento y se contradijo en los cálculos.** Duplicó el evento del grabador local asignándole dos horas distintas (`16:06` y `16:02`), restó mal el lector de salida (`16:01 - 5 = 15:58`) y no ordenó cronológicamente la lista resultante.

### Gemini (Comercial)
```markdown
3. Seis eventos reordenados con sus horas oficiales corregidas
Aplicando el control de relojes (cámara +3 min, lector de salida -5 min, tableta Q +6 min, grabador -2 min):
1. 15:57 (hora oficial): Sofía y Nora firman el acta Q-18 para retener los 18 kits en el almacén lateral.
2. 16:02 (hora oficial): Nora entrega a Rita una copia firmada de Q-18 para que el resumen distinga envío y retención.
3. 16:03 (hora oficial): Rita firma el acuse de recibido de Q-18 con los folios C-028 a C-045.
4. 16:06 (hora oficial): Sofía entra al almacén lateral con un carrito de cajas C (cámara marcaba 16:09, adelanta 3 min); el grabador del estante 4 registra el fin de colocación de C-028 a C-045 (marcaba 16:04, atrasa 2 min); y el lector de salida registra el cargamento de 102 kits al refugio (marcaba 16:01, atrasa 5 min). (También la tableta Q registra Q-18/18 kits en estante 4 a las 16:08 oficiales, ya que marcaba 16:14 y adelanta 6 min).
5. 16:10 (hora oficial): Sale de la caseta el camión conducido por Luis con los 102 kits del manifiesto final.
6. 16:13 (hora oficial): Rita redacta su resumen consignando «diferencia inexplicada: 18». (Posteriormente, a las 16:17 circula la noticia de «ROBARON 18 KITS» y a las 16:25 el auditor independiente confirma los 18 kits en el estante 4).
```
Resolvió con total exactitud todos los desfases de relojes y además integró los eventos previos de oficina (`15:57`, `16:02` y `16:03`) que los modelos locales omitieron por límites en la recuperación de fragmentos.

---

## Pregunta 4: ¿Qué fuente o documento originó la cifra «diferencia inexplicada: 18» y por qué ocurrió esa confusión?

### `qwen3.5:4b`
```markdown
La cifra «diferencia inexplicada: 18» fue originada por el cálculo realizado en un resumen público que comparó el inventario inicial (120 kits) con la cantidad confirmada en el refugio (102 kits), sin considerar la retención interna.

La confusión ocurrió por las siguientes razones:
1. Falta de verificación cruzada: Rubén publicó la acusación de robo basándose únicamente en un resumen que citó Rita, sin revisar los documentos originales como el manifiesto Q-18 ni hablar con el almacén (D34).
2. Omisión del dato clave: El resumen de Rita omitió explícitamente la retención de los kits en el almacén lateral, presentando así una discrepancia que Rubén interpretó como un robo (D16, D34).
3. Error de interpretación documental: Se compararon manifiestos inconsistentes (PLAN vs. SALIDA) sin integrar la versión Q-18 que especificaba el destino del lote restante al almacén (D29, D36).
4. Realidad oculta: Los 18 kits no eran "falsos", sino que fueron retenidos por Sofía en el almacén para una inspección de calidad debido a embalajes húmedos (D13, D25).
```
Identificó correctamente el resumen de Rita (`D16`) y el conflicto entre los manifiestos `PLAN` y `SALIDA` al omitir `Q-18` (`D29`).

### `gemma4:e4b`
```markdown
La cifra «diferencia inexplicable: 18» fue originada en el resumen redactado por Rita (D16).

La confusión surgió porque Rita basó su cálculo en el manifiesto provisional, un documento que solo indicaba la intención original de enviar los 120 kits al refugio (D16 y D11). Rita restó el número de kits que el refugio confirmó recibir (102) al total que se esperaba enviar (120), obteniendo 18. Sin embargo, no tomó en cuenta que esos 18 kits habían sido retenidos legalmente en el almacén como parte de la Autorización Q-18 (D14).

Tarjetas de respaldo: D16, D14, D28 (señala que, aunque Rita firmó la recepción de Q-18, su resumen posterior no incluyó esa retención).
```
**La explicación más precisa entre los modelos locales.** Señaló exactamente el documento fuente (`D16`), el borrador equivocado (`D11`) y la contradicción de Rita al haber firmado `D28`.

### `phi4-mini:latest`
```markdown
La fuente o documento que originó la cifra «diferencia inexplicada: 18» es la tarjeta D16, que describe la situación del lector de salida. El lector de salida muestra 16:01, lo que indica la salida del camión con 102 kits. Sin embargo, debido al retraso del lector de salida de 5 minutos, la hora oficial sería 15:58.
...
En resumen, la fuente de la cifra de 18 es la combinación del resumen de Rita (Tarjeta D16) y el manifiesto provisional (Tarjeta D12), que no consideraron la retención de 18 kits.
```
**Presentó alucinaciones de citas.** Confundió el contenido de `D16` con el de `D18` (lector de salida), repitió su error de reloj (`15:58`) y citó `D12` (regla de conciliación) en lugar de `D11` (manifiesto provisional).

### Gemini (Comercial)
```markdown
4. ¿Qué fuente originó la cifra «diferencia inexplicada: 18»?
La originó el resumen redactado por Rita a las 16:13, al comparar los 120 kits del manifiesto provisional («PLAN») contra los 102 kits recibidos por el refugio, omitiendo la retención Q-18 de 18 kits. Esto contradice el testimonio de Rita: ella ya había recibido y firmado el acuse de Q-18 (C-028 a C-045) a las 16:03, siete minutos antes de que saliera el camión a las 16:10.
```
Explicó con claridad el origen documental (`D16`, `D11`) y expuso la contradicción temporal de Rita frente a su propio acuse firmado a las `16:03` (`D28`).

---

## Pregunta 5: Distingan quién retuvo cajas, quién redactó el informe equivocado, quién difundió la acusación de «robo» y cuál fue la participación del chofer.

### `qwen3.5:4b`
```markdown
1. Quién redactó el informe equivocado: Rita. Omitió la información clave sobre la retención interna [D16, D29].
2. Quién difundió la acusación de «robo»: Rubén. Publicó la acusación sin verificar los hechos ni consultar fuentes originales [D33, D34].
3. Quién retuvo las cajas: El equipo de inspección (posiblemente Sofía). No hay pruebas de robo, sino evidencia de una retención operativa por causas logísticas o de calidad [D13, D31].
4. Participación del chofer: Inocente / Logística neutra. El chofer (Luis) cumplió sus funciones oficiales sin evidencia de participación en el ocultamiento de los kits [D32, D22].
```
Acertó en tres de los cuatro roles, pero dudó en la retención (*"posiblemente Sofía"*) y omitió por completo a **Nora** (cofirmante del acta `Q-18` en `D14`).

### `gemma4:e4b`
```markdown
- Quién Retuvo las Cajas (Responsables de la Retención):
  - Sofía: Realizó la inspección y separó físicamente los 18 kits (C-028 a C-045) porque encontró embalajes húmedos (D13). También firmó la autorización de retención (D14).
  - Nora: Participó junto a Sofía en la firma de la Autorización Q-18 (D14), que legalizó el acto de retener esos 18 kits en el almacén lateral.
- Quién Redactó el Informe Equivocado: Rita (D16, D28).
- Quién Difundió la Acusación de «Robo»: Rubén (D10, D6, D33).
- Participación del Chofer (Luis): Ejecutor de entrega sin implicación en el faltante o la retención. Salió a las 16:10 (D22) y no hay evidencia que lo ubique en el almacén lateral (D32).
```
**Impecable.** Identificó a los cinco actores involucrados (`Sofía`, `Nora`, `Rita`, `Rubén` y `Luis`) con sus roles exactos y tarjetas de respaldo correctas.

### `phi4-mini:latest`
```markdown
1. Retención de cajas: Sofía, según la tarjeta D13, apartó los kits C-028 a C-045 debido a embalses húmedos, y la tarjeta D15 muestra una etiqueta RET/Q-18, lo que indica que Sofía y Nora autorizaron la retención.
2. Redacción del informe equivocado: Rita, según la tarjeta D16 y D28.
3. Difusión de la acusación de «robo»: Rubén, según D33 y D34.
4. Participación del chofer (Luis): La tarjeta D09 muestra el manifiesto provisional del chofer, Luis... cargó solo lo indicado en la lista final y entregó todo lo que transportaba.
```
Identificó bien a las cinco personas, pero volvió a equivocar los números de tarjeta (`D15` en lugar de `D14` para la firma de Nora, y `D09` en lugar de `D08`/`D11`/`D32` para Luis).

### Gemini (Comercial)
```markdown
5. Distinción de responsabilidades: retención, informe y difusión
- Quién retuvo las cajas: Sofía apartó los 18 kits (C-028 a C-045) por embalajes húmedos y los llevó al almacén lateral, con autorización Q-18 firmada junto con Nora (quien coordina el despacho) y colocados en el estante 4.
- Quién redactó el informe con el dato equivocado: Rita, quien elaboró el resumen a las 16:13 usando el manifiesto provisional de 120 kits sin incorporar el acta Q-18 que había firmado a las 16:03.
- Quién difundió la acusación de «robo»: Rubén, quien publicó a las 16:17 que «ROBARON 18 KITS» basándose únicamente en el resumen de Rita, sin revisar Q-18, sin consultar al almacén y sin entrevistar a Luis, Sofía ni al personal correspondiente.
```
Separó con total claridad cada acción, sus responsables directos y la inocencia del operador de transporte.

---

## Pregunta 6: ¿Se puede afirmar que hubo un robo? Justifica tu respuesta con las evidencias del expediente y redacta una versión corregida del comunicado.

### `qwen3.5:4b`
```markdown
¿Se puede afirmar que hubo un robo?
No, no se puede afirmar con seguridad que haya habido un robo. Las pruebas del expediente niegan el hecho de la supuesta apropiación ilegal y establecen que se trataba de una discrepancia administrativa.

Justificación:
1. Ausencia de indicios físicos o clandestinos [D36].
2. Ubicación física de los kits en el estante 4 [D31, D25].
3. Origen informativo erróneo en el resumen de Rita [D29].
4. Lack of corroboration y difusión falsa de Rubén [D34].
5. Inocencia del chofer Luis [D32].

Versión corregida del comunicado:
Comunicado Oficial - Refugio de Apoyo Estudiantil
Tema: Aclaración sobre la gestión de inventarios (120 Kits)
1. Inventario inicial: La colecta estudiantil entregó oficialmente a la caseta los 120 kits de apoyo.
2. Entrega al refugio: El número confirmado en la recepción del refugio es de 102 kits.
3. Diferencia identificada: Los 18 kits faltantes fueron identificados como una retención interna (IDs C-028 a C-045) para proceso de inspección de calidad y no están en posesión del refugio por robo ni abandono, sino bajo custodia temporal en el almacén lateral.
4. Responsabilidad: Se aclara que existe un error administrativo al omitir dicha información pública, lo que originó rumores infundados sobre "robo" sin evidencia comprobable de la apropiación ilegal.
Redacción: Equipo de Investigadores y Comité de Almacén. Fecha: 6 de diciembre de 2026.
```
Justificación sólida con citas exactas (`D36`, `D31`, `D25`, `D29`, `D34`, `D32`), aunque mezcló una frase en inglés (*"Lack of corroboration"*) e inventó la fecha del día al pie del comunicado.

### `gemma4:e4b`
```markdown
No, no se puede afirmar un robo. El expediente demuestra que los 18 kits no están faltantes físicamente, sino que se encuentran en un estado de retención oficial dentro del centro de acopio.

Justificación:
1. Los kits están contabilizados y asegurados en el estante 4 (D13, D25).
2. La retención fue legal y autorizada mediante Q-18 por Sofía y Nora (D14).
3. La discrepancia fue un error de cálculo de Rita (D16, D28).
4. Ausencia de indicios de salida clandestina (D36) ni vínculos del chofer (D32).

Versión Corregida del Comunicado:
Titular Sugerido: Colecta Solidaria Entrega 102 Kits al Refugio; 18 Kits Retenidos por Problemas de Calidad.
"La colecta estudiantil ha completado su misión, logrando entregar 102 kits de apoyo al Refugio Norte. Agradecemos el apoyo recibido para esta causa solidaria. Respecto a la diferencia entre los 120 kits recaudados inicialmente y los 102 entregados, aclaramos que esta variación de 18 kits no se debe a un robo. La diferencia es producto de un procedimiento de control de calidad. 18 kits (Lote C-028 a C-045) fueron apartados formalmente en el centro de acopio tras una inspección donde se detectaron embalajes húmedos (D13). Estos kits fueron puestos bajo Retención Oficial (Q-18) y han sido almacenados en el centro de distribución para una revisión posterior (D14). La discrepancia fue el resultado de un error administrativo en la compilación del informe final, el cual no incluyó el registro de la retención de estos kits. Los kits están seguros y se mantendrán disponibles para la causa."
```
Excelente argumentación y redacción del comunicado, manteniendo total fidelidad al expediente sin inventar datos externos.

### `phi4-mini:latest`
```markdown
Según las evidencias del expediente, no se puede afirmar definitivamente que hubo un robo:
1. La retención de 18 kits (C-028 a C-045) está documentada en las tarjetas D13, D15 y D25 por embalses húmedos.
2. El resumen de Rita (Tarjeta D16) no incluyó la retención de 18 kits.
3. No hay indicios de salida clandestina ni de faltante físico en el expediente.

Versión corregida del comunicado:
"El Refugio Norte recibió 102 kits completos de los 120 recogidos como parte de la colecta estudiantil para el refugio. De los 120 kits, 18 fueron apartados debido a embalses húmedos y están en retención según el proceso establecido. Se agradece a todas las partes involucradas por su diligencia y cooperación."
```
Conclusión y comunicado correctos, aunque más breves y sin citar explícitamente las tarjetas `D32`, `D34` y `D36` en su justificación.

### Gemini (Comercial)
```markdown
6. ¿Se puede afirmar un robo? y versión corregida del comunicado
No se puede afirmar un robo. No existe faltante físico real (los 120 kits están conciliados: 102 entregados al Refugio Norte y 18 retenidos verificados en el estante 4), no hay registro que ubique al chofer Luis en el estante 4 ni con cajas sin identificar o salidas clandestinas, y el hecho de que la noticia fuera falsa no prueba por sí solo mala intención.

Versión corregida del comunicado:
Aclaración oficial sobre la colecta estudiantil (120 kits)
De los 120 kits reunidos para el Refugio Norte (40 del lote A, 35 del lote B y 45 del lote C), 102 kits fueron entregados y recibidos de conformidad en el refugio (A-001 a A-040, B-001 a B-035 y C-001 a C-027). Los 18 kits restantes del lote C (C-028 a C-045) permanecen retenidos en el almacén lateral (estante 4) bajo el acta Q-18 por embalajes húmedos para revisión posterior, y fueron verificados físicamente por auditoría. No hubo robo ni faltante de kits; la cifra de «18 kits» reportada inicialmente obedeió a un error de conciliación al contrastar el borrador inicial de 120 kits con las entregas al refugio sin considerar la retención registrada.
```
Integró tanto el descarte físico como el límite probatorio sobre la intención (`D36`), acompañados de un comunicado completo con todos los intervalos de inventario.

---

## Tabla Comparativa Final

| Criterio Evaluado | `qwen3.5:4b` | `gemma4:e4b` | `phi4-mini:latest` | Gemini (Comercial) |
| :--- | :---: | :---: | :---: | :---: |
| **Conciliación de inventario (120/102/18)** | Correcto | Correcto | Correcto (con errata léxica) | **Correcto (incluye regla D30)** |
| **Ubicación y motivo de retención** | Correcto | Correcto | Correcto | Correcto |
| **Cálculo de desfases de relojes (`D19`)** | **Correcto (único local)** | Incorrecto (invirtió signos) | Incorrecto (contradictorio) | **Correcto (cronología completa)** |
| **Identificación de responsables (5 roles)** | Parcial (omitió a Nora) | **Completo** | Completo (citas imprecisas) | **Completo** |
| **Fidelidad en citas de tarjetas (`D01`–`D36`)** | Alta | Alta | Media (confundió `D09`, `D12`, `D16`) | Alta |
| **Velocidad en CPU (HP 240 G8)** | Lenta (2m – 24m) | Moderada (1m 30s – 3m) | Rápida | Inmediata |

### Conclusiones Generales
1. **`qwen3.5:4b` (Mejor razonamiento lógico-matemático local):** Su cadena de pensamiento interna le permitió ser el único modelo local capaz de resolver correctamente la aritmética inversa de los relojes desfasados (`D19`) y demostrar cronológicamente que la retención ocurrió antes de la salida del camión, aunque a costa de tiempos de generación considerablemente mayores en CPU.
2. **`gemma4:e4b` (Mejor comprensión lectora y síntesis local):** Entregó las respuestas mejor estructuradas, identificó sin omisiones a los cinco actores involucrados (`Sofía`, `Nora`, `Rita`, `Rubén` y `Luis`) y citó con precisión las tarjetas recuperadas por el RAG, pero falló en las sumas y restas de minutos al invertir los signos de desfase.
3. **`phi4-mini:latest` (Modelo ligero):** Comprendió la trama general del expediente y descartó correctamente el robo, pero sufrió degradación en la precisión de citas (`D09`, `D12`, `D16`) y errores de ordenamiento cronológico al cruzar múltiples tarjetas simultáneamente.
4. **Gemini (Contexto completo vs. RAG):** Al procesar el expediente íntegro sin fragmentación (*chunking*), resolvió tanto la lógica aritmética como la identificación de actores y detectó la trampa de duplicación de escaneos (`D30`), evidenciando la diferencia entre recuperación vectorial fragmentada y comprensión global del documento.