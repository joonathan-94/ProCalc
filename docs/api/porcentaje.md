# Contrato de API — Calculadora Porcentual

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Contrato de API: Calculadora Porcentual |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define el contrato completo del endpoint `POST /api/percentage`, responsable de resolver los cálculos porcentuales especializados del Módulo 02 de ProCalc. Cubre los requisitos funcionales **RF-015 a RF-022**.

A diferencia de `/api/calculate`, este endpoint **no consume la gramática de expresiones** (`gramatica-expresiones.md`): recibe parámetros estructurados JSON y utiliza un patrón de **unión discriminada** por el campo `operation`, permitiendo exponer siete operaciones porcentuales bajo un único endpoint con contratos individuales bien definidos.

Los cálculos se realizan con `Decimal` y redondeo `ROUND_HALF_UP` según `especificacion-matematica.md` §3.1 y §5.

## 3. Definición del endpoint

| Atributo | Valor |
|---|---|
| **Método HTTP** | `POST` |
| **Ruta** | `/api/percentage` |
| **Blueprint** | `percentage_bp` |
| **Autenticación** | Ninguna (V1) |
| **Content-Type (request)** | `application/json; charset=utf-8` |
| **Content-Type (response)** | `application/json; charset=utf-8` |
| **Rate limit** | 60 solicitudes/minuto por IP |
| **Idempotencia** | Sí. El backend no almacena estado. |
| **Modo evaluado** | `percentage` |
| **Requisitos cubiertos** | RF-015 a RF-022 |

## 4. El campo `operation` — patrón de unión discriminada

La solicitud incluye un campo obligatorio `operation` que determina qué conjunto de parámetros adicionales es requerido y qué forma tiene la respuesta. El cliente **debe** enviar los parámetros exactos para la operación elegida; enviar parámetros de otra operación es un error de validación.

### 4.1. Operaciones disponibles

| `operation` | Requisito | Propósito |
|---|---|---|
| `"percentage_of"` | RF-015 | Calcular `P%` de una cantidad. |
| `"discount"` | RF-016 | Aplicar un descuento porcentual. |
| `"increment"` | RF-017 | Aplicar un incremento porcentual. |
| `"percentage_difference"` | RF-018 | Diferencia porcentual entre dos valores respecto a su promedio. |
| `"variation"` | RF-019 | Variación porcentual de un valor inicial a uno final. |
| `"original_value"` | RF-020 | Recuperar el valor original antes de un descuento o incremento. |
| `"successive"` | RF-021, RF-022 | Aplicar una cadena de incrementos y/o descuentos sucesivos (misma naturaleza o mixta). |

### 4.2. Reglas del campo

1.  `operation` es **obligatorio** y de tipo `string`. Si falta o su tipo es incorrecto → `40001 VALIDATION_ERROR`.
2.  Si `operation` no pertenece al conjunto anterior → `40003 UNSUPPORTED_OPERATION`.
3.  `operation` es **sensible a mayúsculas**: `"Discount"` o `"DISCOUNT"` son inválidos.
4.  Los campos de la solicitud son **acumulativos por operación**: la operación `"discount"` requiere `amount` y `percentage`; la operación `"variation"` requiere `initial_value` y `final_value`. No se aceptan campos de otras operaciones (se ignoran si son desconocidos, o se rechazan si colisionan con la validación estricta de esquema).

## 5. Convenciones comunes

### 5.1. Tipos numéricos aceptados

- Todos los campos numéricos de la solicitud deben ser **números JSON finitos** (`int` o `float`). No se aceptan cadenas, booleanos, `null`, `NaN` ni `Infinity`.
- Ejemplos válidos: `50000`, `40`, `-12.5`, `0`, `3.14`.
- Ejemplos inválidos: `"50000"`, `true`, `null`, `NaN`, `Infinity`.

### 5.2. Precisión y redondeo

| Aspecto | Regla |
|---|---|
| **Cálculo interno** | `Decimal` con precisión de 28 dígitos (configuración estándar de Python). |
| **Redondeo de salida** | `ROUND_HALF_UP`, **4 decimales**. |
| **Formato JSON** | Los resultados se serializan como `number`. Valores exactos como `20000` se serializan sin decimales (`20000`); valores fraccionarios se serializan con hasta 4 decimales (`18.1818`). |
| **Cálculos intermedios** | Se ejecutan con la precisión completa de `Decimal`. El redondeo se aplica **solo** a los valores de salida. |
| **Normalización de `-0`** | `-0.0` se normaliza a `0` antes de serializar. |

