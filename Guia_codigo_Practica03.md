# Guía de estudio del código de la Práctica 03

**Pearson, Spearman, Kendall y Chi cuadrada.** Esta guía sirve para contestar preguntas del profesor sobre el código, sobre todo las de **"¿dónde está la línea que hace…?"**.

**Cómo está organizada:**
- **Sección 2:** mapa de ubicaciones. Para cada cosa importante dice en qué **celda** y en qué **línea** está.
- **Secciones 3 a 9:** qué hace cada bloque, qué se encontró y qué líneas conviene saber explicar.
- **Sección 10:** el tablero, explicado en código y visualmente.
- **Sección 11:** preguntas probables de tipo "¿dónde…?" con su respuesta.

---

## 1. Panorama general

| Bloque | Responsable | Conjunto | Qué hace | Resultado principal |
|---|---|---|---|---|
| 0 | Melanie | A, B, C y D | Librerías, constantes, carga de datos y **funciones compartidas** (con 12 pruebas) | `dfA`…`dfD` y las funciones |
| A | Melanie | Secado de lotes (157 registros) | Pearson | 8 de 10 pares significativos; Pearson adecuado en 9 pares |
| B | Santiago | Mantenimiento de equipos (188) | Spearman | 10 de 10 significativos; ρs no cambia con el logaritmo |
| C | Ricardo | Inspección de puentes (65) | Kendall τb | 4 de 6 significativos; la codificación alfabética destruye la asociación |
| D | Magaly | Paros por falla (428) | Chi cuadrada | Solo tipo de falla–línea está asociado (V = 0.18) |
| 7 | Ricardo | B (y resultados de A, B y C) | Comparativa r, ρs y τb | Mismo signo; τb < ρs siempre |
| T | Magaly | Todos | Tablero interactivo con `ipywidgets` | Paneles de correlación y Chi² |

**El flujo es el mismo en cada bloque:**
1. **Limpieza (1a):** perfil → quitar duplicados exactos → quitar faltantes. El conjunto C además codifica las ordinales (1b) y el D unifica el texto (1c).
2. **EDA (2a, 2b):** univariado (descriptivos, histogramas, barras) y bivariado (matriz de dispersión, mapas de calor o tablas de contingencia).
3. **Supuestos (2c):** una función por supuesto, numerados del i al vii.
4. **Tabla de decisión (2d):** junta los supuestos y recomienda un método.
5. **Coeficiente o prueba:** puntos 3, 4, 5 y 6.

**Supuestos y a qué método aplica cada uno:**

| Supuesto | Función | Criterio | Aplica a |
|---|---|---|---|
| i. Independencia | `autocorr_lag1` | \|r₁\| < 0.15 | Todos |
| ii. Normalidad | `normalidad` | Shapiro p > 0.05 | Pearson |
| iii. Linealidad | `linealidad` | p del término cuadrático > 0.05 | Pearson |
| iv. Homocedasticidad | `homocedasticidad` | Breusch-Pagan p > 0.05 | Pearson |
| v. Atípicos | `atipicos` | ningún dato con \|z\| > 3 ni fuera de Q1 − 1.5·IQR … Q3 + 1.5·IQR | Todos |
| vi. Monotonía | `monotonia_cuartiles` | medianas de Y por cuartil de X que solo suben o solo bajan | Spearman y Kendall |
| vii. Empates | `empates` | sin valores repetidos | Spearman y Kendall |

---

## 2. Mapa: dónde está cada cosa

### 2.1 Cómo leer las ubicaciones y llegar rápido

- **Celda N:** posición de la celda contando desde arriba **todas** las celdas, de texto y de código (el notebook tiene 213). Si alguien agrega o borra celdas, estos números se recorren; la sección y la línea siguen sirviendo.
- **Línea L:** número de línea **dentro de esa celda**. Para verlos en VS Code, haz clic en la celda, presiona `Esc` y luego `L`. También puedes activarlos para todas las celdas desde la paleta de comandos (`Ctrl+Shift+P`), escribiendo "line numbers".
- **La forma más rápida de llegar en vivo:** `Ctrl+F` dentro del notebook y escribe el texto de la línea, por ejemplo `def coeficiente` o `ALFA =`.
- **Para saltar a una sección:** abre el panel **Esquema** (Outline) del explorador. Ahí aparecen los títulos (0.4, A.3.2, T.1…).
- **Las celdas de funciones del Bloque 0** empiezan con un comentario con su número, por ejemplo `# 0.4.1 coeficiente(x, y, metodo)`. Las definiciones (`def`) están casi siempre en la **línea 11**, porque antes va el encabezado de autor, fecha y descripción.
- **Todas las celdas de código** empiezan con ese encabezado (`# Autor`, `# Fecha`, `# Descripción`, `# Insumo`, `# Resultado`). Si te preguntan "¿qué produce esta celda?", la línea `# Resultado:` lo dice.

### 2.2 Bloque 0: constantes (celda 4, sección 0.0)

| Qué buscas | Línea | Código |
|---|---|---|
| Importación de librerías | 12–27 | `import numpy as np`, `from scipy import stats`, `import statsmodels.api as sm`… |
| Semilla | 30 | `SEED = 42` |
| Nivel de significancia | 31 | `ALFA = 0.05` |
| Umbral de autocorrelación | 32 | `UMBRAL_AUTOCORR = 0.15` |
| Lista de métodos | 33 | `METODOS = ("pearson", "spearman", "kendall")` |
| Nombres de los métodos para títulos | 34 | `NOMBRE_METODO = {...}` |
| Carpeta de datos / de figuras | 37 / 38 | `RUTA_DATOS = Path("dataset")`, `RUTA_FIGURAS = Path("figuras")` |
| Nombres de los CSV | 41 | `ARCHIVOS = {...}` |
| Nombre de cada conjunto | 47 | `NOMBRE_CONJUNTO = {...}` |
| Escalas del Anexo A (id, nominal, ordinal, cuantitativa) | 58 | `ESCALAS = {...}` |
| Orden de las ordinales del conjunto C | 74 | `ORDEN_C = {...}` |
| Colores | 82 | `COLOR_PRINCIPAL = "#257de0"` y siguientes |
| Mapa de color divergente (azul, gris, rojo) | 89 | `CMAP_DIVERGENTE = ...` |
| Mapa de color secuencial (azules) | 92 | `CMAP_SECUENCIAL = ...` |
| Estilo general de las gráficas | 95 | `plt.rcParams.update({...})` |

### 2.3 Bloque 0: funciones

| Función | Celda | Línea del `def` | Líneas clave dentro de la función |
|---|---|---|---|
| `cargar_datos` | 6 | 11 | 25: `datos = cargar_datos()`; 26: `dfA, dfB, dfC, dfD = ...` |
| `columnas_por_escala` | 7 | 11 | la list comprehension del `return` |
| `guardar_figura` / `cerrar_figura` | 8 | 11 / 24 | `fig.savefig(...)`, `fig.suptitle(...)` |
| `perfil_datos` | 9 | 11 | duplicados y faltantes se imprimen al final |
| `limpiar` | 11 | 11 | 23: `drop_duplicates(keep="first")`; 25: `.dropna().reset_index(drop=True)` |
| `_lectura_asimetria` | 13 | 11 | cortes ±0.5 y ±1 |
| `eda_cuantitativa` | 13 | 19 | `x.skew()`, `x.kurt()`; histograma y caja |
| `eda_categorica` | 14 | 11 | 26: `conteo.reindex(categorias, fill_value=0)` |
| `coeficiente` | 16 | 11 | 27: `pearsonr`; 29: `spearmanr`; 31: `kendalltau(..., variant="b")`; 33: `raise ValueError` |
| `matriz_corr` | 17 | 11 | `itertools.combinations`; 30: cálculo de `n` |
| `ic_fisher` | 18 | 11 | 21: `np.arctanh(np.clip(...))` |
| `interpretar_magnitud` | 19 | 11 | cortes 0.20, 0.40, 0.60 y 0.80 |
| `ic_bootstrap` | 20 | 11 | 26: `rng.integers(...)`; 30: `np.nanpercentile(...)` |
| `correlacion` | 21 | 11 | `if metodo == "pearson"` → Fisher; si no, bootstrap |
| `autocorr_lag1` (supuesto i) | 23 | 11 | 22: `.autocorr(lag=1)`; 23: `cumple = abs(r1) < umbral` |
| `normalidad` (ii) | 24 | 11 | 23: `stats.shapiro(...)`; 24: `cumple = p > ALFA`; 35: `probplot` (Q-Q) |
| `linealidad` (iii) | 25 | 11 | 27: `xc = x - x.mean()`; 29: modelo cuadrático; 31: modelo lineal; 33: `cumple`; 41: `lowess` |
| `homocedasticidad` (iv) | 26 | 11 | 28: `het_breuschpagan`; 31: terciles con `qcut`; 33: `stats.levene`; 34: `cumple = bp_p > ALFA` |
| `atipicos` (v) | 27 | 11 | 31: `z = ...std(ddof=1)`; 35: `marca_z`; 36: `marca_iqr`; 45: `conservar = ~(...)` |
| `monotonia_cuartiles` (vi) | 28 | 11 | 25: `pd.qcut(x.rank(method="first"), 4, ...)`; 29: `crece, decrece` |
| `empates` (vii) | 29 | 11 | 27: `pares_emp = ...` |
| `interpretar_v_cramer` | 31 | 11 | cortes 0.07, 0.21 y 0.35 |
| `chi2_completo` | 32 | 11 | 34: `chi2_contingency(..., correction=False)`; 35: esperada; 37: `k = min(...) - 1`; 38: V de Cramér; 40: residuos estandarizados; 43: residuos ajustados; 45: decisión; 46: % de esperadas < 5; 61: negritas si \|r\| > 1.96 |
| `tabla_decision` | 34 | 11 | `.map({True: "Cumple", False: "No cumple"})` |
| `semaforo_supuestos` | 35 | 11 | 23: `es_pearson`; 27: Shapiro; 33: linealidad; 37: monotonía; 42: atípicos; 48–49: color con `np.where`; 56, 58 y 61: advertencias |
| Pruebas del Bloque 0 (12 `assert`) | 37 | — | la última línea imprime "Las 12 pruebas del Bloque 0 pasaron" |

### 2.4 Bloque A (Pearson)

