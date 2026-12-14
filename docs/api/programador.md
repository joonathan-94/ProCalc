# Contrato de API — Calculadora Programador

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Contrato de API: Calculadora Programador |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define el contrato completo del endpoint `POST /api/programmer`, responsable de las operaciones con sistemas numéricos y lógica binaria del Módulo 04 de ProCalc. Cubre los requisitos funcionales **RF-038 a RF-044**.

A diferencia de `/api/calculate` y `/api/scientific`, este endpoint **no consume la gramática de expresiones** (`gramatica-expresiones.md`): recibe parámetros estructurados con una **unión discriminada** por `operation`, similar a `/api/percentage`. Opera sobre **enteros de 32 bits en complemento a dos** y devuelve, en **cada respuesta**, las cuatro representaciones del resultado (DEC, HEX, BIN, OCT) junto con el patrón de bits de 32 caracteres y la doble interpretación (signed/unsigned).

Este diseño está pensado para que el frontend pueda construir una interfaz de calculadora programador real: con las 4 bases visibles simultáneamente, patrón de bits explícito, y cambio instantáneo de base activa sin nuevas llamadas.

## 3. Definición del endpoint

| Atributo | Valor |
|---|---|
| **Método HTTP** | `POST` |
| **Ruta** | `/api/programmer` |
| **Blueprint** | `programmer_bp` |
| **Autenticación** | Ninguna (V1) |
| **Content-Type (request)** | `application/json; charset=utf-8` |
| **Content-Type (response)** | `application/json; charset=utf-8` |
| **Rate limit** | 60 solicitudes/minuto por IP |
| **Idempotencia** | Sí. El backend no almacena estado. |
| **Modo evaluado** | `programmer` |
| **Requisitos cubiertos** | RF-038 a RF-044 |

## 4. El campo `operation` — unión discriminada

La solicitud incluye un campo obligatorio `operation` que determina qué campos adicionales son requeridos, cómo se validan y qué se calcula.

### 4.1. Operaciones disponibles

| `operation` | Categoría | Aridad | Requisito | Descripción |
|---|---|---|:---:|---|---|
| `"convert"` | Conversión | 1 | RF-038, RF-039 | Convierte un valor de la base indicada a las 4 bases. |
| `"add"` | Aritmética | 2 | RF-040 | Suma entera con wrap a 32 bits. |
| `"subtract"` | Aritmética | 2 | RF-040 | Resta entera con wrap a 32 bits. |
| `"multiply"` | Aritmética | 2 | RF-040 | Multiplicación entera con wrap a 32 bits. |
| `"divide"` | Aritmética | 2 | RF-040 | División entera truncada hacia cero. |
| `"and"` | Bitwise | 2 | RF-041 | `operand_a & operand_b` |
| `"or"` | Bitwise | 2 | RF-041 | `operand_a | operand_b` |
| `"xor"` | Bitwise | 2 | RF-041 | `operand_a ^ operand_b` |
| `"not"` | Bitwise | 1 | RF-041 | `~operand_a` en 32 bits (complemento a dos). |
| `"shift_left"` | Desplazamiento | 1 | RF-042 | `operand_a << shift_amount` con wrap a 32 bits. |
| `"shift_right"` | Desplazamiento | 1 | RF-042 | `operand_a >> shift_amount` aritmético (preserva signo). |

### 4.2. Reglas del campo

1.  `operation` es **obligatorio**, tipo `string`, **sensible a mayúsculas**. Si falta o tipo incorrecto → `40001 VALIDATION_ERROR`.
2.  Si `operation` no pertenece al conjunto anterior → `40003 UNSUPPORTED_OPERATION`.
3.  Los campos de la solicitud son **acumulativos por operación**:

| Categoría | Campos requeridos además de `operation` y `base` |
|---|---|
| `convert` | `operand_a` |
| `not` | `operand_a` |
| `shift_left`, `shift_right` | `operand_a`, `shift_amount` |
| `add`, `subtract`, `multiply`, `divide`, `and`, `or`, `xor` | `operand_a`, `operand_b` |

## 5. Request

### 5.1. Esquema

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `operation` | `string` | Sí | Una de las 11 operaciones (§4.1). |
| `base` | `string` enum | Sí | `"DEC"`, `"HEX"`, `"BIN"` o `"OCT"`. Base de **todos** los operandos. |
| `operand_a` | `string` | Sí | Primer operando (o único, según operación), en la base indicada. |
| `operand_b` | `string` | Según operación | Segundo operando (solo operaciones binarias), en la base indicada. |
| `shift_amount` | `integer` | Según operación | Cantidad de desplazamiento (solo `shift_left`/`shift_right`). Siempre en DEC, independientemente de `base`. |
| `mode` | `string` | No | Si se incluye, debe ser `"programmer"`. Otro valor → `40003 UNSUPPORTED_OPERATION`. |

### 5.2. Reglas de validación (en orden)

1.  **`Content-Type`:** si no es `application/json` → `41501 UNSUPPORTED_MEDIA_TYPE`.
2.  **JSON válido:** si el cuerpo no es JSON válido → `40001 VALIDATION_ERROR`.
3.  **`operation`:** obligatorio, tipo `string`, valor en el enum §4.1. Si no → `40001` (falta/tipo) o `40003` (valor desconocido).
4.  **`mode`:** si se incluye y no es `"programmer"` → `40003`.
5.  **`base`:** obligatorio, tipo `string`, valor en `{"DEC", "HEX", "BIN", "OCT"}` (mayúsculas). Otro valor → `40004 INVALID_NUMERIC_BASE`.
6.  **`operand_a` y `operand_b`:** obligatorios según la aridad de la operación. Tipo `string` no vacío. Si faltan → `40001`. Si tienen tipo incorrecto → `40001`.
7.  **`shift_amount`:** obligatorio para `shift_left`/`shift_right`, entero no booleano en `[0, 31]`. Fuera de rango → `40001 VALIDATION_ERROR` con detalle.
8.  **Validación de caracteres de cada operando contra la base (§8).** Carácter inválido o longitud excesiva → `40004 INVALID_NUMERIC_BASE` (o `40001` si la longitud excede el límite de 32 bits y no hay forma de representarlo; ver §8.4).
9.  **Validación de rangos de DEC (§7.3).** Valor fuera de `[-2147483648, 4294967295]` → `40001 VALIDATION_ERROR` con detalle.