### 5.3. Validación de campos numéricos comunes

| Campo | Tipo | Rango | Obligatorio |
|---|---|---|---|
| `amount` | number finito | Sin restricción (acepta negativos) | Según operación |
| `percentage` (genérico) | number finito | Según operación | Según operación |
| `value_a`, `value_b` | number finito | Sin restricción | Según operación |
| `initial_value`, `final_value` | number finito | Sin restricción | Según operación |
| `final_amount` | number finito | Sin restricción | Según operación |
| `type` (en `original_value`, `successive.steps`) | string enum | `"discount"` o `"increment"` | Según operación |
| `steps` (en `successive`) | array<object> | 1 a 20 elementos | Según operación |

### 5.4. Convención de `amount` en solicitud vs `original_amount` en respuesta

Siguiendo el ejemplo de `README.md`, la solicitud utiliza el nombre `amount` para la cantidad base y la respuesta lo refleja como `original_amount` para mayor claridad semántica.

### 5.5. Flujo de la solicitud

```mermaid
flowchart LR
    A[Cliente JS] -->|POST /api/percentage| B[percentage_bp]
    B -->|Validación de esquema| C{operation + campos}
    C -->|Faltantes o tipo incorrecto| E1[40001]
    C -->|Operation desconocida| E2[40003]
    C -->|Operación válida| D[MathService.calculate_percentage]
    D --> ENG[PercentageEngine.execute]
    ENG -->|División por cero / dominio indefinido| E3[42204]
    ENG -->|Cálculo ok| R[Envelope success 200]
    E1 & E2 & E3 --> M[Envelope error 4xx]
```

## 6. Operaciones

### 6.1. `percentage_of` (RF-015)

Calcula `P%` de una cantidad `C`. Fórmula: `resultado = C × (P / 100)`.

**Request:**

| Campo | Tipo | Obligatorio | Rango | Descripción |
|---|---|---|---|---|
| `operation` | string | Sí | `"percentage_of"` | — |
| `amount` | number | Sí | Finito | Cantidad base `C`. Acepta negativos. |
| `percentage` | number | Sí | Finito | Porcentaje `P`. Acepta negativos y valores mayores a 100. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `amount` | number | Cantidad base ecoada. |
| `percentage` | number | Porcentaje ecoado. |
| `result` | number | Resultado `C × P / 100`, redondeado a 4 decimales. |

**Ejemplo:**

```json
// Request
{ "operation": "percentage_of", "amount": 50000, "percentage": 40 }

// Response
{
    "status": "success",
    "data": {
        "amount": 50000,
        "percentage": 40,
        "result": 20000
    }
}
```

### 6.2. `discount` (RF-016)

Aplica un descuento `P%` a una cantidad `C`. Fórmulas: `D = C × (P / 100)`; `F = C − D`.

**Request:**

| Campo | Tipo | Obligatorio | Rango | Descripción |
|---|---|---|---|---|
| `operation` | string | Sí | `"discount"` | — |
| `amount` | number | Sí | Finito | Cantidad base `C`. |
| `percentage` | number | Sí | `[0, 100]` | Porcentaje de descuento. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `original_amount` | number | Cantidad base ecoada. |
| `percentage` | number | Porcentaje ecoado. |
| `discount_amount` | number | Monto del descuento `D`. |
| `final_amount` | number | Valor final `F`. |

**Ejemplo:**

```json
// Request
{ "operation": "discount", "amount": 50000, "percentage": 40 }

// Response
{
    "status": "success",
    "data": {
        "original_amount": 50000,
        "percentage": 40,
        "discount_amount": 20000,
        "final_amount": 30000
    }
}
```

**Validaciones específicas:**
- `percentage < 0` o `percentage > 100` → `40001 VALIDATION_ERROR`.
- `percentage = 0` → `final_amount = original_amount`, `discount_amount = 0`. Válido.
- `percentage = 100` → `final_amount = 0`, `discount_amount = original_amount`. Válido.

