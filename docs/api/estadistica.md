# Contrato de API — Estadística Descriptiva

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Contrato de API: Estadística Descriptiva |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define el contrato completo del endpoint `POST /api/statistics`, responsable de las medidas de estadística descriptiva del Módulo 08 de ProCalc. Cubre los requisitos funcionales **RF-069 a RF-076**.

El endpoint recibe un conjunto numérico y una operación a calcular, bajo un patrón de **unión discriminada** por el campo `operation` (mismo patrón que `/api/percentage` y `/api/programmer`). A diferencia de esos endpoints, la operación `variance` y `standard_deviation` devuelve **ambas interpretaciones** (poblacional y muestral) en una sola respuesta, según exigen `RF-073` CA-073.3 y `RF-074` CA-074.3.

## 3. Definición del endpoint

| Atributo | Valor |
|---|---|
| **Método HTTP** | `POST` |
| **Ruta** | `/api/statistics` |
| **Blueprint** | `statistics_bp` |
| **Autenticación** | Ninguna (V1) |
| **Content-Type (request)** | `application/json; charset=utf-8` |
| **Content-Type (response)** | `application/json; charset=utf-8` |
| **Rate limit** | 60 solicitudes/minuto por IP |
| **Idempotencia** | Sí. El backend no almacena estado. |
| **Modo evaluado** | `statistics` |
| **Requisitos cubiertos** | RF-069 a RF-076 |

### 3.1. Flujo de la solicitud

```mermaid
flowchart LR
    A[Cliente JS] -->|POST /api/statistics| B[statistics_bp]
    B -->|Validación de esquema| C{operation + data}
    C -->|Faltantes / tipo incorrecto| E1[40001]
    C -->|Operation desconocida| E2[40003]
    C -->|data muy grande| E3[41301]
    C -->|Válido| D[MathService.calculate_statistics]
    D --> ENG[StatisticsEngine.execute]
    ENG -->|n insuficiente| E4[42202]
    ENG -->|Cálculo ok| R[Envelope success 200]
    E1 & E2 & E3 & E4 --> M[Envelope error 4xx]
```

## 4. El campo `operation` — unión discriminada

### 4.1. Operaciones disponibles

| `operation` | Requisito | Devuelve | Mínimo `data` |
|---|---|---|---:|
| `"mean"` | RF-069 | Media aritmética | 1 |
| `"median"` | RF-070 | Mediana | 1 |
| `"mode"` | RF-071 | Moda(s) | 1 |
| `"range"` | RF-072 | Rango, mínimo y máximo | 1 |
| `"variance"` | RF-073 | Varianza poblacional **y** muestral | 2 |
| `"standard_deviation"` | RF-074 | Desviación estándar poblacional **y** muestral | 2 |
| `"quartiles"` | RF-075 | Resumen de 5 números (min, Q1, Q2, Q3, max) + IQR | 1 |
| `"percentile"` | RF-076 | Percentil solicitado (requiere parámetro `p`) | 1 |

### 4.2. Reglas del campo

1.  `operation` es **obligatorio**, tipo `string`, **sensible a mayúsculas**. Si falta o tipo incorrecto → `40001 VALIDATION_ERROR`.
2.  Si `operation` no pertenece al conjunto anterior → `40003 UNSUPPORTED_OPERATION`.
3.  La operación `percentile` requiere un campo adicional `p` (ver §6.8). Omitirlo → `40001`.
4.  Los campos no aplicables a la operación elegida se ignoran (no producen error).

## 5. Convenciones comunes

### 5.1. El campo `data`

`data` es un array de números JSON finitos (`int` o `float`). Reglas de validación:

| Regla | Comportamiento |
|---|---|
| `data` ausente o no es array | `40001 VALIDATION_ERROR` |
| `data` vacío (`[]`) | `40001 VALIDATION_ERROR` |
| Elemento no numérico o `bool` | `40001 VALIDATION_ERROR` |
| Elemento `NaN`, `Infinity`, `-Infinity` | `40001 VALIDATION_ERROR` |
| `len(data) > 10000` | `41301 EXPRESSION_TOO_LONG` (reutiliza el código de límite) |
| `len(data) < mínimo de la operación` | `42202 LIMIT_EXCEEDED` (ver §4.1) |

