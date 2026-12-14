# Contrato de API — Calculadora Científica

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Contrato de API: Calculadora Científica |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define el contrato completo del endpoint `POST /api/scientific`, responsable de las operaciones matemáticas avanzadas del Módulo 03 de ProCalc. Cubre los requisitos funcionales **RF-023 a RF-037**.

El endpoint consume la gramática de expresiones definida en `gramatica-expresiones.md` en el modo `scientific`, con la whitelist de funciones `SCIENTIFIC` (§8.2 de ese documento). Añade dos ejes propios que no aparecen en `/api/calculate`:

1.  **Unidad angular configurable (`angle_mode`)**: `"DEG"` o `"RAD"`, que afecta la semántica de las funciones trigonométricas directas e inversas (RF-026).
2.  **Promoción a números complejos**: `sqrt` y `root` con argumentos que no tienen raíz real promueven a resultado complejo en lugar de lanzar error (RF-036), con la limitación explícita de que ni trigonométricas ni logaritmos aceptan entradas complejas en la V1.

## 3. Definición del endpoint

| Atributo | Valor |
|---|---|
| **Método HTTP** | `POST` |
| **Ruta** | `/api/scientific` |
| **Blueprint** | `scientific_bp` |
| **Autenticación** | Ninguna (V1) |
| **Content-Type (request)** | `application/json; charset=utf-8` |
| **Content-Type (response)** | `application/json; charset=utf-8` |
| **Rate limit** | 20 solicitudes/minuto por IP (endpoint costoso) |
| **Idempotencia** | Sí. El backend no almacena estado. |
| **Modo evaluado** | `scientific` |
| **Requisitos cubiertos** | RF-023 a RF-037 |

## 4. Request

### 4.1. Esquema

| Campo | Tipo | Obligatorio | Default | Restricciones | Descripción |
|---|---|---|---|---|---|
| `expression` | `string` | Sí | — | 1–500 caracteres; gramática ProCalc V1 modo `scientific` (`gramatica-expresiones.md`) | Expresión a evaluar. |
| `angle_mode` | `string` enum | No | `"RAD"` | `"DEG"` o `"RAD"`. Cualquier otro valor → `40001 VALIDATION_ERROR`. | Unidad angular para las funciones trigonométricas. Ver §6. |
| `mode` | `string` | No | `"scientific"` | Si se incluye, debe ser `"scientific"`. Otro valor → `40003 UNSUPPORTED_OPERATION`. | Modo de evaluación. Fijo a `"scientific"` en este endpoint. |

### 4.2. Reglas de validación (en orden)

1.  **`Content-Type`:** si no es `application/json` → `41501 UNSUPPORTED_MEDIA_TYPE`.
2.  **JSON válido:** si el cuerpo no es JSON válido → `40001 VALIDATION_ERROR`.
3.  **Campo `expression`:** obligatorio, tipo `string`, no vacío (tras `strip()`). Si falta o tipo incorrecto → `40001`.
4.  **Longitud de `expression`:** `1 <= len(expression) <= 500`. Si supera → `41301 EXPRESSION_TOO_LONG`.
5.  **Campo `angle_mode`:** si se incluye, debe ser exactamente `"DEG"` o `"RAD"` (mayúsculas). Otro valor → `40001` con detalle del campo.
6.  **Campo `mode`:** si se incluye y no es `"scientific"` → `40003 UNSUPPORTED_OPERATION` con sugerencia del endpoint adecuado.
7.  **Parseo y validación de la expresión:** reglas de `gramatica-expresiones.md` §9.3. Errores según §9 de este documento.

### 4.3. Nota sobre la obligatoriedad de `angle_mode`

Según `RF-026` CA-026.3, "el modo viaja explícitamente en cada solicitud a la API". El esquema del backend lo hace **opcional con default `"RAD"`** por robustez, pero el **frontend de ProCalc debe enviarlo siempre explícitamente**, reflejando el modo activo seleccionado por el usuario. El default del backend es una red de seguridad, no el mecanismo esperado de comunicación.

El "modo por defecto" del CA-026.2 se define en la **interfaz de usuario** como **`RAD`**, coherente con la convención matemática para expresiones simbólicas y con el comportamiento de `math` en Python. El usuario puede alternar a `DEG` mediante el selector de la UI, y ese cambio se refleja en cada solicitud subsiguiente.

### 4.4. Ejemplos de solicitud

**Trigonométrica en grados:**
```json
{
    "expression": "sin(30)",
    "angle_mode": "DEG"
}
```

**Trigonométrica en radianes (explícito):**
```json
{
    "expression": "sin(pi / 6)",
    "angle_mode": "RAD"
}
```

**Sin `angle_mode` (usa default `RAD`):**
```json
{ "expression": "log(100)" }
```

**Logaritmo con base arbitraria:**
```json
{
    "expression": "log(8, 2)",
    "angle_mode": "RAD"
}
```

**Combinatoria:**
```json
{ "expression": "comb(5, 2)" }
```

**Promoción a complejo:**
```json
{ "expression": "sqrt(-4)" }
```

