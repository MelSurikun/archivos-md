# Mel · Borrador del informe y guion de slides (Integrante 2)

Material listo para copiar: el resumen de decisiones, los baselines, el borrador de la sección **Preprocesamiento** para el Word, el guion de las 3 slides y las respuestas cortas. Sale de la sección 10 de `notebooks/02_preprocesamiento.ipynb`, con los números de la última ejecución.

## Resumen de decisiones
| Tema (rúbrica) | Decisión | Justificación corta |
|---|---|---|
| Valores faltantes | 0 `NaN`; se elimina 1 fila con −9999 (índice 79543) | Le faltan 3 de 5 magnitudes; es 1 de 21,594 estrellas; deformaba media y desviación (≈ 14 veces) |
| Variables | Se quitan 9 IDs y alpha/delta; se quedan `u g r i z` y `redshift` | Los IDs no son físicos y `plate` filtra la clase (0.718 vs 0.579); la posición refleja la cobertura del sondeo |
| Ingeniería | Se agregan 4 colores: u−g, g−r, r−i, i−z | Forma del espectro, independiente de la distancia; separan a los cuásares (mediana u−g 0.39 contra 1.32–1.64) |
| Codificación | `GALAXY=0, QSO=1, STAR=2` fijo; sin entradas categóricas | Mismo orden en todas las tablas y matrices |
| Partición | 70/15/15 estratificada, semilla 42, índices en `splits/` | Proporciones idénticas (59.45 / 18.96 / 21.59 %) en las tres partes |
| Normalización | `StandardScaler` ajustado solo con train | Evita fuga; necesario para la red, indiferente para árboles |
| Desbalance | `class_weight="balanced"` (0.56 / 1.76 / 1.54) | No inventa datos; se aplica igual en los dos modelos |
| Experimento | Versiones `con_z` (10 variables) y `sin_z` (9) | Mismos índices; mide cuánto depende cada modelo del redshift |

## Baselines: el piso que deben superar los modelos
| Modelo | Variante | Accuracy (val) | Balanced acc. (val) | Macro F1 (val) |
|---|---|---|---|---|
| Siempre "galaxia" (Dummy) | — | 0.594 | 0.333 | 0.249 |
| Regresión logística | con redshift | 0.938 | 0.946 | 0.931 |
| Regresión logística | sin redshift | 0.675 | 0.686 | 0.647 |

- Con redshift, un modelo **lineal** ya llega a macro F1 ≈ 0.93. La estrella se reconoce casi perfecto (recall 99.9%) y la confusión que queda es galaxia ↔ cuásar (8.1% de los cuásares se toman por galaxias).
- Sin redshift, el modelo lineal cae a 0.65. Lo que más se pierde es la **estrella** (recall 55.7%; 24.5% se confunden con galaxias). El cuásar aguanta mejor (recall 83.3%) gracias a sus colores.
- Pregunta abierta para los Integrantes 3 y 4: ¿cuánto de esa caída recuperan la red y el ensamble, que sí pueden aprender fronteras no lineales?

## Borrador de la sección "Preprocesamiento" para el informe
**Preprocesamiento de los datos.** El conjunto original tiene 100,000 observaciones y 18 columnas, sin valores nulos. El análisis exploratorio identificó una observación con un valor centinela (−9999) en las magnitudes *u*, *g* y *z*, que corresponde a mediciones faltantes. Se decidió eliminarla en lugar de imputarla, porque le faltaban tres de sus cinco magnitudes y representa solo 1 de 21,594 estrellas. Con ella, la desviación estándar de esas variables aumentaba unas 14 veces.

