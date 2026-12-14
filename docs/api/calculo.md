# Contrato de API — Cálculo Estándar

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Contrato de API: Cálculo Estándar |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define el contrato completo del endpoint `POST /api/calculate`, responsable de resolver operaciones aritméticas y expresiones combinadas en el modo estándar de ProCalc. Cubre los requisitos funcionales RF-001 a RF-014.

La gramática de las expresiones, la lista blanca de funciones y las reglas de seguridad AST se especifican en `gramatica-expresiones.md`. Este documento **no repite** esas reglas: las referencia y completa con los aspectos específicos del endpoint:

- Contrato de solicitud y respuesta (esquemas, campos, formatos).
- Semántica de la variable `ANS` y su transporte por el cliente.
- Reglas de precisión y formato de resultados (`result`, `result_str`, `result_type`).
- Catálogo de errores concretos con ejemplos de respuesta.
- Ejemplos de extremo a extremo por requisito funcional.

## 3. Definición del endpoint

| Atributo | Valor |
|---|---|
| **Método HTTP** | `POST` |
| **Ruta** | `/api/calculate` |
| **Blueprint** | `calculate_bp` |
| **Autenticación** | Ninguna (V1) |
| **Content-Type (request)** | `application/json; charset=utf-8` |
| **Content-Type (response)** | `application/json; charset=utf-8` |
| **Rate limit** | 60 solicitudes/minuto por IP |
| **Idempotencia** | Sí. El backend no almacena estado; solicitudes idénticas producen respuestas idénticas. |
| **Modo evaluado** | `standard` |
| **Requisitos cubiertos** | RF-001 a RF-014 |

### 3.1. Flujo de la solicitud

```mermaid
flowchart LR
    A[Cliente JS] -->|POST /api/calculate| B[calculate_bp]
    B -->|Validación de esquema| C{¿Válido?}
    C -->|No| E1[40001 / 40003 / 41301 / 41501]
    C -->|Sí| D[MathService.evaluate_standard]
    D --> P[ExpressionParser.parse]
    P -->|Sintaxis inválida| E2[40002]
    P -->|Violación seguridad| E3[42205]
    P -->|Límite excedido| E4[42202]
    P -->|OK| EV[MathEvaluator.evaluate]
    EV -->|Dominio inválido| E5[42201]
    EV -->|No representable| E6[42203]
    EV -->|OK| R[Envelope success 200]
    E1 & E2 & E3 & E4 & E5 & E6 --> M[Envelope error 4xx/5xx]
```

## 4. Request

### 4.1. Esquema

| Campo | Tipo | Obligatorio | Default | Restricciones | Descripción |
|---|---|---|---|---|---|
| `expression` | `string` | Sí | — | 1–500 caracteres; debe cumplir la gramática ProCalc V1 (`gramatica-expresiones.md`) | Expresión matemática a evaluar. |
| `mode` | `string` | No | `"standard"` | Si se incluye, debe ser `"standard"`. Otros valores producen `40003 UNSUPPORTED_OPERATION`. | Modo de evaluación. Fijo a `"standard"` en este endpoint. |
| `ans` | `number \| string \| null` | No | `null` | Número finito o cadena decimal parseable como `Decimal`. No se admite `"NaN"`, `"Infinity"`, `"-Infinity"`. | Último resultado de la sesión del cliente, utilizado para resolver la variable `ANS` en la expresión. Ver §6. |

### 4.2. Reglas de validación (en orden)

1.  **`Content-Type`:** si no es `application/json`, responder `41501 UNSUPPORTED_MEDIA_TYPE`.
2.  **JSON válido:** si el cuerpo no es JSON válido, responder `40001 VALIDATION_ERROR`.
3.  **Campo `expression`:** obligatorio, tipo `string`, no vacío (después de `strip()`). Si falta o tiene tipo incorrecto → `40001`.
4.  **Longitud de `expression`:** `1 <= len(expression) <= 500`. Si supera 500 → `41301 EXPRESSION_TOO_LONG`.
5.  **Campo `mode`:** si se incluye, debe ser exactamente `"standard"`. Otro valor → `40003 UNSUPPORTED_OPERATION` con sugerencia de usar el endpoint adecuado.
6.  **Campo `ans`:** si se incluye y no es `null`, debe ser `number` finito o `string` parseable como `Decimal`. Si no → `40001`.
7.  **Parseo y validación de la expresión:** se aplican las reglas de `gramatica-expresiones.md` §9.3. Los errores resultantes se mapean según §8 de este documento.