### 6.3. `increment` (RF-017)

Aplica un incremento `P%` a una cantidad `C`. Fórmulas: `D = C × (P / 100)`; `F = C + D`.

**Request:**

| Campo | Tipo | Obligatorio | Rango | Descripción |
|---|---|---|---|---|
| `operation` | string | Sí | `"increment"` | — |
| `amount` | number | Sí | Finito | Cantidad base `C`. |
| `percentage` | number | Sí | `[0, ∞)` | Porcentaje de incremento. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `original_amount` | number | Cantidad base ecoada. |
| `percentage` | number | Porcentaje ecoado. |
| `increment_amount` | number | Monto del incremento `D`. |
| `final_amount` | number | Valor final `F`. |

**Ejemplo:**

```json
// Request
{ "operation": "increment", "amount": 50000, "percentage": 19 }

// Response
{
    "status": "success",
    "data": {
        "original_amount": 50000,
        "percentage": 19,
        "increment_amount": 9500,
        "final_amount": 59500
    }
}
```

**Validaciones específicas:**
- `percentage < 0` → `40001 VALIDATION_ERROR`. Para descuentos debe usarse la operación `discount`.
- `percentage = 0` → `final_amount = original_amount`. Válido.

### 6.4. `percentage_difference` (RF-018)

Calcula la diferencia porcentual entre dos cantidades `A` y `B` respecto a su promedio. Fórmula: `dif% = |A − B| / ((A + B) / 2) × 100`.

**Request:**

| Campo | Tipo | Obligatorio | Rango | Descripción |
|---|---|---|---|---|
| `operation` | string | Sí | `"percentage_difference"` | — |
| `value_a` | number | Sí | Finito | Valor `A`. |
| `value_b` | number | Sí | Finito | Valor `B`. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `value_a` | number | Valor `A` ecoado. |
| `value_b` | number | Valor `B` ecoado. |
| `average` | number | Promedio `(A + B) / 2`. |
| `difference_percentage` | number | Diferencia porcentual (redondeada a 4 decimales). |

**Ejemplo:**

```json
// Request
{ "operation": "percentage_difference", "value_a": 100, "value_b": 120 }

// Response
{
    "status": "success",
    "data": {
        "value_a": 100,
        "value_b": 120,
        "average": 110,
        "difference_percentage": 18.1818
    }
}
```

**Validaciones específicas:**
- `value_a + value_b = 0` (denominador nulo) → `42204 UNDEFINED_OPERATION`. El promedio es cero y la diferencia porcentual no está definida.
- `value_a = value_b` → `difference_percentage = 0`. Válido.

### 6.5. `variation` (RF-019)

Calcula la variación porcentual de un valor inicial a uno final. Fórmula: `var% = ((final − inicial) / inicial) × 100`.

**Request:**

| Campo | Tipo | Obligatorio | Rango | Descripción |
|---|---|---|---|---|
| `operation` | string | Sí | `"variation"` | — |
| `initial_value` | number | Sí | Finito | Valor inicial. |
| `final_value` | number | Sí | Finito | Valor final. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `initial_value` | number | Valor inicial ecoado. |
| `final_value` | number | Valor final ecoado. |
| `variation_percentage` | number | Variación porcentual (redondeada a 4 decimales). |
| `direction` | string enum | `"increase"`, `"decrease"` o `"no_change"`. |

**Ejemplo:**

```json
// Request
{ "operation": "variation", "initial_value": 40000, "final_value": 50000 }

// Response
{
    "status": "success",
    "data": {
        "initial_value": 40000,
        "final_value": 50000,
        "variation_percentage": 25,
        "direction": "increase"
    }
}
```

**Validaciones específicas:**
- `initial_value = 0` → `42204 UNDEFINED_OPERATION`. La variación respecto a cero no está definida.
- `initial_value = final_value` → `variation_percentage = 0`, `direction = "no_change"`.
- `final_value < initial_value` → `variation_percentage < 0`, `direction = "decrease"`.

### 6.6. `original_value` (RF-020)

Recupera el valor original `C` a partir del valor final `F` y el porcentaje `P` aplicado. Fórmulas:
- Descuento: `C = F / (1 − P/100)`.
- Incremento: `C = F / (1 + P/100)`.

