# Contrato de API — Graficador Matemático

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Contrato de API: Graficador Matemático |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define el contrato completo del endpoint `POST /api/graph`, responsable de evaluar funciones matemáticas y generar los conjuntos de coordenadas que el frontend utilizará para dibujar las curvas. Cubre los requisitos funcionales **RF-045 a RF-054**.

A diferencia de `/api/calculate` y `/api/scientific`, este endpoint:

1.  Acepta **múltiples funciones** en una sola solicitud (hasta 5 simultáneas, RF-053).
2.  Genera un **conjunto de puntos** `{x, y}` por función, no un único resultado.
3.  **Omite los puntos indefinidos** (`NaN`, `Infinity`, errores de dominio) en lugar de fallar (RF-054).
4.  Expone metadatos de rango (`x_min`, `x_max`, `step`, `expected_total_points`) para que el frontend pueda detectar discontinuidades y dibujar múltiples curvas correctamente.

La gramática de las expresiones, la whitelist `GRAPH` y las reglas de seguridad AST se heredan de `gramatica-expresiones.md`. La semántica de `angle_mode` se hereda de `cientifica.md` §6.

## 3. Definición del endpoint

| Atributo | Valor |
|---|---|
| **Método HTTP** | `POST` |
| **Ruta** | `/api/graph` |
| **Blueprint** | `graph_bp` |
| **Servicio** | `GraphService` → `GraphEngine` |
| **Autenticación** | Ninguna (V1) |
| **Content-Type (request)** | `application/json; charset=utf-8` |
| **Content-Type (response)** | `application/json; charset=utf-8` |
| **Rate limit** | 20 solicitudes/minuto por IP (endpoint costoso) |
| **Idempotencia** | Sí. El backend no almacena estado. |
| **Modo evaluado** | `graph` |
| **Requisitos cubiertos** | RF-045 a RF-054 |

### 3.1. Flujo de la solicitud

```mermaid
flowchart LR
    A[Cliente JS] -->|POST /api/graph| B[graph_bp]
    B -->|Validación de esquema| C{¿Payload válido?}
    C -->|No| E1[40001 / 40002 / 40003 / 41301]
    C -->|Sí| D[GraphService.generate]
    D --> V{Validar rango\nx_min < x_max\nstep > 0\nn <= 10000}
    V -->|No| E2[40001 / 42202]
    V -->|Sí| P[GraphEngine: parse AST\npor cada función]
    P -->|Error de parseo| E3[40002 / 40003 / 42205]
    P -->|OK| L[Loop: generar puntos\npor cada función]
    L -->|NaN/Inf/dominio| X[excluir punto\nincrementar excluded_count]
    L -->|OK| Y[agregar a points]
    X & Y --> R[Envelope success 200]
    E1 & E2 & E3 --> M[Envelope error 4xx]
```

## 4. Request

### 4.1. Esquema

| Campo | Tipo | Obligatorio | Default | Restricciones | Descripción |
|---|---|---|---|---|---|
| `functions` | `array<object>` | Sí | — | 1 a 5 elementos | Lista de funciones a graficar. Ver §4.2. |
| `x_min` | `number` | Sí | — | Número finito. Debe cumplir `x_min < x_max`. | Inicio del intervalo del eje X. |
| `x_max` | `number` | Sí | — | Número finito. Debe cumplir `x_min < x_max`. | Fin del intervalo del eje X. |
| `step` | `number` | Sí | — | Número finito, `> 0`. `floor((x_max − x_min) / step) + 1 ≤ 10000`. | Paso entre puntos consecutivos de X. |
| `angle_mode` | `string` enum | No | `"RAD"` | `"DEG"` o `"RAD"`. | Unidad angular para `sin`/`cos`/`tan`. Heredado de `cientifica.md` §6. |
| `mode` | `string` | No | `"graph"` | Si se incluye, debe ser `"graph"`. Otro valor → `40003`. | Modo de evaluación. Fijo a `"graph"` en este endpoint. |

### 4.2. Esquema de cada elemento de `functions`

| Campo | Tipo | Obligatorio | Restricciones | Descripción |
|---|---|---|---|---|
| `expression` | `string` | Sí | 1–500 caracteres; gramática ProCalc V1 modo `graph` | Expresión con variable `x`. Puede ser constante (`5`, `pi`). |
| `label` | `string` | No | 1–64 caracteres; sin restricciones de charset (UTF-8 permitido) | Etiqueta legible para la UI. Si se omite, se usa `expression` como etiqueta. |

### 4.3. Reglas de validación (en orden)