### 4.3. Ejemplos de solicitud

**Mínima:**
```json
{ "expression": "2 + 3" }
```

**Con `mode` explícito:**
```json
{
    "expression": "2 + 3 * 4",
    "mode": "standard"
}
```

**Con `ANS`:**
```json
{
    "expression": "ANS * 2 + 1",
    "ans": 41
}
```

**Con `ANS` en cadena para resultados grandes:**
```json
{
    "expression": "ANS + 1",
    "ans": "1267650600228229401496703205376"
}
```

**Con notación científica:**
```json
{ "expression": "1.5e3 + 2E-4" }
```

## 5. Response

### 5.1. Campos de `data`

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `expression` | `string` | Sí | Expresión original tal como fue recibida (sin normalizar). |
| `result` | `number` | Sí | Resultado numérico. Será entero o flotante según `result_type`. |
| `result_str` | `string` | No | Representación decimal exacta del resultado como cadena. Presente únicamente cuando `result_type == "integer"` y `abs(result) > 9007199254740991` (2^53−1), donde los clientes JavaScript perderían precisión al parsear el número JSON. El cliente debe preferir este campo para la presentación exacta. |
| `result_type` | `string` | Sí | Tipo del resultado: `"integer"` o `"float"`. |

**Nota sobre `expression`:** se devuelve sin normalizar. Si el cliente envió `"  2 +  3  "`, la respuesta contiene exactamente esa cadena.

**Nota sobre el ejemplo del README:** el `README.md` muestra `"result": 1522.07` para `1500000 / 985.5`, que es una representación redondeada para efectos ilustrativos. El backend devuelve la precisión completa del tipo flotante (`1522.0690045659066`). El formateo de la presentación es responsabilidad del frontend.

### 5.2. Ejemplos de respuesta

**Suma simple:**
```json
{
    "status": "success",
    "data": {
        "expression": "2 + 3",
        "result": 5,
        "result_type": "integer"
    },
    "meta": {
        "request_id": "req_01JF8Z9K2M7Q4X1V6B3N0C5P8T",
        "timestamp": "2026-12-14T10:30:00-03:00"
    }
}
```

**División (resultado flotante):**
```json
{
    "status": "success",
    "data": {
        "expression": "10 / 2",
        "result": 5.0,
        "result_type": "float"
    }
}
```

**División no exacta:**
```json
{
    "status": "success",
    "data": {
        "expression": "10 / 3",
        "result": 3.3333333333333335,
        "result_type": "float"
    }
}
```

**Potencia grande (con `result_str`):**
```json
{
    "status": "success",
    "data": {
        "expression": "2 ^ 100",
        "result": 1267650600228229401496703205376,
        "result_str": "1267650600228229401496703205376",
        "result_type": "integer"
    }
}
```

> **Nota importante:** en el JSON de ejemplo, `result` y `result_str` coinciden textualmente (ambos contienen la cifra completa). Sin embargo, un cliente JavaScript que parsee el JSON con `JSON.parse` obtendrá un `number` aproximado en `result` (`1.2676506002282294e+30`), mientras que `result_str` permanece exacto como cadena. El cliente debe preferir `result_str` para presentación y para encadenar como `ans` en la siguiente solicitud.

**Uso de `ANS`:**
```json
{
    "status": "success",
    "data": {
        "expression": "ANS * 2 + 1",
        "result": 83,
        "result_type": "integer"
    }
}
```

## 6. Semántica de `ANS`

La variable `ANS` permite encadenar cálculos refiriéndose al último resultado de la sesión. Dado que el backend es *stateless* (`arquitectura-del-sistema.md` §3.1), `ANS` **no reside en el servidor**: es el cliente quien lo mantiene en `sessionStorage` y lo envía en el campo `ans` de cada solicitud.

### 6.1. Reglas