Se descartaron las nueve columnas de identificación (`obj_ID`, `run_ID`, `rerun_ID`, `cam_col`, `field_ID`, `spec_obj_ID`, `plate`, `MJD`, `fiber_ID`) porque describen el instrumento y la observación, no propiedades físicas del objeto. Además, `plate` filtra información de la clase: la pureza promedio por placa es de 0.718, contra 0.579 al revolver las etiquetas. También se descartaron la ascensión recta y la declinación (`alpha`, `delta`), que reflejan la cobertura del sondeo. Se conservaron las magnitudes *u, g, r, i, z* y el corrimiento al rojo, y se agregaron cuatro **colores** (u−g, g−r, r−i, i−z), diferencias de magnitudes que describen la forma del espectro con independencia de la distancia. Las variables finales son 10 (9 en la versión sin redshift).

La clase se codificó como entero con un orden fijo (GALAXY = 0, QSO = 1, STAR = 2); no quedaron variables de entrada categóricas. Los datos se dividieron una sola vez en entrenamiento, validación y prueba (70/15/15, 69,999 / 15,000 / 15,000 observaciones), de forma estratificada por clase y con semilla 42, y ambos modelos usan exactamente estos índices. Las variables se estandarizaron con `StandardScaler` ajustado únicamente con el conjunto de entrenamiento, para evitar fuga de información; la estandarización es necesaria para la red neuronal y no afecta a los modelos basados en árboles. El desbalance es moderado (59.4 % / 19.0 % / 21.6 %, razón ≈ 3.1 : 1) y se atendió con pesos por clase inversamente proporcionales a su frecuencia (`class_weight="balanced"`: 0.56, 1.76 y 1.54), aplicados igual en ambos modelos. Por la misma razón, además de la exactitud se reportan la exactitud balanceada, el F1 macro y las métricas por clase.

Para validar el flujo de evaluación se entrenaron dos modelos de referencia: un clasificador que siempre predice la clase mayoritaria (exactitud 0.594, F1 macro 0.249) y una regresión logística multinomial, que obtuvo un F1 macro de 0.931 con redshift y de 0.647 sin él en validación.

## Guion de las slides (≈ 3 min)
| Slide (título = la idea) | Qué se ve | Qué se dice |
|---|---|---|
| 1. **"Qué se queda y qué se va"** | Dos columnas: *se queda* (u, g, r, i, z, redshift) y *se va* (9 IDs, posición) | Los IDs son como el número de folio de un paciente: no dicen nada de su salud. Además, la placa delataba la clase (72% de pureza contra 58% por azar) |
| 2. **"Lo importante no es qué tan brillante, sino de qué color"** | `figs/08_colores_clase.png` (o un diagrama de las restas) | Una canción se reconoce por sus notas, no por el volumen. Los cuásares son "planos": u−g de 0.39 contra ≈ 1.5 |
| 3. **"Una sola división, la misma para los dos modelos"** | `figs/09_particion.png` | Estudias con tus apuntes, practicas con un examen de práctica y el final no lo ves antes. Cierre: *"Con los datos listos, entrenamos dos tipos de modelo."* |

## Respuestas cortas para la ronda de preguntas
- **¿Por qué quitaron los IDs?** No son físicos, y `plate` filtra la clase (pureza 0.718 contra 0.579 por azar). El modelo aprendería el programa de observación, no la física.
- **¿Qué hicieron con el −9999?** Era 1 fila, una estrella a la que le faltaban 3 de 5 magnitudes. Se eliminó porque imputar sería inventar casi todo el objeto, y con ella la desviación de *u*, *g* y *z* crecía unas 14 veces.
- **¿Por qué escalar para la red y no para el árbol?** La red aprende por gradiente y necesita escalas comparables. El árbol corta por umbrales, así que la escala no cambia sus divisiones.
- **¿Por qué el escalador solo con train?** Para no filtrar información de val y test (fuga). Por eso en val y test la media queda cerca de 0, pero no exactamente.
- **¿Por qué tres particiones?** Val sirve para elegir hiperparámetros y para el early stopping; test es el examen final y se usa una sola vez.
- **¿Por qué estratificar?** Para que las tres partes tengan 59.45 / 18.96 / 21.59 %, sobre todo los cuásares.
- **¿Por qué class_weight y no SMOTE?** No inventa datos, se aplica igual en ambos modelos y con ≈ 19,000 cuásares reales no hace falta sintetizar.
- **¿Por qué los colores?** Describen la forma del espectro sin depender de la distancia; es lo que usan los astrónomos. El EDA mostró que separan a los cuásares.