| Qué buscas | Celda | Línea | Código |
|---|---|---|---|
| Perfil de los datos crudos | 41 | 10 | `display(perfil_datos(dfA, "A"))` |
| Limpieza | 42 | 9 | `dfA_limpio, conteosA = limpiar(dfA, "A")` |
| Variables del coeficiente | 42 | 14 | `colsA = columnas_por_escala("A", "cuantitativa")` |
| Los 10 pares | 42 | 15 | `paresA = list(itertools.combinations(colsA, 2))` |
| EDA cuantitativo | 45 | 9 | `edaA = eda_cuantitativa(...)` |
| EDA de turno | 46 | 9 | `frecA = eda_categorica(...)` |
| Matriz de dispersión | 49 | 9 | `pd.plotting.scatter_matrix(...)` |
| Supuesto i | 52 | 9 | `autoA = autocorr_lag1(dfA_limpio, colsA)` |
| Supuesto ii | 55 | 9 | `normA = normalidad(...)` |
| Supuesto iii | 58 | 9 | `linA = {}` (luego un ciclo por par) |
| Supuesto iv | 61 | 9 | `homA = {}` |
| Supuesto v | 64 | 9 | `atA = atipicos(..., pares=paresA, metodo="pearson")` |
| Función `es_influyente` | 67 | 17 | `def es_influyente(r_original, r_sin, n_sin):` |
| ¿Hay atípicos en el par? | 67 | 33 | `hay_atipicos = n_sin < nA` |
| ¿Son influyentes? | 67 | 34 | `influyente = hay_atipicos and es_influyente(...)` |
| Motivos para no usar Pearson | 67 | 52 | `motivos = [...]` |
| Regla de recomendación | 67 | 56–63 | `recomendado = "Pearson"` / `"Spearman (motivo: ..."` / precaución |
| Tabla de decisión | 67 | 69 | `decisionA = tabla_decision(filas)` |
| Matriz de Pearson (3a) | 70 | 9 | `matrizA, paresA_r = matriz_corr(..., "pearson", ...)` |
| IC, r² y magnitud (3b) | 73 | 10–17 | `tabla3b[...]`; r² en la línea 14 |
| Par del registro artificial (3c) | 76 | 9 | `X_3C, Y_3C = "temperatura_C", "tiempo_secado_min"` |
| Registro artificial | 76 | 10 | `registro = pd.DataFrame([{... 120.0, ... 400.0}])` |
| Copia con el registro | 76 | 11 | `dfA_artificial = pd.concat([...])` |
| Tabla antes/después | 76 | 23 | `tabla3c = pd.DataFrame(filas3c)` |
| Rectas de la figura A.8 | 76 | 46–47 | `np.polyfit(...)` |
| Rangos de la figura A.8 | 76 | 56 | `rx, ry = ....rank()` |

### 2.5 Bloque B (Spearman)

| Qué buscas | Celda | Línea | Código |
|---|---|---|---|
| Limpieza | 82 | 9 | `dfB_limpio, conteosB = limpiar(dfB, "B")` |
| Conversión a enteros | 82 | 15 | `dfB_limpio.astype({"paros_anuales": int, ...})` |
| Variables del coeficiente (incluye la ordinal) | 82 | 18 | `colsB = columnas_por_escala("B", "cuantitativa", "ordinal")` |
| Los 10 pares | 82 | 19 | `paresB = ...` |
| Solo las cuantitativas | 85 | 9 | `cuantB = columnas_por_escala("B", "cuantitativa")` |
| EDA | 85 / 86 | 10 / 9 | `edaB = ...`, `frecB = ...` |
| Matriz de dispersión | 89 | 10 | `pd.plotting.scatter_matrix(...)` |
| Supuestos i, v, vi y vii | 92 / 95 / 98 / 101 | 9 / 10 / 9 / 9 | `autoB`, `atB`, `monoB`, `empB` |
| Criterio de influyente | 104 | 22 | `influyente = interpretar_magnitud(rho_con) != interpretar_magnitud(rho_sin)` |
| Regla de recomendación | 104 | 25–29 | `recomendado = "Spearman (rangos promedio)" ...` |
| Tabla de decisión | 104 | 52 | `decisionB = tabla_decision(filas)` |
| Matriz de Spearman (4a) | 107 | 10 | `matrizB, paresB_rho = matriz_corr(..., "spearman", ...)` |
| Rangos a mano (4b) | 110 | 13–14 | `rx = dfB_limpio[x].rank()` |
| Fórmula 1 (Pearson sobre rangos) | 110 | 19 | `rho_1 = ...` |
| Diferencia de rangos | 110 | 22 | `d = rx - ry` |
| Fórmula 2 (simplificada) | 110 | 23 | `rho_2 = 1 - 6 * (d ** 2).sum() / (n * (n ** 2 - 1))` |
| Valor sin empates n(n²−1)/12 | 110 | 34 | `sin_empates = ...` |
| Bootstrap (4c) | 113 | 15 | `icB = pd.DataFrame(filas)`; la llamada a `ic_bootstrap` está dentro del ciclo |
| r contra ρs (4d) | 116 | 12 | `comparacionB = pd.DataFrame({...})` |
| Logaritmo | 119 | 13 | `y_log = np.log(y)` |
| Comprobación de que los rangos no cambian | 119 | 19 | `"mismos_rangos": (y.rank() == y_log.rank()).all()` |

### 2.6 Bloque C (Kendall)

| Qué buscas | Celda | Línea | Código |
|---|---|---|---|
| Limpieza | 126 | 9 | `dfC_limpio, conteosC = limpiar(dfC, "C")` |
| Variables y pares | 126 | 14–15 | `colsC = columnas_por_escala("C", "ordinal")`, `paresC = ...` |
| Lista de ordinales de texto | 129 | 9 | `ordinales_texto = [...]` |
| Copia con etiquetas | 129 | 10 | `dfC_texto = dfC_limpio.copy()` |
| Diccionario de códigos (1b) | 129 | 15 | `codigosC[col] = {categoria: k for k, categoria in enumerate(ORDEN_C[col], start=1)}` |
| Aplicación de la codificación | 129 | 16 | `dfC_limpio[col] = dfC_texto[col].map(codigosC[col]).astype(int)` |
| EDA | 132 | 10 | `frecC = eda_categorica(..., orden=ORDEN_C, ...)` |
| Mapas de calor de frecuencias | 135 | 12 | `pd.crosstab(...).reindex(index=ORDEN_C[x], columns=ORDEN_C[y], ...)` |
| Supuestos i, v, vi y vii | 138 / 141 / 144 / 147 | 9 / 11 / 9 / 9 | `autoC`, `atC`, `monoC`, `empC` |
| Regla de recomendación | 150 | 23–25 | `recomendado = "Kendall τb" ...` |
| Tabla de decisión | 150 | 50 | `decisionC = tabla_decision(filas)` |
| τb y p (5a) | 153 | 9 | `matrizC, paresC_tau = matriz_corr(..., "kendall", graficar=False)` |
| Par del inciso 5b | 156 | 9 | `X5, Y5 = "estado_estructural", "prioridad_intervencion"` |
| τb | 156 | 10 | `res_b = stats.kendalltau(..., variant="b")` |
| τc | 156 | 11 | `res_c = stats.kendalltau(..., variant="c")` |
| τb contra ρs (5c) | 159 | 10 | `comparacionC = pd.DataFrame({...})` |
| Codificación alfabética (5d) | 162 | 12 | `alfabetico = {cat: k for k, cat in enumerate(sorted(ORDEN_C[col]), start=1)}` |
| τc con el diccionario / alfabético | 162 | 22 / 23 | `dicc = stats.kendalltau(...)`, `alfa = stats.kendalltau(...)` |

### 2.7 Bloque D (Chi cuadrada)

| Qué buscas | Celda | Línea | Código |
|---|---|---|---|
| Perfil crudo | 166 | 15 | `perfilD = perfil_datos(dfD, "D")` |
| Catálogo de categorías oficiales | 168 | 14 | `CATEGORIAS_D = {...}` |
| Función que normaliza el texto | 168 | 21 | `def normalizar_texto(valor):` |
| Quitar acentos | 168 | 42 | `unicodedata.normalize("NFKD", texto)` |
| Función que unifica | 168 | 50 | `def unificar_categorias(df, catalogo):` |
| Diccionario llave → forma oficial | 168 | 71 | `equivalencias = {...}` |
| Llaves de cada valor | 168 | 75 | `llaves = df[col].map(normalizar_texto)` |
| Valores desconocidos | 168 | 80 | `desconocidas = set(...) - set(equivalencias)` |
| Error si hay un valor desconocido | 168 | 85 | `raise ValueError(...)` |
| Aplicación de la unificación | 169 | 14 | `dfD_unificado, cambiosD = unificar_categorias(dfD, CATEGORIAS_D)` |
| Limpieza (después de unificar) | 171 | 14 | `dfD_limpio, conteosD = limpiar(dfD_unificado, "D")` |
| Lista de nominales | 174 | 10 | `nominalesD = list(CATEGORIAS_D)` |
| EDA | 174 / 175 | 18 / 12 | `frecuenciasD = ...`, `descriptivosD = ...` |
| Los 3 pares | 178 | 10 | `PARES_D = [...]` |
| Función de tablas de contingencia | 178 | 15 | `def contingencia(...)`; línea 31: porcentajes por columna |
| Función de barras apiladas | 178 | 40 | `def barras_apiladas(...)`; línea 63: `base = base + valores` |
| Variables indicadoras (supuesto i) | 181 | 13 | `indicadorasD = pd.get_dummies(...)` |
| Decisión del supuesto i | 181 | 46 | `autoD = pd.DataFrame(filas)` |
| Atípicos de la duración | 184 | 11 | `atD = atipicos(dfD_limpio, ["duracion_paro_min"])` |
| Máscara de marcados | 184 | 16 | `marcadosD = atD["marcas"]["duracion_paro_min"]` |
| ¿Cambia la decisión sin ellos? | 184 | 32 | `"cambia_decision": ...` |
| Frecuencias esperadas | 187 | 19 | `esperadasD = pd.DataFrame(filas)` |
| Regla de recomendación | 190 | 38–43 | `recomendado = "Chi cuadrada de independencia"` … |
| Tabla de decisión | 190 | 54 | `decisionD = tabla_decision(filas)` |
| Prueba de los 3 pares (6a–6c) | 193 | 10 | `chi2D = {}` y el ciclo que llama a `chi2_completo` |
| Resumen de los 3 pares | 193 | 54 | `resumenD = pd.concat(...)` |
| χ² rápido | 196 | 11 | `def chi2_rapido(...)`; línea 24: `np.bincount(...)` |
| Prueba de permutaciones | 196 | 33 | `def prueba_permutaciones(...)` |
| Códigos enteros | 196 | 47–48 | `pd.factorize(...)` |
| Revolver la columna | 196 | 56 | `revuelto = rng.permutation(codigos2)` |
| k (permutados ≥ observado) | 196 | 61 | `k = int((distribucion >= chi2_obs - 1e-9).sum())` |
| Valor p de permutaciones | 196 | 62 | `p_perm = (k + 1) / (B + 1)` |
| Tabla teórico contra permutaciones | 196 | 83 | `permD_tabla = pd.DataFrame(filas)` |

### 2.8 Comparativa y tablero