**Redondeo HALF_UP:**
```json
{ "expression": "round(2.5)" }
```

## 5. Response

### 5.1. Campos de `data`

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `expression` | `string` | Sí | Expresión original tal como fue recibida. |
| `result` | `number \| object` | Sí | Resultado numérico (ver §5.2 para tipo `complex`). |
| `result_str` | `string` | No | Representación decimal exacta para enteros que exceden `2^53−1` (`9007199254740991`). Mismo criterio que `calculo.md` §7.2. |
| `result_type` | `string` | Sí | Tipo del resultado: `"integer"`, `"float"` o `"complex"`. |
| `angle_mode` | `string` | Sí | Modo angular efectivamente aplicado (`"DEG"` o `"RAD"`). Se incluye siempre, incluso si la expresión no usa trigonométricas, para trazabilidad. |

### 5.2. Representación de resultados por tipo

| `result_type` | Forma de `result` | `result_str` |
|---|---|---|
| `"integer"` | Número entero JSON | Presente solo si `abs(result) > 9007199254740991`. |
| `"float"` | Número flotante JSON | Nunca. Los flotantes fuera de rango se serializan automáticamente en notación científica (`1.5e-31`, `2.3e+40`). |
| `"complex"` | Objeto `{"real": <number>, "imag": <number>}` | Nunca. Ver §7 para limitaciones. |

### 5.3. Ejemplos de respuesta

**Trigonométrica en DEG:**
```json
{
    "status": "success",
    "data": {
        "expression": "sin(30)",
        "result": 0.5,
        "result_type": "float",
        "angle_mode": "DEG"
    }
}
```

**Logaritmo en base 2:**
```json
{
    "status": "success",
    "data": {
        "expression": "log(8, 2)",
        "result": 3.0,
        "result_type": "float",
        "angle_mode": "RAD"
    }
}
```

**Combinatoria (resultado entero):**
```json
{
    "status": "success",
    "data": {
        "expression": "comb(5, 2)",
        "result": 10,
        "result_type": "integer",
        "angle_mode": "RAD"
    }
}
```

**Resultado complejo:**
```json
{
    "status": "success",
    "data": {
        "expression": "sqrt(-4)",
        "result": {
            "real": 0,
            "imag": 2
        },
        "result_type": "complex",
        "angle_mode": "RAD"
    }
}
```

**Entero grande (con `result_str`):**
```json
{
    "status": "success",
    "data": {
        "expression": "factorial(100)",
        "result": 93326215443944152681699238856266700490715968264381621468592963895217599993229915608941463976156518286253697920827223758251185210916864000000000000000000000000,
        "result_str": "93326215443944152681699238856266700490715968264381621468592963895217599993229915608941463976156518286253697920827223758251185210916864000000000000000000000000",
        "result_type": "integer",
        "angle_mode": "RAD"
    }
}
```

### 5.4. Precisión y normalización

| Aspecto | Regla |
|---|---|
| **Cálculo** | Python `math` (IEEE-754 doble) para funciones reales; `cmath` solo para la promoción `sqrt`/`root` en dominio complejo. |
| **Constantes** | `pi = math.pi`, `e = math.e` (15+ dígitos significativos). |
| **Normalización de `-0.0`** | Se convierte a `0.0` antes de serializar. |
| **`NaN`/`Infinity`** | Nunca se devuelven en `data`. Se traducen a `42203 UNREPRESENTABLE_RESULT`. |
| **`result_str` en enteros** | Aplicado con el mismo umbral que `calculo.md`: `abs(result) > 9007199254740991`. |
| **Notación científica** | Los flotantes extremos se serializan automáticamente por `json.dumps` (ej. `1e-31`, `1.5e+40`). El frontend puede reformatear para presentación. |
| **Enteros de `factorial`/`perm`/`comb`** | Se devuelven como `result_type: "integer"`; si exceden `2^53−1` se incluye `result_str` para clientes JavaScript. |

### 5.5. Precisión de identidades trigonométricas

Debido a la representación IEEE-754, algunas identidades matemáticas exactas producen valores muy próximos a cero pero no exactamente cero:

| Expresión | Modo | Resultado esperado | Resultado real (IEEE-754) |
|---|---|---|---|
| `sin(180)` | `DEG` | `0` | `1.2246467991473532e-16` |
| `sin(pi)` | `RAD` | `0` | `1.2246467991473532e-16` |
| `cos(90)` | `DEG` | `0` | `6.123233995736766e-17` |
| `cos(pi/2)` | `RAD` | `0` | `6.123233995736766e-17` |
| `sin(0)` | cualquiera | `0` | `0.0` (exacto) |
| `cos(0)` | cualquiera | `1` | `1.0` (exacto) |
| `sin(pi/2)` | `RAD` | `1` | `1.0` (exacto) |

**Decisión de diseño:** el backend **no** aplica *snapping* a cero ni redondeo de identidades. Devuelve el valor IEEE-754 resultante. Esto preserva la fidelidad matemática y es coherente con el comportamiento de `math` en Python. El frontend puede aplicar redondeo de presentación si lo considera apropiado para la UX (ej. mostrar `0` cuando `|x| < 1e-12`).

