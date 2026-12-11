# Generacion-autorregresiva-de-musica-coral-mediante-Transformers

## Presentación

Esta presentación acompaña el artículo de Milton Alejandro Villarroel Garvizu. El recorrido usa el **Coral 310** para conectar la escucha, la representación SATB y la comparación de continuaciones en MuseScore.

**Estado al 11 de diciembre de 2026:** portada y diapositivas 02 a 11 implementadas en [`index.html`](index.html).

## Archivos y uso

| Archivo | Uso |
|---|---|
| `index.html` | Presentación activa. Abrir en un navegador y avanzar con las flechas del pie o del teclado. |
| `Corales-de-Bach-mockup.html` | Referencia del tratamiento visual aprobado. |
| `README.md` | Diseño, guion, fuentes y estado de cada diapositiva. |

El HTML incluye los estilos, los controles, las fuentes, las imágenes locales y el audio sintetizado de la semilla. La partitura incrustada de MuseScore en la 02 y los enlaces a publicaciones requieren conexión a internet. Cada diapositiva tiene un fragmento de URL, por ejemplo `index.html#dataset-y-representacion`. La navegación actualiza el encabezado y el pie, y detiene la reproducción al abandonar la diapositiva de escucha.

## Diseño acordado

| Zona | Tratamiento |
|---|---|
| **Portada** | Título exacto del artículo y datos del autor centrados, en el orden del paper. Great Vibes se aplica al título como texto editable. La partitura queda tenue, como tinta sobre el papel. Las franjas café enmarcan la portada. |
| **Encabezado interior** | Franja café oscuro y línea dorada fina, con pluma y tintero a la izquierda. Título de la diapositiva en Great Vibes dentro del encabezado. El cuerpo empieza con el contenido. |
| **Cuerpo** | Fondo crema. Cormorant para rótulos y Manrope para lectura. Las voces se distinguen con los mismos colores en la matriz, la partitura y las arquitecturas: soprano en vino, alto en ocre, tenor en verde azulado y bajo en azul grisáceo. |
| **Pie interior** | Franja café oscuro, datos del autor y navegación con el número de diapositiva. |

**Datos tal como aparecen en el artículo**

Milton Alejandro Villarroel Garvizu  
Carrera de Informática  
Universidad Mayor de San Andrés  
La Paz, Bolivia  
ORCID: 0009-0002-5489-8226

## Guion de 10 minutos

| Tiempo | Diapositiva o bloque | Contenido previsto | Estado |
|---|---|---|---|
| Antes de iniciar | 01 · Portada | Título exacto y datos del autor. | Implementada |
| 0:00–0:50 | 02 · Conceptos musicales | Escuchar unos segundos del Coral 310. Ubicar soprano, alto, tenor y bajo. Seguir una voz para oír su melodía y señalar notas simultáneas para explicar la sonoridad. Introducir altura, duración y pulso sobre la partitura. | Implementada |
| 0:50–1:20 | 03 · Problema y objetivo | Plantear cómo continuar un coral a cuatro voces. Comparar tres Transformers con una representación SATB común y evaluar capacidad predictiva y comportamiento musical. | Implementada |
| 1:20–1:45 | 04 · Cronología | Recorrer los antecedentes del artículo desde JSB Chorales hasta los enfoques recientes de representación y control musical. | Implementada |
| 1:45–2:35 | 05 · Dataset y representación | Mostrar el corpus y sus particiones. Recorrer partitura, matriz SATB y reconstrucción de duraciones con el Coral 310. Abrir la exploración del corpus para comparar particiones. | Implementada |
| 2:35–4:10 | 06 · Tres arquitecturas | Mantener entrada y salidas comunes. Revelar dónde se aplica la atención en cada arquitectura. | Implementada |
| 4:10–4:55 | 07 · Pérdida y entrenamiento | Alinear la entrada real con el objetivo desplazado un paso. Explicar teacher forcing, entropía cruzada, Adam y selección por pérdida de validación. Cada lote contiene un coral completo de longitud original. | Implementada |
| 4:55–5:25 | 08 · Generación autorregresiva | Mostrar el ciclo predecir cuatro alturas, añadirlas al contexto y repetir. Las tres arquitecturas reciben los mismos 16 pasos reales y generan 64 pasos de modo determinista. | Implementada |
| 5:25–6:30 | 09 · Dos evaluaciones | En los 77 corales de prueba se predice el siguiente paso con contexto real. En el análisis musical de 20 corales se comparan continuaciones generadas con segmentos originales. | Implementada |
| 6:30–9:00 | 10 · Demostración en MuseScore | Mostrar la captura de la interfaz de Coral SATB (Figura 7 del artículo). | Implementada |
| 9:00–9:40 | 11 · Conclusiones | Resumir los resultados de las tres arquitecturas, la pérdida de movimiento al extender las continuaciones y la propuesta de incorporar anotaciones armónicas y melódicas. | Implementada |
| 9:40–10:00 | Margen | Reservar 20 segundos para la reproducción o el cambio de ventana. | Reservado |