1.  **`Content-Type`:** si no es `application/json` → `41501 UNSUPPORTED_MEDIA_TYPE`.
2.  **JSON válido:** si el cuerpo no es JSON válido → `40001 VALIDATION_ERROR`.
3.  **`mode`:** si se incluye y no es `"graph"` → `40003 UNSUPPORTED_OPERATION`.
4.  **`functions`:** obligatorio, array, longitud 1 a 5. Si falta, no es array, está vacío o excede 5 → `40001 VALIDATION_ERROR` con detalle.
5.  **Cada `functions[i]`:** objeto, con `expression` obligatoria de tipo `string` no vacía. Si falta o tipo incorrecto → `40001`.
6.  **`label`:** si se incluye, debe ser `string` de 1 a 64 caracteres. Si no → `40001`.
7.  **`x_min`, `x_max`, `step`:** obligatorios, tipo `number` finito (no `bool`, no `NaN`, no `Infinity`). Si no → `40001`.
8.  **`x_min < x_max`:** debe cumplirse. Si `x_min >= x_max` → `40001`.
9.  **`step > 0`:** debe cumplirse. Si `step <= 0` → `40001`.
10. **Cálculo de `expected_total_points`:** `n = floor((x_max − x_min) / step) + 1`. Si `n > 10000` → `42202 LIMIT_EXCEEDED`. Si `n < 1` (caso imposible tras validaciones anteriores, pero se verifica) → `40001`.
11. **`angle_mode`:** si se incluye, debe ser exactamente `"DEG"` o `"RAD"`. Otro valor → `40001`.
12. **Parseo y validación AST de cada `expression`:** reglas de `gramatica-expresiones.md` §9.3 en modo `graph`. Los errores se mapean según §8 de este documento.

### 4.4. Nota sobre `expected_total_points`

El campo `expected_total_points` en la respuesta se calcula como:

```
n = floor((x_max − x_min) / step) + 1
```

Ejemplos:

| `x_min` | `x_max` | `step` | `expected_total_points` |
|---:|---:|---:|---:|
| -10 | 10 | 0.1 | 201 |
| -5 | 5 | 1 | 11 |
| 0 | 1 | 0.01 | 101 |
| 0 | 100 | 10 | 11 |
| 0 | 1 | 1 | 2 |
| 0 | 0.5 | 1 | 1 (solo x=0) |

**Nota:** si `step > (x_max − x_min)`, se genera un solo punto (`x = x_min`). Esto es válido.

### 4.5. Ejemplos de solicitud

**Ejemplo canónico del README:**
```json
{
    "functions": [ { "expression": "x^2" } ],
    "x_min": -10,
    "x_max": 10,
    "step": 0.1
}
```

**Múltiples funciones con etiquetas:**
```json
{
    "functions": [
        { "expression": "x^2", "label": "Parábola" },
        { "expression": "sin(x)", "label": "Seno" },
        { "expression": "2*x + 1", "label": "Recta" }
    ],
    "x_min": -5,
    "x_max": 5,
    "step": 0.1,
    "angle_mode": "RAD"
}
```

**Función constante:**
```json
{
    "functions": [ { "expression": "5" } ],
    "x_min": 0,
    "x_max": 10,
    "step": 1
}
```

**Trigonométrica en grados:**
```json
{
    "functions": [ { "expression": "sin(x)" } ],
    "x_min": 0,
    "x_max": 360,
    "step": 1,
    "angle_mode": "DEG"
}
```

**Función con discontinuidad:**
```json
{
    "functions": [ { "expression": "1/x" } ],
    "x_min": -2,
    "x_max": 2,
    "step": 0.1
}
```

## 5. Response

### 5.1. Estructura general

```json
{
    "status": "success",
    "data": {
        "range": {
            "x_min": -10,
            "x_max": 10,
            "step": 0.1,
            "expected_total_points": 201
        },
        "angle_mode": "RAD",
        "functions": [
            {
                "expression": "x^2",
                "label": "x^2",
                "point_count": 201,
                "excluded_count": 0,
                "points": [
                    { "x": -10, "y": 100 },
                    { "x": -9.9, "y": 98.01 },
                    "..."
                ]
            }
        ]
    }
}
```

### 5.2. Campos de `data`

| Campo | Tipo | Descripción |
|---|---|---|
| `range` | `object` | Metadatos del intervalo solicitado. |
| `range.x_min` | `number` | Eco de `x_min`. |
| `range.x_max` | `number` | Eco de `x_max`. |
| `range.step` | `number` | Eco de `step`. |
| `range.expected_total_points` | `integer` | Cantidad esperada de puntos si no se excluyera ninguno (§4.4). |
| `angle_mode` | `string` | Modo angular efectivamente aplicado (`"DEG"` o `"RAD"`). |
| `functions` | `array<object>` | Lista de resultados, uno por función en el mismo orden de la solicitud. |