### 5.3. Ejemplos de solicitud

**Convertir desde HEX (el ejemplo canónico de RF-038):**
```json
{
    "operation": "convert",
    "base": "HEX",
    "operand_a": "FF"
}
```

**Suma en HEX:**
```json
{
    "operation": "add",
    "base": "HEX",
    "operand_a": "FF",
    "operand_b": "01"
}
```

**AND en BIN (ejemplo de RF-041):**
```json
{
    "operation": "and",
    "base": "BIN",
    "operand_a": "1100",
    "operand_b": "1010"
}
```

**NOT en BIN:**
```json
{
    "operation": "not",
    "base": "BIN",
    "operand_a": "0101"
}
```

**Desplazamiento a la izquierda:**
```json
{
    "operation": "shift_left",
    "base": "DEC",
    "operand_a": "1",
    "shift_amount": 4
}
```

**Convertir -1 desde DEC (representación de negativos, RF-043):**
```json
{
    "operation": "convert",
    "base": "DEC",
    "operand_a": "-1"
}
```

**División entera:**
```json
{
    "operation": "divide",
    "base": "DEC",
    "operand_a": "-7",
    "operand_b": "2"
}
```

## 6. Response

### 6.1. Estructura general

Toda respuesta exitosa devuelve:

```json
{
    "status": "success",
    "data": {
        "operation": "add",
        "base": "HEX",
        "word_size": 32,
        "expression": "FF + 01",
        "result": {
            "signed_value": 256,
            "unsigned_value": 256,
            "representations": {
                "DEC": "256",
                "HEX": "100",
                "BIN": "100000000",
                "OCT": "400"
            },
            "bits": "00000000000000000000000100000000"
        }
    }
}
```

### 6.2. Campos de `data`

| Campo | Tipo | Descripción |
|---|---|---|
| `operation` | `string` | Operación ejecutada (eco). |
| `base` | `string` | Base de los operandos de entrada (eco). |
| `word_size` | `integer` | Ancho de palabra del cálculo. Fijo en `32` para la V1. |
| `expression` | `string` | Representación legible de la operación en la base activa, útil para mostrar en el historial de la UI. Ver §6.3. |
| `result` | `object` | Resultado de la operación. Ver §6.4. |

### 6.3. Formato del campo `expression`

El campo `expression` es una representación textual de la operación, orientada a la presentación en UI (historial, display de cálculo):

| `operation` | Ejemplo de `expression` (con `base: "HEX"`) |
|---|---|
| `convert` | `"FF"` |
| `not` | `"~FF"` |
| `add` | `"FF + 01"` |
| `subtract` | `"FF - 01"` |
| `multiply` | `"FF * 02"` |
| `divide` | `"FF / 02"` |
| `and` | `"FF AND 0F"` |
| `or` | `"FF OR 0F"` |
| `xor` | `"FF XOR 0F"` |
| `shift_left` | `"FF << 4"` |
| `shift_right` | `"FF >> 4"` |

Los operandos en `expression` se muestran **normalizados** en la base activa (mayúsculas para HEX, sin ceros a la izquierda). El `shift_amount` siempre en DEC.

### 6.4. Campos de `result`

| Campo | Tipo | Descripción |
|---|---|---|
| `signed_value` | `integer` | Interpretación con signo del resultado en 32 bits (`[-2147483648, 2147483647]`). |
| `unsigned_value` | `integer` | Interpretación sin signo del resultado en 32 bits (`[0, 4294967295]`). |
| `representations` | `object` | Las 4 representaciones textuales del resultado en bases DEC, HEX, BIN, OCT. |
| `representations.DEC` | `string` | Representación en DEC **con signo** (ej. `"-1"`). |
| `representations.HEX` | `string` | Representación en HEX **en mayúsculas**, sin prefijo `0x`, sin ceros a la izquierda (ej. `"FFFFFFFF"`, `"100"`, `"0"`). |
| `representations.BIN` | `string` | Representación en BIN sin ceros a la izquierda (ej. `"11111111111111111111111111111111"`, `"100000000"`, `"0"`). |
| `representations.OCT` | `string` | Representación en OCT sin ceros a la izquierda, sin prefijo `0o` (ej. `"37777777777"`, `"400"`, `"0"`). |
| `bits` | `string` | Patrón de bits de **exactamente 32 caracteres** (`0`/`1`), MSB a la izquierda, con ceros a la izquierda. Ver §6.5. |

**Regla de formato por base:**
- **DEC** → interpretación con signo (coherente con la convención matemática y con el display principal de las calculadoras de escritorio).
- **HEX** → mayúsculas, sin ceros a la izquierda, sin prefijo. Muestra el patrón de bits de 32 bits interpretado como número sin signo.
- **BIN** → sin ceros a la izquierda, sin prefijo. Muestra el patrón de bits de 32 bits interpretado como número sin signo.
- **OCT** → sin ceros a la izquierda, sin prefijo. Muestra el patrón de bits de 32 bits interpretado como número sin signo.

**Ejemplos de representaciones para valores clave:**