---

# Guía de estudio para la exposición (Integrante 2, preprocesamiento)

## Tu papel en el proyecto, en una frase
Recibiste los datos crudos y el análisis exploratorio de la Integrante 1, y **dejaste los datos listos y las reglas del juego iguales para todos**: limpieza, variables, partición, escalado, pesos de clase y una sola función de métricas. Gracias a eso, la comparación entre la red neuronal (Integrante 3) y el ensamble (Integrante 4) es justa.

Tu trabajo vive en tres lugares:
- **`src/preprocess.py`**: el pipeline. Su función principal es `preparar_datos()`, que es lo único que llaman los demás.
- **`src/metrics.py`**: la función `evaluar()`, la única que calcula métricas en todo el equipo.
- **`splits/`**: los índices de train, val y test guardados para que nadie vuelva a partir los datos.

La rúbrica te pedía justificar cuatro cosas: **valores faltantes, normalización, codificación y desbalance**. Todo lo que sigue responde a eso.

## Paso 1. Valores faltantes y centinelas
**Contexto.** Un valor "centinela" es un número imposible que significa "no hay dato". Las magnitudes reales van de ~10 a ~33, así que un −9999 no es una medición, es un código de error disfrazado.

**Qué hiciste.**
- Revisaste nulos: **0 NaN** en todo el dataset.
- Encontraste **1 fila** (índice 79543, una estrella) con −9999 en `u`, `g` y `z`.
- **La eliminaste**, no la imputaste.

**Por qué eliminar y no imputar:**
1. Le faltaban **3 de sus 5 magnitudes**, así que imputarla era inventar casi todo el objeto.
2. Es **1 de 21,594 estrellas** (0.005 %), así que quitarla no cambia nada.
3. Con ese −9999 adentro, la **desviación estándar de u, g y z se multiplicaba por ~14** (de 2.25 a 31.77 en `u`). Eso habría arruinado el escalado.
4. La quitaste **antes** de partir y de escalar, para que no contaminara la media ni la desviación.

**Cómo decirlo:** *"Solo había un dato faltante y venía disfrazado de −9999. Era una estrella a la que le faltaban 3 de 5 magnitudes, así que la eliminamos. Imputarla era inventar el objeto, y con ella la desviación crecía 14 veces."*

## Paso 2. Qué variables se quedan y cuáles se van
**Contexto.** El CSV tiene 18 columnas, pero no todas describen al objeto. Muchas describen **cómo se observó**: qué placa, qué fibra óptica, qué fecha.

| Se quedan | Se van |
|---|---|
| `u, g, r, i, z` (brillo en 5 filtros) | 9 identificadores: `obj_ID, run_ID, rerun_ID, cam_col, field_ID, spec_obj_ID, plate, MJD, fiber_ID` |
| `redshift` (distancia) | `alpha, delta` (posición en el cielo) |

**Por qué se van los IDs:**
- No son propiedades físicas del objeto.
- **`plate` filtra la clase.** Este es tu argumento más fuerte:
  - Para cada placa con al menos 30 objetos se calculó su "pureza", es decir, qué fracción de sus objetos es de la clase más común.
  - Pureza real: **0.718**. Pureza con las etiquetas revueltas al azar: **0.579**.
  - Esos ~14 puntos de diferencia significan que **algunas placas apuntaban a un tipo de objeto en particular**. Un modelo con `plate` aprendería "qué programa de observación fue" y no "cómo es el objeto".
- `rerun_ID` es constante (no aporta nada) y `obj_ID` no es confiable como identificador: viene redondeado en el CSV, y 80,846 valores distintos en 100,000 filas no corresponden a objetos repetidos.