### 5.3. Campos de cada elemento de `functions[i]`

| Campo | Tipo | Descripción |
|---|---|---|
| `expression` | `string` | Eco de la expresión original (sin normalizar). |
| `label` | `string` | Etiqueta de la función. Si no se proporcionó en la solicitud, coincide con `expression`. |
| `point_count` | `integer` | Número de puntos **válidos** en `points`. |
| `excluded_count` | `integer` | Número de puntos **excluidos** por evaluación indefinida. |
| `points` | `array<object>` | Lista de puntos válidos, ordenados ascendente por `x`. Cada punto es `{"x": <number>, "y": <number>}`. |

**Invariante:** `point_count + excluded_count == expected_total_points` para cada función.

### 5.4. Ejemplos de respuesta

**Ejemplo con `x^2` (sin exclusiones):**
```json
{
    "status": "success",
    "data": {
        "range": {
            "x_min": -2,
            "x_max": 2,
            "step": 1,
            "expected_total_points": 5
        },
        "angle_mode": "RAD",
        "functions": [
            {
                "expression": "x^2",
                "label": "x^2",
                "point_count": 5,
                "excluded_count": 0,
                "points": [
                    { "x": -2, "y": 4 },
                    { "x": -1, "y": 1 },
                    { "x": 0, "y": 0 },
                    { "x": 1, "y": 1 },
                    { "x": 2, "y": 4 }
                ]
            }
        ]
    }
}
```

**Ejemplo con `1/x` (con 1 exclusión en x=0):**
```json
{
    "status": "success",
    "data": {
        "range": {
            "x_min": -1,
            "x_max": 1,
            "step": 0.5,
            "expected_total_points": 5
        },
        "angle_mode": "RAD",
        "functions": [
            {
                "expression": "1/x",
                "label": "1/x",
                "point_count": 4,
                "excluded_count": 1,
                "points": [
                    { "x": -1, "y": -1 },
                    { "x": -0.5, "y": -2 },
                    { "x": 0.5, "y": 2 },
                    { "x": 1, "y": 1 }
                ]
            }
        ]
    }
}
```

**Ejemplo con múltiples funciones:**
```json
{
    "status": "success",
    "data": {
        "range": {
            "x_min": 0,
            "x_max": 2,
            "step": 1,
            "expected_total_points": 3
        },
        "angle_mode": "RAD",
        "functions": [
            {
                "expression": "x^2",
                "label": "Parábola",
                "point_count": 3,
                "excluded_count": 0,
                "points": [
                    { "x": 0, "y": 0 },
                    { "x": 1, "y": 1 },
                    { "x": 2, "y": 4 }
                ]
            },
            {
                "expression": "2*x + 1",
                "label": "Recta",
                "point_count": 3,
                "excluded_count": 0,
                "points": [
                    { "x": 0, "y": 1 },
                    { "x": 1, "y": 3 },
                    { "x": 2, "y": 5 }
                ]
            }
        ]
    }
}
```

## 6. Generación de puntos

### 6.1. Algoritmo

Para cada función, el backend ejecuta:

```python
n = math.floor((x_max - x_min) / step) + 1
points = []
excluded_count = 0
for i in range(n):
    x = x_min + i * step
    try:
        y = evaluate(expression_ast, x=x, angle_mode=angle_mode)
        if math.isnan(y) or math.isinf(y):
            excluded_count += 1
            continue
        if isinstance(y, complex):
            excluded_count += 1
            continue
        points.append({"x": x, "y": float(y)})
    except (MathDomainError, ValueError, ZeroDivisionError, OverflowError):
        excluded_count += 1
```

**Decisiones arquitectónicas:**

1.  **Cálculo de `x`:** se usa `x = x_min + i * step` (no acumulación `x += step`). Esto evita drift de punto flotante. Cada `x` se calcula de forma independiente desde `x_min`.
2.  **Una evaluación por punto:** cada función se evalúa una vez por cada `x` del rango. El AST se parsea **una sola vez** por función (no por punto), reduciendo el costo computacional.
3.  **Resultado complejo:** si `evaluate` retorna un número complejo (ej. `sqrt(x)` evaluado con `x = -1` en modo real), se excluye el punto. En modo `graph` nunca se promueve a complejo (`cientifica.md` §7.1 solo aplica en `scientific`).
4.  **Tipo de `y`:** siempre `float`. Si la expresión produce un `int` (ej. `x^2` con `x=2` → `4`), se convierte a `float` (`4.0`). Esto unifica el tipo en JSON y simplifica el frontend.