| Qué buscas | Celda | Línea | Código |
|---|---|---|---|
| r, ρs y τb del conjunto B (7a) | 201 | 15 | `comparativaB = pd.DataFrame(filas)` |
| Datos del tablero | 209 | 19 | `DATOS_TABLERO = {...}` |
| Colores del semáforo | 209 | 21 | `COLOR_SEMAFORO = {...}` |
| Panel de correlación | 209 | 90 | `def panel_correlacion(...)` |
| Panel de Chi cuadrada | 209 | 197 | `def panel_chi2(...)` |
| Menús | 211 | 11–15 | `sel_conjunto`, `sel_metodo`, `sel_x`, `sel_y` |
| Conexión de los menús | 211 | 73–77 | `.observe(...)` |
| Pestañas | 211 | 84 | `tablero = widgets.Tab(...)` |
| Mostrar el tablero | 211 | 91 | `display(tablero)` |
| Ejemplos fijos (evidencia) | 213 | 10 | `EJEMPLOS = [...]` |

La sección 10 detalla el tablero línea por línea.

---

## 3. Conceptos de Python que aparecen en todo el notebook

Si te preguntan "¿qué hace esta línea?", casi siempre es una de estas:

| Código | Qué hace | Dónde aparece |
|---|---|---|
| `itertools.combinations(cols, 2)` | Da todos los pares sin repetir y sin orden: con 5 variables, 5·4/2 = 10 pares | `matriz_corr`, `paresA`, `paresB`, `paresC` |
| `np.asarray(x, dtype=float)` | Convierte una Serie o lista en arreglo de numpy de decimales | `coeficiente`, `ic_bootstrap` |
| `~(np.isnan(x) \| np.isnan(y))` | Máscara booleana: `True` donde **ninguno** de los dos es NaN (`~` es "no", `\|` es "o") | `coeficiente`, `correlacion` |
| `df.drop_duplicates(keep="first")` | Quita filas idénticas y deja la primera aparición | `limpiar` |
| `df.dropna()` | Quita filas con al menos un NaN | `limpiar` |
| `.reset_index(drop=True)` | Renumera el índice desde 0 sin guardar el anterior | `limpiar` |
| `df.duplicated(keep=False)` | Marca **todas** las copias de una fila repetida (para mostrarlas) | perfiles de A a D |
| `serie.rank()` | Rango de cada dato; a los empatados les da el **promedio** de sus lugares | Spearman a mano (B) |
| `rank(method="first")` | Rango sin empates: los iguales se ordenan por aparición | `monotonia_cuartiles`, `homocedasticidad` |
| `pd.qcut(x, 4)` | Parte en 4 grupos del mismo tamaño (cuartiles) | `monotonia_cuartiles` |
| `pd.crosstab(a, b)` | Tabla de contingencia: cuenta cada combinación de categorías | `chi2_completo`, `contingencia` |
| `.reindex(index=..., columns=..., fill_value=0)` | Acomoda filas y columnas en el orden que tú das y pone 0 en las que faltan | `eda_categorica`, `chi2_completo` |
| `serie.map(diccionario)` | Cambia cada valor por el que dice el diccionario | codificación de C, unificación de D |
| `pd.get_dummies(...)` | Crea una columna 0/1 por categoría (variables indicadoras) | supuesto i en D |
| `pd.factorize(serie)` | Convierte categorías en códigos enteros 0, 1, 2… | permutaciones en D |
| `np.random.default_rng(seed)` | Generador aleatorio **propio** con semilla: reproducible y no lo afectan otras celdas | bootstrap, permutaciones |
| `assert condición, "mensaje"` | Detiene la celda con ese mensaje si la condición es falsa | pruebas 0.8, verificaciones de D |
| `with warnings.catch_warnings(): ...` | Silencia avisos **solo** dentro de ese bloque | `ic_bootstrap`, atípicos de C |
| `with pd.option_context(...)` | Cambia una opción de pandas solo dentro del bloque (p. ej. no recortar texto) | tablas de decisión |
| `fig, ejes = plt.subplots(f, c)` | Crea una figura con una cuadrícula de f × c gráficas; `ejes.flat` las recorre en orden | casi todas las figuras |

**Convenciones del equipo:**
- Cada función tiene un docstring con **Inciso, Qué hace, Recibe, Regresa y Ejemplo**.
- Las funciones **regresan datos** (DataFrame, dict o números), no solo imprimen. Así el tablero las reutiliza.
- Las que dibujan aceptan `graficar`, `titulo` y `archivo`; con `archivo` la figura se guarda en `figuras/`.
- Los datos limpios se llaman `dfA_limpio` … `dfD_limpio`.

---

## 4. Bloque 0: preparación común (Melanie)

### 4.1 Constantes (sección 0.0, celda 4)

| Constante | Valor | Para qué |
|---|---|---|
| `SEED` | 42 | Semilla de bootstrap, permutaciones y del desplazamiento de puntos en el tablero |
| `ALFA` | 0.05 | Nivel de significancia de todas las pruebas |
| `UMBRAL_AUTOCORR` | 0.15 | Criterio del supuesto i |
| `METODOS`, `NOMBRE_METODO` | `("pearson", "spearman", "kendall")` | Valores válidos de `metodo` y su nombre para títulos |
| `ESCALAS` | dict por conjunto | Escala de cada variable según el Anexo A: `id`, `nominal`, `ordinal` o `cuantitativa` |
| `ORDEN_C` | dict | Orden de menor a mayor de las ordinales de texto del conjunto C |
| `CMAP_DIVERGENTE` | azul → gris → rojo | Correlaciones y residuos (negativo, 0, positivo) |
| `CMAP_SECUENCIAL` | azules de claro a oscuro | Frecuencias |

**¿Por qué `ESCALAS`?** Es la "fuente de verdad" de qué variable puede entrar a un coeficiente. `columnas_por_escala` y `semaforo_supuestos` la consultan para no meter identificadores ni nominales, y para advertir si se usa Pearson con una ordinal.

### 4.2 Carga y utilidades (0.1)

- **`cargar_datos()`**: recorre `ARCHIVOS` y lee cada CSV con `encoding="utf-8"` para que no se rompan los acentos. Regresa `{"A": df, ...}`, que después se desempaca en `dfA, dfB, dfC, dfD`.
- **`columnas_por_escala(conjunto, *escalas)`**: es una *list comprehension*: `[col for col, escala in ESCALAS[conjunto].items() if escala in escalas]`. El `*escalas` permite pasar una o varias escalas, por ejemplo `("B", "cuantitativa", "ordinal")`.
- **`guardar_figura` / `cerrar_figura`**: ponen el título (`fig.suptitle`), ajustan márgenes (`tight_layout`), guardan el PNG con `bbox_inches="tight"` y fondo blanco, y muestran la figura (`plt.show()`).
- **`perfil_datos(df, nombre)`**: por columna da tipo, escala, faltantes y únicos. Las categorías salen **entre comillas** para que se vean los espacios sobrantes (`' Mecánica '`); eso fue clave para detectar el problema del conjunto D. También imprime duplicados exactos y filas con faltantes.

### 4.3 Limpieza (0.2): `limpiar(df, nombre)`

```python
sin_duplicados = df.drop_duplicates(keep="first")
df_limpio = sin_duplicados.dropna().reset_index(drop=True)
```
- **Orden:** primero duplicados y luego faltantes. Así los conteos de cada paso salen separados en la tabla `conteos`.
- **Conserva el orden de registro.** Es importante porque el supuesto i (autocorrelación) se calcula en el orden del archivo. Si se ordenaran los datos, r₁ perdería sentido.
- Regresa una **tupla** `(df_limpio, conteos)`.

### 4.4 EDA (0.3)

- **`eda_cuantitativa`**: calcula media, desviación estándar, cuartiles, IQR, asimetría (`x.skew()`) y curtosis en exceso (`x.kurt()`; vale 0 en una normal). `_lectura_asimetria` traduce la asimetría a texto con los cortes ±0.5 y ±1. Dibuja un histograma y una caja por variable. En la caja, los puntos sueltos son los que están fuera de Q1 − 1.5·IQR o Q3 + 1.5·IQR.
- **`eda_categorica`**: hace `value_counts()` y luego `reindex(categorias, fill_value=0)` para respetar el orden de las ordinales y mostrar también las categorías vacías. El porcentaje acumulado se calcula con `cumsum()`.

### 4.5 Coeficientes e intervalos (0.4)

**`coeficiente(x, y, metodo)`: la única puerta para calcular un coeficiente.**
```python
validos = ~(np.isnan(x) | np.isnan(y))       # pares completos
if metodo == "pearson":  res = stats.pearsonr(x, y)
elif metodo == "spearman": res = stats.spearmanr(x, y)        # rangos promedio con empates
elif metodo == "kendall":  res = stats.kendalltau(x, y, variant="b")   # tau-b
return float(res.statistic), float(res.pvalue)
```
- Al pasar todo por aquí, todos los bloques calculan igual: Spearman con rangos promedio y Kendall siempre como **tau-b**.
- El valor p es **bilateral**, con H0: no hay asociación.

**`matriz_corr(df, cols, metodo)`**
- Empieza con `np.eye(k)` (unos en la diagonal) y recorre los k(k−1)/2 pares con `itertools.combinations`.
- Llena `matriz.loc[a, b] = matriz.loc[b, a] = coef`, porque la matriz es simétrica.
- Arma la tabla `pares` (coeficiente, p, n y "significativo").
- El mapa de calor usa `vmin=-1, vmax=1` para que los colores sean comparables entre conjuntos. El texto de las celdas con \|valor\| > 0.6 va en blanco para que se lea.

**`ic_fisher(r, n)`: IC de Pearson con la z de Fisher**
```python
z = np.arctanh(np.clip(r, -0.999999, 0.999999))   # z = artanh(r)
ee = 1 / np.sqrt(n - 3)
z_critico = stats.norm.ppf(1 - alfa/2)             # 1.96
return tanh(z - z_critico*ee), tanh(z + z_critico*ee)
```
- **¿Por qué se transforma?** r no tiene distribución normal, sobre todo cerca de ±1. artanh(r) sí es aproximadamente normal, con error estándar 1/√(n−3). Se arma el intervalo en la escala z y se regresa a la escala de r con tanh.
- **¿Por qué `np.clip`?** Si r = 1, artanh da infinito.
- **Consecuencia:** el IC **no queda centrado** en r; es más corto del lado de ±1.

**`interpretar_magnitud(r)`**: cortes en 0.20, 0.40, 0.60 y 0.80 sobre \|r\| (muy débil, débil, moderada, fuerte, muy fuerte), más el signo.