**Por qué se van alpha y delta:** dicen hacia dónde apuntó el telescopio. En las orillas del sondeo, entre 88 % y 97 % de los objetos son estrellas. Eso es un atajo de la cobertura, no física.

**Analogía:** *"Es como diagnosticar a un paciente por su número de folio en vez de por sus síntomas: funciona en este hospital, pero no aprende medicina."*

## Paso 3. Ingeniería de variables: los colores
**Contexto astronómico.** En astronomía, un **color** es la resta de dos magnitudes de filtros vecinos. El brillo total depende de qué tan lejos esté el objeto. El color, en cambio, describe **la forma del espectro**: si el objeto emite más en azul o en rojo.

**Qué hiciste.** Creaste 4 variables nuevas: **u−g, g−r, r−i, i−z** (en el código se llaman `u_g`, `g_r`, `r_i`, `i_z`).

**Por qué:**
- El EDA mostró que las magnitudes vecinas están **muy correlacionadas (0.85 a 0.97)**: cada una repite casi lo mismo que la anterior. La resta saca a la luz justo la parte que cambia.
- Los cuásares quedan claramente aparte: su mediana de **u−g es 0.39**, contra **1.32 de las estrellas y 1.64 de las galaxias**. Son "planos", con un brillo casi igual en todos los filtros.
- También conservaste las 5 magnitudes, para que cada modelo elija qué le sirve.

Resultado: **10 variables** (5 magnitudes, 4 colores y el redshift).

**Analogía:** *"Una canción se reconoce por sus notas, no por el volumen."*

**El dato que te luce, porque confirma que tu decisión funcionó:** sin redshift, los colores terminaron siendo **las variables más importantes** de los ensambles. Al revolver `r−i`, la macro F1 cae entre 0.24 y 0.27, mientras que ninguna magnitud sola baja más de 0.05 (notebook 04, sección 7).

## Paso 4. Codificación
**Qué hiciste:**
- La clase se convirtió a entero con **orden fijo**: `GALAXY = 0`, `QSO = 1`, `STAR = 2`.
- **No hizo falta one-hot en las entradas**, porque después de quitar los IDs no quedó ninguna variable categórica. La única candidata era `cam_col`, y era del instrumento.
- Para la red en PyTorch tampoco hizo falta one-hot en la salida: `CrossEntropyLoss` recibe directamente las etiquetas 0, 1, 2 y aplica la softmax por dentro.

**Por qué orden fijo:** así todas las matrices de confusión y tablas por clase de todos los modelos se leen igual. Por eso también definiste una **paleta de colores fija por clase** (`COLORES_CLASE`), que el equipo usa en todas las gráficas.

## Paso 5. La partición 70/15/15
**Contexto.** Para comparar modelos de forma justa, la actividad exige **las mismas particiones** para ambos. Tú hiciste esa partición **una sola vez** y la guardaste.

**Qué hiciste:**
- **Train (70 %, 69,999)**: para entrenar.
- **Validación (15 %, 15,000)**: para elegir hiperparámetros y para el early stopping.
- **Test (15 %, 15,000)**: el examen final, que se usa **una sola vez**, al final.
- **Estratificada:** las tres partes tienen exactamente **59.45 % galaxias, 18.96 % cuásares y 21.59 % estrellas**. Importa sobre todo para los cuásares, que son la clase minoritaria.
- **Semilla 42:** cualquiera que la regenere obtiene los mismos índices. El notebook incluso lo verifica: recalcula la partición y comprueba que coincide con la guardada.
- **Guardaste los índices originales del CSV** en `splits/idx_train.npy`, etc. Nadie más parte los datos: todos los cargan con `preparar_datos()`.

**Analogía:** *"Estudias con tus apuntes (train), practicas con un examen de práctica (validación) y el examen final (test) no lo ves antes."*

## Paso 6. Normalización
**Qué hiciste.** Usaste `StandardScaler`, que deja cada variable con media 0 y desviación 1, **ajustado solo con train** y aplicado igual a validación y test.