### 6.2. Precisión de `x` y `y`

- **`x`:** se serializa como `number` JSON. Puede tener drift de punto flotante mínimo (ej. `0.30000000000000004` en lugar de `0.3`). El frontend **no debe** asumir valores exactos.
- **`y`:** se serializa como `number` JSON con la precisión completa de IEEE-754. Aplica la misma nota de §5.5 de `cientifica.md` sobre identidades trigonométricas (ej. `sin(pi)` ≈ `1.2246e-16`).

### 6.3. Ejemplo de valores con drift

Con `x_min = -1`, `step = 0.1`:

| `i` | `x` calculado | Valor JSON |
|---:|---:|---:|
| 0 | -1 | `-1.0` |
| 1 | -0.9 | `-0.9` |
| 2 | -0.8 | `-0.8` |
| 3 | -0.7 | `-0.7` |
| ... | ... | ... |
| 10 | 0 | `0.0` |
| ... | ... | ... |
| 15 | 0.5 | `0.5` |
| 19 | 0.9 | `0.9` |
| 20 | 1.0 | `1.0` |

Los valores anteriores son exactos en IEEE-754 porque `0.1` es representable aproximadamente pero los productos por enteros pequeños suelen caer en valores exactos. Casos con drift más visible aparecen con pasos como `0.3` o `0.7`.

**Recomendación al frontend:** no hacer comparaciones de igualdad con `x` (`x === 0.3`); usar tolerancias.

## 7. Manejo de discontinuidades (RF-054)

### 7.1. Reglas de exclusión por función

| Función / Operación | Condición de exclusión | Requisito |
|---|---|---|
| `1/x` | `x = 0` (división por cero) | RF-054 CA-054.1 |
| `a / b` (general) | `b = 0` | — |
| `log(x)`, `ln(x)` | `x ≤ 0` | — |
| `log(x, b)` | `x ≤ 0`, `b ≤ 0`, `b = 1` | — |
| `sqrt(x)` | `x < 0` | — |
| `root(x, n)` | `x < 0` y `n` par; `n = 0` | — |
| `tan(x)` | `|cos(x_rad)| < 1e-10` (asíntota) | RF-054 CA-054.2 |
| `exp(x)` | overflow (|resultado| = `Inf`) | — |
| `x ^ y` | base negativa con exponente no entero | — |
| Cualquier operación | resultado `NaN` o `Inf` | — |
| Cualquier operación | resultado complejo (en modo real) | — |

### 7.2. Detección de asíntotas de `tan`

En Python, `math.tan(math.pi/2)` devuelve `1.633e16` (un número enorme pero finito), no `Inf`. Para excluir la asíntota de `tan`, el `ScientificEngine`/`GraphEngine` aplica la misma lógica que en `cientifica.md` §8.1: verifica `|cos(x_rad)| < 1e-10` antes de delegar en `math.tan`. Si se cumple, lanza `MathDomainError`, que el loop del graficador captura y traduce a exclusión del punto.

**Cobertura:**

| Expresión | Modo | `|cos(x_rad)|` | Resultado |
|---|---|---:|---|
| `tan(90)` | `DEG` | `6.12e-17` | Excluido |
| `tan(pi/2)` | `RAD` | `6.12e-17` | Excluido |
| `tan(89.99)` | `DEG` | `1.745e-4` | Incluido (`≈ 5729`) |
| `tan(1.5707)` | `RAD` | `1.0e-4` | Incluido (`≈ 9999`) |

**Nota sobre el rango de exclusión:** el umbral `1e-10` excluye únicamente puntos que están matemáticamente en la asíntota (o a `1e-10` de distancia). Puntos cercanos pero no exactos se incluyen con su valor real (grande pero finito).

### 7.3. Comportamiento del frontend ante discontinuidades

Con la información del contrato, el frontend puede detectar discontinuidades de dos maneras:

**A. Por ausencia de puntos en el array:**

Los puntos excluidos **no aparecen** en `points`. El frontend detecta la discontinuidad comparando `x` de puntos consecutivos:

```javascript
const step = data.range.step;
const threshold = step * 1.5;
for (let i = 1; i < points.length; i++) {
    if (points[i].x - points[i-1].x > threshold) {
        // Hay una discontinuidad entre points[i-1] y points[i]
        // No dibujar segmento entre ellos
    }
}
```

**B. Por comparación de `point_count` vs `expected_total_points`:**

Si `point_count < expected_total_points`, el frontend sabe que hay al menos una exclusión, pero no dónde está. Útil como señal general, pero insuficiente para dibujar correctamente.