**`ic_bootstrap(x, y, metodo, B=2000, seed=42)`**
```python
rng = np.random.default_rng(seed)
indices = rng.integers(0, len(x), size=(B, len(x)))   # B filas; cada fila es una remuestra
coefs = np.array([coeficiente(x[i], y[i], metodo)[0] for i in indices])
li, ls = np.nanpercentile(coefs, [2.5, 97.5])
```
- Se remuestrean **índices**, así que cada observación conserva su par (x, y). Si se remuestrearan x y y por separado se rompería la relación.
- **Con reemplazo:** un mismo equipo puede salir varias veces en una remuestra.
- Es el **método de percentiles**: el IC va del percentil 2.5 al 97.5 de los 2,000 coeficientes.
- `nanpercentile` ignora las remuestras en que una variable quedó constante (dan NaN). Los avisos de esas remuestras se silencian con `warnings`.
- Usa un generador propio: con la misma semilla el intervalo sale idéntico (la prueba 4 lo comprueba).

**`correlacion(x, y, metodo)`**: junta todo para el tablero. Usa **Fisher si es Pearson y bootstrap si es Spearman o Kendall**, porque el error estándar 1/√(n−3) está deducido para Pearson.

### 4.6 Supuestos (0.5)

**i. `autocorr_lag1(df, cols)`**
- `pd.Series(df[col]).autocorr(lag=1)` es la correlación de Pearson entre la serie y la misma serie desplazada un lugar: (x₁, x₂), (x₂, x₃)…
- Si los registros son independientes, saber un dato no ayuda a predecir el siguiente y r₁ ≈ 0.
- Criterio: \|r₁\| < 0.15.

**ii. `normalidad(df, cols)`**
- `stats.shapiro` da W y p (H0: la variable es normal). Cumple si p > 0.05.
- La gráfica Q-Q sale de `stats.probplot`: compara los cuantiles observados con los de una normal. Si los puntos siguen la recta, la variable es aproximadamente normal.

**iii. `linealidad(x, y)`**
```python
xc = x - x.mean()                                            # x centrada
modelo_cuadratico = sm.OLS(y, sm.add_constant(np.column_stack([xc, xc**2]))).fit()
c, t, p = params[2], tvalues[2], pvalues[2]                  # coeficiente de xc²
modelo_lineal = sm.OLS(y, sm.add_constant(x)).fit()          # residuos para la gráfica
```
- **Idea:** si al agregar un término x² este sale significativo, hay curvatura. H0: c = 0.
- **¿Por qué centrar x?** Con valores grandes (flujo ≈ 1,200), x y x² están casi perfectamente correlacionadas y el ajuste se vuelve numéricamente inestable. Centrar no cambia c ni su p.
- `sm.add_constant` agrega la columna de unos del intercepto `a`. El índice `[2]` es c porque el orden es [constante, xc, xc²].
- La gráfica de residuos contra ajustados lleva una curva **LOWESS** (suavizado local). Si queda plana cerca de 0, no hay patrón.
- El parámetro `ax=None` permite dibujar dentro de una cuadrícula (los 10 pares en una figura de 2 × 5).

**iv. `homocedasticidad(x, y)`**
- Ajusta y = a + b·x y aplica `het_breuschpagan(modelo.resid, exog)`: hace una regresión de los residuos al cuadrado contra x. Si x explica la varianza de los residuos, hay heterocedasticidad. **Esta prueba decide.**
- De apoyo, **Levene** con `center="median"` compara la varianza de los residuos entre los **terciles** de X. Los terciles se forman con `pd.qcut(rank(method="first"), 3)` para que los empates no dejen grupos vacíos.
- `het_breuschpagan` regresa 4 valores (LM, p de LM, F, p de F); se usan los dos primeros.

**v. `atipicos(df, cols, pares, metodo)`**
```python
z = (x - x.mean()) / x.std(ddof=1)          # z con desviación muestral
marca_z = z.abs() > 3
marca_iqr = (x < q1 - 1.5*iqr) | (x > q3 + 1.5*iqr)
marcas[col] = marca_z | marca_iqr            # se marca si cumple cualquiera de los dos
```
- Regresa `"resumen"` (conteos por variable), `"marcas"` (máscara booleana del mismo tamaño que df) y `"pares"`.
- Con `pares`, recalcula el coeficiente **sin los registros marcados en X o en Y** (`conservar = ~(marcas[a] | marcas[b])`) para ver cuánto cambia.

**vi. `monotonia_cuartiles(x, y)`**
```python
cuartil = pd.qcut(x.rank(method="first"), 4, labels=["Q1","Q2","Q3","Q4"])
tabla = ... .groupby("cuartil").agg(mediana_y=("y", "median"), ...)
diferencias = np.diff(tabla["mediana_y"])
crece, decrece = (diferencias >= 0).all(), (diferencias <= 0).all()
```
- **¿Por qué `rank(method="first")`?** Si X es una ordinal de 4 niveles, `qcut` directo sobre X fallaría por los empates (bordes repetidos). Sobre rangos sin empates siempre salen 4 grupos de tamaño parecido.
- Se permiten medianas iguales (`>=` y `<=`). Si todas son iguales, la dirección es "constante" y sí cumple.

**vii. `empates(df, cols)`**
- `value_counts()` → grupos con más de un dato → pares empatados = Σ t(t−1)/2, donde t es el tamaño de cada grupo.
- Porcentaje = pares empatados / [n(n−1)/2].
- Ejemplo de la prueba 6: [1, 1, 2, 2, 2, 3] tiene 1 + 3 = 4 pares empatados de 15.

### 4.7 Chi cuadrada (0.6)

**`interpretar_v_cramer(v)`**: cortes en 0.07 (pequeño), 0.21 (mediano) y 0.35 (grande). Por debajo de 0.07 es despreciable.

**`chi2_completo(df, var1, var2, orden1, orden2)`**
```python
observada = pd.crosstab(df[var1], df[var2])                    # (+ reindex si hay orden)
prueba = stats.chi2_contingency(observada, correction=False)   # sin Yates
esperada = prueba.expected_freq                                 # E = fila·columna / n
v = sqrt(chi2 / (n * (min(filas, columnas) - 1)))               # V de Cramér
res_est = (O - E) / sqrt(E)                                     # estandarizados
res_aj  = (O - E) / sqrt(E * outer(1 - prop_fila, 1 - prop_col))  # ajustados
```
- **Sin corrección de Yates** porque esa corrección es para tablas de 2 × 2; aquí son de 4 × 3 y 3 × 3.
- **V de Cramér:** χ² crece con n, así que no sirve como tamaño del efecto. V lo divide entre n y el tamaño de la tabla para dejarlo entre 0 y 1.
- **Residuos estandarizados:** dicen cuánto aporta cada celda. La suma de sus cuadrados es exactamente χ² (la prueba 8 lo verifica).
- **Residuos ajustados:** además corrigen por el tamaño de la fila y la columna. Bajo H0 siguen una normal estándar, así que \|r\| > 1.96 señala las celdas que causan la dependencia. El mapa de calor usa estos y pone en negritas los mayores que 1.96.
- `np.outer(a, b)` arma la matriz con todos los productos aᵢ·bⱼ.
- También calcula el % de celdas con frecuencia esperada < 5.

### 4.8 Tabla de decisión y semáforo (0.7)

- **`tabla_decision(filas)`**: recibe una lista de dicts `{par, supuesto, evidencia, cumple, recomendado}` y regresa una tabla con columnas uniformes. Traduce `cumple` a "Cumple" o "No cumple" con `.map({True: ..., False: ...})`. Así las tablas de los cuatro conjuntos se ven iguales.
- **`semaforo_supuestos(df, x, y, metodo, conjunto)`** (tablero):
  - Evalúa la normalidad (Shapiro en X y en Y), la linealidad si es Pearson o la monotonía si no, y la ausencia de atípicos.
  - El color sale de `np.where(cumple, "verde", np.where(requerido, "rojo", "amarillo"))`. **Verde:** se cumple. **Rojo:** no se cumple y el método lo exige. **Amarillo:** no se cumple, pero el método no lo necesita.
  - Las advertencias consultan `ESCALAS`: si la variable es id o nominal, no debe usarse; si es ordinal y el método es Pearson, recomienda Spearman o Kendall.

### 4.9 Pruebas automáticas (0.8)

Son 12 `assert` con casos de resultado conocido:
1. Relación perfecta: los tres coeficientes dan 1 (y −1 si es inversa).
2. Spearman es igual a Pearson aplicado a los rangos promedio.
3. Fisher coincide con el cálculo a mano para r = 0.5 y n = 28 (EE = 1/5).
4. El bootstrap es reproducible.
5. La magnitud respeta los cortes de la práctica.
6. El conteo de empates es correcto.
7. La monotonía acepta una ordinal creciente y rechaza una U.
8. `chi2_completo` coincide con scipy, V está entre 0 y 1 y la suma de los residuos al cuadrado es χ².
9. Una serie que alterna tiene r₁ ≈ −1.
10. La linealidad detecta una U.
11. La limpieza quita exactamente 1 duplicado y 1 faltante.
12. Un valor muy alejado queda marcado como atípico y los demás no.

**Para qué sirven:** comprueban que las funciones calculan bien **antes** de usarlas con los datos reales.

---

## 5. Bloque A: Pearson, secado de lotes (Melanie)

### Qué se hizo
- **Limpieza:** 157 → 154 (3 duplicados: L037, L048 y L066) → **150** (4 faltantes, uno por variable).
- **Variables:** las 5 cuantitativas (temperatura, flujo, humedad, tiempo y consumo), es decir, 10 pares. `id_lote` y `turno` no entran.
- **EDA:** las 5 variables son casi simétricas (asimetría de −0.26 a 0.11) y su curtosis está cerca de 0. Los turnos están balanceados.

### Supuestos

| Supuesto | Resultado |
|---|---|
| i | Falla solo la humedad (r₁ = −0.215) → precaución en sus 4 pares |
| ii | Las 5 son normales (p ≥ 0.557) |
| iii | Los 10 pares son lineales (p mínimo 0.114) |
| iv | Los 10 cumplen con Breusch-Pagan; Levene discrepa en flujo–humedad (p = 0.042), pero decide BP |
| v | 2 valores marcados por IQR: humedad 10.7 (L015) y tiempo 155 (L107) → 7 pares no cumplen |

**Regla de recomendación y función `es_influyente`:**
```python
def es_influyente(r_original, r_sin, n_sin):
    def p(r, n): return 2 * stats.t.sf(abs(r*np.sqrt((n-2)/(1-r**2))), n-2)
    cambia_magnitud = interpretar_magnitud(r_original) != interpretar_magnitud(r_sin)
    cambia_significancia = (p(r_original, nA) < ALFA) != (p(r_sin, n_sin) < ALFA)
    return cambia_magnitud or cambia_significancia
```
- Un atípico es **influyente** si al quitarlo cambia la clase de magnitud o la decisión de significancia.
- `stats.t.sf` es la cola superior de la t (1 − FDA); se multiplica por 2 porque la prueba es bilateral.
- Se recomienda **Pearson** si ii, iii y iv se cumplen y no hay atípicos influyentes; si no, **Spearman**.
- **Resultado:** Pearson en 9 pares. En **tiempo–consumo** se recomienda Spearman, porque sin L107 r pasa de −0.175 (p = 0.032) a −0.134 (p = 0.104) y deja de ser significativa.