1.  **Opcionalidad:** el campo `ans` es opcional. Si el cliente omite el campo o lo envía como `null`, equivale a "sin valor previo".
2.  **Uso en la expresión:** si la expresión contiene el identificador `ANS` y el campo `ans` está ausente o es `null` → `42201 MATH_DOMAIN_ERROR` con mensaje específico ("La variable ANS no está definida.").
3.  **Uso no requerido:** si la expresión no contiene `ANS`, el campo `ans` se ignora (aunque se valida su tipo si está presente).
4.  **Tipo de `ans`:** se acepta como número JSON (`int` o `float`) o como cadena decimal parseable como `Decimal`. Internamente se maneja con `Decimal` para preservar precisión en el encadenamiento.
5.  **Actualización:** el backend **no** actualiza `ANS`. El cliente debe tomar el campo `result` (o `result_str` si está presente) de la respuesta exitosa y almacenarlo como el nuevo `ans` para la siguiente solicitud.
6.  **Multiplicidad:** `ANS` puede aparecer múltiples veces en la expresión (ej. `ANS * ANS`).
7.  **Modo:** `ANS` solo está disponible en modo `standard`. En los modos `scientific` y `graph` no es un identificador válido (`40002 MALFORMED_EXPRESSION`).

### 6.2. Ejemplos

**Primera operación de la sesión (sin `ANS`):**
```json
// Request
{ "expression": "2 ^ 10" }

// Response
{
    "status": "success",
    "data": { "expression": "2 ^ 10", "result": 1024, "result_type": "integer" }
}
```
El cliente almacena `1024` como `ans` en `sessionStorage`.

**Segunda operación (con `ANS`):**
```json
// Request
{ "expression": "ANS + 1", "ans": 1024 }

// Response
{
    "status": "success",
    "data": { "expression": "ANS + 1", "result": 1025, "result_type": "integer" }
}
```

**Uso de `ANS` sin valor previo:**
```json
// Request
{ "expression": "ANS + 1" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "La variable ANS no está definida. Envía un valor en el campo 'ans'."
    }
}
```

**Preservación de precisión en `ANS` (resultado grande):**
```json
// Request — el cliente reenvía el result_str como ans
{
    "expression": "ANS + 1",
    "ans": "1267650600228229401496703205376"
}

// Response
{
    "status": "success",
    "data": {
        "expression": "ANS + 1",
        "result": 1267650600228229401496703205377,
        "result_str": "1267650600228229401496703205377",
        "result_type": "integer"
    }
}
```

## 7. Precisión y formato de resultados

### 7.1. Tipos numéricos

El modo estándar opera con `int` y `float` de Python (IEEE-754 de 64 bits). El campo `result_type` informa el tipo del resultado:

- `"integer"`: el resultado es un `int` de Python (operaciones entre enteros con `+`, `-`, `*`, `^` con exponente no negativo, `%` entre enteros, `abs` sobre entero, `sqrt`/`root` de cuadrado/cubo perfectos si el backend los resuelve como enteros exactos).
- `"float"`: el resultado es un `float` de Python (división `/`, operaciones con al menos un operando flotante, notación científica, exponente negativo en `^`, `sqrt`/`root` no exactos).

**Regla de división:** el operador `/` siempre devuelve `float` (`10 / 2 = 5.0`, `result_type: "float"`), coherente con la semántica de Python.

**División por cero:** `x / 0` o `x % 0` → `42201 MATH_DOMAIN_ERROR`.

### 7.2. `result_str` y precisión para clientes JavaScript

El rango seguro de enteros en JavaScript es `[-(2^53−1), 2^53−1]`, es decir `[-9007199254740991, 9007199254740991]`. Un entero fuera de este rango pierde precisión al ser parseado como `number` en JavaScript, aunque el texto JSON contenga la cifra completa.

Por ello, el backend incluye `result_str` (cadena decimal exacta) cuando:

- `result_type == "integer"`, y
- `abs(result) > 9007199254740991`.

**Regla para el cliente:** cuando `result_str` esté presente, el cliente debe:

1.  Usar `result_str` para la presentación exacta al usuario.
2.  Almacenar `result_str` como `ans` para el encadenamiento de operaciones, en lugar de `result`.

### 7.3. Normalización de valores especiales

- `-0.0` se normaliza a `0.0` antes de serializar (`result: 0.0`, `result_type: "float"`).
- `NaN`, `+Infinity` y `-Infinity` **nunca** se devuelven en `data`. Si el cálculo los produce (ej. desbordamiento en `2 ^ 10000` o en una multiplicación de flotantes muy grandes), se traduce a `42203 UNREPRESENTABLE_RESULT`.
- Los resultados complejos no están permitidos en modo estándar. Si una operación los produce (ej. `(-1) ^ 0.5`, `sqrt(-4)`, `root(-1, 2)`), se traduce a `42201 MATH_DOMAIN_ERROR`.