**Request:**

| Campo | Tipo | Obligatorio | Rango | Descripción |
|---|---|---|---|---|
| `operation` | string | Sí | `"original_value"` | — |
| `final_amount` | number | Sí | Finito | Valor final `F`. |
| `percentage` | number | Sí | `[0, 100)` para `discount`; `[0, ∞)` para `increment` | Porcentaje aplicado. |
| `type` | string enum | Sí | `"discount"` o `"increment"` | Naturaleza de la operación inversa. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `original_amount` | number | Valor original `C` recuperado. |
| `final_amount` | number | Valor final ecoado. |
| `percentage` | number | Porcentaje ecoado. |
| `type` | string | Tipo ecoado. |

**Ejemplo:**

```json
// Request
{
    "operation": "original_value",
    "final_amount": 30000,
    "percentage": 40,
    "type": "discount"
}

// Response
{
    "status": "success",
    "data": {
        "original_amount": 50000,
        "final_amount": 30000,
        "percentage": 40,
        "type": "discount"
    }
}
```

**Ejemplo con incremento:**

```json
// Request
{
    "operation": "original_value",
    "final_amount": 59500,
    "percentage": 19,
    "type": "increment"
}

// Response
{
    "status": "success",
    "data": {
        "original_amount": 50000,
        "final_amount": 59500,
        "percentage": 19,
        "type": "increment"
    }
}
```

**Validaciones específicas:**
- `type = "discount"` y `percentage = 100` → `42204 UNDEFINED_OPERATION`. El divisor `1 − 100/100 = 0` produce una división por cero.
- `type = "discount"` y `percentage > 100` → `40001 VALIDATION_ERROR`.
- `type = "increment"` y `percentage < 0` → `40001 VALIDATION_ERROR`.

### 6.7. `successive` (RF-021, RF-022)

Aplica una cadena de incrementos y/o descuentos sucesivos a una cantidad base. Cubre tanto las cadenas de misma naturaleza (RF-021: todos incrementos o todos descuentos) como las cadenas mixtas (RF-022: descuento seguido de incremento, o viceversa).

**Fórmula:** `F = C × Π (1 ± Pᵢ/100)`, donde el signo es `−` para `discount` y `+` para `increment`.

> **Nota sobre el orden:** todas las operaciones de la cadena son multiplicativas, por lo que el resultado final es independiente del orden de los pasos (conmutatividad de la multiplicación). El array `steps` de la respuesta preserva el orden de la solicitud para trazabilidad y muestra el `amount_after` acumulado tras cada paso.

**Request:**

| Campo | Tipo | Obligatorio | Rango | Descripción |
|---|---|---|---|---|
| `operation` | string | Sí | `"successive"` | — |
| `amount` | number | Sí | Finito | Cantidad base `C`. |
| `steps` | array<object> | Sí | 1 a 20 elementos | Cadena de operaciones porcentuales. |

**Estructura de cada elemento de `steps`:**

| Campo | Tipo | Obligatorio | Rango | Descripción |
|---|---|---|---|---|
| `type` | string enum | Sí | `"discount"` o `"increment"` | Tipo de operación del paso. |
| `percentage` | number | Sí | `[0, 100]` para `discount`; `[0, ∞)` para `increment` | Porcentaje del paso. |

**Response `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `original_amount` | number | Cantidad base ecoada. |
| `steps` | array<object> | Traza de la cadena aplicada. |
| `steps[].order` | integer | Número de orden (1-indexado). |
| `steps[].type` | string | Tipo del paso ecoado. |
| `steps[].percentage` | number | Porcentaje del paso ecoado. |
| `steps[].factor` | number | Factor multiplicativo `1 ± P/100`, redondeado a 4 decimales. |
| `steps[].amount_after` | number | Cantidad acumulada tras este paso, redondeada a 4 decimales. |
| `final_amount` | number | Cantidad final tras todos los pasos. |

**Ejemplo — cadena de incrementos (RF-021 CA-021.1):**

```json
// Request
{
    "operation": "successive",
    "amount": 100,
    "steps": [
        { "type": "increment", "percentage": 10 },
        { "type": "increment", "percentage": 20 }
    ]
}