## 6. `angle_mode` — Semántica detallada

### 6.1. Regla general

`angle_mode` determina:

1.  La **unidad de entrada** de las funciones trigonométricas directas (`sin`, `cos`, `tan`): el argumento se interpreta en grados o radianes según corresponda.
2.  La **unidad de salida** de las funciones trigonométricas inversas (`asin`, `acos`, `atan`): el resultado se expresa en grados o radianes según corresponda.

### 6.2. Funciones NO afectadas por `angle_mode`

- **Hiperbólicas y sus inversas** (`sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh`): siempre operan en radianes según su definición matemática estándar. No dependen de `angle_mode`.
- **Logaritmos, exponenciales, potencias, raíces y constantes** (`log`, `ln`, `exp`, `sqrt`, `root`, `pi`, `e`): no dependen de `angle_mode`.

### 6.3. Modo `"DEG"`

- Las funciones directas interpretan el argumento como grados.
- Las funciones inversas devuelven grados.
- **Conversión interna:** el argumento `θ_deg` se convierte a radianes como `θ_rad = θ_deg × (π / 180)` antes de llamar a las funciones de `math`.
- Para inversas, el resultado de `math.asin(x)` (en radianes) se convierte a grados como `result_deg = result_rad × (180 / π)`.

**Ejemplos:**

| Expresión | Resultado | Nota |
|---|---|---|
| `sin(30)` | `0.5` | 30° = π/6 rad |
| `cos(0)` | `1.0` | — |
| `cos(90)` | `6.123233995736766e-17` | ≈ 0 (ver §5.5) |
| `tan(45)` | `1.0` | — |
| `tan(90)` | `42201 MATH_DOMAIN_ERROR` | Asíntota (ver §8.1) |
| `asin(1)` | `90.0` | Devuelve 90° |
| `asin(0.5)` | `30.0` | — |
| `acos(0.5)` | `60.0` | — |
| `atan(1)` | `45.0` | — |
| `sin(pi / 2)` | `0.0274...` | `pi/2 ≈ 1.5708` se interpreta como **1.5708°**, no como π/2 rad. El usuario debe usar modo `RAD` para esto. |

### 6.4. Modo `"RAD"` (default)

- Las funciones directas interpretan el argumento como radianes.
- Las funciones inversas devuelven radianes.
- Se invoca directamente `math.sin`, `math.cos`, etc.

**Ejemplos:**

| Expresión | Resultado | Nota |
|---|---|---|
| `sin(pi / 6)` | `0.49999999999999994` | Aproximación IEEE-754 de 0.5 |
| `sin(pi / 2)` | `1.0` | — |
| `cos(pi)` | `-1.0` | — |
| `tan(pi / 4)` | `0.9999999999999999` | Aproximación IEEE-754 de 1.0 |
| `tan(pi / 2)` | `42201 MATH_DOMAIN_ERROR` | Asíntota |
| `asin(1)` | `1.5707963267948966` | π/2 rad |
| `asin(0.5)` | `0.5235987755982989` | π/6 rad |
| `acos(0.5)` | `1.0471975511965979` | π/3 rad |
| `sin(180)` | `-0.8011526357338304` | 180 rad ≈ 28.65π, no es 0 |

### 6.5. Efecto en expresiones con constantes

El modo angular se aplica **al argumento numérico** de las funciones trigonométricas, sin importar cómo se haya obtenido. Por tanto:

- En `"DEG"`, `sin(pi/2)` evalúa `pi/2 ≈ 1.5708` y lo interpreta como 1.5708°, devolviendo `≈ 0.0274`.
- En `"RAD"`, `sin(pi/2)` interpreta `π/2` como radianes y devuelve `1.0`.

Esta es la convención estándar en calculadoras científicas y es responsabilidad del usuario elegir el modo adecuado a la expresión.

### 6.6. Valor por defecto

Si `angle_mode` no se incluye en la solicitud, el backend asume `"RAD"`. Como se indicó en §4.3, el frontend debe enviar `angle_mode` explícitamente en cada solicitud.

## 7. Números complejos

### 7.1. Regla de promoción

En modo `scientific`, ciertas operaciones que en el dominio real son inválidas retornan un número complejo en lugar de lanzar error:

| Operación | Condición de promoción | Resultado |
|---|---|---|
| `sqrt(x)` | `x < 0` | `{"real": 0, "imag": √|x|}` |
| `root(x, n)` | `x < 0` y `n` es entero par | `{"real": 0, "imag": |x|^(1/n)}` |
| `root(x, n)` | `x < 0` y `n` es entero impar | **No promueve**: raíz real negativa (`root(-8, 3) = -2`) |
| `root(x, n)` | `x < 0` y `n` no es entero | `42201 MATH_DOMAIN_ERROR` |
| `root(x, 0)` | `n = 0` | `42204 UNDEFINED_OPERATION` |

### 7.2. Operaciones que NO promueven a complejo en V1

Las siguientes operaciones **siempre lanzan error de dominio** cuando la entrada está fuera de rango real, incluso en modo `scientific`:

| Operación | Dominio real | Fuera de dominio |
|---|---|---|
| `log(x)` / `log(x, b)` / `ln(x)` | `x > 0`, `b > 0`, `b ≠ 1` | `42201 MATH_DOMAIN_ERROR` |
| `asin(x)` / `acos(x)` | `|x| ≤ 1` | `42201 MATH_DOMAIN_ERROR` |
| `acosh(x)` | `x ≥ 1` | `42201 MATH_DOMAIN_ERROR` |
| `atanh(x)` | `|x| < 1` | `42201 MATH_DOMAIN_ERROR` |
| `(-x) ^ y` con `x > 0`, `y` no entero | — | `42201 MATH_DOMAIN_ERROR` |

**Decisión de la V1:** la promoción a complejo se limita a `sqrt` y `root` por ser los casos de uso más frecuentes y matemáticamente bien definidos. La extensión a otros dominios complejos (logaritmos complejos, trigonométricas complejas) se contempla como parte de la fase de expansión con SymPy (`README.md` §2.2). Se documenta explícitamente para evitar expectativas incorrectas.

### 7.3. Representación en la respuesta

Cuando `result_type == "complex"`:

```json
{
    "expression": "sqrt(-4)",
    "result": {"real": 0, "imag": 2},
    "result_type": "complex",
    "angle_mode": "RAD"
}
```

- `result.real` y `result.imag` son **números JSON** (no cadenas).
- `result_str` **no** se incluye para resultados complejos. Si algún componente excediera el rango seguro de JavaScript, el cliente debe aplicar la lógica correspondiente. En la V1 esto es una limitación aceptada (los casos de uso típicos producen componentes pequeños: `sqrt(-4)` → `0+2i`, `root(-1, 2)` → `0+1i`).
- Valores `-0.0` en componentes se normalizan a `0.0`.
- Si un componente produce `NaN`/`Infinity`, se retorna `42203 UNREPRESENTABLE_RESULT`.

### 7.4. Ejemplos

| Expresión | Resultado | `result_type` |
|---|---|---|
| `sqrt(-4)` | `{"real": 0, "imag": 2}` | `complex` |
| `sqrt(-1)` | `{"real": 0, "imag": 1}` | `complex` |
| `root(-1, 2)` | `{"real": 0, "imag": 1}` | `complex` |
| `root(-8, 3)` | `-2.0` | `float` |
| `root(-8, 2)` | `{"real": 0, "imag": 2.828427...}` | `complex` |
| `sqrt(16)` | `4.0` | `float` |
| `sqrt(0)` | `0.0` | `float` |
| `sqrt(-4) + 1` | `42201 MATH_DOMAIN_ERROR` | — (complejo en aritmética real no soportado en V1; ver §7.5) |

### 7.5. Limitación importante: aritmética compleja en V1

La promoción a complejo solo aplica **en el resultado final** de `sqrt`/`root`. La **aritmética entre complejos** (`(0+2i) + 1`, `i * i`) **no está soportada** en la V1: el evaluador opera en dominio real y, si una operación aritmética entre un complejo y un real aparece en la expresión, produce `42201 MATH_DOMAIN_ERROR`.

Esto es coherente con `gramatica-expresiones.md`: no existen literales complejos (`i`, `2j`) en el lenguaje, y el único productor de complejos en V1 es `sqrt`/`root` cuando el resultado no es real. Una expresión como `sqrt(-4) + 1` falla en la evaluación de `+` porque uno de los operandos es complejo.

La extensión a aritmética compleja completa se contempla para la fase de expansión con SymPy.

## 8. Dominios de funciones y casos especiales

### 8.1. Tangente en asíntotas

`tan(x)` es matemáticamente indefinida en `x = π/2 + kπ`. En punto flotante, `math.tan(math.pi/2)` devuelve un número enorme (`1.633123935319537e+16`), no `Infinity`. Para alinearse con `RF-023` CA-023.3 ("`tan(90°)` → error de dominio"), el backend detecta asíntotas antes de delegar en `math.tan`.

**Regla:** se convierte el argumento a radianes (`x_rad`), se calcula `cos(x_rad)` y, si `|cos(x_rad)| < 1e-12`, se retorna `42201 MATH_DOMAIN_ERROR`.

Casos cubiertos:

| Expresión | Modo | `|cos(x_rad)|` | Resultado |
|---|---|---|---|
| `tan(90)` | `DEG` | `6.12e-17` | `42201` |
| `tan(270)` | `DEG` | `~1.8e-16` | `42201` |
| `tan(-90)` | `DEG` | `6.12e-17` | `42201` |
| `tan(pi / 2)` | `RAD` | `6.12e-17` | `42201` |
| `tan(3 * pi / 2)` | `RAD` | `~1.8e-16` | `42201` |
| `tan(89.999999)` | `DEG` | `≈ 1.745e-8` | válido (≈ 5.73e7) |
| `tan(45)` | `DEG` | `≈ 0.707` | `1.0` |
| `tan(90)` | `RAD` | `≈ -0.448` | válido (≈ -1.995) |