### Resultados del punto 3
- **3a:** 8 de 10 pares significativos. Los no significativos son temperatura–humedad (r = 0.098) y flujo–humedad (r = −0.059).
- **El más fuerte:** humedad–tiempo, **r = 0.676**, con r² = 45.7 % e IC [0.578, 0.755].
- **El tiempo baja** con el flujo (−0.556) y con la temperatura (−0.454). **El consumo sube** con la temperatura (0.558), el flujo (0.480) y la humedad (0.350).
- **3b:** tabla con IC de Fisher, r² y magnitud. Solo los dos pares no significativos tienen un IC que contiene el 0.
- **3c, registro artificial (120 °C, 400 min):**

| | Original | Con el registro |
|---|---|---|
| r de Pearson | −0.454 (moderada) | **−0.203** (débil), cambia 55 % |
| ρs de Spearman | −0.437 | −0.408, cambia 6.5 % |

  - El punto está a z = 5.8 y 5.3 de la media y va en contra de la tendencia.
  - **Pearson cambia mucho** porque usa los valores: el producto (xᵢ − x̄)(yᵢ − ȳ) de ese punto es enorme y positivo, y además infla las varianzas.
  - **Spearman casi no cambia** porque en rangos el punto solo es el lugar 151.
  - El registro se agrega a una **copia** con `pd.concat` (`dfA_artificial`), así que `dfA_limpio` no se modifica.

---

## 6. Bloque B: Spearman, mantenimiento (Santiago)

### Qué se hizo
- **Limpieza:** 188 → 185 (3 duplicados) → **180** (5 faltantes).
- `paros_anuales` y `calificacion_estado` se convierten a `int` con `astype`. Se habían leído como float solo porque tenían un NaN.
- **Variables:** 4 cuantitativas y la ordinal `calificacion_estado`, es decir, 10 pares. La ordinal sí entra porque Spearman solo necesita orden.
- **EDA:** todas tienen cola larga a la derecha (asimetría de 1.08 a 9.16). La curtosis de la vibración es 44 y la del costo 97. Hay dos equipos extremos, **E036 y E122** (los más antiguos).

### Supuestos (solo i, v, vi y vii, porque Spearman no necesita ii a iv)

| Supuesto | Resultado |
|---|---|
| i | Las 5 cumplen (\|r₁\| máximo 0.135) |
| v | Muchos marcados por IQR (12 en vibración y 12 en costo) porque las colas son largas → no cumple en los 10 pares, pero ρs cambia poco |
| vi | Los 10 son monótonos (6 crecientes y 4 decrecientes con la calificación) |
| vii | Las 5 tienen empates (calificación 23.6 %, paros 11.4 %) → rangos promedio |

- **Recomendación:** Spearman en los 10 pares. Lleva cautela en antigüedad–calificación y vibración–calificación, que pasan de "fuerte" a "moderada" sin los atípicos (estaban apenas arriba de 0.60).
- Aquí "influyente" solo revisa el cambio de magnitud.

### Resultados del punto 4
- **4a:** los 10 pares son significativos. El más fuerte es antigüedad–vibración (**ρs = 0.876**, muy fuerte). Todos los pares con la calificación son negativos.
- **4b, ρs a mano con dos fórmulas:**
```python
rx, ry = df[x].rank(), df[y].rank()                          # rangos promedio
rho_1 = (dx*dy).sum() / np.sqrt((dx**2).sum() * (dy**2).sum())   # Pearson sobre rangos
rho_2 = 1 - 6 * (d**2).sum() / (n*(n**2 - 1))                     # fórmula simplificada
```

| Par | Fórmula 1 | Fórmula 2 |
|---|---|---|
| antigüedad–vibración (casi sin empates) | 0.8763 | 0.8763 |
| paros–calificación (muchos empates) | **−0.457** (igual que scipy) | **−0.397** |

  - La fórmula 2 supone rangos 1…n sin repetir. Con esa condición, la suma de cuadrados de los rangos siempre vale n(n²−1)/12 = 485,985.
  - Con empates esa suma baja: en la calificación es el 93.6 % de ese valor (Tabla B.17), así que la fórmula 2 falla. **La fórmula 1 siempre es correcta.**
- **4c, bootstrap:** se hizo en los 10 pares. Ningún IC contiene el 0. El más angosto es antigüedad–vibración [0.831, 0.912]; los más anchos son los de relaciones débiles.
- **4d, r contra ρs:** tienen el mismo signo en los 10 pares.
  - **ρs > r** en las relaciones curvas, por ejemplo antigüedad–costo (0.775 contra 0.657) y costo–calificación (0.553 contra 0.374).
  - **r > ρs** en vibración–costo (0.857 contra 0.726): los dos extremos van a favor de la tendencia y "estiran" la nube.
- **Logaritmo:** ρs **no cambia** (0.8763 → 0.8763) porque log es creciente y no altera el orden (la columna `mismos_rangos` es `True`). r **sube** (0.815 → 0.919 y 0.657 → 0.845) porque el logaritmo endereza la curva y acerca los extremos. A esto se le llama **invarianza a transformaciones monótonas**.

---

## 7. Bloque C: Kendall, inspección de puentes (Ricardo)

### Qué se hizo
- **Limpieza:** 65 → 63 (2 duplicados) → **60** (3 faltantes).
- **Codificación (1b):**
```python
codigosC[col] = {categoria: k for k, categoria in enumerate(ORDEN_C[col], start=1)}
dfC_limpio[col] = dfC_texto[col].map(codigosC[col]).astype(int)
```
  - Muy bueno = 1 … Crítico = 5; Baja = 1 … Urgente = 4; Bajo = 1 … Alto = 3.
  - Un código mayor siempre significa "más" (peor estado, más urgencia), así que τ > 0 se lee como "suben juntas".
  - `dfC_texto` guarda las etiquetas para tablas y gráficas; `dfC_limpio` guarda los códigos.
- **EDA:** frecuencias concentradas en las categorías centrales. Mapas de calor por par con `pd.crosstab(...).reindex(ORDEN_C)`: estado–prioridad forma una diagonal casi perfecta.

### Supuestos

| Supuesto | Resultado |
|---|---|
| i | Fallan tráfico (−0.182) y antigüedad (−0.156) → precaución en 5 de 6 pares |
| v | IQR marca los 4 "Crítico" y **28 de tráfico**: como Q1 = Q3 = Medio, IQR = 0 y todo lo que no sea Medio queda fuera. Son categorías válidas, no errores. Sin ellos el τb con tráfico da NaN (la variable queda constante) |
| vi | 5 de 6 cumplen; tráfico–antigüedad cambia de dirección (3, 3, 2, 3) |
| vii | Todas tienen empates (28 % a 38 %) → **tau-b** |

- **Recomendación:** Kendall τb en los 6 pares, con cautela en tráfico–antigüedad.

### Resultados del punto 5
- **5a:** τb = (n_c − n_d) / √((n₀ − n₁)(n₀ − n₂)), donde n_c y n_d son los pares concordantes y discordantes.
  - 4 de 6 pares significativos. **Estado–prioridad τb = 0.679** (fuerte) y estado–antigüedad 0.472.
  - No significativos: estado–tráfico y tráfico–antigüedad.
- **5b, τb contra τc** (estado 5 × prioridad 4):
  - τb = 0.679 y τc = 0.640, **con el mismo p**, porque comparten el numerador n_c − n_d.
  - **τc es más apropiado en tablas rectangulares:** τb solo llega a ±1 en tablas cuadradas, y τc corrige por el tamaño de la tabla (m = min(filas, columnas) = 4).
  - **¿Por qué no tau-a?** Divide entre todos los pares, incluidos los empatados, así que con muchos empates subestima la asociación.
  - En el código basta cambiar `variant="b"` por `variant="c"` en `stats.kendalltau`.
- **5c, τb contra ρs:** mismo signo y mismo orden, pero **ρs > τb** en los 6 pares (1.09 a 1.19 veces). Son escalas distintas: τb cuenta pares que concuerdan o no, y ρs pesa más los desacuerdos grandes.
- **5d, codificación alfabética:**
```python
alfabetico = {cat: k for k, cat in enumerate(sorted(ORDEN_C[col]), start=1)}
```
  - Bueno = 1, Crítico = 2, Malo = 3, Muy bueno = 4, Regular = 5.
  - τc pasa de **0.640 a −0.010** (p = 0.92): la asociación desaparece e incluso cambia de signo.
  - **Por qué:** Kendall solo usa el orden. Con un orden incorrecto, pares que eran concordantes se vuelven discordantes.
  - **Lección:** nunca codificar ordinales con `LabelEncoder` o `factorize`, que ordenan alfabéticamente.
  - Las columnas `_alfa` se agregan a `dfC_texto` para no alterar `dfC_limpio`, que usa el tablero.

---

## 8. Bloque D: Chi cuadrada, paros por falla (Magaly)

### Unificación de categorías (1c): `normalizar_texto` y `unificar_categorias`
```python
texto = " ".join(str(valor).split()).lower()      # quita espacios sobrantes y pasa a minúsculas
texto = unicodedata.normalize("NFKD", texto)       # "á" → "a" + acento suelto
return "".join(ch for ch in texto if unicodedata.category(ch) != "Mn")   # quita los acentos
```
- Así se obtiene una **llave** (`" HIDRÁULICA "` → `"hidraulica"`).
- Se arma `equivalencias = {llave: forma oficial}` con `CATEGORIAS_D` y se traduce cada valor.
- Si una llave no corresponde a ninguna categoría oficial, se lanza `raise ValueError` en lugar de inventar una categoría nueva.
- `set(llaves) - set(equivalencias)` es una resta de conjuntos: deja las llaves desconocidas.
- **Resultado:** el turno pasó de 12 formas escritas a 3 categorías y el tipo de falla de 16 a 4.
- **Se unifica ANTES de quitar duplicados**, porque dos filas que solo difieren en cómo se escribió la categoría se vuelven duplicados exactos después de unificar.
- **Limpieza:** 428 → 425 → **420**. Al final hay `assert` que comprueban que no quedan faltantes, duplicados ni categorías fuera del catálogo.

### EDA
- L1 y L2 concentran casi el 80 % de los paros. Los turnos están parejos. Control es el tipo de falla menos común (12.9 %).
- La duración tiene asimetría 1.29 (cola derecha).
- **`contingencia()`:** `crosstab` + `reindex` en el orden del Anexo + totales. Los porcentajes por columna salen de `100 * conteos / conteos.sum(axis=0)`.
- **`barras_apiladas()`:** cada segmento se dibuja con `bottom=base` y luego `base += valores`, por eso se "apilan".