**Recomendación:** método A. Funciona porque `step` es uniforme.

### 7.4. Ejemplo paso a paso de `1/x`

Solicitud: `x_min = -1, x_max = 1, step = 0.5`.

Puntos esperados: `x ∈ {-1, -0.5, 0, 0.5, 1}` (5 puntos).

Evaluaciones:

| `x` | `1/x` | Resultado |
|---:|---:|---|
| `-1` | `-1` | Válido → incluir |
| `-0.5` | `-2` | Válido → incluir |
| `0` | — | `ZeroDivisionError` → excluir |
| `0.5` | `2` | Válido → incluir |
| `1` | `1` | Válido → incluir |

Respuesta: `point_count = 4`, `excluded_count = 1`, `points = [{x:-1,y:-1}, {x:-0.5,y:-2}, {x:0.5,y:2}, {x:1,y:1}]`.

Frontend ve `points[1].x = -0.5` y `points[2].x = 0.5` → diferencia `1.0 = 2 * step` → detecta discontinuidad → no dibuja segmento entre ellos. ✓

### 7.5. Ejemplo paso a paso de `tan(x)` en `RAD`

Solicitud: `x_min = 1.5, x_max = 1.6, step = 0.05`. Modo `RAD`.

Puntos esperados: `x ∈ {1.5, 1.55, 1.6}` (3 puntos).

Evaluaciones:

| `x` | `cos(x)` | `|cos(x)| < 1e-10`? | Resultado |
|---:|---:|---|---|
| `1.5` | `0.0707` | No | Válido → `tan(1.5) ≈ 14.10` |
| `1.55` | `0.0207` | No | Válido → `tan(1.55) ≈ 48.08` |
| `1.6` | `-0.0292` | No | Válido → `tan(1.6) ≈ -34.23` |

Ninguna asíntota cae exactamente en los puntos (la asíntota es `π/2 ≈ 1.5708`). Todos válidos.

Respuesta: `point_count = 3, excluded_count = 0`. Los puntos `{1.5, 14.10}`, `{1.55, 48.08}`, `{1.6, -34.23}` forman un segmento casi vertical entre `1.55` y `1.6`, visualmente indistinguible de una asíntota. El frontend puede decidir si aplicar heurísticas para "cortar" segmentos con magnitudes excesivas (por ejemplo, si `|y| > 1e6`).

**Nota:** esta es una limitación conocida del método: la asíntota matemáticamente exacta solo se excluye cuando el muestreo coincide con ella (caso raro). En la práctica, el frontend debe aplicar lógica de presentación (como `thresholding`) para evitar líneas verticales no deseadas.

## 8. Catálogo de errores específicos

### 8.1. Tabla de errores

| Situación | HTTP | Código | Excepción Python | Origen |
|---|---|---|---|---|
| `Content-Type` no JSON | 415 | `41501` | `ValidationError` | Capa API |
| Cuerpo no es JSON válido | 400 | `40001` | `ValidationError` | Capa API |
| `functions` ausente, no es array, vacío o > 5 elementos | 400 | `40001` | `ValidationError` | Capa API |
| Elemento de `functions` no es objeto | 400 | `40001` | `ValidationError` | Capa API |
| `functions[i].expression` ausente o tipo incorrecto | 400 | `40001` | `ValidationError` | Capa API |
| `functions[i].label` tipo incorrecto o longitud > 64 | 400 | `40001` | `ValidationError` | Capa API |
| `x_min`, `x_max` o `step` ausentes o no numéricos finitos | 400 | `40001` | `ValidationError` | Capa API |
| `x_min >= x_max` | 400 | `40001` | `ValidationError` | Capa API |
| `step <= 0` | 400 | `40001` | `ValidationError` | Capa API |
| `angle_mode` inválido | 400 | `40001` | `ValidationError` | Capa API |
| `mode` distinto de `"graph"` | 400 | `40003` | `UnsupportedOperationError` | Capa API |
| `expected_total_points > 10000` | 422 | `42202` | `LimitExceededError` | Capa API / `Validators` |
| Expresión vacía | 400 | `40002` | `MalformedExpressionError` | `ExpressionParser` |
| Expresión con sintaxis inválida | 400 | `40002` | `MalformedExpressionError` | `ExpressionParser` |
| Expresión con variable no permitida (`ANS`) | 400 | `40002` | `MalformedExpressionError` | `ExpressionParser` |
| Expresión con identificador desconocido | 400 | `40002` | `MalformedExpressionError` | `ExpressionParser` |
| Expresión con función no habilitada en `graph` (ej. `factorial`, `atan`) | 400 | `40003` | `UnsupportedOperationError` | `ExpressionParser` |
| Expresión excede 500 caracteres | 413 | `41301` | `LimitExceededError` | `Validators` |
| AST supera profundidad de 50 | 422 | `42202` | `LimitExceededError` | `ExpressionParser` |
| Nodo AST prohibido | 422 | `42205` | `SecurityViolationError` | `ExpressionParser` |