### 8.2. Dominios de funciones

| Función | Dominio real | Fuera de dominio → |
|---|---|---|
| `sin`, `cos` | ℝ | — (siempre definidas; para argumentos muy grandes, precisión reducida según IEEE-754) |
| `tan` | ℝ \ {π/2 + kπ} | `42201` (ver §8.1) |
| `asin`, `acos` | `[-1, 1]` | `42201` |
| `atan` | ℝ | — |
| `sinh`, `cosh`, `tanh` | ℝ (con posible overflow en `cosh`/`sinh` de argumentos muy grandes) | overflow → `42203` |
| `asinh` | ℝ | — |
| `acosh` | `[1, ∞)` | `42201` |
| `atanh` | `(-1, 1)` | `42201` |
| `log(x)`, `ln(x)` | `x > 0` | `42201` |
| `log(x, b)` | `x > 0`, `b > 0`, `b ≠ 1` | `42201` |
| `exp(x)` | ℝ (overflow si `x` es muy grande positivo) | overflow → `42203` |
| `sqrt(x)` | `x ≥ 0` en modo real; `x < 0` promueve a complejo | — |
| `root(x, n)` | ver §7.1 | `42201` / `42204` |
| `factorial(n)` | `n` entero, `n ≥ 0`, `n ≤ 1000` | `42201` (n<0 o no entero); `42202` (n>1000) |
| `perm(n, k)` | `n, k` enteros, `n ≥ k ≥ 0` | `42201` |
| `comb(n, k)` | `n, k` enteros, `n ≥ k ≥ 0` | `42201` |
| `round`, `floor`, `ceil`, `trunc` | ℝ | — |
| `abs` | ℝ | — |

### 8.3. Casos especiales de `root`

`root(x, n)` con `n` entero:

| `x` | `n` | Resultado | Nota |
|---|---|---|---|
| `≥ 0` | positivo | `x^(1/n)` (real) | — |
| `< 0` | impar | `-|x|^(1/n)` (real) | Ej. `root(-8, 3) = -2` |
| `< 0` | par | Complejo: `{"real": 0, "imag": |x|^(1/n)}` | Ej. `root(-1, 2) = 0+1i` |
| cualquier `x` | `0` | `42204 UNDEFINED_OPERATION` | `n = 0` indefinido |
| cualquier `x` | no entero | Si `x ≥ 0`: real; si `x < 0`: `42201 MATH_DOMAIN_ERROR` | Convención matemática |

Para raíces enteras exactas, el backend busca la raíz entera antes de calcular la potencia:

- `root(27, 3)` → `3.0` (no `3.0000000000000004`)
- `root(16, 4)` → `2.0`
- `root(256, 8)` → `2.0`

### 8.4. Límites operativos

| Recurso | Límite | Referencia |
|---|---|---|
| Longitud de la expresión | 500 caracteres | RNF-03 |
| Profundidad del AST | 50 nodos | RNF-03 |
| `n` en `factorial(n)` | `0 ≤ n ≤ 1000` | RNF-03 / `gramatica-expresiones.md` §10 |
| `n` y `k` en `perm`/`comb` | enteros, `n ≥ k ≥ 0`, `n ≤ 1000` | RNF-03 |
| Argumento de `sin`/`cos`/`tan` | Sin límite explícito | Precisión reducida en IEEE-754 para `|x| > 1e15` |
| Argumento de `exp` | Overflow → `42203` | — |
| Resultado `NaN`/`Infinity` | `42203` | — |

## 9. Catálogo de errores específicos

### 9.1. Tabla de errores

| Situación | HTTP | Código | Excepción Python |
|---|---|---|---|
| `Content-Type` no JSON | 415 | `41501` | `ValidationError` |
| Cuerpo no es JSON válido | 400 | `40001` | `ValidationError` |
| `expression` ausente o tipo incorrecto | 400 | `40001` | `ValidationError` |
| `angle_mode` presente y no es `"DEG"` ni `"RAD"` | 400 | `40001` | `ValidationError` |
| `mode` presente y distinto de `"scientific"` | 400 | `40003` | `UnsupportedOperationError` |
| Expresión vacía | 400 | `40002` | `MalformedExpressionError` |
| Sintaxis inválida | 400 | `40002` | `MalformedExpressionError` |
| Identificador desconocido | 400 | `40002` | `MalformedExpressionError` |
| Función no habilitada en modo `scientific` (ej. `ANS`, `x`) | 400 | `40002` | `MalformedExpressionError` |
| Aridad incorrecta en llamada | 400 | `40002` | `MalformedExpressionError` |
| Longitud excedida | 413 | `41301` | `LimitExceededError` |
| Profundidad AST excedida | 422 | `42202` | `LimitExceededError` |
| `factorial(n)` con `n > 1000` | 422 | `42202` | `LimitExceededError` |
| `perm(n, k)` o `comb(n, k)` con `n > 1000` | 422 | `42202` | `LimitExceededError` |
| Nodo AST prohibido | 422 | `42205` | `SecurityViolationError` |
| `tan` en asíntota | 422 | `42201` | `MathDomainError` |
| `asin`/`acos` fuera de `[-1, 1]` | 422 | `42201` | `MathDomainError` |
| `acosh(x)` con `x < 1` | 422 | `42201` | `MathDomainError` |
| `atanh(x)` con `|x| ≥ 1` | 422 | `42201` | `MathDomainError` |
| `log`/`ln` de argumento no positivo | 422 | `42201` | `MathDomainError` |
| `log` con base `≤ 0` o `= 1` | 422 | `42201` | `MathDomainError` |
| `factorial` de negativo o no entero | 422 | `42201` | `MathDomainError` |
| `perm`/`comb` con `k > n` o negativos | 422 | `42201` | `MathDomainError` |
| `root` con índice no entero y `x < 0` | 422 | `42201` | `MathDomainError` |
| División por cero | 422 | `42201` | `MathDomainError` |
| `root(x, 0)` | 422 | `42204` | `MathDomainError` |
| `(-x) ^ y` con base negativa y exponente no entero | 422 | `42201` | `MathDomainError` |
| `exp(x)` con `x` grande → overflow | 422 | `42203` | `UnrepresentableResultError` |
| Resultado `NaN`/`Infinity` en cualquier operación | 422 | `42203` | `UnrepresentableResultError` |
| Complejo en aritmética real (ej. `sqrt(-4) + 1`) | 422 | `42201` | `MathDomainError` |