**Acepta negativos y decimales.** El orden de los elementos en `data` es irrelevante para todas las operaciones (el backend ordena internamente cuando es necesario).

**Límite máximo de 10000 elementos** — coherente con `RNF-03`. Para conjuntos mayores, el usuario debe usar una herramienta especializada.

### 5.2. Precisión y formato de salida

| Aspecto | Regla |
|---|---|
| **Cálculo interno** | Python `float` (IEEE-754 doble), coherente con `especificacion-matematica.md` §3.1. |
| **Módulo `statistics`** | Se utiliza la librería estándar `statistics` para `mean`, `median`, `variance`, `stdev`, `quantiles`. La moda y el percentil general se implementan con lógica propia. |
| **Serialización** | Los resultados se serializan como `number` JSON. |
| **Normalización de `-0.0`** | Se convierte a `0.0`. |
| **Valores exactos** | Si un resultado es matemáticamente entero (ej. `mean([1,2,3,4,5]) = 3.0`), se serializa como `3.0` (float). El frontend puede formatear a `3` si lo desea. |
| **Valores `NaN`/`Infinity`** | Nunca se devuelven en `data`. Si el cálculo los produce, se traduce a `42203 UNREPRESENTABLE_RESULT`. |

### 5.3. Campos comunes de `data` en la respuesta

Todos los operations devuelven al menos:

| Campo | Tipo | Descripción |
|---|---|---|
| `operation` | `string` | Operación ejecutada (eco). |
| `count` | `integer` | Número de elementos procesados (`len(data)`). |
| ...campos específicos de la operación... | | Ver §6. |

### 5.4. Ejemplos de solicitud

**Media:**
```json
{ "operation": "mean", "data": [1, 2, 3, 4, 5] }
```

**Varianza (devuelve poblacional y muestral):**
```json
{ "operation": "variance", "data": [1, 2, 3, 4, 5] }
```

**Cuartiles:**
```json
{ "operation": "quartiles", "data": [1, 2, 3, 4, 5] }
```

**Percentil 90:**
```json
{ "operation": "percentile", "data": [1, 2, 3, 4, 5], "p": 90 }
```

**Moda:**
```json
{ "operation": "mode", "data": [1, 2, 2, 3, 3, 4] }
```

## 6. Operaciones en detalle

### 6.1. `mean` (RF-069)

Calcula la media aritmética `x̄ = Σxᵢ / n`.

**Request:**

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `operation` | string | Sí | `"mean"` |
| `data` | array<number> | Sí | Al menos 1 elemento. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `operation` | string | `"mean"` |
| `count` | integer | `len(data)` |
| `mean` | number | Media aritmética. |

**Ejemplo:**
```json
// Request
{ "operation": "mean", "data": [1, 2, 3, 4, 5] }

// Response
{
    "status": "success",
    "data": {
        "operation": "mean",
        "count": 5,
        "mean": 3.0
    }
}
```

### 6.2. `median` (RF-070)

Calcula el valor central. Para `n` impar, el elemento en la posición central del arreglo ordenado. Para `n` par, el promedio de los dos elementos centrales.

**Request:**

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `operation` | string | Sí | `"median"` |
| `data` | array<number> | Sí | Al menos 1 elemento. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `operation` | string | `"median"` |
| `count` | integer | `len(data)` |
| `median` | number | Mediana. |

**Ejemplos:**
```json
// n impar
{ "operation": "median", "data": [1, 2, 3] }
// → { "median": 2.0 }

// n par
{ "operation": "median", "data": [1, 2, 3, 4] }
// → { "median": 2.5 }

// n = 1
{ "operation": "median", "data": [5] }
// → { "median": 5.0 }
```

### 6.3. `mode` (RF-071)

Calcula el valor (o valores) con mayor frecuencia en `data`.

**Definición operativa de "moda" en ProCalc V1:**

Sea `freq(x)` la frecuencia de cada valor único en `data` y `max_freq = max(freq)`.

- Si `max_freq == 1` (todos los valores son únicos): **no hay moda**.
- Si `max_freq > 1`: los modos son **todos** los valores cuya frecuencia es igual a `max_freq`.