| Valor (DEC signed) | `signed_value` | `unsigned_value` | `representations` | `bits` |
|---|---:|---:|---|---|
| `0` | `0` | `0` | `DEC:"0", HEX:"0", BIN:"0", OCT:"0"` | 32 ceros |
| `1` | `1` | `1` | `DEC:"1", HEX:"1", BIN:"1", OCT:"1"` | `00000000000000000000000000000001` |
| `-1` | `-1` | `4294967295` | `DEC:"-1", HEX:"FFFFFFFF", BIN:32×"1", OCT:"37777777777"` | 32×"1" |
| `-2` | `-2` | `4294967294` | `DEC:"-2", HEX:"FFFFFFFE", BIN:"...11111110", OCT:"37777777776"` | `...11111110` |
| `2147483647` (max signed) | `2147483647` | `2147483647` | `DEC:"2147483647", HEX:"7FFFFFFF", BIN:"1111111111111111111111111111111"` | `01111111...111` |
| `-2147483648` (min signed) | `-2147483648` | `2147483648` | `DEC:"-2147483648", HEX:"80000000", BIN:"10000000...0"` | `10000000...0` |
| `255` | `255` | `255` | `DEC:"255", HEX:"FF", BIN:"11111111", OCT:"377"` | `00000000000000000000000011111111` |

### 6.5. El campo `bits`

`bits` es siempre una cadena de **32 caracteres** compuesta por `0` y `1`, MSB a la izquierda, con ceros a la izquierda. Es la representación binaria completa y de ancho fijo del resultado, pensada para que el frontend pueda renderizar visualizaciones bit a bit (por ejemplo, agrupada en bytes, resaltando nibbles, o mostrando overlay de operaciones).

- Ejemplo para `unsigned_value = 256`: `"00000000000000000000000100000000"`.
- Ejemplo para `unsigned_value = 4294967295`: `"11111111111111111111111111111111"`.
- Ejemplo para `unsigned_value = 0`: `"00000000000000000000000000000000"`.

**Diferencia con `representations.BIN`:** `representations.BIN` es minimal (sin ceros a la izquierda) y sirve para el display compacto en la base activa; `bits` es la forma expandida de ancho fijo y sirve para visualización detallada.

### 6.6. Ejemplos de respuesta

**Suma en HEX (`FF + 01`):**
```json
{
    "status": "success",
    "data": {
        "operation": "add",
        "base": "HEX",
        "word_size": 32,
        "expression": "FF + 01",
        "result": {
            "signed_value": 256,
            "unsigned_value": 256,
            "representations": {
                "DEC": "256",
                "HEX": "100",
                "BIN": "100000000",
                "OCT": "400"
            },
            "bits": "00000000000000000000000100000000"
        }
    }
}
```

**NOT en BIN (`~0101`):**
```json
{
    "status": "success",
    "data": {
        "operation": "not",
        "base": "BIN",
        "word_size": 32,
        "expression": "~0101",
        "result": {
            "signed_value": -6,
            "unsigned_value": 4294967290,
            "representations": {
                "DEC": "-6",
                "HEX": "FFFFFFFA",
                "BIN": "11111111111111111111111111111010",
                "OCT": "37777777772"
            },
            "bits": "11111111111111111111111111111010"
        }
    }
}
```

**Convertir `-1` desde DEC (RF-043):**
```json
{
    "status": "success",
    "data": {
        "operation": "convert",
        "base": "DEC",
        "word_size": 32,
        "expression": "-1",
        "result": {
            "signed_value": -1,
            "unsigned_value": 4294967295,
            "representations": {
                "DEC": "-1",
                "HEX": "FFFFFFFF",
                "BIN": "11111111111111111111111111111111",
                "OCT": "37777777777"
            },
            "bits": "11111111111111111111111111111111"
        }
    }
}
```

**División entera truncada hacia cero (`-7 / 2`):**
```json
{
    "status": "success",
    "data": {
        "operation": "divide",
        "base": "DEC",
        "word_size": 32,
        "expression": "-7 / 2",
        "result": {
            "signed_value": -3,
            "unsigned_value": 4294967293,
            "representations": {
                "DEC": "-3",
                "HEX": "FFFFFFFD",
                "BIN": "11111111111111111111111111111101",
                "OCT": "37777777775"
            },
            "bits": "11111111111111111111111111111101"
        }
    }
}
```

**Desplazamiento a la izquierda (`1 << 4` en DEC):**
```json
{
    "status": "success",
    "data": {
        "operation": "shift_left",
        "base": "DEC",
        "word_size": 32,
        "expression": "1 << 4",
        "result": {
            "signed_value": 16,
            "unsigned_value": 16,
            "representations": {
                "DEC": "16",
                "HEX": "10",
                "BIN": "10000",
                "OCT": "20"
            },
            "bits": "00000000000000000000000000010000"
        }
    }
}
```

## 7. Representación numérica y aritmética de 32 bits

### 7.1. Convención de enteros de 32 bits

Todos los valores se manejan internamente como **enteros de 32 bits en complemento a dos**, según `especificacion-matematica.md` §7.2.

| Interpretación | Rango | Uso |
|---|---|---|
| **Con signo** | `[-2147483648, 2147483647]` | Interpretación para `signed_value` y para el `representations.DEC`. |
| **Sin signo** | `[0, 4294967295]` | Interpretación para `unsigned_value` y para el patrón de bits de las bases HEX, BIN y OCT. |

El **mismo patrón de 32 bits** tiene dos lecturas válidas:

| Patrón de bits | `unsigned_value` | `signed_value` |
|---|---:|---:|
| `00000000000000000000000000000000` | `0` | `0` |
| `00000000000000000000000000000001` | `1` | `1` |
| `01111111111111111111111111111111` | `2147483647` | `2147483647` |
| `10000000000000000000000000000000` | `2147483648` | `-2147483648` |
| `11111111111111111111111111111111` | `4294967295` | `-1` |