### 9.2. Ejemplos de respuestas de error

**`angle_mode` inválido:**
```json
// Request
{ "expression": "sin(30)", "angle_mode": "gradians" }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "El valor de 'angle_mode' no es válido.",
        "details": [
            { "field": "angle_mode", "reason": "Valores permitidos: DEG, RAD." }
        ]
    }
}
```

**Tangente en asíntota:**
```json
// Request
{ "expression": "tan(90)", "angle_mode": "DEG" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "La tangente no está definida en este ángulo (asíntota)."
    }
}
```

**`asin` fuera de dominio:**
```json
// Request
{ "expression": "asin(2)" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "El argumento de asin debe estar en el rango [-1, 1]."
    }
}
```

**`acosh` fuera de dominio:**
```json
// Request
{ "expression": "acosh(0.5)" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "El argumento de acosh debe ser mayor o igual a 1."
    }
}
```

**`atanh` fuera de dominio:**
```json
// Request
{ "expression": "atanh(1)" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "El argumento de atanh debe estar en el rango (-1, 1)."
    }
}
```

**Logaritmo de cero:**
```json
// Request
{ "expression": "log(0)" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "El argumento del logaritmo debe ser mayor que cero."
    }
}
```

**Logaritmo con base 1:**
```json
// Request
{ "expression": "log(100, 1)" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "La base del logaritmo debe ser mayor que cero y distinta de 1."
    }
}
```

**Factorial de negativo:**
```json
// Request
{ "expression": "factorial(-1)" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "El factorial solo está definido para enteros no negativos."
    }
}
```

**Factorial sobre límite:**
```json
// Request
{ "expression": "factorial(1001)" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42202,
        "message": "El argumento de factorial excede el límite permitido (1000)."
    }
}
```

**Combinaciones con `k > n`:**
```json
// Request
{ "expression": "comb(3, 5)" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "En comb(n, k) se requiere n >= k >= 0."
    }
}
```

**Overflow en `exp`:**
```json
// Request
{ "expression": "exp(1000)" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42203,
        "message": "El resultado excede el rango representable en punto flotante."
    }
}
```

**Complejo en aritmética real:**
```json
// Request
{ "expression": "sqrt(-4) + 1" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "La aritmética entre números complejos y reales no está soportada en la V1."
    }
}
```

## 10. Ejemplos por requisito funcional

Se omiten `meta` y `angle_mode` en las respuestas por brevedad salvo cuando son relevantes.

### RF-023 — Trigonométricas directas

```json
// sin(0°) = 0
{ "expression": "sin(0)", "angle_mode": "DEG" }
// → { "result": 0.0, "result_type": "float" }

// cos(0°) = 1
{ "expression": "cos(0)", "angle_mode": "DEG" }
// → { "result": 1.0, "result_type": "float" }

// sin(π/2 rad) = 1
{ "expression": "sin(pi / 2)", "angle_mode": "RAD" }
// → { "result": 1.0, "result_type": "float" }

// tan(90°) → error de dominio
{ "expression": "tan(90)", "angle_mode": "DEG" }
// → 42201 MATH_DOMAIN_ERROR
```

### RF-024 — Trigonométricas inversas

```json
// asin(1) en DEG = 90°
{ "expression": "asin(1)", "angle_mode": "DEG" }
// → { "result": 90.0, "result_type": "float" }

// asin(1) en RAD = π/2
{ "expression": "asin(1)", "angle_mode": "RAD" }
// → { "result": 1.5707963267948966, "result_type": "float" }

// asin(2) → fuera de dominio
{ "expression": "asin(2)" }
// → 42201 MATH_DOMAIN_ERROR

// acos(0.5) en DEG = 60°
{ "expression": "acos(0.5)", "angle_mode": "DEG" }
// → { "result": 60.0, "result_type": "float" }
```