**Request:**

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `operation` | string | Sí | `"mode"` |
| `data` | array<number> | Sí | Al menos 1 elemento. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `operation` | string | `"mode"` |
| `count` | integer | `len(data)` |
| `has_mode` | boolean | `true` si existe al menos una moda (`max_freq > 1`), `false` en caso contrario. |
| `modes` | array<number> | Lista de modos. Vacía si `has_mode == false`. Orden ascendente. |
| `frequency` | integer | Frecuencia máxima observada (`max_freq`). Informativo, siempre presente. |

**Ejemplos:**
```json
// Moda única
{ "operation": "mode", "data": [1, 2, 2, 3, 4] }
// → { "has_mode": true, "modes": [2], "frequency": 2 }

// Multimodal
{ "operation": "mode", "data": [1, 2, 2, 3, 3, 4] }
// → { "has_mode": true, "modes": [2, 3], "frequency": 2 }

// Sin moda (todos únicos)
{ "operation": "mode", "data": [1, 2, 3, 4, 5] }
// → { "has_mode": false, "modes": [], "frequency": 1 }

// Todos con la misma frecuencia > 1 → multimodal (todos son moda)
{ "operation": "mode", "data": [1, 1, 2, 2, 3, 3] }
// → { "has_mode": true, "modes": [1, 2, 3], "frequency": 2 }

// Un solo valor
{ "operation": "mode", "data": [5] }
// → { "has_mode": false, "modes": [], "frequency": 1 }

// Un solo valor repetido
{ "operation": "mode", "data": [5, 5, 5] }
// → { "has_mode": true, "modes": [5], "frequency": 3 }
```

### 6.4. `range` (RF-072)

Calcula el rango `max(X) − min(X)`.

**Request:**

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `operation` | string | Sí | `"range"` |
| `data` | array<number> | Sí | Al menos 1 elemento. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `operation` | string | `"range"` |
| `count` | integer | `len(data)` |
| `min` | number | Mínimo del conjunto. |
| `max` | number | Máximo del conjunto. |
| `range` | number | `max − min`. |

**Ejemplos:**
```json
{ "operation": "range", "data": [1, 2, 3, 4, 5] }
// → { "min": 1, "max": 5, "range": 4 }

{ "operation": "range", "data": [7] }
// → { "min": 7, "max": 7, "range": 0 }

{ "operation": "range", "data": [-3, 0, 7, 2] }
// → { "min": -3, "max": 7, "range": 10 }
```

### 6.5. `variance` (RF-073)

Calcula **ambas** varianzas: poblacional y muestral.

**Fórmulas:**
- Poblacional: `σ² = Σ(xᵢ − μ)² / N`
- Muestral: `s² = Σ(xᵢ − x̄)² / (n − 1)`

**Request:**

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `operation` | string | Sí | `"variance"` |
| `data` | array<number> | Sí | Al menos **2** elementos. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `operation` | string | `"variance"` |
| `count` | integer | `len(data)` |
| `variance_population` | number | Varianza poblacional `σ²`. |
| `variance_sample` | number | Varianza muestral `s²`. |

**Ejemplo (RF-073 CA-073.1 y CA-073.2):**
```json
// Request
{ "operation": "variance", "data": [1, 2, 3, 4, 5] }

// Response
{
    "status": "success",
    "data": {
        "operation": "variance",
        "count": 5,
        "variance_population": 2.0,
        "variance_sample": 2.5
    }
}
```

**Validación de mínimo:** con `n = 1`, la varianza muestral es indefinida (`n − 1 = 0`). El backend rechaza la solicitud con `42202 LIMIT_EXCEEDED`:
```json
// Request
{ "operation": "variance", "data": [5] }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42202,
        "message": "La operación 'variance' requiere al menos 2 elementos en 'data'."
    }
}
```

### 6.6. `standard_deviation` (RF-074)

Calcula **ambas** desviaciones estándar: poblacional y muestral.

**Fórmulas:**
- Poblacional: `σ = √σ²`
- Muestral: `s = √s²`