**Por qué solo con train:** si se ajustara con todo el dataset, se colaría información del examen final. Eso es **fuga de datos**, y las métricas saldrían optimistas. Por eso en validación y test la media queda *cerca* de 0 pero no exactamente, que es lo correcto: es lo que pasaría con datos nuevos del telescopio.

**Por qué la red sí lo necesita y los árboles no:**
- **Red:** aprende por descenso de gradiente. Con escalas distintas (redshift de 0 a 7, magnitudes de 10 a 33, colores de 0 a 3), el entrenamiento se vuelve lento e inestable.
- **Árboles:** cortan por umbrales ("¿redshift > 0.004?"). Cambiar la escala mueve el umbral, pero no cambia qué filas quedan de cada lado.

Por eso `preparar_datos()` tiene el parámetro `escalar=True` o `False`: la red lo usa en `True` y los árboles en `False`.

## Paso 7. Desbalance de clases
**Contexto.** Galaxia 59.4 %, estrella 21.6 % y cuásar 19.0 %: una razón de ~3.1 a 1, desbalance **moderado**. Un modelo que siempre diga "galaxia" saca 59.4 % de accuracy sin aprender nada.

**Qué hiciste.** Aplicaste **`class_weight="balanced"`**: cada error pesa de forma inversa a la frecuencia de su clase.
- Fórmula: w = n / (k · n_clase), con n = total de train, k = 3 clases y n_clase = ejemplos de esa clase.
- Pesos: **galaxia 0.561, cuásar 1.758, estrella 1.544**.

**Por qué esto y no SMOTE:**
1. **No inventa datos.** SMOTE crea cuásares sintéticos interpolando, y con ~19,000 cuásares reales no hace falta.
2. **Se aplica igual en los dos modelos**: en la red con `CrossEntropyLoss(weight=...)` y en los árboles con `class_weight`. Así la comparación es justa.
3. Validación y test **no se tocan**: deben parecerse a la realidad.

**Consecuencia en las métricas:** por el desbalance no basta el accuracy, así que se reportan **balanced accuracy, macro F1 y métricas por clase**.

**Dato que confirma la decisión:** en la red, los pesos subieron el **recall de cuásar** (de 0.931 a 0.945 con redshift y de 0.805 a 0.845 sin él), a cambio de una caída mínima de macro F1 (notebook 03, sección 5).

## Paso 8. El experimento con y sin redshift
**Contexto.** El redshift casi resuelve el problema por sí solo: el 100 % de las estrellas tiene |z| < 0.01. Pero el redshift **se mide con un espectro, que es caro**. Las magnitudes salen de una simple foto.

**Qué hiciste.** Preparaste dos versiones con **los mismos índices**, cambiando solo las columnas:
- **`con_z`**: 10 variables.
- **`sin_z`**: 9 variables, solo fotometría. Es el caso de uso real.

Esto le dio al proyecto su pregunta central: *¿se puede saber qué es un objeto solo por su luz?* La respuesta final fue **sí, en buena medida**: la red acierta 88.6 % sin redshift y 97.8 % con él.

## Paso 9. La función `evaluar()` y los baselines
**Qué hiciste.** Escribiste `evaluar()` en `src/metrics.py`, la **única** función de métricas del equipo. Calcula:
- **Globales:** accuracy, balanced accuracy, y precision, recall, specificity y F1 en promedio **macro** (cada clase pesa lo mismo, para que no se esconda un mal desempeño en cuásares).
- **Por clase:** precision, recall, specificity y F1.
- **Specificity**, que sklearn no trae: se calcula uno contra el resto como TN / (TN + FP) desde la matriz de confusión.
- **Matriz de confusión** (filas = real, columnas = predicho).
- Cada llamada guarda sus resultados en `resultados/metricas.csv`, y así la Integrante 5 armó la tabla final con `leer_resultados()`.