// Response
{
    "status": "success",
    "data": {
        "original_amount": 100,
        "steps": [
            { "order": 1, "type": "increment", "percentage": 10, "factor": 1.1, "amount_after": 110 },
            { "order": 2, "type": "increment", "percentage": 20, "factor": 1.2, "amount_after": 132 }
        ],
        "final_amount": 132
    }
}
```

**Ejemplo — cadena de descuentos (RF-021 CA-021.2):**

```json
// Request
{
    "operation": "successive",
    "amount": 100,
    "steps": [
        { "type": "discount", "percentage": 10 },
        { "type": "discount", "percentage": 20 }
    ]
}

// Response
{
    "status": "success",
    "data": {
        "original_amount": 100,
        "steps": [
            { "order": 1, "type": "discount", "percentage": 10, "factor": 0.9, "amount_after": 90 },
            { "order": 2, "type": "discount", "percentage": 20, "factor": 0.8, "amount_after": 72 }
        ],
        "final_amount": 72
    }
}
```

**Ejemplo — cadena mixta (RF-022):**

```json
// Request
{
    "operation": "successive",
    "amount": 100,
    "steps": [
        { "type": "discount", "percentage": 10 },
        { "type": "increment", "percentage": 20 }
    ]
}

// Response
{
    "status": "success",
    "data": {
        "original_amount": 100,
        "steps": [
            { "order": 1, "type": "discount", "percentage": 10, "factor": 0.9, "amount_after": 90 },
            { "order": 2, "type": "increment", "percentage": 20, "factor": 1.2, "amount_after": 108 }
        ],
        "final_amount": 108
    }
}
```

**Validaciones específicas:**
- `steps` vacío → `40001 VALIDATION_ERROR`.
- `steps` con más de 20 elementos → `40001 VALIDATION_ERROR`.
- `steps[i].type` no es `"discount"` ni `"increment"` → `40001 VALIDATION_ERROR`.
- `steps[i].percentage` fuera de rango según `type` → `40001 VALIDATION_ERROR`.
- Los campos `amount` y `percentage` de cada paso faltantes o con tipo incorrecto → `40001 VALIDATION_ERROR`.

## 7. Catálogo de errores específicos

| Situación | HTTP | Código | Excepción Python | Origen |
|---|---|---|---|---|
| `Content-Type` no JSON | 415 | `41501` | `ValidationError` | Capa API |
| Cuerpo no es JSON válido | 400 | `40001` | `ValidationError` | Capa API |
| `operation` ausente o de tipo incorrecto | 400 | `40001` | `ValidationError` | Capa API |
| `operation` desconocida | 400 | `40003` | `UnsupportedOperationError` | Capa API |
| Campos obligatorios faltantes | 400 | `40001` | `ValidationError` | Capa API |
| Campo numérico con tipo incorrecto o no finito | 400 | `40001` | `ValidationError` | Capa API |
| `percentage` fuera de rango según operación | 400 | `40001` | `ValidationError` | Capa API |
| `steps` vacío o con más de 20 elementos | 400 | `40001` | `ValidationError` | Capa API |
| `steps[i].type` inválido | 400 | `40001` | `ValidationError` | Capa API |
| `value_a + value_b = 0` en `percentage_difference` | 422 | `42204` | `MathDomainError` | `PercentageEngine` |
| `initial_value = 0` en `variation` | 422 | `42204` | `MathDomainError` | `PercentageEngine` |
| `original_value` con `discount` y `percentage = 100` | 422 | `42204` | `MathDomainError` | `PercentageEngine` |

### 7.1. Ejemplos de respuestas de error

**Operación desconocida:**
```json
// Request
{ "operation": "apply_discount", "amount": 50000, "percentage": 40 }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40003,
        "message": "La operación 'apply_discount' no está soportada.",
        "details": [
            {
                "field": "operation",
                "reason": "Valores permitidos: percentage_of, discount, increment, percentage_difference, variation, original_value, successive."
            }
        ]
    }
}
```

**Descuento con porcentaje fuera de rango:**
```json
// Request
{ "operation": "discount", "amount": 50000, "percentage": 150 }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "El porcentaje está fuera del rango permitido para la operación 'discount'.",
        "details": [
            { "field": "percentage", "reason": "Debe estar en el rango [0, 100]." }
        ]
    }
}
```

**Variación con valor inicial cero:**
```json
// Request
{ "operation": "variation", "initial_value": 0, "final_value": 50000 }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42204,
        "message": "La variación porcentual no está definida cuando el valor inicial es cero."
    }
}
```

**Original value con descuento del 100%:**
```json
// Request
{
    "operation": "original_value",
    "final_amount": 0,
    "percentage": 100,
    "type": "discount"
}

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42204,
        "message": "No se puede recuperar el valor original con un descuento del 100% (división por cero)."
    }
}
```

## 8. Ejemplos por requisito funcional

Cada bloque muestra el ejemplo canónico del requisito. Se omite `meta` por brevedad.

### RF-015 — Porcentaje de una cantidad

```json
// 40% de 50.000 = 20.000
{ "operation": "percentage_of", "amount": 50000, "percentage": 40 }
// → data: { "amount": 50000, "percentage": 40, "result": 20000 }
```

### RF-016 — Descuento

```json
// 50.000 con 40% de descuento = 30.000
{ "operation": "discount", "amount": 50000, "percentage": 40 }
// → data: { "original_amount": 50000, "percentage": 40, "discount_amount": 20000, "final_amount": 30000 }
```

### RF-017 — Incremento

```json
// 50.000 con 19% de incremento = 59.500
{ "operation": "increment", "amount": 50000, "percentage": 19 }
// → data: { "original_amount": 50000, "percentage": 19, "increment_amount": 9500, "final_amount": 59500 }
```

### RF-018 — Diferencia porcentual

```json
// Diferencia entre 100 y 120 respecto a su promedio
{ "operation": "percentage_difference", "value_a": 100, "value_b": 120 }
// → data: { "value_a": 100, "value_b": 120, "average": 110, "difference_percentage": 18.1818 }
```

### RF-019 — Variación entre dos cantidades

```json
// Variación de 40.000 a 50.000 = +25%
{ "operation": "variation", "initial_value": 40000, "final_value": 50000 }
// → data: { "initial_value": 40000, "final_value": 50000, "variation_percentage": 25, "direction": "increase" }
```

### RF-020 — Valor original

```json
// Precio final 30.000 tras un descuento del 40% → original 50.000
{
    "operation": "original_value",
    "final_amount": 30000,
    "percentage": 40,
    "type": "discount"
}
// → data: { "original_amount": 50000, "final_amount": 30000, "percentage": 40, "type": "discount" }
```

### RF-021 — Porcentajes sucesivos

```json
// 100 con +10% y +20% = 132 (no 130)
{
    "operation": "successive",
    "amount": 100,
    "steps": [
        { "type": "increment", "percentage": 10 },
        { "type": "increment", "percentage": 20 }
    ]
}
// → data: { ..., "final_amount": 132 }
```

```json
// 100 con −10% y −20% = 72 (no 70)
{
    "operation": "successive",
    "amount": 100,
    "steps": [
        { "type": "discount", "percentage": 10 },
        { "type": "discount", "percentage": 20 }
    ]
}
// → data: { ..., "final_amount": 72 }
```

### RF-022 — Operaciones porcentuales combinadas

```json
// 100 con −10% y luego +20% = 108
{
    "operation": "successive",
    "amount": 100,
    "steps": [
        { "type": "discount", "percentage": 10 },
        { "type": "increment", "percentage": 20 }
    ]
}
// → data: { ..., "final_amount": 108 }
```

## 9. Referencias

- `docs/requisitos/requisitos-funcionales.md` (RF-015 a RF-022)
- `docs/requisitos/requisitos-no-funcionales.md` (RNF-01, RNF-02, RNF-03)
- `docs/requisitos/especificacion-matematica.md` (§3.1, §5)
- `docs/arquitectura/estructura-del-proyecto.md`
- `docs/arquitectura/arquitectura-del-backend.md`
- `docs/api/vision-general-api.md`

## 10. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición del contrato de `POST /api/percentage` con patrón de unión discriminada, siete operaciones (`percentage_of`, `discount`, `increment`, `percentage_difference`, `variation`, `original_value`, `successive`), política de precisión `Decimal` + `ROUND_HALF_UP`, catálogo de errores y ejemplos por requisito funcional. |