### 7.2. Reglas de promoción de entrada

Cada operando se parsea según `base` y se interpreta según las siguientes reglas:

| `base` | Regla de parseo | Regla de interpretación |
|---|---|---|
| `"DEC"` | `int(operand, 10)`. Acepta prefijo opcional `+` o `-`. | Rango aceptado: `[-2147483648, 4294967295]`. Si `>= 2147483648`, se interpreta como **unsigned** y se convierte a signed restando `2^32`. Si `≤ 2147483647`, se interpreta como **signed** sin cambio. |
| `"HEX"` | `int(operand, 16)`. Acepta `A-F` y `a-f`. Rechaza `0x` prefix y signos. | Siempre **unsigned** (bit pattern). Rango aceptado: `[0, 4294967295]` (máx. 8 dígitos hex). Se convierte a signed si `>= 2^31`. |
| `"BIN"` | `int(operand, 2)`. | Igual que HEX: bit pattern, rango `[0, 2^32-1]`, máx. 32 caracteres. |
| `"OCT"` | `int(operand, 8)`. | Igual que HEX: bit pattern, rango `[0, 2^32-1]`, máx. 11 caracteres. |

**Ejemplos de interpretación:**

| `base` | Entrada | Valor parseado | `signed_value` interno |
|---|---|---:|---:|
| `"DEC"` | `"-1"` | `-1` | `-1` |
| `"DEC"` | `"256"` | `256` | `256` |
| `"DEC"` | `"4294967295"` | `4294967295` | `-1` (porque ≥ 2^31) |
| `"DEC"` | `"2147483648"` | `2147483648` | `-2147483648` |
| `"HEX"` | `"FF"` | `255` | `255` |
| `"HEX"` | `"FFFFFFFF"` | `4294967295` | `-1` |
| `"HEX"` | `"80000000"` | `2147483648` | `-2147483648` |
| `"BIN"` | `"1111"` | `15` | `15` |
| `"BIN"` | `"11111111111111111111111111111111"` (32×1) | `4294967295` | `-1` |

**Regla de rechazo:** cualquier operando cuyo valor parseado exceda `[0, 4294967295]` para HEX/BIN/OCT, o `[-2147483648, 4294967295]` para DEC, produce `40001 VALIDATION_ERROR` (a menos que el problema sea de caracteres, que produce `40004` — ver §8).

### 7.3. Aritmética y wrap-around

Las operaciones aritméticas y bit a bit se ejecutan en **32 bits con wrap-around** (equivalente a `result & 0xFFFFFFFF` antes de interpretar el signo). El resultado se re-interpreta como signed según el bit 31.

**Ejemplos de wrap-around:**

| Operación | Cálculo matemático | Resultado 32-bit |
|---|---|---|
| `2147483647 + 1` | `2147483648` | signed `-2147483648` (bit 31 = 1) |
| `-1 + 1` | `0` | `0` |
| `-1 + 2` | `1` | `1` |
| `-2147483648 - 1` | `-2147483649` | signed `2147483647` (wrap) |
| `65536 * 65536` | `4294967296` | `0` (wrap: `2^32 & 0xFFFFFFFF = 0`) |
| `0xFFFFFFFF * 2` | `8589934590` | signed `-2` (wrap: `0xFFFFFFFE`) |

**Regla de presentación:** el wrap-around es intencional (semántica de la calculadora programador). El frontend puede mostrar una advertencia al usuario si detecta que el resultado se alejó del rango matemático esperado, pero el backend no lanza error por overflow.

### 7.4. División entera

La operación `divide` realiza **división entera con truncamiento hacia cero** (semántica C/Java), coherente con la convención de calculadoras programador:

- `7 / 2 = 3`
- `-7 / 2 = -3` (no `-4` como en Python `//`)
- `7 / -2 = -3`
- `-7 / -2 = 3`
- `7 / 0` → `42201 MATH_DOMAIN_ERROR`
- `-2147483648 / -1` → wrap: resultado `-2147483648` (no representable como positivo en signed)

**Nota:** la división entera truncada hacia cero **difiere** de la división floor de Python (`//`). El motor de programador debe implementar truncamiento explícito:

```python
def trunc_div(a: int, b: int) -> int:
    if b == 0:
        raise MathDomainError("División por cero")
    q = abs(a) // abs(b)
    return -q if (a < 0) != (b < 0) else q
```

### 7.5. Desplazamientos

- **`shift_left`:** `(operand_a << shift_amount) & 0xFFFFFFFF`, re-interpretado como signed. Los bits que salen del bit 31 se pierden (wrap).
- **`shift_right`:** desplazamiento **aritmético** (preserva el bit de signo), equivalente a `operand_a >> shift_amount` en Python para enteros con signo.
  - `-1 >> 1 = -1` (`0xFFFFFFFF >> 1 = 0xFFFFFFFF`, sign-extend)
  - `-16 >> 2 = -4`
  - `16 >> 2 = 4`
  - `0x80000000 >> 1 = 0xC0000000` (signed `-1073741824`)

**Nota sobre desplazamiento lógico:** el desplazamiento lógico a la derecha (`>>>`, que rellena con ceros en lugar de preservar el signo) se contempla como **extensión futura**. En la V1 solo se expone `shift_right` aritmético, coherente con `RF-042` (`<<` y `>>`). Si el usuario necesita desplazamiento lógico, puede usar `and` con máscara o `shift_right` sobre un valor previamente convertido a unsigned.

### 7.6. Límites de `shift_amount`

- Rango permitido: `[0, 31]`.
- Fuera de rango → `40001 VALIDATION_ERROR` con detalle del campo.
- `shift_amount = 0` es válido y devuelve el operando sin cambios (en todas las bases).
- `shift_amount = 32` o superior no está soportado en V1. Si el usuario intenta `<< 32`, el frontend debería advertir, y el backend rechaza con `40001`.