**Request:**

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `operation` | string | Sí | `"standard_deviation"` |
| `data` | array<number> | Sí | Al menos **2** elementos. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `operation` | string | `"standard_deviation"` |
| `count` | integer | `len(data)` |
| `std_population` | number | Desviación estándar poblacional `σ`. |
| `std_sample` | number | Desviación estándar muestral `s`. |

**Ejemplo (RF-074 CA-074.1 y CA-074.2):**
```json
// Request
{ "operation": "standard_deviation", "data": [1, 2, 3, 4, 5] }

// Response
{
    "status": "success",
    "data": {
        "operation": "standard_deviation",
        "count": 5,
        "std_population": 1.4142135623730951,
        "std_sample": 1.5811388300841898
    }
}
```

**Validación de mínimo:** mismo criterio que `variance` (`n >= 2`).

### 6.7. `quartiles` (RF-075)

Calcula el resumen de 5 números y el rango intercuartílico (IQR).

**Método:** interpolación lineal (`inclusive`), según `especificacion-matematica.md` §9.3. Ver §7.2 para la fórmula exacta.

**Request:**

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `operation` | string | Sí | `"quartiles"` |
| `data` | array<number> | Sí | Al menos 1 elemento. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `operation` | string | `"quartiles"` |
| `count` | integer | `len(data)` |
| `min` | number | Mínimo (`P0`). |
| `q1` | number | Primer cuartil (`P25`). |
| `q2` | number | Segundo cuartil / mediana (`P50`). |
| `q3` | number | Tercer cuartil (`P75`). |
| `max` | number | Máximo (`P100`). |
| `iqr` | number | Rango intercuartílico `q3 − q1`. |

**Ejemplos:**

```json
// [1, 2, 3, 4, 5] — n impar
{ "operation": "quartiles", "data": [1, 2, 3, 4, 5] }
// → {
//     "min": 1,
//     "q1": 2,
//     "q2": 3,
//     "q3": 4,
//     "max": 5,
//     "iqr": 2
//   }

// [1, 2, 3, 4] — n par, interpolación
{ "operation": "quartiles", "data": [1, 2, 3, 4] }
// → {
//     "min": 1,
//     "q1": 1.75,
//     "q2": 2.5,
//     "q3": 3.25,
//     "max": 4,
//     "iqr": 1.5
//   }

// [5] — n = 1
{ "operation": "quartiles", "data": [5] }
// → {
//     "min": 5,
//     "q1": 5,
//     "q2": 5,
//     "q3": 5,
//     "max": 5,
//     "iqr": 0
//   }
```

**Invariantes verificables (RF-075 CA-075.3):**
- `q1 <= q2 <= q3` siempre.
- `min <= q1` y `q3 <= max`.
- `q2 == median(data)` siempre (verificado por diseño).

### 6.8. `percentile` (RF-076)

Calcula el valor en un percentil específico `P` del conjunto.

**Request:**

| Campo | Tipo | Obligatorio | Rango | Descripción |
|---|---|---|---|---|
| `operation` | string | Sí | `"percentile"` | — |
| `data` | array<number> | Sí | Al menos 1 elemento | Conjunto numérico. |
| `p` | number | Sí | `[0, 100]` | Percentil solicitado. Acepta decimales (ej. `25.5`). |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `operation` | string | `"percentile"` |
| `count` | integer | `len(data)` |
| `p` | number | Percentil solicitado (eco). |
| `percentile_value` | number | Valor en el percentil `p`. |

**Ejemplos:**

```json
// P50 = mediana
{ "operation": "percentile", "data": [1, 2, 3, 4, 5], "p": 50 }
// → { "p": 50, "percentile_value": 3.0 }

// P0 = min
{ "operation": "percentile", "data": [1, 2, 3, 4, 5], "p": 0 }
// → { "p": 0, "percentile_value": 1 }

// P100 = max
{ "operation": "percentile", "data": [1, 2, 3, 4, 5], "p": 100 }
// → { "p": 100, "percentile_value": 5 }

// P90
{ "operation": "percentile", "data": [1, 2, 3, 4, 5], "p": 90 }
// → { "p": 90, "percentile_value": 4.6 }

// Percentil decimal
{ "operation": "percentile", "data": [1, 2, 3, 4, 5], "p": 12.5 }
// → { "p": 12.5, "percentile_value": 1.5 }
```