**Nota importante:** los errores de dominio durante la evaluación de puntos individuales (`ValueError`, `ZeroDivisionError`, `MathDomainError`, `OverflowError`) **no son errores fatales**. Se traducen a exclusión del punto (incremento de `excluded_count`). Solo los errores de parseo AST (previos a la evaluación) abortan la solicitud completa.

### 8.2. Ejemplos de respuestas de error

**Rango inválido:**
```json
// Request
{ "functions": [{"expression": "x"}], "x_min": 10, "x_max": 5, "step": 1 }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "El rango del eje X es inválido.",
        "details": [
            { "field": "x_min", "reason": "Debe ser estrictamente menor que x_max." }
        ]
    }
}
```

**Paso inválido:**
```json
// Request
{ "functions": [{"expression": "x"}], "x_min": 0, "x_max": 10, "step": -1 }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "El paso 'step' debe ser mayor que cero.",
        "details": [
            { "field": "step", "reason": "Debe ser un número finito y positivo." }
        ]
    }
}
```

**Demasiados puntos:**
```json
// Request
{ "functions": [{"expression": "x"}], "x_min": 0, "x_max": 1, "step": 0.00001 }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42202,
        "message": "La cantidad de puntos solicitada excede el máximo permitido (10000).",
        "details": [
            { "field": "step", "reason": "Genera aproximadamente 100001 puntos; reduce el rango o aumenta el paso." }
        ]
    }
}
```

**Función no habilitada en modo gráfico:**
```json
// Request
{
    "functions": [{"expression": "factorial(x)"}],
    "x_min": 0, "x_max": 5, "step": 1
}

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40003,
        "message": "La función 'factorial' no está habilitada en el modo gráfico."
    }
}
```

**Variable `ANS` en modo gráfico:**
```json
// Request
{
    "functions": [{"expression": "ANS + x"}],
    "x_min": 0, "x_max": 5, "step": 1
}

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40002,
        "message": "La variable 'ANS' no está permitida en modo gráfico. Solo 'x' está disponible."
    }
}
```

**Más de 5 funciones:**
```json
// Request
{
    "functions": [
        {"expression": "x"},
        {"expression": "x^2"},
        {"expression": "x^3"},
        {"expression": "x^4"},
        {"expression": "x^5"},
        {"expression": "x^6"}
    ],
    "x_min": 0, "x_max": 1, "step": 0.1
}

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "El campo 'functions' excede el máximo de 5 funciones.",
        "details": [
            { "field": "functions", "reason": "Se recibieron 6 funciones; máximo permitido: 5." }
        ]
    }
}
```

## 9. Ejemplos por requisito funcional

Se omiten `meta`, `range`, `angle_mode` y `label` (cuando coincide con `expression`) por brevedad salvo cuando son relevantes.

### RF-045 — Ingreso de expresiones con variable `x`

```json
// x^2 evaluado en x = 2 retorna 4
{
    "functions": [{"expression": "x^2"}],
    "x_min": 2, "x_max": 2.1, "step": 0.1
}
// → points[0] = {x: 2, y: 4}

// Expresión sin x se trata como constante
{
    "functions": [{"expression": "5"}],
    "x_min": 0, "x_max": 2, "step": 1
}
// → points = [{x: 0, y: 5}, {x: 1, y: 5}, {x: 2, y: 5}]

// Variable distinta de x → error
{
    "functions": [{"expression": "y + 1"}],
    "x_min": 0, "x_max": 1, "step": 0.5
}
// → 40002 MALFORMED_EXPRESSION (y no permitida)
```

### RF-046 — Funciones lineales

```json
// 2x + 1
{
    "functions": [{"expression": "2*x + 1"}],
    "x_min": -1, "x_max": 1, "step": 1
}
// → points = [{x:-1,y:-1}, {x:0,y:1}, {x:1,y:3}]

// Pendiente negativa
{
    "functions": [{"expression": "-3*x + 5"}],
    "x_min": 0, "x_max": 2, "step": 1
}
// → points = [{x:0,y:5}, {x:1,y:2}, {x:2,y:-1}]
```

### RF-047 — Funciones cuadráticas y polinómicas