**La verificaste contra scikit-learn:** sus números coinciden con `classification_report`, `balanced_accuracy_score` y `confusion_matrix`, y la specificity de cuásar se comprobó a mano (0.8745).

**Baselines, el "piso" que los modelos debían superar (validación):**

| Modelo | Accuracy | Macro F1 |
|---|---|---|
| Siempre "galaxia" | 0.594 | 0.249 |
| Regresión logística con redshift | 0.938 | 0.931 |
| Regresión logística sin redshift | 0.675 | 0.647 |

Lectura:
- Con redshift, hasta un modelo lineal llega a 0.93.
- Sin redshift cae a 0.65, y lo que más se pierde es la estrella (recall 55.7 %).
- Al final, la red y los ensambles recuperaron gran parte de esa caída (macro F1 ≈ 0.86 sin redshift) gracias a que aprenden fronteras no lineales con **tus colores**.

## Preguntas probables (además de las de arriba)
- **¿Qué es la macro F1 y por qué es la métrica principal?** Es el promedio simple del F1 de las tres clases. Da el mismo peso a cuásar que a galaxia, así que no se infla por la clase mayoritaria.
- **¿Qué es estratificar?** Partir los datos manteniendo la misma proporción de cada clase en train, validación y test.
- **¿Por qué no usaron validación cruzada?** Se usó una sola partición fija para que todos los modelos compartieran exactamente los mismos datos. Queda como trabajo futuro.
- **¿Cómo saben que su función de métricas está bien?** La verifiqué contra scikit-learn y calculé la specificity a mano.
- **¿Por qué no dejaron las magnitudes fuera si ya están los colores?** Los colores son combinaciones de ellas, pero a ningún modelo le estorba la redundancia, y así cada uno elige qué le sirve.

---

# Ideas para las slides

Una idea por slide, con el título como la idea misma.

**Slide 1. "Datos limpios: qué se queda y qué se va"**
- Dos columnas visuales: ✓ *se queda* (u, g, r, i, z, redshift) y ✗ *se va* (9 IDs, alpha y delta).
- Un recuadro chico con el dato de `plate`: **72 % de pureza contra 58 % por azar**.
- Una línea abajo: "1 fila con −9999 eliminada: le faltaban 3 de 5 magnitudes".
- Para decir: la analogía del número de folio.

**Slide 2. "No importa qué tan brillante, sino de qué color"**
- Imagen: `figs/08_colores_clase.png` (los boxplots de colores por clase).
- Resalta la caja de cuásar en u−g: **0.39 contra ~1.5**.
- Si te da tiempo, un mini dato de cierre: "Sin redshift, los colores fueron las variables más importantes del ensamble". Es tu mejor argumento, porque muestra que la decisión funcionó.
- Para decir: la analogía de la canción.

**Slide 3. "Una sola división, la misma para todos"**
- Imagen: `figs/09_particion.png` (la barra 70/15/15).
- Debajo, tres viñetas cortas:
  - **StandardScaler** solo con train (sin fuga de datos).
  - **class_weight**: 0.56, 1.76 y 1.54 (sin datos inventados).
  - **Con y sin redshift**: mismos índices, solo cambian las columnas.
- Para decir: la analogía del examen. Cierre: *"Con los datos listos y las mismas reglas para todos, entrenamos dos tipos de modelo"*, que da el pase a la parte de la red neuronal (Integrante 3).

**Slide opcional, si te dan más tiempo: "El piso a superar"**
- La tabla de baselines (siempre "galaxia" 0.25, regresión logística 0.93 y 0.65 de macro F1).
- Mensaje: *"Sin redshift, un modelo lineal se cae a 0.65. ¿Cuánto recuperan la red y el ensamble?"*. Es una pregunta abierta que engancha con las siguientes exposiciones.

**Consejos de forma:**
- Usa poco texto en las slides; los números y las analogías los dices tú.
- Mantén los mismos colores por clase que en las gráficas (`COLORES_CLASE`) para que todo el equipo se vea consistente.