**Validaciones específicas:**
- `p` ausente → `40001 VALIDATION_ERROR` con detalle del campo.
- `p` no es número finito (ej. `"50"`, `true`, `null`, `NaN`) → `40001 VALIDATION_ERROR`.
- `p < 0` o `p > 100` → `40001 VALIDATION_ERROR`.
- `p = 0` → válido, devuelve `min(data)`.
- `p = 100` → válido, devuelve `max(data)`.

## 7. Métodos estadísticos y casos especiales

### 7.1. Varianza y desviación estándar: poblacional vs muestral

Las dos variantes reflejan el **tipo de conjunto de datos** que el usuario tiene:

| Variante | División por | Uso típico | Referencia |
|---|---|---|---|
| **Poblacional** (`σ²`, `σ`) | `N` | El conjunto `data` es **toda la población** (todos los elementos de interés). | `especificacion-matematica.md` §9.2 |
| **Muestral** (`s²`, `s`) | `N − 1` | El conjunto `data` es una **muestra** de una población mayor (corrección de Bessel). | `especificacion-matematica.md` §9.2 |

**Implementación:** Python `statistics.pvariance(data)` para poblacional y `statistics.variance(data)` para muestral. `statistics.pstdev(data)` y `statistics.stdev(data)` para las desviaciones.

**Precisión:** con `float` (IEEE-754 doble), se sigue el comportamiento estándar de `statistics`. Para `[1, 2, 3, 4, 5]`:
- `σ² = 2.0` (exacto)
- `s² = 2.5` (exacto)
- `σ = 1.4142135623730951` (irracional)
- `s = 1.5811388300841898` (irracional)

### 7.2. Cuartiles y percentiles: método de interpolación lineal

El método adoptado (`inclusive`, consistente con `statistics.quantiles(..., method="inclusive")` y con `PERCENTIL.INC` de Excel) se define como sigue:

**Algoritmo:**

```
function percentile(sorted_data, p):
    n = len(sorted_data)
    position = (n - 1) * (p / 100)
    i = floor(position)
    frac = position - i
    if i + 1 >= n:
        return sorted_data[i]
    return sorted_data[i] + frac * (sorted_data[i + 1] - sorted_data[i])
```

**Propiedades:**

- `p = 0` → `position = 0` → `sorted_data[0] = min(data)`.
- `p = 100` → `position = n - 1` → `sorted_data[n - 1] = max(data)`.
- `p = 50` → coincide exactamente con `median(data)` (verificado: para `n` impar es el elemento central; para `n` par es el promedio de los dos centrales).
- Cuartiles: `q1 = percentile(25)`, `q2 = percentile(50) = median`, `q3 = percentile(75)`.

**Ejemplo paso a paso:** `data = [1, 2, 3, 4]`, `p = 25`:

1.  Ordenado: `[1, 2, 3, 4]`, `n = 4`.
2.  `position = (4 - 1) * (25 / 100) = 3 * 0.25 = 0.75`.
3.  `i = 0`, `frac = 0.75`.
4.  `sorted_data[0] + 0.75 * (sorted_data[1] - sorted_data[0]) = 1 + 0.75 * (2 - 1) = 1.75`.
5.  Resultado: `q1 = 1.75`. ✓

**Implementación:** Python `statistics.quantiles(data, n=4, method="inclusive")` devuelve `[Q1, Q2, Q3]`. Para el percentil general, se implementa el algoritmo de §7.2 con lógica propia (ya que `statistics.quantiles` solo funciona con `n` fijo de cortes regulares).

### 7.3. Moda: definición operativa

**Definición adoptada en ProCalc V1** (ver §6.3):

La moda es el conjunto de valores cuya frecuencia **iguala la frecuencia máxima observada**, siempre y cuando esa frecuencia máxima sea **estrictamente mayor que 1**.

**Justificación:** la ambigüedad clásica entre "unimodal / multimodal / sin moda" se resuelve con un criterio claro y consistente:

| Conjunto | `max_freq` | `has_mode` | `modes` | Interpretación |
|---|---:|---|---|---|
| `[1, 2, 3, 4, 5]` | 1 | `false` | `[]` | Sin moda (todos únicos). |
| `[5]` | 1 | `false` | `[]` | Sin moda (un solo elemento, freq 1). |
| `[1, 2, 2, 3]` | 2 | `true` | `[2]` | Moda única. |
| `[1, 2, 2, 3, 3]` | 2 | `true` | `[2, 3]` | Multimodal. |
| `[1, 1, 2, 2, 3, 3]` | 2 | `true` | `[1, 2, 3]` | Multimodal (todos empatados al máximo). |
| `[5, 5, 5]` | 3 | `true` | `[5]` | Moda única (valor único repetido). |
| `[1, 1, 1, 2, 2]` | 3 | `true` | `[1]` | Moda única. |

**Implementación:** `statistics.multimode(data)` devuelve todos los valores con frecuencia máxima, pero incluye los valores únicos cuando todos tienen freq 1. Para nuestra definición, se requiere un chequeo adicional: si `max_freq == 1`, devolver `has_mode = false, modes = []`.

**Orden de `modes`:** ascendente por valor. Esto hace la respuesta determinista y facilita las pruebas.

### 7.4. Precisión y redondeo

**No se aplica redondeo.** Los valores se devuelven con la precisión completa de IEEE-754. El redondeo para presentación es responsabilidad del frontend.

Comparación con otros endpoints:
- `/api/calculate`: sin redondeo, `result_type` + `result_str` para enteros grandes.
- `/api/scientific`: sin redondeo, `result_type` + `result_str` para enteros grandes.
- `/api/percentage`: redondeo a 4 decimales con `ROUND_HALF_UP` (contexto financiero).
- `/api/programmer`: enteros exactos, sin redondeo.
- `/api/statistics`: sin redondeo (contexto científico, igual que `scientific`).

### 7.5. Casos especiales

| Caso | Comportamiento |
|---|---|
| `data = []` | `40001 VALIDATION_ERROR`. |
| `data` con 1 elemento y operación que requiere ≥ 2 (`variance`, `standard_deviation`) | `42202 LIMIT_EXCEEDED`. |
| `data` con todos los valores iguales (ej. `[5, 5, 5]`) | Válido. `variance_population = variance_sample = 0`, `std_population = std_sample = 0`, `q1 = q2 = q3 = min = max = 5`, `iqr = 0`. |
| `data` con negativos y positivos | Válido. Cálculos estándar. |
| `data` con decimales | Válido. Cálculos con `float`. |
| `data` muy grande (`> 10000` elementos) | `41301 EXPRESSION_TOO_LONG`. |
| `data` con duplicados | Válido. Afecta frecuencia de moda y varianza, pero no la mecánica. |
| `p` fuera de `[0, 100]` | `40001 VALIDATION_ERROR`. |
| `p = 0` o `p = 100` | Válido. Devuelve min y max respectivamente. |

## 8. Catálogo de errores específicos

### 8.1. Tabla de errores

| Situación | HTTP | Código | Excepción Python | Origen |
|---|---|---|---|---|
| `Content-Type` no JSON | 415 | `41501` | `ValidationError` | Capa API |
| Cuerpo no es JSON válido | 400 | `40001` | `ValidationError` | Capa API |
| `operation` ausente o tipo incorrecto | 400 | `40001` | `ValidationError` | Capa API |
| `operation` desconocida | 400 | `40003` | `UnsupportedOperationError` | Capa API |
| `mode` presente y distinto de `"statistics"` | 400 | `40003` | `UnsupportedOperationError` | Capa API |
| `data` ausente, no es array, o vacío | 400 | `40001` | `ValidationError` | Capa API |
| Elemento de `data` no numérico o `bool` | 400 | `40001` | `ValidationError` | Capa API |
| Elemento de `data` es `NaN`/`Infinity` | 400 | `40001` | `ValidationError` | Capa API |
| `data` con más de 10000 elementos | 413 | `41301` | `LimitExceededError` | `Validators` |
| `data` con menos elementos que el mínimo de la operación | 422 | `42202` | `LimitExceededError` | `StatisticsEngine` |
| `p` ausente, tipo incorrecto o fuera de `[0, 100]` en `percentile` | 400 | `40001` | `ValidationError` | Capa API |
| Resultado `NaN`/`Infinity` (casos extremos) | 422 | `42203` | `UnrepresentableResultError` | `StatisticsEngine` |