## Diapositivas implementadas

### 01 · Portada

Ruta `#portada`. Reproduce el título **«Generación autorregresiva de música coral mediante Transformers»** y el bloque de autor de la primera página del PDF del 6 de diciembre de 2026. La flecha del pie abre la sección de conceptos musicales.

### 02 · Conceptos musicales

Ruta `#conceptos-musicales`. El reproductor de MuseScore permite escuchar y seguir el **Coral 310**. Junto a él, la guía identifica las voces en orden vertical y distingue melodía, sonoridad, altura, duración y pulso. El enlace inferior abre la partitura original de MuseScore.

- [Coral 310 en MuseScore](https://musescore.com/user/31506590/scores/41768502/s/a86oKs)
- [Vista incrustada de Coral 310](https://musescore.com/user/31506590/scores/41768502/s/a86oKs/embed)

### 03 · Problema y objetivo

Ruta `#problema-y-objetivo`. La pregunta es **«¿Cómo continuar un coral a cuatro voces?»**. El esquema muestra las cuatro voces de un fragmento real y la continuación por generar. Presenta la representación SATB común y los dos criterios de evaluación: aciertos en las notas del siguiente paso y evolución de voces y acordes en las continuaciones.

### 04 · Cronología

Ruta `#cronologia`. La diapositiva reúne los **12 antecedentes** de la introducción y el estado del arte. Cada nombre enlaza a su publicación. Las dos columnas se recorren de arriba abajo, comenzando por la izquierda.

| Año | Trabajo y aporte |
|---|---|
| 2012 | **JSB Chorales**. Corpus de corales de Bach. |
| 2017 | **DeepBach**. Generación coral a cuatro voces. **Coconet**. Completa partituras polifónicas parciales. **Transformer**. Modelado de secuencias por autoatención. |
| 2019 | **Music Transformer**. Atención relativa para relaciones musicales a largo plazo. |
| 2021 | **Compound Word Transformer**. Agrupa atributos en unidades musicales. **MusicBERT**. Representa notas con varios atributos. |
| 2024 | **Anticipatory Music Transformer**. Intercala eventos musicales e indicaciones de control. |
| 2025 | **AI Harmonizer**. Armoniza una melodía vocal a cuatro voces. **MLAT**. Combina representaciones mediante atención cruzada. **Aria**. Preentrenamiento autorregresivo con música de piano. |
| 2026 | **Chord-Transformer**. Condiciona la generación a una progresión de acordes. |

### 05 · Dataset y representación

Ruta `#dataset-y-representacion`. La franja superior resume los 382 corales y las tres particiones.

| Partición | Corales | Longitud mínima | Mediana | Media | Máxima |
|---|---:|---:|---:|---:|---:|
| Entrenamiento | 229 | 100 | 228 | 241,17 | 516 |
| Validación | 76 | 128 | 216 | 242,21 | 576 |
| Prueba | 77 | 128 | 228 | 245,45 | 640 |
| Todo el corpus | 382 | 100 | 228 | 242,24 | 640 |

La longitud se expresa en pasos. Los recuentos y las estadísticas se verificaron con los CSV de `Colab/jsb_chorales`.

**Vista Coral 310**

- La matriz muestra los 16 primeros pasos reales de un coral de prueba. Cada fila es un paso y cada columna es una voz SATB. El valor 60 es do central, cada unidad representa un semitono y el 0 indica silencio.
- La partitura visible proviene de la Figura 8 y el botón de referencia abre la Figura 1 original. Las alturas de la semilla de la Figura 8 se verificaron contra los 16 pasos del CSV.
- **Reproducir MIDI** inicia ocho segundos de sonido sintetizado a partir de `coral310.mid`. La fila activa resalta las cuatro alturas y el cursor marca las notas correspondientes en la partitura. El deslizador y un clic en la partitura permiten saltar a un paso. **Reiniciar** vuelve al principio de la semilla.
- El MIDI de escucha se reproduce a 120 pulsos por minuto y un paso por pulso. La regla de exportación predeterminada documentada en el artículo usa cuatro pasos por pulso. En esa regla, alturas iguales y consecutivas de una misma voz se agrupan en una nota sostenida. La Figura 1 muestra la tabla de 16 filas junto al primer compás de la semilla notada para la escucha.

**Ventana flotante de exploración del corpus**

El botón **Explorar el corpus** abre el resumen sobre la partitura y la matriz. Se puede cerrar con **Cerrar** o con **Escape**. Al abrirla se pausa el audio de la matriz. El selector actualiza el histograma de longitud, la cantidad de corales y las cifras de mínimo, mediana, media y máximo para todo el corpus, entrenamiento, validación o prueba. Las barras muestran el número de corales de cada intervalo. La escala se ajusta a la partición seleccionada.

| Voz | Rango MIDI | Media MIDI | Silencios | Cruce con la voz inferior |
|---|---:|---:|---:|---:|
| Soprano | 60–81 | 70,416 | 0,132 % | 0,221 % |
| Alto | 52–74 | 64,980 | 0,174 % | 1,430 % |
| Tenor | 46–69 | 59,463 | 0,214 % | 0,726 % |
| Bajo | 36–66 | 50,638 | 0,225 % | — |

El perfil corresponde al entrenamiento, según la Tabla II. Hay un cruce cuando una voz queda por debajo de la inmediatamente inferior.

### 06 · Tres arquitecturas

Ruta `#tres-arquitecturas`. Cada pestaña muestra la figura original del artículo, con dos o tres puntos de lectura al lado. Pulsa **Ampliar** para leer el diagrama a mayor tamaño y recorrerlo en vertical. Los diagramas conservan la representación SATB común, los embeddings de 32 componentes por voz y las cuatro salidas de 128 logits.

| Pestaña | Figura original y recorrido |
|---|---|
| **Atención temporal** | **Fig. 3**, `arquitectura_1_temporal.svg`. Concatenación en **T × 128**, posición sinusoidal, atención temporal causal y bloque feed-forward. |
| **Doble atención** | **Fig. 4**, `arquitectura_2_temporal_entre_voces.svg`. Atención entre las cuatro voces de un paso, concatenación y atención temporal causal. |
| **MLAT-SATB** | **Fig. 5**, `arquitectura_3_mlat_satb.svg`. CRM agrupa voces en **T × 128**. IRM las procesa por separado en **4T × 32** y las reagrupa. FIM las combina mediante atención cruzada causal. |

### 07 · Pérdida y entrenamiento

Ruta `#perdida-y-entrenamiento`. La matriz triangular inferior muestra la máscara causal sobre los pasos reales 1–3 del Coral 310 frente a sus objetivos 2–4. Al seleccionar una fila (`t = 1`, `t = 2` o `t = 3`) se destacan los pasos reales visibles, los pasos futuros bloqueados y el acorde objetivo a predecir. En `t = 2`, el tenor pasa de 58 a 60 y el bajo de 43 a 45; soprano y alto mantienen sus alturas.

El ejemplo muestra el uso de *teacher forcing*. A la derecha se presentan las tres ecuaciones de pérdida del artículo en orden jerárquico: pérdida por voz `(1)`, promedio del coral `(2)` y promedio de la época `(3)` con igual peso por coral. Adam ajusta los pesos con un coral completo por lote, tasa inicial de 0,001, `clipnorm` de 1,0 y hasta 30 épocas con detención temprana guiada por la pérdida de validación.

### 08 · Generación autorregresiva

Ruta `#generacion-autorregresiva`. Muestra el ciclo en cuatro etapas (**Contexto → Modelo → Selección → Añadir ↺**) sobre los datos reales de la semilla del Coral 310 (paso 16: `[72, 69, 62, 42]`) y los cinco primeros pasos generados por atención temporal (`horizontal.mscz`, pasos 17–21). Los controles permiten animar el ciclo, avanzar paso a paso, saltar a cualquier paso generado o reiniciar al punto de partida de 16 pasos reales. A la derecha se resumen la selección por voz (`argmax` determinista y muestreo opcional con temperatura y semilla) y el protocolo experimental común (16 pasos reales + 64 pasos adicionales con contexto creciente), con acceso al diagrama vectorial original de la **Fig. 6** (`generacion_autorregresiva.svg`).

### 09 · Dos evaluaciones

Ruta `#dos-evaluaciones`. La franja superior resume las dos poblaciones de evaluación (77 corales de prueba con 18 823 pasos y 20 corales de prueba con continuaciones de 64 pasos) y los hallazgos principales. Dos pestañas separan ambas vistas:

- **Evaluación predictiva · 77 corales:** presenta la Tabla IV (NLL global, aciertos por voz y coincidencia exacta de 4 voces, liderada por MLAT-SATB con `0,7304`, `78,99 %` y `58,53 %`) junto con barras comparativas por voz con selector entre **Cambios de nota** (Tabla VII, exponiendo el `3,69 %–6,37 %` de doble atención) y **Aciertos globales** (Tabla VI).
- **Evaluación musical · 20 corales:** contrasta mediante barras los **cambios de nota** (`23,35 %` original frente a `6,87 %`, `6,85 %` y `0,54 %`) y la **repetición de acordes** (`62,30 %` original frente a `79,76 %`, `83,17 %` y `98,02 %` en doble atención), junto con una tabla de indicadores de la Tabla VIII (acordes únicos, permanencia máxima, disonancias, paralelas, cruces y fuera de rango).

### 10 · Demostración en MuseScore

Ruta `#demostracion-en-musescore`. El contenido central es la captura de Coral SATB, extraída de la Figura 7 e incrustada en el HTML. La franja superior lleva el título y el pie conserva los datos del autor.

### 11 · Conclusiones

Ruta `#conclusiones`. Cinco puntos recogen el liderazgo predictivo de MLAT-SATB, la variedad y coherencia observadas en la escucha del modelo temporal, el estancamiento de doble atención, la pérdida de movimiento al prolongar la generación y el trabajo futuro en anotaciones armónicas y melódicas.

## Fuentes de trabajo y verificación

| Fuente en el proyecto | Uso |
|---|---|
| `Artículo/20261206  - Generación autorregresiva de música coral mediante Transformers - Milton Villarroel.pdf` | Título, datos de autor, antecedentes, Figuras 1, 7 y 8, metodología y resultados. |
| `Artículo/figuras/arquitectura_*.svg` | Originales vectoriales de las Figuras 3, 4 y 5 usados en la diapositiva de arquitecturas. |
| `Artículo/figuras/generacion_autorregresiva.svg` | Original vectorial de la Figura 6 usado en el modal de la diapositiva de generación autorregresiva. |
| `Colab/jsb_chorales/` | CSV de entrenamiento, validación y prueba. |
| `Colab/jsb_chorales/test/chorale_310.csv` | Alturas SATB de la matriz y muestra de entrada para las arquitecturas. |
| `Colab/comparacion/midi/prueba_manual/coral310.mid` | Fuente del audio de escucha y de su sincronización con los 16 pasos. |
| `Colab/comparacion/midi/prueba_manual/semilla.mscz` | Alturas y duraciones por voz usadas para verificar el seguimiento de la partitura. |
| `Colab/comparacion/midi/prueba_manual/horizontal.mscz` | Ejemplo de atención temporal de la diapositiva 08. |
| `Colab/comparacion/midi/prueba_manual/mlat.mscz` | Continuación de referencia de MLAT-SATB. |
| `Colab/comparacion/midi/prueba_manual/vertical_horizontal.mscz` | Continuación de referencia de doble atención. |

Se comprobó en el navegador la navegación, el reproductor incrustado de MuseScore, la sincronización entre audio, fila de la matriz y notas activas, el salto directo desde la partitura, los filtros del corpus y las tres pestañas de arquitectura.