### Supuestos (solo i, v y la condición de frecuencias esperadas)
- **i con variables indicadoras:** las nominales no tienen números, y asignar L1 = 1, L2 = 2… sería arbitrario. Por eso `pd.get_dummies` crea una columna 0/1 por categoría y se calcula r₁ de cada una. Una variable cumple si todas sus indicadoras cumplen. **Todas cumplen** (máximo 0.084).
- **v:** solo aplica a la duración (es la única numérica). Se marcan 11 paros de más de 70 min. Sin ellos se recalcula χ² y **ninguna decisión cambia**. `~marcadosD` invierte la máscara.
- **Frecuencias esperadas ≥ 5:** se cumplen en los 3 pares (la mínima es 12.21, en Control–L3). La aproximación χ² es válida y no hace falta la prueba exacta de Fisher.

### Resultados del punto 6

| Par | χ² | gl | p | V de Cramér | Decisión |
|---|---|---|---|---|---|
| tipo_falla – línea | 27.14 | 6 | 0.00014 | 0.180 (pequeño) | **Hay asociación** |
| tipo_falla – turno | 3.14 | 6 | 0.792 | 0.061 (despreciable) | Independientes |
| línea – turno | 2.58 | 4 | 0.630 | 0.056 (despreciable) | Independientes |

- gl = (r − 1)(c − 1): 3·2 = 6 y 2·2 = 4.
- **Residuos ajustados > 1.96 en tipo de falla–línea:** Mecánica en L1 (+3.49), Hidráulica en L3 (+3.55), Eléctrica en L2 (+2.48) y Eléctrica en L3 (−2.47). Cada línea tiene su tipo de falla característico.

### Permutaciones (6d)
```python
def chi2_rapido(codigos_fila, codigos_col, n_filas, n_cols):
    observada = np.bincount(codigos_fila*n_cols + codigos_col,
                            minlength=n_filas*n_cols).reshape(n_filas, n_cols)
    esperada = np.outer(observada.sum(axis=1), observada.sum(axis=0)) / n
    return ((observada - esperada)**2 / esperada).sum()
```
- **Truco de `bincount`:** cada par (fila, columna) se convierte en un solo número, `fila·n_cols + columna`. `bincount` cuenta cuántas veces sale cada número y `reshape` lo acomoda como tabla. Es mucho más rápido que `crosstab` dentro de un ciclo de 10,000 vueltas.
- **`prueba_permutaciones`:**
  - Revuelve con `rng.permutation` la columna de la segunda variable. Eso rompe la relación pero conserva los totales; es decir, simula H0.
  - Calcula χ² 10,000 veces.
  - **p = (k + 1)/(B + 1)**, donde k es cuántos χ² permutados son ≥ el observado. El +1 cuenta los datos reales como una permutación más y evita un p = 0.
  - El `- 1e-9` en la comparación hace que los empates numéricos cuenten como "iguales".
  - Un `assert` comprueba que el χ² rápido coincide con el de `chi2_completo`.
- **Resultado:** las decisiones coinciden en los 3 pares (0.0001 contra 0.0002; 0.792 contra 0.791; 0.630 contra 0.635). En tipo de falla–línea solo 1 de 10,000 permutaciones alcanzó el χ² observado. El histograma de los χ² permutados sigue la curva χ² teórica.

---

## 9. Comparativa (punto 7, Ricardo)

- **7a:** con `coeficiente()` se calculan r, ρs y τb en los 10 pares de B. Se usa la misma función para que las diferencias vengan del método y no del cálculo.
- **7b, similitudes:** mismo signo en los 10 pares; los 30 coeficientes son significativos; ρs y τb ordenan los pares igual.
- **7b, diferencias y causas:**
  - **Escala:** τb siempre es el menor (ρs ≈ 1.25 a 1.35 veces τb en B).
  - **Atípicos:** inflan r en vibración–costo.
  - **No linealidad:** r < ρs en antigüedad–costo.
  - **Ordinal con empates:** r subestima en costo–calificación.
  - **Tamaño de muestra:** n = 180 en B contra n = 60 en C.
- **7c, significancia contra relevancia:**
  - Temperatura–flujo es significativa, pero solo explica el 4.3 % de la varianza.
  - **Comparaciones múltiples:** con 10 pruebas, la probabilidad de al menos un falso positivo es 1 − 0.95¹⁰ = 0.40.
  - **Bonferroni** pide p < α/k (0.005 en A y B, 0.0083 en C). Con ella dejarían de ser significativos temperatura–flujo y tiempo–consumo (A), y prioridad–tráfico y prioridad–antigüedad (C).
  - Los IC son más angostos con mayor n y relaciones más fuertes.
- **7d, vibración y costo:** correlacionan (ρs = 0.726), pero la **antigüedad es una variable de confusión**: los equipos viejos vibran más y cuestan más. Correlación no implica causalidad.
- **7e, qué usar en cada caso:**
  - Pearson: cuantitativas que cumplen los supuestos.
  - Spearman: asimetría, atípicos o relaciones curvas.
  - Kendall τb: ordinales con muchos empates o muestras pequeñas (τc si la tabla es rectangular).
  - Chi² con V de Cramér: dos nominales.
  - Ninguno: identificadores.

---

## 10. Tablero interactivo (punto 8, Magaly): cómo explicarlo

### 10.1 La idea en una frase

> "El tablero no calcula nada nuevo: tiene menús que, cada vez que cambian, llaman a las mismas funciones del Bloque 0 (`correlacion`, `semaforo_supuestos` y `chi2_completo`) con los datos limpios, y dibujan el resultado como una sola imagen."

Por eso sus números coinciden con los del reporte. Por ejemplo, el ρs = 0.8763 de la T.2 es el mismo de la Tabla B.15.

### 10.2 Las tres celdas del tablero

| Celda | Sección | Qué contiene |
|---|---|---|
| **209** | T.1 | Los datos del tablero y las funciones que **dibujan** los paneles. No muestra nada por sí sola. |
| **211** | T.2 | Los **menús**, las funciones que reaccionan a ellos, las pestañas y el `display(tablero)`. |
| **213** | T.3 | La **evidencia**: llama a las funciones de dibujo con selecciones fijas y guarda las figuras T.1 a T.5. |

**¿Por qué están separadas?** Las funciones de dibujo (209) no dependen de los menús (211). Por eso la celda 213 puede llamarlas sin menús y generar la evidencia que se ve aunque el notebook no esté en ejecución.

### 10.3 Celda 209: datos y funciones de dibujo

| Línea | Código | Qué hace |
|---|---|---|
| 13–15 | `import ipywidgets as widgets`, `clear_output`, `FancyBboxPatch` | Librerías de menús, de borrado de salida y de rectángulos redondeados |
| 19 | `DATOS_TABLERO = {"A": (dfA_limpio, colsA), ...}` | Para cada conjunto: su DataFrame limpio y las variables válidas. Solo A, B y C, porque D no tiene correlaciones. En C se usan las ordinales **ya codificadas** |
| 21 | `COLOR_SEMAFORO = {"verde": ..., "amarillo": ..., "rojo": ...}` | Colores de los círculos del semáforo |
| 24 | `def formato_p(p)` | Escribe "< 0.0001" si p es muy chico; si no, 4 decimales |
| 35 | `def dibujar_tarjeta(ax, titulo, valor, detalle)` | Dibuja una tarjeta: rectángulo redondeado (línea 46), título chico (48), valor grande en negritas (49) y detalle gris (50) |
| 53 | `def dibujar_texto_recuadro(ax, lineas, fondo)` | Recuadro de color con texto (las advertencias) |
| 66 | `def dibujar_tabla(ax, tabla, titulo, decimales)` | Dibuja un DataFrame como tabla de texto (observada y esperada de Chi²) |
| **90** | `def panel_correlacion(conjunto, x, y, metodo)` | Arma el panel completo de correlación (8b, 8c y 8d) |
| **197** | `def panel_chi2(var_fila, var_col)` | Arma el panel completo de Chi² (8e) |

**Dentro de `panel_correlacion` (celda 209):**

| Línea | Código | Qué hace |
|---|---|---|
| 100 | `df, cols = DATOS_TABLERO[conjunto]` | Toma los datos del conjunto elegido |
| **101** | `res = correlacion(df[x], df[y], metodo)` | **Cálculo** del coeficiente, p, IC, n y magnitud (Bloque 0) |
| **102** | `sem = semaforo_supuestos(df, x, y, metodo, conjunto)` | **Cálculo** del semáforo y las advertencias (Bloque 0) |
| 107 | `alto_advertencias = ...` | El recuadro de advertencias crece según cuántas haya |
| 110 | `fig = plt.figure(figsize=(10, 12.5))` | Crea la figura vacía |
| **112** | `rejilla = fig.add_gridspec(5, 12, ...)` | Divide la figura en **5 filas × 12 columnas** |
| 116–121 | `dibujar_tarjeta(fig.add_subplot(rejilla[0, 0:3]), ...)` ×4 | Las 4 tarjetas de la fila 0; cada una ocupa 3 columnas |
| 124–128 | `ax_adv = ...`; `if sem["advertencias"]:` | Fila 1: recuadro **rojo** con ⚠ si hay advertencias; si no, **verde** con ✔ |
| 131–150 | `ax_sem = ...`, `ax_sem.scatter(..., color=COLOR_SEMAFORO[fila.color])` | Fila 2: el semáforo, un renglón por supuesto con su círculo de color, más la leyenda de colores |
| 155–157 | `ax1`, `ax2`, `ax3 = fig.add_subplot(rejilla[...])` | Los recuadros de las 3 gráficas |
| 158–163 | `rng = ...`; `def desplazar(var)` | Desplazamiento de ±0.15 **solo para dibujar** las ordinales, para que los puntos no queden encimados |
| 166 | `ax1.scatter(desplazar(x), desplazar(y), ...)` | Dispersión con los valores originales |
| 171–178 | `if metodo == "spearman": ax2.scatter(df[x].rank(), df[y].rank(), ...)` / `else:` mensaje | Dispersión de **rangos** solo con Spearman |
| 182 | `matriz = df[cols].corr(method=metodo)` | Matriz del conjunto con el método elegido |
| 183 | `ax3.imshow(..., cmap=CMAP_DIVERGENTE, vmin=-1, vmax=1)` | Mapa de calor de la matriz |
| 194 | `return fig` | Regresa la figura; no la muestra |

**Dentro de `panel_chi2` (celda 209):**