### 8.2. Ejemplos de respuestas de error

**Operación desconocida:**
```json
// Request
{ "operation": "average", "data": [1, 2, 3] }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40003,
        "message": "La operación 'average' no está soportada.",
        "details": [
            {
                "field": "operation",
                "reason": "Valores permitidos: mean, median, mode, range, variance, standard_deviation, quartiles, percentile."
            }
        ]
    }
}
```

**`data` vacío:**
```json
// Request
{ "operation": "mean", "data": [] }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "El campo 'data' no puede estar vacío.",
        "details": [
            { "field": "data", "reason": "Se requiere al menos 1 elemento." }
        ]
    }
}
```

**Elemento no numérico:**
```json
// Request
{ "operation": "mean", "data": [1, "dos", 3] }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "El campo 'data' contiene elementos no numéricos.",
        "details": [
            { "field": "data[1]", "reason": "Se esperaba un número, se recibió string." }
        ]
    }
}
```

**Varianza con `n = 1`:**
```json
// Request
{ "operation": "variance", "data": [5] }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42202,
        "message": "La operación 'variance' requiere al menos 2 elementos en 'data'."
    }
}
```

**Percentil sin `p`:**
```json
// Request
{ "operation": "percentile", "data": [1, 2, 3] }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "El campo 'p' es obligatorio para la operación 'percentile'.",
        "details": [
            { "field": "p", "reason": "Campo requerido ausente." }
        ]
    }
}
```

**Percentil fuera de rango:**
```json
// Request
{ "operation": "percentile", "data": [1, 2, 3], "p": 150 }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "El campo 'p' está fuera del rango permitido.",
        "details": [
            { "field": "p", "reason": "Debe ser un número finito en el rango [0, 100]." }
        ]
    }
}
```

**Demasiados elementos:**
```json
// Request
{ "operation": "mean", "data": [ ... 10001 elementos ... ] }

// Response (413)
{
    "status": "error",
    "error": {
        "code": 41301,
        "message": "El campo 'data' excede el máximo de 10000 elementos."
    }
}
```

## 9. Ejemplos por requisito funcional

### RF-069 — Media aritmética

```json
// [1,2,3,4,5] → 3
{ "operation": "mean", "data": [1, 2, 3, 4, 5] }
// → { "mean": 3.0 }

// Conjunto vacío → error
{ "operation": "mean", "data": [] }
// → 40001 VALIDATION_ERROR

// Acepta decimales y negativos
{ "operation": "mean", "data": [-2.5, 0, 3.5] }
// → { "mean": 0.3333333333333333 }
```

### RF-070 — Mediana

```json
// n impar: [1,2,3] → 2
{ "operation": "median", "data": [1, 2, 3] }
// → { "median": 2.0 }

// n par: [1,2,3,4] → 2.5
{ "operation": "median", "data": [1, 2, 3, 4] }
// → { "median": 2.5 }

// No requiere orden previo
{ "operation": "median", "data": [3, 1, 4, 1, 5] }
// → { "median": 3.0 }
```

### RF-071 — Moda

```json
// Moda única
{ "operation": "mode", "data": [1, 2, 2, 3] }
// → { "has_mode": true, "modes": [2], "frequency": 2 }

// Multimodal
{ "operation": "mode", "data": [1, 1, 2, 2, 3] }
// → { "has_mode": true, "modes": [1, 2], "frequency": 2 }

// Sin moda
{ "operation": "mode", "data": [1, 2, 3, 4, 5] }
// → { "has_mode": false, "modes": [], "frequency": 1 }
```

### RF-072 — Rango

```json
// [1,2,3,4,5] → 4
{ "operation": "range", "data": [1, 2, 3, 4, 5] }
// → { "min": 1, "max": 5, "range": 4 }

// Un solo dato → 0
{ "operation": "range", "data": [7] }
// → { "min": 7, "max": 7, "range": 0 }

// Conjunto vacío → error
{ "operation": "range", "data": [] }
// → 40001 VALIDATION_ERROR
```