```json
// x^2 - 4
{
    "functions": [{"expression": "x^2 - 4"}],
    "x_min": -3, "x_max": 3, "step": 1
}
// → points = [{x:-3,y:5}, {x:-2,y:0}, {x:-1,y:-3}, {x:0,y:-4}, {x:1,y:-3}, {x:2,y:0}, {x:3,y:5}]

// Polinomio de grado 3
{
    "functions": [{"expression": "x^3 - x"}],
    "x_min": -2, "x_max": 2, "step": 1
}
// → points = [{x:-2,y:-6}, {x:-1,y:0}, {x:0,y:0}, {x:1,y:0}, {x:2,y:6}]
```

### RF-048 — Funciones exponenciales y logarítmicas

```json
// exp(x)
{
    "functions": [{"expression": "exp(x)"}],
    "x_min": 0, "x_max": 2, "step": 1
}
// → points = [{x:0,y:1}, {x:1,y:2.718...}, {x:2,y:7.389...}]

// log(x) — omite x ≤ 0
{
    "functions": [{"expression": "log(x)"}],
    "x_min": -1, "x_max": 2, "step": 1
}
// → point_count = 2, excluded_count = 2
// → points = [{x:1,y:0}, {x:2,y:0.301...}]

// ln(x) — omite x ≤ 0
{
    "functions": [{"expression": "ln(x)"}],
    "x_min": 0, "x_max": 2, "step": 1
}
// → point_count = 2, excluded_count = 1 (x=0 excluido)
// → points = [{x:1,y:0}, {x:2,y:0.693...}]
```

### RF-049 — Funciones trigonométricas

```json
// sin(x) en RAD
{
    "functions": [{"expression": "sin(x)"}],
    "x_min": 0, "x_max": 3.1416, "step": 1.5708,
    "angle_mode": "RAD"
}
// → aprox [{x:0,y:0}, {x:1.5708,y:1}, {x:3.1416,y:~0}]

// tan(x) — omite asíntotas
{
    "functions": [{"expression": "tan(x)"}],
    "x_min": 0, "x_max": 3.1416, "step": 0.7854,
    "angle_mode": "RAD"
}
// → point_count = 4 (el punto cercano a pi/2 no está exactamente en la asíntota)
// → si el paso hubiera caído exactamente en pi/2, se excluiría

// sin(x) en DEG
{
    "functions": [{"expression": "sin(x)"}],
    "x_min": 0, "x_max": 180, "step": 90,
    "angle_mode": "DEG"
}
// → points = [{x:0,y:0}, {x:90,y:1}, {x:180,y:~0}]
```

### RF-050 — Configuración de intervalos

```json
// x_min < x_max y step > 0 → válido
{ "functions": [{"expression": "x"}], "x_min": -5, "x_max": 5, "step": 1 }

// x_min >= x_max → error 40001
{ "functions": [{"expression": "x"}], "x_min": 5, "x_max": 5, "step": 1 }

// step <= 0 → error 40001
{ "functions": [{"expression": "x"}], "x_min": 0, "x_max": 1, "step": 0 }

// cantidad de puntos límite superada → error 42202
{ "functions": [{"expression": "x"}], "x_min": 0, "x_max": 1000, "step": 0.01 }
```

### RF-051 — Generación de coordenadas

```json
{
    "functions": [{"expression": "x^2"}],
    "x_min": -2, "x_max": 2, "step": 1
}
// → points en orden creciente de x
// → estructura [{x: <number>, y: <number>}, ...]
// → NaN/Inf excluidos (ver §7.1)
```

### RF-052 — Visualización de puntos y coordenadas

La estructura de respuesta (§5.1) está diseñada para consumo directo por Chart.js, SVG nativo, o cualquier librería de gráficos:

- `functions[i].points` es un array de `{x, y}` que se puede pasar directamente al dataset de Chart.js.
- `functions[i].label` sirve como nombre de serie.
- `range.step` permite al frontend detectar discontinuidades (§7.3).
- `angle_mode` en `data` permite mostrar en UI el modo activo.

### RF-053 — Múltiples funciones simultáneas

```json
{
    "functions": [
        {"expression": "x^2", "label": "Cuadrática"},
        {"expression": "x^3", "label": "Cúbica"},
        {"expression": "sin(x)", "label": "Seno"}
    ],
    "x_min": -2, "x_max": 2, "step": 1,
    "angle_mode": "RAD"
}
// → functions: array de 3 objetos, cada uno con point_count y points
// → cada función tiene su propia exclusión (independiente)
```

### RF-054 — Manejo de discontinuidades