**Justificación:** en aritmética de 32 bits, desplazar por `>= 32` produce `0` (para `shift_left` y `shift_right` lógico) o `-1`/`0` (para `shift_right` aritmético según el signo), lo cual es un caso degenerado que suele indicar error del usuario más que intención legítima.

## 8. Validación de entradas (RF-044)

Esta sección implementa `RF-044`: validación de caracteres según la base seleccionada.

### 8.1. Patrones por base

Cada operando se valida primero contra un patrón de caracteres:

| `base` | Patrón aceptado | Notas |
|---|---|---|
| `"DEC"` | `^[+-]?[0-9]+$` | Prefijo opcional `+` o `-`. Sin espacios, sin guiones bajos. |
| `"HEX"` | `^[0-9A-Fa-f]+$` | Mayúsculas y minúsculas. Sin prefijo `0x`. Sin signos. |
| `"BIN"` | `^[01]+$` | Sin prefijo `0b`. Sin signos. |
| `"OCT"` | `^[0-7]+$` | Sin prefijo `0o`. Sin signos. |

### 8.2. Longitud máxima por base

| `base` | Máximo de caracteres | Equivalente en bits |
|---|---|---|
| `"DEC"` | Sin límite en el patrón; el valor debe estar en `[-2147483648, 4294967295]` | 32 bits (con signo) |
| `"HEX"` | `8` | 32 bits |
| `"BIN"` | `32` | 32 bits |
| `"OCT"` | `11` | 32 bits (valor ≤ `0xFFFFFFFF`) |

> **Nota sobre OCT:** 11 dígitos octales pueden representar hasta `2^33 − 1`, por lo que la validación de longitud no es suficiente. El backend **valida el valor parseado** contra `<= 0xFFFFFFFF` después del parseo.

### 8.3. Regla de rechazo

| Situación | Código | `details` |
|---|---|---|
| Carácter inválido para la base | `40004 INVALID_NUMERIC_BASE` | `{"field": "operand_a", "reason": "Carácter 'G' no permitido en base HEX."}` |
| Longitud excede el límite de la base | `40004 INVALID_NUMERIC_BASE` | `{"field": "operand_a", "reason": "Operando HEX excede 8 caracteres (máximo 32 bits)."}` |
| Valor DEC fuera de rango | `40001 VALIDATION_ERROR` | `{"field": "operand_a", "reason": "Valor DEC fuera del rango [-2147483648, 4294967295]."}` |
| Valor HEX/BIN/OCT ≥ 2^32 (excede 32 bits) | `40004 INVALID_NUMERIC_BASE` | `{"field": "operand_a", "reason": "El valor del operando excede el ancho de 32 bits."}` |
| Operando vacío | `40001 VALIDATION_ERROR` | `{"field": "operand_a", "reason": "El operando no puede estar vacío."}` |

### 8.4. Normalización de la entrada

- **HEX:** se acepta `A-F` y `a-f` (case-insensitive). El eco en `expression` usa **mayúsculas** (`FF`, no `ff`).
- **Espacios:** los operandos **no se recortan** automáticamente. Si el usuario envía `" FF "`, se rechaza con `40004` (espacio no permitido en HEX).
- **Prefijos:** no se aceptan (`0x`, `0b`, `0o`). El prefijo debe ser rechazado con `40004`.
- **Signos en bases no decimales:** `-FF` en HEX, `+01` en BIN, etc. → rechazo con `40004`.

## 9. Operaciones en detalle

### 9.1. `convert` (RF-038, RF-039)

Convierte un único `operand_a` a las 4 bases.

**Request:** `operation: "convert"`, `base`, `operand_a`.

**Cálculo:** parsea `operand_a` según `base`, produce `signed_value` y `unsigned_value` según §7.2, y genera las 4 representaciones.

**Response:** `data.expression = operand_a` (normalizado).

**Ejemplo canónico (RF-038 CA-038.1):**
```json
// Request
{ "operation": "convert", "base": "DEC", "operand_a": "255" }

// Response data
{
    "operation": "convert",
    "base": "DEC",
    "word_size": 32,
    "expression": "255",
    "result": {
        "signed_value": 255,
        "unsigned_value": 255,
        "representations": {
            "DEC": "255",
            "HEX": "FF",
            "BIN": "11111111",
            "OCT": "377"
        },
        "bits": "00000000000000000000000011111111"
    }
}
```

**Ejemplo inverso (RF-038 CA-038.2):**
```json
// Request
{ "operation": "convert", "base": "HEX", "operand_a": "FF" }

// Response data
{
    "operation": "convert",
    "base": "HEX",
    "word_size": 32,
    "expression": "FF",
    "result": {
        "signed_value": 255,
        "unsigned_value": 255,
        "representations": {
            "DEC": "255",
            "HEX": "FF",
            "BIN": "11111111",
            "OCT": "377"
        },
        "bits": "00000000000000000000000011111111"
    }
}
```

### 9.2. Aritmética: `add`, `subtract`, `multiply`, `divide` (RF-040)

Operaciones binarias con wrap-around a 32 bits (§7.3). `divide` usa truncamiento hacia cero (§7.4).

**Ejemplo `add` en HEX (RF-040 CA-040.1):**
```json
// Request
{ "operation": "add", "base": "HEX", "operand_a": "FF", "operand_b": "01" }

// Response data
{
    "operation": "add",
    "base": "HEX",
    "word_size": 32,
    "expression": "FF + 01",
    "result": {
        "signed_value": 256,
        "unsigned_value": 256,
        "representations": { "DEC": "256", "HEX": "100", "BIN": "100000000", "OCT": "400" },
        "bits": "00000000000000000000000100000000"
    }
}
```