| Línea | Código | Qué hace |
|---|---|---|
| **207** | `res = chi2_completo(dfD_limpio, var_fila, var_col, orden1=..., graficar=False)` | **Cálculo** de la prueba (Bloque 0); `graficar=False` porque el dibujo lo hace este panel |
| 212 | `rejilla = fig.add_gridspec(3, 12, ...)` | **3 filas × 12 columnas** |
| 216–219 | 4 × `dibujar_tarjeta(...)` | Tarjetas de χ², gl, p y V de Cramér |
| 222–223 | 2 × `dibujar_tabla(...)` | Tablas observada (izquierda) y esperada (derecha) |
| 226–229 | `ax = ...`; `resid = res["residuos_ajustados"]`; `imshow(...)` | Mapa de calor de residuos ajustados |
| 238 | `fontweight="bold" if abs(v) > 1.96 else "normal"` | Negritas en las celdas significativas |

### 10.4 Celda 211: menús y cómo reaccionan

| Línea | Código | Qué hace |
|---|---|---|
| 11 | `sel_conjunto = widgets.Dropdown(...)` | Menú desplegable de conjunto (A, B o C) |
| 13 | `sel_metodo = widgets.ToggleButtons(...)` | Tres botones: Pearson, Spearman y Kendall |
| 14–15 | `sel_x`, `sel_y = widgets.Dropdown(...)` | Menús de X y de Y (empiezan vacíos) |
| 16 | `salida_corr = widgets.Output()` | Área donde se dibuja el panel |
| 19 | `def actualizar_variables(cambio=None)` | Al cambiar el conjunto, llena X y Y con sus variables (líneas 27–28) |
| 31 | `def actualizar_correlacion(cambio=None)` | Redibuja el panel de correlación |
| 38–39 | `with salida_corr: clear_output(wait=True)` | Borra el dibujo anterior dentro del área de salida |
| 42–44 | `if sel_x.value == sel_y.value: print(...)` | Si X = Y, avisa en lugar de calcular |
| 45–46 | `panel_correlacion(...)`; `plt.show()` | Dibuja y muestra |
| 50–53 | `sel_fila`, `sel_col`, `salida_chi2` | Menús y área de la pestaña Chi² |
| 56 | `def actualizar_chi2(cambio=None)` | Igual, para Chi² (llama a `panel_chi2` en la línea 68) |
| **73** | `sel_conjunto.observe(actualizar_variables, names="value")` | **Conexión:** si cambia el conjunto, se recargan X y Y |
| **74–75** | `menu.observe(actualizar_correlacion, names="value")` | Si cambia cualquier menú de correlación, se redibuja |
| **76–77** | `menu.observe(actualizar_chi2, names="value")` | Si cambia un menú de Chi², se redibuja |
| 81–83 | `pestana_corr = widgets.VBox([...])`, `pestana_chi2 = ...` | Acomodo: `VBox` apila hacia abajo y `HBox` pone lado a lado |
| 84–86 | `tablero = widgets.Tab(...)`; `set_title(...)` | Las dos pestañas con su nombre |
| 88–90 | `actualizar_variables()`, `actualizar_correlacion()`, `actualizar_chi2()` | Dibujan el primer resultado al abrir |
| 91 | `display(tablero)` | Muestra el tablero |

**El parámetro `cambio=None`:** cuando un menú cambia, `observe` llama a la función y le pasa un diccionario con el valor viejo y el nuevo. Las funciones no lo usan, porque leen directamente `sel_x.value`, etc. Se pone `=None` para poder llamarlas también a mano, sin argumentos (líneas 88–90).

**Flujo de un clic, para explicarlo en voz alta:**
```
La usuaria cambia el método a "Spearman"
  → observe (línea 75) detecta el cambio en sel_metodo
  → llama a actualizar_correlacion (línea 31)
      → clear_output borra el panel anterior (línea 39)
      → panel_correlacion("B", "antiguedad_anios", "vibracion_mm_s", "spearman")   (línea 45)
          → correlacion(...)          → coeficiente, p, IC bootstrap, n   (celda 209, línea 101)
          → semaforo_supuestos(...)   → colores y advertencias            (celda 209, línea 102)
          → dibuja tarjetas, advertencias, semáforo, dispersión, rangos y matriz
      → plt.show() lo muestra dentro de salida_corr (línea 46)
```

### 10.5 Celda 213: evidencia con selecciones fijas

| Línea | Código | Qué hace |
|---|---|---|
| 10–15 | `EJEMPLOS = [(1, "A", ...), ...]` | Las 4 selecciones de correlación: número de figura, conjunto, X, Y, método y qué demuestra |
| 16–17 | `for ... in EJEMPLOS: fig = panel_correlacion(...)` | Llama a la misma función que usan los menús |
| 19 | `fig.suptitle(...)` | Pone el título "Figura T.n" |
| 22 | `guardar_figura(fig, ...)` | La guarda en `figuras/` (función del Bloque 0) |
| 25–29 | `fig = panel_chi2("tipo_falla", "linea_produccion")` … | La figura T.5 de Chi² |

**¿Por qué existe esta celda?** Los menús de `ipywidgets` solo funcionan con un kernel en ejecución. En GitHub, Drive o en el notebook guardado no se ven. Como todo el panel es una imagen de matplotlib, estas figuras sí se ven en cualquier visor.

### 10.6 Cómo explicarlo visualmente

**Pestaña Correlación: de arriba abajo** (esta es la cuadrícula `rejilla`, de 5 filas × 12 columnas):
```
┌──────────────┬──────────────┬──────────────┬──────────────┐
│ Coeficiente  │   Valor p    │   IC 95 %    │      n       │  fila 0: tarjetas (8b)
│ + magnitud   │ + ¿signific.?│ + método IC  │              │
├──────────────┴──────────────┴──────────────┴──────────────┤
│ ⚠ advertencias (rojo)   o   ✔ método adecuado (verde)     │  fila 1 (8d)
├────────────────────────────────────────────────────────────┤
│ ● Normalidad   | evidencia | ¿lo exige?   + leyenda        │  fila 2: semáforo (8d)
│ ● Lineal./Monot.                                           │
│ ● Sin atípicos                                             │
├─────────────────────────────┬──────────────────────────────┤
│ Dispersión X contra Y       │ Dispersión de rangos         │  fila 3 (8b)
│ (valores originales)        │ (solo con Spearman)          │
├─────────────────────────────┴──────────────────────────────┤
│          Mapa de calor de la matriz del conjunto           │  fila 4 (8c)
└────────────────────────────────────────────────────────────┘
```
Arriba de todo están los menús: Conjunto y Método en un renglón, X y Y en otro (8a).

**Qué decir de cada parte:**
1. **Tarjetas (8b):** el coeficiente con su magnitud (muy débil … muy fuerte), el valor p con "significativo o no", el IC de 95 % con el método que se usó (z de Fisher en Pearson; bootstrap de 2,000 remuestras con semilla 42 en Spearman y Kendall) y n.
2. **Advertencias (8d):** aparecen si el método no es adecuado para la **escala** de las variables (Pearson con una ordinal, o una nominal o un identificador) o si Pearson no cumple algún supuesto que exige.
3. **Semáforo (8d):** un renglón por supuesto con su evidencia. **Verde:** se cumple. **Amarillo:** no se cumple, pero este método no lo exige (por ejemplo, la normalidad en Spearman). **Rojo:** no se cumple y el método sí lo exige. La columna "¿Lo exige?" explica por qué sale amarillo o rojo.
4. **Dispersión (8b):** los datos tal cual. En variables ordinales los puntos se mueven un poquito (±0.15) solo para que no queden encimados; el cálculo usa los valores reales.
5. **Dispersión de rangos (8b):** solo con Spearman. Muestra lo que "ve" Spearman: cada dato se cambia por su lugar (1, 2, …, n). Con otro método aparece un mensaje en su lugar.
6. **Matriz (8c):** todos los pares del conjunto con el método elegido. Rojo = positiva, azul = negativa, gris = cerca de 0, siempre en la escala de −1 a 1.

**Pestaña Chi cuadrada (cuadrícula de 3 filas × 12 columnas):**
```
┌──────────┬──────────┬──────────────────┬──────────────────┐
│    χ²    │    gl    │     Valor p      │   V de Cramér    │  tarjetas
│  (n)     │ (r−1)(c−1)│ + decisión H0   │ + interpretación │
├──────────┴──────────┴──────┬───────────┴──────────────────┤
│ Tabla observada            │ Tabla esperada bajo H0        │  tablas
├────────────────────────────┴──────────────────────────────┤
│   Mapa de residuos ajustados (negritas si |r| > 1.96)      │  mapa
└────────────────────────────────────────────────────────────┘
```
- **Qué decir:** "Arriba, el resultado de la prueba: χ², grados de libertad, valor p con la decisión y la V de Cramér con su tamaño de efecto. En medio, lo que pasó (observada) contra lo que pasaría si no hubiera relación (esperada). Abajo, qué celdas causan la diferencia: rojo = más paros de los esperados, azul = menos; las negritas son las significativas."

### 10.7 Las cinco figuras de evidencia, una por una

| Figura | Selección | Qué se ve | Qué demuestra |
|---|---|---|---|
| **T.1** | A, Pearson, temperatura–tiempo | r = −0.4539 (moderada negativa), p < 0.0001, IC [−0.573, −0.317] por Fisher, n = 150. Semáforo: normalidad y linealidad en verde, "sin atípicos" en **rojo** (1 dato marcado). Advertencia: "considera Spearman". Recuadro de rangos con mensaje | Pearson con todos sus supuestos revisados |
| **T.2** | B, Spearman, antigüedad–vibración | ρs = 0.8763 (muy fuerte), IC bootstrap [0.831, 0.912], n = 180. Recuadro verde "método adecuado". Normalidad y atípicos en **amarillo** (no se cumplen, pero Spearman no los exige) y monotonía en verde. La dispersión es curva y con 2 puntos extremos; **la de rangos es una nube recta** | Por qué Spearman funciona aquí: en rangos la relación se ve lineal |
| **T.3** | C, Kendall, estado–prioridad | τb = 0.6787 (fuerte), IC bootstrap [0.528, 0.793], n = 60. Recuadro verde. Normalidad y atípicos en amarillo; monotonía en verde. Los puntos forman columnas por categoría (ligeramente desplazados) | Kendall con ordinales codificadas |
| **T.4** | C, **Pearson**, estado–prioridad | r = 0.7643. **Tres advertencias:** las dos variables son ordinales ("usa Spearman o Kendall") y no se cumplen los supuestos de Pearson. Normalidad y atípicos en **rojo** | El tablero detecta un método inadecuado para la escala. Se compara con la T.3: mismo par, método correcto contra incorrecto |
| **T.5** | Chi², tipo de falla × línea | χ² = 27.14, gl = 6, p = 0.0001 ("se rechaza H0"), V = 0.180 (pequeño). En el mapa, en negritas: Mecánica–L1 (+3.49), Eléctrica–L2 (+2.48), Eléctrica–L3 (−2.47) e Hidráulica–L3 (+3.55) | Sección 8e completa |