```json
// 1/x omite x = 0
{
    "functions": [{"expression": "1/x"}],
    "x_min": -1, "x_max": 1, "step": 0.5
}
// → point_count = 4, excluded_count = 1
// → points sin {x: 0}

// tan(x) omite asíntotas exactas (si el muestreo coincide)
{
    "functions": [{"expression": "tan(x)"}],
    "x_min": 1.5, "x_max": 1.6, "step": 0.05,
    "angle_mode": "RAD"
}
// → si step no cae en pi/2, point_count = 3, excluded_count = 0
// → frontend usa heurísticas para evitar líneas verticales

// log(x) omite x ≤ 0
{
    "functions": [{"expression": "log(x)"}],
    "x_min": -1, "x_max": 1, "step": 0.5
}
// → point_count = 2, excluded_count = 3 (x=-1, -0.5, 0 excluidos)
// → points = [{x:0.5, y:-0.301...}, {x:1, y:0}]
```

## 10. Consideraciones de UX y frontend

### 10.1. Capacidades habilitadas por el contrato

- **Múltiples curvas simultáneas:** `functions` array permite graficar varias curvas con una sola llamada. El frontend itera `data.functions` y crea un dataset por cada una.
- **Etiquetado de series:** `label` sirve para la leyenda. Si no se envía, coincide con `expression`.
- **Detección de discontinuidades:** `point_count` vs `expected_total_points` indica si hubo exclusiones; el gap entre `points[i].x` y `points[i+1].x` (si es `> 1.5 * step`) identifica dónde.
- **Modo angular visible:** `angle_mode` en `data` permite mostrar en UI si se está graficando en grados o radianes.
- **Metadatos de rango:** `range` permite al frontend configurar los ejes sin recalcular.

### 10.2. Recomendaciones de renderizado

1.  **Saltar segmentos discontinuos:** si `points[i].x - points[i-1].x > step * 1.5`, no conectar los puntos (dejar un hueco).
2.  **Manejo de valores extremos:** `tan(x)` cerca de asíntotas produce valores de `y` muy grandes. Considerar clipping de `y` a un umbral (ej. `|y| > 1e6`) para evitar escalas que aplasten la curva.
3.  **Autoescalado de ejes:** calcular `y_min`/`y_max` de los puntos válidos, con opción de clipping por percentiles (ej. descartar el 1% superior/inferior para evitar outliers).
4.  **Colores por función:** asignar un color distinto por cada `functions[i]` para distinguirlas visualmente.
5.  **Tooltips:** al hacer hover sobre un punto, mostrar `x`, `y`, y `label` de la función.

## 11. Limitaciones conocidas de la V1

Documentadas para evitar expectativas incorrectas:

- **No hay interpolación entre puntos.** El frontend dibuja líneas rectas entre puntos consecutivos. Para curvas suaves se necesita un paso más pequeño.
- **Detección de asíntotas de `tan` solo en puntos exactos.** Ver §7.2 y §7.5. El frontend debe complementar con heurísticas.
- **Sin soporte para funciones implícitas** (`x^2 + y^2 = 4`). Solo funciones explícitas `y = f(x)`.
- **Sin soporte para coordenadas polares.** Solo cartesianas.
- **Sin zoom/pan en el backend.** El frontend puede solicitar nuevos rangos y volver a llamar.
- **Sin detección automática de puntos de interés** (raíces, máximos, mínimos, intersecciones). El frontend puede calcularlos localmente sobre `points`.
- **Sin anti-aliasing ni suavizado.** Responsabilidad del renderizador del frontend (Canvas/SVG).
- **Tamaño de respuesta:** 10.000 puntos × 5 funciones = ~50.000 objetos JSON. Puede ser lento de transferir; considerar reducir `expected_total_points` en gráficos interactivos.

## 12. Referencias

- `docs/requisitos/requisitos-funcionales.md` (RF-045 a RF-054)
- `docs/requisitos/requisitos-no-funcionales.md` (RNF-01, RNF-03)
- `docs/requisitos/especificacion-matematica.md` (§3, §8)
- `docs/arquitectura/estructura-del-proyecto.md`
- `docs/arquitectura/arquitectura-del-backend.md`
- `docs/api/vision-general-api.md`
- `docs/api/gramatica-expresiones.md` (modo `graph`, whitelist `GRAPH`, `x`)
- `docs/api/cientifica.md` (§6 `angle_mode`, §8.1 detección de asíntotas)

## 13. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición del contrato de `POST /api/graph`: solicitud con múltiples funciones, generación de coordenadas con paso configurable, manejo de discontinuidades por exclusión, detección de asíntotas de `tan`, reutilización de `angle_mode`, catálogo de errores y ejemplos por requisito funcional. |