### RF-025 — Hiperbólicas e inversas

```json
// sinh(0) = 0
{ "expression": "sinh(0)" }
// → { "result": 0.0, "result_type": "float" }

// cosh(0) = 1
{ "expression": "cosh(0)" }
// → { "result": 1.0, "result_type": "float" }

// tanh(0) = 0
{ "expression": "tanh(0)" }
// → { "result": 0.0, "result_type": "float" }

// acosh(1) = 0
{ "expression": "acosh(1)" }
// → { "result": 0.0, "result_type": "float" }

// acosh(0.5) → fuera de dominio
{ "expression": "acosh(0.5)" }
// → 42201 MATH_DOMAIN_ERROR

// atanh(0) = 0
{ "expression": "atanh(0)" }
// → { "result": 0.0, "result_type": "float" }

// atanh(1) → fuera de dominio
{ "expression": "atanh(1)" }
// → 42201 MATH_DOMAIN_ERROR
```

### RF-026 — Selector DEG / RAD

```json
// La misma expresión en ambos modos produce resultados distintos
{ "expression": "sin(30)", "angle_mode": "DEG" }
// → { "result": 0.5, "result_type": "float" }

{ "expression": "sin(30)", "angle_mode": "RAD" }
// → { "result": -0.9880316240928618, "result_type": "float" }

// Las hiperbólicas no dependen del modo
{ "expression": "sinh(1)", "angle_mode": "DEG" }
// → { "result": 1.1752011936438014, "result_type": "float" }
{ "expression": "sinh(1)", "angle_mode": "RAD" }
// → { "result": 1.1752011936438014, "result_type": "float" }  (idéntico)
```

### RF-027 — Logaritmos

```json
// log(100) = 2 (base 10)
{ "expression": "log(100)" }
// → { "result": 2.0, "result_type": "float" }

// ln(e) = 1
{ "expression": "ln(e)" }
// → { "result": 1.0, "result_type": "float" }

// log(8, 2) = 3
{ "expression": "log(8, 2)" }
// → { "result": 3.0, "result_type": "float" }

// log(0) → error de dominio
{ "expression": "log(0)" }
// → 42201 MATH_DOMAIN_ERROR

// log(-1) → error de dominio
{ "expression": "log(-1)" }
// → 42201 MATH_DOMAIN_ERROR

// log(100, 1) → base inválida
{ "expression": "log(100, 1)" }
// → 42201 MATH_DOMAIN_ERROR
```

### RF-028 — Exponenciales

```json
// exp(0) = 1
{ "expression": "exp(0)" }
// → { "result": 1.0, "result_type": "float" }

// exp(1) = e
{ "expression": "exp(1)" }
// → { "result": 2.718281828459045, "result_type": "float" }

// e ^ 5 = exp(5)
{ "expression": "e ^ 5" }
// → { "result": 148.4131591025766, "result_type": "float" }

// exp(1000) → overflow
{ "expression": "exp(1000)" }
// → 42203 UNREPRESENTABLE_RESULT
```

### RF-029 — Potencias y raíces de índice arbitrario

```json
// sqrt(16) = 4
{ "expression": "sqrt(16)" }
// → { "result": 4.0, "result_type": "float" }

// root(27, 3) = 3
{ "expression": "root(27, 3)" }
// → { "result": 3.0, "result_type": "float" }

// root(16, 4) = 2
{ "expression": "root(16, 4)" }
// → { "result": 2.0, "result_type": "float" }

// 2 ^ 10 = 1024
{ "expression": "2 ^ 10" }
// → { "result": 1024, "result_type": "integer" }

// root(-8, 3) = -2 (raíz impar, real)
{ "expression": "root(-8, 3)" }
// → { "result": -2.0, "result_type": "float" }

// root(-1, 2) → complejo en scientific
{ "expression": "root(-1, 2)" }
// → { "result": {"real": 0, "imag": 1}, "result_type": "complex" }
```

### RF-030 — Factorial

```json
// 0! = 1
{ "expression": "factorial(0)" }
// → { "result": 1, "result_type": "integer" }

// 5! = 120
{ "expression": "factorial(5)" }
// → { "result": 120, "result_type": "integer" }

// factorial(-1) → error
{ "expression": "factorial(-1)" }
// → 42201 MATH_DOMAIN_ERROR

// factorial(1.5) → error (no entero)
{ "expression": "factorial(1.5)" }
// → 42201 MATH_DOMAIN_ERROR

// factorial(1001) → límite excedido
{ "expression": "factorial(1001)" }
// → 42202 LIMIT_EXCEEDED
```

### RF-031 — Permutaciones

```json
// perm(5, 2) = 20
{ "expression": "perm(5, 2)" }
// → { "result": 20, "result_type": "integer" }

// perm(5, 0) = 1
{ "expression": "perm(5, 0)" }
// → { "result": 1, "result_type": "integer" }

// perm(5, 5) = 120
{ "expression": "perm(5, 5)" }
// → { "result": 120, "result_type": "integer" }

// perm(3, 5) → k > n
{ "expression": "perm(3, 5)" }
// → 42201 MATH_DOMAIN_ERROR
```