### 7.4. Precisión de constantes

Las constantes `pi` (y su alias `π`) y `e` se exponen con la máxima precisión de IEEE-754 doble (`math.pi = 3.141592653589793`, `math.e = 2.718281828459045`), superando el requisito de 10 decimales (`RF-011` CA-011.1).

### 7.5. Raíces exactas

El motor de raíces (`sqrt`, `root`) resuelve exactamente las raíces enteras cuando existen:

- `sqrt(16)` → `4.0` (float exacto).
- `root(27, 3)` → `3.0` (float exacto).
- `root(-8, 3)` → `-2.0` (raíz impar de negativo, float exacto).
- `sqrt(2)` → `1.4142135623730951` (aproximación IEEE-754).

El backend implementa la búsqueda de raíces enteras exactas para evitar artefactos como `27 ** (1/3) = 3.0000000000000004`.

### 7.6. Notación científica en resultados

Los resultados numéricos se serializan como `number` JSON estándar. Python (`json.dumps`) utiliza notación científica automáticamente para magnitudes muy grandes o muy pequeñas en floats, y preserva la cifra completa en enteros:

- `2 ^ 100` → `result: 1267650600228229401496703205376` (int, con `result_str` por §7.2).
- `2 ^ -100` → `result: 7.888609052210118e-31` (float, sin `result_str`).
- `0.0002` → `result: 0.0002` (float, sin `result_str`).

El umbral de notación científica y el formato de presentación son competencia del frontend, no del backend. El backend garantiza únicamente la integridad numérica del campo `result` (y `result_str` cuando aplica).

## 8. Catálogo de errores específicos

### 8.1. Tabla de errores

| Situación | HTTP | Código negocio | Excepción Python | Origen |
|---|---|---|---|---|
| `Content-Type` no JSON | 415 | `41501` | `ValidationError` | Capa API |
| Cuerpo no es JSON válido | 400 | `40001` | `ValidationError` | Capa API |
| `expression` ausente o de tipo incorrecto | 400 | `40001` | `ValidationError` | Capa API |
| `mode` presente y distinto de `"standard"` | 400 | `40003` | `UnsupportedOperationError` | Capa API |
| `ans` presente con tipo o valor inválido | 400 | `40001` | `ValidationError` | Capa API |
| `expression` vacía | 400 | `40002` | `MalformedExpressionError` | `ExpressionParser` |
| `expression` con sintaxis inválida | 400 | `40002` | `MalformedExpressionError` | `ExpressionParser` |
| `expression` con identificador desconocido | 400 | `40002` | `MalformedExpressionError` | `ExpressionParser` |
| `expression` con caracteres prohibidos | 400 | `40002` | `MalformedExpressionError` | `ExpressionParser` |
| `expression` con función no habilitada en `standard` (ej. `sin`, `log`, `factorial`) | 400 | `40003` | `UnsupportedOperationError` | `ExpressionParser` |
| `expression` excede 500 caracteres | 413 | `41301` | `LimitExceededError` | `Validators` |
| AST supera profundidad de 50 | 422 | `42202` | `LimitExceededError` | `ExpressionParser` |
| Exponente entero excesivo (ver §8.3) | 422 | `42202` | `LimitExceededError` | `MathEvaluator` |
| Nodo AST prohibido (`Attribute`, `Subscript`, `Call` a no-whitelisted, etc.) | 422 | `42205` | `SecurityViolationError` | `ExpressionParser` |
| Operador binario/unario prohibido | 422 | `42205` | `SecurityViolationError` | `ExpressionParser` |
| Literal no numérico o booleano | 422 | `42205` | `SecurityViolationError` | `ExpressionParser` |
| División por cero (`x / 0`, `x % 0`) | 422 | `42201` | `MathDomainError` | `MathEvaluator` |
| Raíz de índice par de negativo (`sqrt(-4)`, `root(-1, 2)`) | 422 | `42201` | `MathDomainError` | `MathEvaluator` |
| Base negativa con exponente no entero (`(-1) ^ 0.5`) | 422 | `42201` | `MathDomainError` | `MathEvaluator` |
| `ANS` sin valor disponible | 422 | `42201` | `MathDomainError` | `MathEvaluator` |
| `root(x, 0)` (índice cero) | 422 | `42204` | `MathDomainError` | `MathEvaluator` |
| Resultado `NaN`, `Inf` o desbordamiento | 422 | `42203` | `UnrepresentableResultError` | `MathEvaluator` |