---

# Guion por slide (≈ 3 a 4 minutos)

Las frases en cursiva son para decirlas casi tal cual; lo demás es la idea que tienes que transmitir con tus palabras.

**Slide 1. Portada (≈ 20 s)**
*"Mi parte fue el preprocesamiento: dejar los datos listos y poner las mismas reglas del juego para todos los modelos. La rúbrica pide justificar cuatro cosas, valores faltantes, normalización, codificación y desbalance, y eso es lo que les voy a contar."*

**Slide 2. Qué se queda y qué se va (≈ 50 s)**
- *"Nos quedamos con lo que describe físicamente al objeto: su brillo en los cinco filtros, u, g, r, i, z, y el redshift, que nos dice qué tan lejos está."*
- *"Quitamos los nueve identificadores. Son como el número de folio de un paciente: no dicen nada de su salud."*
- Señala el 0.718 contra 0.579: *"Además, la placa delataba la clase. Dentro de una misma placa, la clase más común ocupa el 72 % de los objetos, contra 58 % si revolvemos las etiquetas al azar. El modelo aprendería qué programa de observación fue, no cómo es el objeto."*
- *"Alpha y delta también se van: dicen hacia dónde apuntó el telescopio, no qué es el objeto."*
- Señala la fila eliminada: *"No había nulos. El único dato faltante venía disfrazado de −9999, en una estrella a la que le faltaban 3 de sus 5 magnitudes. La eliminamos, porque imputarla era inventar el objeto."*

**Slide 3. Los colores (≈ 50 s)**
- *"En astronomía, un color es la resta de dos magnitudes de filtros vecinos. El brillo depende de la distancia, pero el color describe la forma del espectro."*
- *"Es como una canción: se reconoce por sus notas, no por el volumen."*
- Señala la caja magenta en u−g: *"Miren a los cuásares: su u−g es 0.39, contra 1.3 a 1.6 de las otras clases. Su luz es casi plana entre filtros."*
- *"Y funcionó: sin redshift, los cuatro colores terminaron siendo las variables más importantes del ensamble."*
- Cierre: *"Quedamos con 10 variables: 5 magnitudes, 4 colores y el redshift."*

**Slide 4. La partición (≈ 50 s)**
- *"Partimos los datos una sola vez: 70 % para entrenar, 15 % para validar y 15 % para el examen final. Es como estudiar con tus apuntes, practicar con un examen de práctica y no ver el final antes."*
- *"Es estratificada, así que las tres partes tienen la misma proporción de cada clase, y los índices quedaron guardados para que todos usaran exactamente los mismos datos."*
- Tarjeta de escalado: *"El escalador se ajusta solo con train, para que no se cuele información del examen. La red lo necesita, los árboles no, porque cortan por umbrales."*
- Tarjeta de desbalance: *"Para el desbalance usamos pesos de clase en lugar de SMOTE: no inventa datos y se aplica igual en los dos modelos."*
- Tarjeta del experimento: *"Y preparamos dos versiones, con y sin redshift, porque el redshift se mide con un espectro, que es caro."*

**Slide 5. El piso a superar (≈ 30 s)**
- *"Para probar todo el flujo entrenamos dos modelos de referencia con nuestra función de métricas, que verifiqué contra scikit-learn."*
- *"Un modelo que siempre dice galaxia saca 59 % de accuracy sin aprender nada; por eso usamos la macro F1."*
- *"Con redshift, hasta una regresión logística llega a 0.93. Pero sin redshift cae a 0.65."*
- Pase: *"¿Cuánto de esa caída recuperan la red y el ensamble? Eso lo vemos en la siguiente parte, la red neuronal."*

**Tips:**
- Si vas justa de tiempo, la slide 5 se puede saltar o decir en una frase.
- Los números que más te conviene tener memorizados: **0.718 contra 0.579**, **3 de 5 magnitudes**, **0.39**, **70/15/15** y **0.93 contra 0.65**.