**Ejemplo `subtract`:**
```json
// Request
{ "operation": "subtract", "base": "DEC", "operand_a": "10", "operand_b": "15" }

// Response data
{
    "operation": "subtract",
    "base": "DEC",
    "word_size": 32,
    "expression": "10 - 15",
    "result": {
        "signed_value": -5,
        "unsigned_value": 4294967291,
        "representations": {
            "DEC": "-5",
            "HEX": "FFFFFFFB",
            "BIN": "11111111111111111111111111111011",
            "OCT": "37777777773"
        },
        "bits": "11111111111111111111111111111011"
    }
}
```

**Ejemplo `multiply`:**
```json
// Request
{ "operation": "multiply", "base": "DEC", "operand_a": "1000", "operand_b": "2000" }

// Response data
{
    "operation": "multiply",
    "base": "DEC",
    "word_size": 32,
    "expression": "1000 * 2000",
    "result": {
        "signed_value": 2000000,
        "unsigned_value": 2000000,
        "representations": {
            "DEC": "2000000",
            "HEX": "1E8480",
            "BIN": "111101000010010000000",
            "OCT": "7502200"
        },
        "bits": "00000000000111101000010010000000"
    }
}
```

**Ejemplo `divide` (truncamiento hacia cero):**
```json
// Request
{ "operation": "divide", "base": "DEC", "operand_a": "-7", "operand_b": "2" }

// Response data
{
    "operation": "divide",
    "base": "DEC",
    "word_size": 32,
    "expression": "-7 / 2",
    "result": {
        "signed_value": -3,
        "unsigned_value": 4294967293,
        "representations": {
            "DEC": "-3",
            "HEX": "FFFFFFFD",
            "BIN": "11111111111111111111111111111101",
            "OCT": "37777777775"
        },
        "bits": "11111111111111111111111111111101"
    }
}
```

### 9.3. Bitwise: `and`, `or`, `xor`, `not` (RF-041)

Operaciones bit a bit sobre el patrón de 32 bits. El resultado se re-interpreta como signed según el bit 31.

**Ejemplo `and` en BIN (RF-041 CA-041.1):**
```json
// Request
{ "operation": "and", "base": "BIN", "operand_a": "1100", "operand_b": "1010" }

// Response data
{
    "operation": "and",
    "base": "BIN",
    "word_size": 32,
    "expression": "1100 AND 1010",
    "result": {
        "signed_value": 8,
        "unsigned_value": 8,
        "representations": {
            "DEC": "8",
            "HEX": "8",
            "BIN": "1000",
            "OCT": "10"
        },
        "bits": "00000000000000000000000000001000"
    }
}
```

**Ejemplo `or`:**
```json
// Request
{ "operation": "or", "base": "BIN", "operand_a": "1100", "operand_b": "1010" }

// Response data
{
    "operation": "or",
    "base": "BIN",
    "word_size": 32,
    "expression": "1100 OR 1010",
    "result": {
        "signed_value": 14,
        "unsigned_value": 14,
        "representations": { "DEC": "14", "HEX": "E", "BIN": "1110", "OCT": "16" },
        "bits": "00000000000000000000000000001110"
    }
}
```

**Ejemplo `xor`:**
```json
// Request
{ "operation": "xor", "base": "BIN", "operand_a": "1100", "operand_b": "1010" }

// Response data
{
    "operation": "xor",
    "base": "BIN",
    "word_size": 32,
    "expression": "1100 XOR 1010",
    "result": {
        "signed_value": 6,
        "unsigned_value": 6,
        "representations": { "DEC": "6", "HEX": "6", "BIN": "110", "OCT": "6" },
        "bits": "00000000000000000000000000000110"
    }
}
```

**Ejemplo `not` (RF-041 CA-041.2):**
```json
// Request
{ "operation": "not", "base": "BIN", "operand_a": "0101" }

// Response data
{
    "operation": "not",
    "base": "BIN",
    "word_size": 32,
    "expression": "~0101",
    "result": {
        "signed_value": -6,
        "unsigned_value": 4294967290,
        "representations": {
            "DEC": "-6",
            "HEX": "FFFFFFFA",
            "BIN": "11111111111111111111111111111010",
            "OCT": "37777777772"
        },
        "bits": "11111111111111111111111111111010"
    }
}
```

### 9.4. Shift: `shift_left`, `shift_right` (RF-042)

**`shift_left`:** `(operand_a << shift_amount) & 0xFFFFFFFF`, re-interpretado como signed.

**Ejemplo (RF-042 CA-042.1):**
```json
// Request
{ "operation": "shift_left", "base": "DEC", "operand_a": "1", "shift_amount": 4 }

// Response data
{
    "operation": "shift_left",
    "base": "DEC",
    "word_size": 32,
    "expression": "1 << 4",
    "result": {
        "signed_value": 16,
        "unsigned_value": 16,
        "representations": { "DEC": "16", "HEX": "10", "BIN": "10000", "OCT": "20" },
        "bits": "00000000000000000000000000010000"
    }
}
```

**`shift_right`:** desplazamiento aritmético (preserva bit de signo).

**Ejemplo (RF-042 CA-042.2):**
```json
// Request
{ "operation": "shift_right", "base": "DEC", "operand_a": "16", "shift_amount": 2 }

// Response data
{
    "operation": "shift_right",
    "base": "DEC",
    "word_size": 32,
    "expression": "16 >> 2",
    "result": {
        "signed_value": 4,
        "unsigned_value": 4,
        "representations": { "DEC": "4", "HEX": "4", "BIN": "100", "OCT": "4" },
        "bits": "00000000000000000000000000000100"
    }
}
```