### RF-032 — Combinaciones

```json
// comb(5, 2) = 10
{ "expression": "comb(5, 2)" }
// → { "result": 10, "result_type": "integer" }

// comb(5, 0) = 1
{ "expression": "comb(5, 0)" }
// → { "result": 1, "result_type": "integer" }

// comb(5, 5) = 1
{ "expression": "comb(5, 5)" }
// → { "result": 1, "result_type": "integer" }

// Simetría: comb(5, 2) == comb(5, 3)
{ "expression": "comb(5, 3)" }
// → { "result": 10, "result_type": "integer" }
```

### RF-033 — Constantes matemáticas

```json
// pi
{ "expression": "pi" }
// → { "result": 3.141592653589793, "result_type": "float" }

// Alias Unicode
{ "expression": "π" }
// → { "result": 3.141592653589793, "result_type": "float" }

// e
{ "expression": "e" }
// → { "result": 2.718281828459045, "result_type": "float" }

// 2 * pi
{ "expression": "2 * pi" }
// → { "result": 6.283185307179586, "result_type": "float" }
```

### RF-034 — Valor absoluto

```json
// abs(-5) = 5
{ "expression": "abs(-5)" }
// → { "result": 5, "result_type": "integer" }

// abs(0) = 0
{ "expression": "abs(0)" }
// → { "result": 0, "result_type": "integer" }

// abs(-3.14) = 3.14
{ "expression": "abs(-3.14)" }
// → { "result": 3.14, "result_type": "float" }

// abs(2 - 10) = 8
{ "expression": "abs(2 - 10)" }
// → { "result": 8, "result_type": "integer" }
```

### RF-035 — Redondeos y auxiliares

```json
// round(2.5) = 3 (HALF_UP, no el 2 de Python)
{ "expression": "round(2.5)" }
// → { "result": 3, "result_type": "integer" }

// round(2.4) = 2
{ "expression": "round(2.4)" }
// → { "result": 2, "result_type": "integer" }

// round(-2.5) = -3 (HALF_UP en magnitud)
{ "expression": "round(-2.5)" }
// → { "result": -3, "result_type": "integer" }

// round(3.14159, 2) = 3.14
{ "expression": "round(3.14159, 2)" }
// → { "result": 3.14, "result_type": "float" }

// floor(-1.5) = -2
{ "expression": "floor(-1.5)" }
// → { "result": -2, "result_type": "integer" }

// ceil(1.1) = 2
{ "expression": "ceil(1.1)" }
// → { "result": 2, "result_type": "integer" }

// trunc(-1.5) = -1 (hacia cero)
{ "expression": "trunc(-1.5)" }
// → { "result": -1, "result_type": "integer" }
```

### RF-036 — Números complejos

```json
// sqrt(-4) = 2i
{ "expression": "sqrt(-4)" }
// → { "result": {"real": 0, "imag": 2}, "result_type": "complex" }

// sqrt(-1) = i
{ "expression": "sqrt(-1)" }
// → { "result": {"real": 0, "imag": 1}, "result_type": "complex" }

// root(-1, 2) = i
{ "expression": "root(-1, 2)" }
// → { "result": {"real": 0, "imag": 1}, "result_type": "complex" }

// root(-8, 3) = -2 (raíz impar, real)
{ "expression": "root(-8, 3)" }
// → { "result": -2.0, "result_type": "float" }
```

### RF-037 — Notación científica en resultados

```json
// 2^(-100) = 7.888609052210118e-31
{ "expression": "2 ^ -100" }
// → { "result": 7.888609052210118e-31, "result_type": "float" }

// exp(-500) ≈ 7.12e-218
{ "expression": "exp(-500)" }
// → { "result": 7.124576406741286e-218, "result_type": "float" }

// Notación científica en la entrada
{ "expression": "1.5e3 + 2E-4" }
// → { "result": 1500.0002, "result_type": "float" }

// Resultado grande con result_str
{ "expression": "2 ^ 100" }
// → { "result": 1267650600228229401496703205376,
//      "result_str": "1267650600228229401496703205376",
//      "result_type": "integer" }
```

## 11. Referencias

- `docs/requisitos/requisitos-funcionales.md` (RF-023 a RF-037)
- `docs/requisitos/requisitos-no-funcionales.md` (RNF-01, RNF-02, RNF-03)
- `docs/requisitos/especificacion-matematica.md` (§3, §6)
- `docs/arquitectura/estructura-del-proyecto.md`
- `docs/arquitectura/arquitectura-del-backend.md`
- `docs/api/vision-general-api.md`
- `docs/api/gramatica-expresiones.md`
- `docs/api/calculo.md`

## 12. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición del contrato de `POST /api/scientific`: esquema de request/response, semántica de `angle_mode`, reglas de promoción a complejo, dominios de funciones, detección de asíntotas en `tan`, catálogo de errores específicos y ejemplos por requisito funcional. |