### 8.2. Ejemplos de respuestas de error

**Expresión vacía:**
```json
// Request
{ "expression": "" }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40002,
        "message": "La expresión está vacía."
    }
}
```

**Campo obligatorio ausente:**
```json
// Request
{}

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "Faltan campos obligatorios en la solicitud.",
        "details": [
            { "field": "expression", "reason": "Campo requerido ausente." }
        ]
    }
}
```

**Sintaxis inválida:**
```json
// Request
{ "expression": "(2 + 3" }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40002,
        "message": "La expresión contiene un error de sintaxis: paréntesis desbalanceados."
    }
}
```

**Función no habilitada en modo estándar:**
```json
// Request
{ "expression": "sin(30)" }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40003,
        "message": "La función 'sin' no está habilitada en el modo 'standard'. Usa /api/scientific para funciones científicas."
    }
}
```

**Modo inválido:**
```json
// Request
{ "expression": "2 + 2", "mode": "scientific" }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40003,
        "message": "El modo 'scientific' no está soportado en /api/calculate. Usa /api/scientific."
    }
}
```

**División por cero:**
```json
// Request
{ "expression": "10 / 0" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "División por cero."
    }
}
```

**Raíz de negativo en modo estándar:**
```json
// Request
{ "expression": "sqrt(-4)" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "No se puede calcular la raíz cuadrada de un número negativo en modo estándar."
    }
}
```

**Violación de seguridad:**
```json
// Request
{ "expression": "().__class__.__bases__" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42205,
        "message": "La expresión contiene estructuras no permitidas por la política de seguridad."
    }
}
```

**Exponente excesivo:**
```json
// Request
{ "expression": "9 ^ 9 ^ 9" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42202,
        "message": "El exponente excede el límite permitido para el cálculo."
    }
}
```

### 8.3. Límite de exponente entero

Para prevenir consumo excesivo de recursos (`RNF-03`), el backend aplica un límite al exponente entero en el operador `^`:

- Si `base` y `exp` son enteros, y `abs(base) > 1`, entonces `exp <= 10000`.
- Si `exp > 10000`, se devuelve `42202 LIMIT_EXCEEDED`.

Casos que exceden el límite:

- `9 ^ 9 ^ 9` → el exponente efectivo es `387420489` (> 10000) → `42202`.
- `2 ^ 10001` → `42202`.
- `2 ^ 10000` → permitido (resultado de 3011 dígitos, `result_str` incluido).

Este límite no aplica cuando `abs(base) <= 1` (el resultado es trivial).

> **Nota de consistencia con `gramatica-expresiones.md`:** el ejemplo `9 ^ 9 ^ 9` figura en `gramatica-expresiones.md` §12.2 con código `42203` (bajo la premisa de detectar `Inf`/`NaN` post-cálculo). En la práctica, el contrato operativo de este endpoint aplica el límite de exponente entero **antes** de calcular, devolviendo `42202 LIMIT_EXCEEDED`. Se recomienda actualizar gramatica §12.2 en la próxima revisión.

## 9. Ejemplos por requisito funcional

Cada ejemplo muestra una solicitud válida representativa y su respuesta exitosa (se omite `meta` por brevedad).

### RF-001 — Suma

```json
// Request
{ "expression": "2 + 3" }
// Response data
{ "expression": "2 + 3", "result": 5, "result_type": "integer" }
```

```json
// Request
{ "expression": "1 + 2 + 3" }
// Response data
{ "expression": "1 + 2 + 3", "result": 6, "result_type": "integer" }
```

### RF-002 — Resta

```json
// Request
{ "expression": "10 - 3" }
// Response data
{ "expression": "10 - 3", "result": 7, "result_type": "integer" }
```

```json
// Request
{ "expression": "3 - 10" }
// Response data
{ "expression": "3 - 10", "result": -7, "result_type": "integer" }
```

### RF-003 — Multiplicación