**Ejemplo `shift_right` aritmético sobre negativo:**
```json
// Request
{ "operation": "shift_right", "base": "DEC", "operand_a": "-16", "shift_amount": 2 }

// Response data
{
    "operation": "shift_right",
    "base": "DEC",
    "word_size": 32,
    "expression": "-16 >> 2",
    "result": {
        "signed_value": -4,
        "unsigned_value": 4294967292,
        "representations": {
            "DEC": "-4",
            "HEX": "FFFFFFFC",
            "BIN": "11111111111111111111111111111100",
            "OCT": "37777777774"
        },
        "bits": "11111111111111111111111111111100"
    }
}
```

### 9.5. Representación de negativos (RF-043)

Cualquier operación que produzca un valor con bit 31 = 1 se interpreta como negativo en `signed_value` y en `representations.DEC`. En las demás bases se muestra el patrón de bits sin signo.

**Ejemplo completo (RF-043):**
```json
// Request
{ "operation": "convert", "base": "DEC", "operand_a": "-1" }

// Response data
{
    "operation": "convert",
    "base": "DEC",
    "word_size": 32,
    "expression": "-1",
    "result": {
        "signed_value": -1,
        "unsigned_value": 4294967295,
        "representations": {
            "DEC": "-1",
            "HEX": "FFFFFFFF",
            "BIN": "11111111111111111111111111111111",
            "OCT": "37777777777"
        },
        "bits": "11111111111111111111111111111111"
    }
}
```

**Idempotencia (RF-043 CA-043.3):** el usuario puede hacer ida y vuelta sin pérdida:

1.  Entrada `-1` en DEC → resultado `representations.HEX = "FFFFFFFF"`.
2.  El usuario reenvía `operation: "convert", base: "HEX", operand_a: "FFFFFFFF"` → `signed_value = -1`, `representations.DEC = "-1"`.

El ciclo `DEC → HEX → DEC` recupera el valor original porque ambos patrones corresponden al mismo `0xFFFFFFFF`.

## 10. Catálogo de errores específicos

### 10.1. Tabla de errores

| Situación | HTTP | Código | Excepción Python | Origen |
|---|---|---|---|---|
| `Content-Type` no JSON | 415 | `41501` | `ValidationError` | Capa API |
| Cuerpo no es JSON válido | 400 | `40001` | `ValidationError` | Capa API |
| `operation` ausente o tipo incorrecto | 400 | `40001` | `ValidationError` | Capa API |
| `operation` desconocida | 400 | `40003` | `UnsupportedOperationError` | Capa API |
| `mode` distinto de `"programmer"` | 400 | `40003` | `UnsupportedOperationError` | Capa API |
| `base` ausente, tipo incorrecto o valor desconocido | 400 | `40004` | `InvalidNumericBaseError` | Capa API |
| `operand_a` / `operand_b` ausentes o tipo incorrecto | 400 | `40001` | `ValidationError` | Capa API |
| `shift_amount` ausente, tipo incorrecto o fuera de `[0, 31]` | 400 | `40001` | `ValidationError` | Capa API |
| Operando vacío | 400 | `40001` | `ValidationError` | Capa API |
| Carácter inválido para la base | 400 | `40004` | `InvalidNumericBaseError` | `Validators` |
| Longitud excede el máximo de la base | 400 | `40004` | `InvalidNumericBaseError` | `Validators` |
| Valor HEX/BIN/OCT ≥ 2^32 | 400 | `40004` | `InvalidNumericBaseError` | `Validators` |
| Valor DEC fuera de `[-2147483648, 4294967295]` | 400 | `40001` | `ValidationError` | `Validators` |
| `divide` con `operand_b = 0` | 422 | `42201` | `MathDomainError` | `ProgrammerEngine` |

### 10.2. Ejemplos de respuestas de error

**Base inválida:**
```json
// Request
{ "operation": "convert", "base": "DECIMAL", "operand_a": "255" }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40004,
        "message": "La base numérica no es válida.",
        "details": [
            { "field": "base", "reason": "Valores permitidos: DEC, HEX, BIN, OCT." }
        ]
    }
}
```

**Carácter inválido para HEX (RF-044 CA-044.1):**
```json
// Request
{ "operation": "convert", "base": "HEX", "operand_a": "FG" }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40004,
        "message": "El operando contiene caracteres no válidos para la base HEX.",
        "details": [
            { "field": "operand_a", "reason": "Carácter 'G' no permitido en base HEX." }
        ]
    }
}
```

**Carácter inválido para BIN (RF-044 CA-044.2):**
```json
// Request
{ "operation": "add", "base": "BIN", "operand_a": "10", "operand_b": "12" }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40004,
        "message": "El operando contiene caracteres no válidos para la base BIN.",
        "details": [
            { "field": "operand_b", "reason": "Carácter '2' no permitido en base BIN." }
        ]
    }
}
```

**Carácter inválido para OCT (RF-044 CA-044.3):**
```json
// Request
{ "operation": "convert", "base": "OCT", "operand_a": "8" }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40004,
        "message": "El operando contiene caracteres no válidos para la base OCT.",
        "details": [
            { "field": "operand_a", "reason": "Carácter '8' no permitido en base OCT." }
        ]
    }
}
```

**Shift negativo:**
```json
// Request
{ "operation": "shift_left", "base": "DEC", "operand_a": "1", "shift_amount": -1 }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "El campo 'shift_amount' está fuera de rango.",
        "details": [
            { "field": "shift_amount", "reason": "Debe ser un entero en el rango [0, 31]." }
        ]
    }
}
```

**División por cero:**
```json
// Request
{ "operation": "divide", "base": "DEC", "operand_a": "10", "operand_b": "0" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "División por cero."
    }
}
```

**Valor DEC fuera de rango:**
```json
// Request
{ "operation": "convert", "base": "DEC", "operand_a": "4294967296" }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "El valor está fuera del rango representable en 32 bits.",
        "details": [
            { "field": "operand_a", "reason": "Valor DEC fuera del rango [-2147483648, 4294967295]." }
        ]
    }
}
```