**Pregunta trampa probable sobre la T.1:** "¿Por qué el tablero dice 'considera Spearman' si en el Bloque A recomendaron Pearson para temperatura–tiempo?"
- El semáforo aplica el **criterio estricto**: si hay **cualquier** dato marcado, "sin atípicos" sale en rojo (celda 35, línea 42 en adelante). La advertencia sale de la celda 35, **línea 61**: si es Pearson y falla linealidad o atípicos, agrega "considera Spearman".
- La tabla de decisión del Bloque A va un paso más allá: revisa si el atípico es **influyente** (`es_influyente`, celda 67, línea 17). En este par, quitar el lote L107 mueve r de −0.454 a −0.439, sin cambiar magnitud ni significancia, así que se mantiene Pearson.
- **Respuesta corta:** el semáforo es una **alerta rápida**; la decisión final es la de la tabla de decisión, que evalúa la influencia del atípico.

### 10.8 Si te piden usarlo en vivo

1. Ejecuta todo el notebook con el kernel **practica03** (Run All). El tablero necesita que las celdas anteriores ya hayan corrido.
2. Baja a la sección **T.2** (celda 211). Ahí aparecen las dos pestañas.
3. **Demostración sugerida para correlación:**
   - **Conjunto B, Pearson, antigüedad–vibración:** semáforo en rojo y advertencia.
   - **Cambia a Spearman:** el recuadro se pone verde, aparece la dispersión de rangos y los rojos pasan a amarillo.
   - **Conjunto C, Pearson:** aparecen las advertencias de "es ordinal".
   - **Pon X = Y:** sale el aviso "Elige dos variables distintas".
4. **Pestaña Chi cuadrada:**
   - **tipo de falla × línea:** significativo, con residuos en negritas.
   - **tipo de falla × turno:** no significativo, sin negritas.
5. Si los menús no aparecen, ejecuta otra vez la celda 211.

---

## 11. Preguntas probables: "¿dónde está…?"

Las respuestas dan la **celda y la línea**. Para llegar rápido usa `Ctrl+F` con el texto del código.

**Bloque 0**
- **¿Dónde se define el nivel de significancia?** Celda 4, línea 31: `ALFA = 0.05`.
- **¿Dónde se fija la semilla?** Celda 4, línea 30: `SEED = 42`. Se usa en `ic_bootstrap` (celda 20), en `prueba_permutaciones` (celda 196) y en el tablero (celda 209, línea 158).
- **¿Dónde está el umbral de autocorrelación?** Celda 4, línea 32: `UMBRAL_AUTOCORR = 0.15`.
- **¿Dónde se dice qué variable es nominal u ordinal?** Celda 4, línea 58: `ESCALAS = {...}`.
- **¿Dónde está el orden de las categorías del conjunto C?** Celda 4, línea 74: `ORDEN_C = {...}`.
- **¿Dónde se cargan los CSV?** Celda 6: `def cargar_datos` en la línea 11 y `dfA, dfB, dfC, dfD = ...` en la línea 26.
- **¿Dónde se quitan los duplicados y los faltantes?** Celda 11 (`limpiar`), líneas 23 y 25.
- **¿Dónde se calcula el coeficiente de Pearson / Spearman / Kendall?** Celda 16 (`coeficiente`), líneas 27, 29 y 31.
- **¿Dónde se elige tau-b?** Celda 16, línea 31: `variant="b"`.
- **¿Dónde se arma la matriz de correlación?** Celda 17, `def matriz_corr` en la línea 11.
- **¿Dónde está la transformación z de Fisher?** Celda 18, línea 21: `np.arctanh(...)`.
- **¿Dónde están los cortes de "débil", "moderada", etc.?** Celda 19 (`interpretar_magnitud`).
- **¿Dónde se generan las 2,000 remuestras del bootstrap?** Celda 20, línea 26: `rng.integers(0, len(x), size=(B, len(x)))`.
- **¿Dónde se toman los percentiles 2.5 y 97.5?** Celda 20, línea 30: `np.nanpercentile(...)`.
- **¿Dónde se decide si el IC es Fisher o bootstrap?** Celda 21 (`correlacion`), en el `if metodo == "pearson"`.
- **¿Dónde se calcula la autocorrelación?** Celda 23, línea 22: `.autocorr(lag=1)`.
- **¿Dónde está la prueba de Shapiro-Wilk?** Celda 24, línea 23.
- **¿Dónde se ajusta el modelo cuadrático?** Celda 25, línea 29: `sm.OLS(y, sm.add_constant(np.column_stack([xc, xc ** 2])))`.
- **¿Dónde se centra x?** Celda 25, línea 27: `xc = x - x.mean()`.
- **¿Dónde está Breusch-Pagan? ¿Y Levene?** Celda 26, línea 28 y línea 33.
- **¿Dónde se marcan los atípicos?** Celda 27: línea 31 (z), línea 35 (\|z\| > 3) y línea 36 (IQR).
- **¿Dónde se recalcula el coeficiente sin atípicos?** Celda 27, línea 45: `conservar = ~(marcas[a] | marcas[b])`.
- **¿Dónde se forman los cuartiles para la monotonía?** Celda 28, línea 25: `pd.qcut(x.rank(method="first"), 4, ...)`.
- **¿Dónde se cuentan los pares empatados?** Celda 29, línea 27.
- **¿Dónde se hace la prueba Chi cuadrada?** Celda 32, línea 34: `stats.chi2_contingency(observada, correction=False)`.
- **¿Dónde se calcula la V de Cramér?** Celda 32, línea 38.
- **¿Dónde están los residuos estandarizados y los ajustados?** Celda 32, líneas 40 y 43.
- **¿Dónde se decide el color del semáforo?** Celda 35, líneas 48–49: `np.where(...)`.
- **¿Dónde están las 12 pruebas?** Celda 37.

**Bloques A, B, C y D**
- **¿Dónde se eligen las variables que entran al coeficiente?** A: celda 42, línea 14. B: celda 82, línea 18. C: celda 126, línea 14.
- **¿Dónde se generan los pares?** Con `itertools.combinations`: A en la celda 42, línea 15; B en la 82, línea 19; C en la 126, línea 15.
- **¿Dónde está la regla para recomendar Pearson o Spearman?** Celda 67, líneas 52–63; la función `es_influyente` está en la línea 17.
- **¿Dónde se crea el registro artificial (120 °C, 400 min)?** Celda 76, línea 10; la copia se arma en la línea 11.
- **¿Dónde se calcula r²?** Celda 73, línea 14: `tabla3b["r2"] = tabla3b["r"] ** 2`.
- **¿Dónde se convierten paros y calificación a enteros?** Celda 82, línea 15.
- **¿Dónde está la fórmula simplificada de Spearman?** Celda 110, línea 23 (`rho_2`); la fórmula con rangos está en la línea 19 (`rho_1`).
- **¿Dónde se aplica el logaritmo?** Celda 119, línea 13.
- **¿Dónde se codifican las ordinales de C?** Celda 129, líneas 15 (diccionario) y 16 (`.map`).
- **¿Dónde se calcula τc?** Celda 156, línea 11: `variant="c"`.
- **¿Dónde está la codificación alfabética?** Celda 162, línea 12: `sorted(ORDEN_C[col])`.
- **¿Dónde se quitan acentos y espacios en D?** Celda 168: `normalizar_texto` en la línea 21; el quitado de acentos está en la línea 42.
- **¿Dónde están las categorías oficiales de D?** Celda 168, línea 14: `CATEGORIAS_D`.
- **¿Dónde están los 3 pares de Chi²?** Celda 178, línea 10: `PARES_D`.
- **¿Dónde se crean las variables indicadoras?** Celda 181, línea 13: `pd.get_dummies(...)`.
- **¿Dónde se revuelven los datos en las permutaciones?** Celda 196, línea 56: `rng.permutation(codigos2)`.
- **¿Dónde se calcula el valor p de permutaciones?** Celda 196, línea 62: `p_perm = (k + 1) / (B + 1)`.

**Tablero**
- **¿Dónde se definen los menús?** Celda 211, líneas 11–15 (correlación) y 51–52 (Chi²).
- **¿Dónde se conectan los menús con las funciones?** Celda 211, líneas 73–77 (`.observe`).
- **¿Dónde se calcula lo que muestran las tarjetas?** Celda 209, línea 101 (`correlacion`) y línea 207 (`chi2_completo`).
- **¿Dónde se calcula el semáforo?** Celda 209, línea 102, que llama a `semaforo_supuestos` (celda 35).
- **¿Dónde se dibuja la dispersión de rangos?** Celda 209, línea 172.
- **¿Dónde se calcula la matriz del tablero?** Celda 209, línea 182: `df[cols].corr(method=metodo)`.
- **¿Dónde se arma la cuadrícula del panel?** Celda 209, línea 112 (correlación) y línea 212 (Chi²).
- **¿Dónde se valida que X sea distinta de Y?** Celda 211, línea 42.
- **¿Dónde se guardan las figuras T.1 a T.5?** Celda 213, líneas 22 y 28.

**Si además preguntan "¿por qué…?"** (respuesta de una línea)
- **`variant="b"`:** porque hay empates; tau-b los descuenta del denominador.
- **Fisher en Pearson y bootstrap en los otros:** el error estándar 1/√(n−3) está deducido para Pearson.
- **`correction=False`:** la corrección de Yates solo es para tablas de 2 × 2.
- **`rank(method="first")`:** para que los empates no dejen cuartiles vacíos.
- **Centrar x:** evita problemas numéricos entre x y x²; no cambia c ni su p.
- **(k + 1)/(B + 1):** los datos reales cuentan como una permutación más; nunca da p = 0.
- **Unificar antes de quitar duplicados:** dos filas que solo difieren en cómo se escribió la categoría se vuelven duplicados después de unificar.

**Números clave**
- **A:** r(humedad, tiempo) = 0.676; el registro artificial lleva r de −0.454 a −0.203, mientras ρs solo va de −0.437 a −0.408.
- **B:** ρs(antigüedad, vibración) = 0.876; las fórmulas de ρs dan −0.457 contra −0.397 en paros–calificación.
- **C:** τb(estado, prioridad) = 0.679 y τc = 0.640; con la codificación alfabética τc = −0.010.
- **D:** solo tipo de falla–línea es significativo (χ² = 27.14, gl = 6, p = 0.00014, V = 0.18).

---

## 12. Detalles a revisar antes de entregar

- En la comparativa, el texto de 7.2 menciona **"Tabla E.1"**, pero la celda de código imprime **"Tabla 7.1"**. Además, la tabla de la portada llama a ese bloque **"E"** mientras que la sección se titula **"7. Comparativa"**. Conviene unificar el nombre.
- En la Tabla D.22, el resumen muestra "True" y "False" en vez de ✔ y ✘ como en la A.15. No está mal, pero no es igual que en A.