```json
// Request
{ "expression": "6 * 7" }
// Response data
{ "expression": "6 * 7", "result": 42, "result_type": "integer" }
```

### RF-004 — División

```json
// Request
{ "expression": "10 / 2" }
// Response data
{ "expression": "10 / 2", "result": 5.0, "result_type": "float" }
```

```json
// Request
{ "expression": "10 / 0" }
// Response (422)
{ "status": "error", "error": { "code": 42201, "message": "División por cero." } }
```

### RF-005 — Operaciones combinadas

```json
// Request
{ "expression": "2 + 3 * 4" }
// Response data
{ "expression": "2 + 3 * 4", "result": 14, "result_type": "integer" }
```

```json
// Request
{ "expression": "(2 + 3) * 4" }
// Response data
{ "expression": "(2 + 3) * 4", "result": 20, "result_type": "integer" }
```

```json
// Request
{ "expression": "10 / 2 + 3" }
// Response data
{ "expression": "10 / 2 + 3", "result": 8.0, "result_type": "float" }
```

### RF-006 — Paréntesis y precedencia

```json
// Request
{ "expression": "((2 + 3) * (4 - 1))" }
// Response data
{ "expression": "((2 + 3) * (4 - 1))", "result": 15, "result_type": "integer" }
```

### RF-007 — Negativos y decimales

```json
// Request
{ "expression": "-5 + 3" }
// Response data
{ "expression": "-5 + 3", "result": -2, "result_type": "integer" }
```

```json
// Request
{ "expression": "3.14 * 2" }
// Response data
{ "expression": "3.14 * 2", "result": 6.28, "result_type": "float" }
```

```json
// Request
{ "expression": "-2.5 * -4" }
// Response data
{ "expression": "-2.5 * -4", "result": 10.0, "result_type": "float" }
```

### RF-008 — Potencias

```json
// Request
{ "expression": "2 ^ 10" }
// Response data
{ "expression": "2 ^ 10", "result": 1024, "result_type": "integer" }
```

```json
// Request
{ "expression": "2 ^ -2" }
// Response data
{ "expression": "2 ^ -2", "result": 0.25, "result_type": "float" }
```

### RF-009 — Raíces

```json
// Request
{ "expression": "sqrt(16)" }
// Response data
{ "expression": "sqrt(16)", "result": 4.0, "result_type": "float" }
```

```json
// Request
{ "expression": "root(27, 3)" }
// Response data
{ "expression": "root(27, 3)", "result": 3.0, "result_type": "float" }
```

### RF-010 — Módulo y resto

```json
// Request
{ "expression": "10 % 3" }
// Response data
{ "expression": "10 % 3", "result": 1, "result_type": "integer" }
```

```json
// Request
{ "expression": "-7 % 3" }
// Response data
{ "expression": "-7 % 3", "result": 2, "result_type": "integer" }
```

### RF-011 — Constantes matemáticas

```json
// Request
{ "expression": "2 * pi" }
// Response data
{ "expression": "2 * pi", "result": 6.283185307179586, "result_type": "float" }
```

```json
// Request
{ "expression": "e ^ 1" }
// Response data
{ "expression": "e ^ 1", "result": 2.718281828459045, "result_type": "float" }
```

### RF-012 — Variable `ANS`

Ver §6.2.

### RF-013 — Notación científica

```json
// Request
{ "expression": "1.5e3" }
// Response data
{ "expression": "1.5e3", "result": 1500.0, "result_type": "float" }
```

```json
// Request
{ "expression": "2E-4" }
// Response data
{ "expression": "2E-4", "result": 0.0002, "result_type": "float" }
```

### RF-014 — Control de errores

Ver ejemplos en §8.2.

## 10. Referencias

- `docs/requisitos/requisitos-funcionales.md` (RF-001 a RF-014)
- `docs/requisitos/requisitos-no-funcionales.md` (RNF-01, RNF-03)
- `docs/requisitos/especificacion-matematica.md` (§3, §4)
- `docs/arquitectura/estructura-del-proyecto.md`
- `docs/arquitectura/arquitectura-del-backend.md`
- `docs/api/vision-general-api.md`
- `docs/api/gramatica-expresiones.md`

## 11. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición del contrato de `POST /api/calculate`: esquema de request/response, semántica de `ANS`, reglas de precisión, catálogo de errores específicos, ejemplos por requisito funcional. |