## 11. Ejemplos por requisito funcional

### RF-038 — Conversión entre bases

```json
// DEC → todas las bases
{ "operation": "convert", "base": "DEC", "operand_a": "255" }
// → representations: DEC "255", HEX "FF", BIN "11111111", OCT "377"

// HEX → todas las bases
{ "operation": "convert", "base": "HEX", "operand_a": "FF" }
// → representations: DEC "255", HEX "FF", BIN "11111111", OCT "377"

// BIN → todas las bases
{ "operation": "convert", "base": "BIN", "operand_a": "11111111" }
// → representations: DEC "255", HEX "FF", BIN "11111111", OCT "377"
```

### RF-039 — Representación simultánea en 4 bases

Cualquier operación devuelve las 4 bases en `representations`. Ejemplo con `add` en HEX:

```json
{ "operation": "add", "base": "HEX", "operand_a": "FF", "operand_b": "01" }
// → representations: DEC "256", HEX "100", BIN "100000000", OCT "400"
// → bits: "00000000000000000000000100000000"
```

### RF-040 — Operaciones aritméticas con enteros

```json
// Suma
{ "operation": "add", "base": "HEX", "operand_a": "FF", "operand_b": "01" }

// Resta
{ "operation": "subtract", "base": "DEC", "operand_a": "10", "operand_b": "3" }

// Multiplicación
{ "operation": "multiply", "base": "DEC", "operand_a": "1000", "operand_b": "2000" }

// División (truncada hacia cero)
{ "operation": "divide", "base": "DEC", "operand_a": "7", "operand_b": "2" }
// → signed_value = 3
```

### RF-041 — Operadores bit a bit

```json
// AND
{ "operation": "and", "base": "BIN", "operand_a": "1100", "operand_b": "1010" }
// → BIN "1000"

// OR
{ "operation": "or", "base": "BIN", "operand_a": "1100", "operand_b": "1010" }
// → BIN "1110"

// XOR
{ "operation": "xor", "base": "BIN", "operand_a": "1100", "operand_b": "1010" }
// → BIN "110"

// NOT
{ "operation": "not", "base": "BIN", "operand_a": "0101" }
// → BIN "11111111111111111111111111111010" (signed -6)
```

### RF-042 — Desplazamientos

```json
// Shift izquierda
{ "operation": "shift_left", "base": "DEC", "operand_a": "1", "shift_amount": 4 }
// → signed_value = 16

// Shift derecha (aritmético)
{ "operation": "shift_right", "base": "DEC", "operand_a": "16", "shift_amount": 2 }
// → signed_value = 4

// Shift derecha sobre negativo (preserva signo)
{ "operation": "shift_right", "base": "DEC", "operand_a": "-16", "shift_amount": 2 }
// → signed_value = -4
```

### RF-043 — Representación de negativos

```json
{ "operation": "convert", "base": "DEC", "operand_a": "-1" }
// → signed_value: -1
// → unsigned_value: 4294967295
// → representations.HEX: "FFFFFFFF"
// → representations.BIN: "11111111111111111111111111111111"
// → bits: "11111111111111111111111111111111"
```

Idempotencia verificada:
```json
{ "operation": "convert", "base": "HEX", "operand_a": "FFFFFFFF" }
// → signed_value: -1
// → representations.DEC: "-1"
```

### RF-044 — Validación de caracteres por base

```json
// G en HEX → 40004
{ "operation": "convert", "base": "HEX", "operand_a": "FG" }
// → error 40004

// 2 en BIN → 40004
{ "operation": "convert", "base": "BIN", "operand_a": "102" }
// → error 40004

// 8 en OCT → 40004
{ "operation": "convert", "base": "OCT", "operand_a": "8" }
// → error 40004
```

## 12. Consideraciones de UX habilitadas por este contrato

El contrato está diseñado para que el frontend pueda construir una UI de calculadora programador de calidad profesional. Algunas capacidades que habilita:

- **Panel de 4 bases simultáneas:** con `representations.DEC/HEX/BIN/OCT` en cada respuesta, el frontend puede renderizar las 4 bases al mismo tiempo, permitiendo al usuario cambiar entre ellas sin nuevas llamadas.
- **Visualización de bits:** `bits` (32 caracteres) permite agrupar en 4 bytes, resaltar nibbles, o mostrar overlay de operaciones bit a bit.
- **Indicador de overflow:** el frontend puede comparar `signed_value` con el resultado esperado matemáticamente para advertir al usuario de wrap-around.
- **Doble interpretación visible:** `signed_value` y `unsigned_value` permiten mostrar ambos valores, útil para debugging de operaciones bit a bit.
- **Historial legible:** `expression` está formateada para mostrarse directamente en el historial de la calculadora.
- **Cambio de base sin re-llamada:** si el usuario cambia la base activa (ej. de HEX a BIN) y quiere ver el mismo valor en la nueva base, puede leer directamente de `representations`.

## 13. Referencias

- `docs/requisitos/requisitos-funcionales.md` (RF-038 a RF-044)
- `docs/requisitos/requisitos-no-funcionales.md` (RNF-01, RNF-03)
- `docs/requisitos/especificacion-matematica.md` (§7)
- `docs/arquitectura/estructura-del-proyecto.md`
- `docs/arquitectura/arquitectura-del-backend.md`
- `docs/api/vision-general-api.md`
- `docs/api/porcentaje.md` (patrón de unión discriminada)

## 14. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición del contrato de `POST /api/programmer`: unión discriminada con 11 operaciones, aritmética de 32 bits con wrap-around, representación de negativos en complemento a dos, validación por base, respuesta enriquecida con las 4 representaciones y patrón de bits. |