### RF-073 — Varianza

```json
// [1,2,3,4,5] → σ² = 2, s² = 2.5
{ "operation": "variance", "data": [1, 2, 3, 4, 5] }
// → { "variance_population": 2.0, "variance_sample": 2.5 }
```

### RF-074 — Desviación estándar

```json
// [1,2,3,4,5] → σ ≈ 1.4142, s ≈ 1.5811
{ "operation": "standard_deviation", "data": [1, 2, 3, 4, 5] }
// → {
//     "std_population": 1.4142135623730951,
//     "std_sample": 1.5811388300841898
//   }
```

### RF-075 — Cuartiles

```json
// [1,2,3,4,5]
{ "operation": "quartiles", "data": [1, 2, 3, 4, 5] }
// → { "min": 1, "q1": 2, "q2": 3, "q3": 4, "max": 5, "iqr": 2 }

// Verificable: q2 == median
// → q2 = 3 = median([1,2,3,4,5])
// → q1 <= q2 <= q3 ✓
```

### RF-076 — Percentiles

```json
// P50 = mediana
{ "operation": "percentile", "data": [1, 2, 3, 4, 5], "p": 50 }
// → { "p": 50, "percentile_value": 3.0 }

// P0 = min
{ "operation": "percentile", "data": [1, 2, 3, 4, 5], "p": 0 }
// → { "p": 0, "percentile_value": 1 }

// P100 = max
{ "operation": "percentile", "data": [1, 2, 3, 4, 5], "p": 100 }
// → { "p": 100, "percentile_value": 5 }

// p fuera de rango → error
{ "operation": "percentile", "data": [1, 2, 3], "p": -5 }
// → 40001 VALIDATION_ERROR
```

## 10. Consideraciones de UX habilitadas por este contrato

- **Un solo round-trip para dispersión completa:** `variance` y `standard_deviation` devuelven ambas variantes, evitando que el frontend haga dos llamadas para mostrar el análisis completo.
- **5-number summary en `quartiles`:** con `min, q1, q2, q3, max, iqr`, el frontend puede dibujar un box plot directamente desde la respuesta.
- **`has_mode` explícito:** el frontend no necesita inferir si hay moda desde `modes.length`; el booleano `has_mode` está disponible.
- **`frequency` informativo:** aunque no haya moda, el frontend puede mostrar "frecuencia máxima: 1" para dar contexto.
- **Orden determinista de `modes`:** ascendente, lo que permite ordenamiento y comparación predecible.
- **Eco de `p` en `percentile`:** el frontend puede verificar que el percentil devuelto coincide con el solicitado sin mantener estado.

## 11. Futuras extensiones (fuera de V1)

Documentadas para evitar que se asuman como parte del contrato actual:

- **Operación `describe`:** devolver un resumen completo (count, min, max, mean, median, mode, variance, std, quartiles) en una sola solicitud.
- **Correlación y covarianza:** operaciones para dos conjuntos (`data_x`, `data_y`).
- **Regresión lineal:** ajuste de mínimos cuadrados.
- **Pruebas de normalidad:** Shapiro-Wilk, Anderson-Darling.
- **Percentiles especializados:** deciles, quintiles como operaciones de primera clase (actualmente se pueden obtener con `percentile` y `p = 10, 20, ...`).
- **Detección de outliers:** método de IQR (1.5 × IQR) o Z-score.

## 12. Referencias

- `docs/requisitos/requisitos-funcionales.md` (RF-069 a RF-076)
- `docs/requisitos/requisitos-no-funcionales.md` (RNF-01, RNF-02, RNF-03)
- `docs/requisitos/especificacion-matematica.md` (§3.1, §9)
- `docs/arquitectura/estructura-del-proyecto.md`
- `docs/arquitectura/arquitectura-del-backend.md`
- `docs/api/vision-general-api.md`
- `docs/api/porcentaje.md` (patrón de unión discriminada)

## 13. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición del contrato de `POST /api/statistics`: 8 operaciones, devolución simultánea de varianza/desviación poblacional y muestral, resumen de 5 números en cuartiles, método de interpolación lineal para percentiles, definición operativa de moda multimodal. |