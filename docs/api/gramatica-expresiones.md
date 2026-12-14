# Gramática de Expresiones — ProCalc

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Gramática de Expresiones |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define el **lenguaje de expresiones ProCalc V1**: el contrato formal, léxico y sintáctico que consumen todos los endpoints que reciben expresiones matemáticas como texto. Es la fuente única de verdad para el `ExpressionParser` (`app/core/expression_parser.py`) y para el `MathEvaluator` (`app/core/math_evaluator.py`).

Al centralizar la gramática en un documento dedicado se elimina la duplicación entre los contratos de `/api/calculate`, `/api/scientific` y `/api/graph`, se evita su divergencia a medida que evolucione el parser y se garantiza que las reglas de seguridad AST (RNF-01) tengan un único lugar donde están especificadas.

## 3. Alcance

| Endpoint | Modo de evaluación | Variables | Funciones habilitadas |
|---|---|---|---|
| `POST /api/calculate` | `standard` | `ANS` | Whitelist `STANDARD` (§8.2) |
| `POST /api/scientific` | `scientific` | — | Whitelist `SCIENTIFIC` (§8.2) |
| `POST /api/graph` | `graph` | `x` | Whitelist `GRAPH` (§8.2) |

**Fuera de alcance:** `/api/percentage` y `/api/statistics` no reciben expresiones en texto; reciben parámetros estructurados JSON y se documentan en sus propios archivos. `/api/programmer` recibe tokens numéricos en bases DEC/HEX/BIN/OCT y tampoco utiliza esta gramática.

## 4. Principios de Diseño

1.  **Superficie mínima:** Solo se aceptan los operadores, constantes y funciones estrictamente necesarios para la V1. Todo lo demás es rechazado en el parseo.
2.  **Seguridad primero:** El parser valida la expresión contra una lista blanca de nodos AST y una lista blanca de funciones **antes** de que el evaluador toque ningún dato. Ver §9.
3.  **Notación matemática estándar:** Precedencia y asociatividad siguen la convención matemática universal (no la de Python ni la de C), con una única excepción documentada: `%` es módulo, no porcentaje.
4.  **Sin azúcar sintáctica:** No se admite multiplicación implícita (`2π`, `2sin(x)`), ni `**` como alias de `^`, ni notación factorial postfija (`5!`), ni símbolos Unicode matemáticos (`×`, `÷`, `√`). El usuario debe escribir la forma canónica ASCII.
5.  **Determinismo:** El resultado de evaluar una expresión válida depende únicamente de la expresión, del `angle_mode` (en científico) y del contexto `ANS` (en estándar). No hay estado oculto.

## 5. Estructura Léxica

### 5.1. Espacios en blanco

- Se ignoran entre tokens: espacio (U+0020), tabulación (U+0009), salto de línea (U+000A) y retorno de carro (U+000D).
- No se ignoran dentro de tokens (ej. `1 000` no es un número, son dos tokens `1` y `000`).

### 5.2. Números (literales)

| Forma | Patrón | Ejemplo |
|---|---|---|
| Entero | `[0-9]+` | `0`, `42`, `1500000` |
| Decimal | `[0-9]+\.[0-9]+` | `3.14`, `0.5` |
| Notación científica | `[0-9]+(\.[0-9]+)?[eE][+-]?[0-9]+` | `1.5e3`, `2E-4`, `1e+10` |

**Reglas estrictas:**
- Se requiere al menos un dígito antes del punto decimal: `.5` es inválido, debe escribirse `0.5`.
- Se requiere al menos un dígito después del punto decimal: `5.` es inválido, debe escribirse `5.0` o `5`.
- En notación científica, el exponente requiere dígitos: `2e` no es un literal válido (el lexer lo separa en `2` y `e`, y el parser rechaza la yuxtaposición sin operador).
- Separador de miles (`,` o `_` o espacio) no está soportado.

### 5.3. Identificadores

- Patrón ASCII: `[a-zA-Z_][a-zA-Z0-9_]*`
- **Sensibles a mayúsculas/minúsculas.**
- Se clasifican en tres categorías por su nombre:
  - **Constantes:** `pi`, `e`, `π` (U+03C0, se tokeniza como identificador de un solo carácter).
  - **Variables:** `ANS` (mayúsculas, solo en modo estándar), `x` (minúsculas, solo en modo gráfico).
  - **Funciones:** ver §8. Todas en minúsculas.

Cualquier identificador que no pertenezca a una de estas categorías produce `40002 MALFORMED_EXPRESSION`.

### 5.4. Operadores y delimitadores

| Token | Símbolo | Notas |
|---|---|---|
| Suma | `+` | Binario y unario |
| Resta | `-` | Binario y unario |
| Multiplicación | `*` | Explícita (no implícita) |
| División | `/` | División real (no entera) |
| Módulo | `%` | Resto de división, no porcentaje (§4 principio 3) |
| Potencia | `^` | Asociatividad derecha |
| Paréntesis izquierdo | `(` | Agrupación y llamadas a función |
| Paréntesis derecho | `)` | |
| Coma | `,` | Separador de argumentos en llamadas a función |

### 5.5. Caracteres prohibidos

Todo carácter fuera del conjunto anterior produce `40002 MALFORMED_EXPRESSION`:

- `;`, `:`, `?`, `=`, `!`, `&`, `|`, `<`, `>`, `~`, `@`, `$`, `#`, `` ` ``, `"`, `'`, `[`, `]`, `{`, `}`, `\`.
- Símbolos Unicode matemáticos: `×`, `÷`, `−`, `√`, `∞`, `∑`, `∏`, `∫`, `≤`, `≥`, `≠`.
- Operadores Python-like: `**`, `//`, `and`, `or`, `not`, `in`, `is`, `if`, `else`.

## 6. Gramática Formal (EBNF)

### 6.1. Reglas de producción

```ebnf
expression     = term, { ( "+" | "-" ), term } ;
term           = unary, { ( "*" | "/" | "%" ), unary } ;
unary          = ( "+" | "-" ), unary
               | power ;
power          = primary, [ "^", unary ] ;
primary        = number
               | constant
               | variable
               | function_call
               | "(", expression, ")" ;
function_call  = identifier, "(", [ argument_list ], ")" ;
argument_list  = expression, { ",", expression } ;
```

**Convenciones EBNF:**
- `,` : concatenación (secuencia).
- `|` : alternativa.
- `[ x ]` : opcional (cero o una vez).
- `{ x }` : repetición (cero o más veces).

### 6.2. Precedencia y Asociatividad

De mayor a menor prioridad (lo más interno se evalúa primero):

| Nivel | Operadores | Asociatividad | Ejemplo | Resultado |
|---|---|---|---|---|
| 1 (más alto) | `( )`, llamadas a función | — | `(2 + 3) * 4` | `20` |
| 2 | `^` (potencia) | **Derecha** | `2 ^ 3 ^ 2` | `512` (= `2 ^ (3 ^ 2)`) |
| 3 | `+`, `-` unarios | **Derecha** | `-2 ^ 2` | `-4` (= `-(2 ^ 2)`) |
| 4 | `*`, `/`, `%` | Izquierda | `10 / 2 * 3` | `15` (= `(10 / 2) * 3`) |
| 5 (más bajo) | `+`, `-` binarios | Izquierda | `10 - 3 - 2` | `5` (= `(10 - 3) - 2`) |

### 6.3. Semántica del menos unario

El operador unario `-` tiene **menor precedencia que `^`**, lo que garantiza que `-2 ^ 2` se evalúe como `-(2 ^ 2) = -4` (convención matemática estándar) y no como `(-2) ^ 2 = 4`.

Sin embargo, el exponente de `^` **sí** puede ser unario: `2 ^ -3 = 2 ^ (-3) = 0.125`.

Ejemplos de trazado:

| Expresión | Parseo | Resultado |
|---|---|---|
| `-2 ^ 2` | `-(2 ^ 2)` | `-4` |
| `(-2) ^ 2` | `(-2) ^ 2` | `4` |
| `2 ^ -3` | `2 ^ (-3)` | `0.125` |
| `-2 ^ -3` | `-(2 ^ (-3))` | `-0.125` |
| `-2 * 3` | `(-2) * 3` | `-6` |
| `-2 * -3` | `(-2) * (-3)` | `6` |
| `--5` | `-(-5)` | `5` |
| `+-5` | `+(-5)` | `-5` |

### 6.4. Semántica del módulo `%`

`%` sigue la semántica de Python: el resultado tiene el **signo del divisor**.

| Expresión | Resultado |
|---|---|
| `10 % 3` | `1` |
| `-7 % 3` | `2` |
| `7 % -3` | `-2` |
| `-7 % -3` | `-1` |

`x % 0` → `42201 MATH_DOMAIN_ERROR`.

## 7. Entidades Nombradas

### 7.1. Constantes

| Nombre | Valor | Disponibilidad |
|---|---|---|
| `pi` | `π ≈ 3.141592653589793` | Estándar, Científico, Gráfico |
| `π` (U+03C0) | Alias de `pi` | Estándar, Científico, Gráfico |
| `e` | `≈ 2.718281828459045` | Estándar, Científico, Gráfico |

Precisión mínima garantizada: **15 dígitos significativos** (compatible con IEEE-754 doble precisión y con `Decimal` a 28 dígitos configurado en `especificacion-matematica.md` §3.1).

### 7.2. Variables

| Nombre | Disponibilidad | Semántica |
|---|---|---|
| `ANS` | Solo modo `standard` (`/api/calculate`) | Último resultado de la sesión, enviado por el cliente en la solicitud. Si está ausente, su uso produce `42201 MATH_DOMAIN_ERROR`. |
| `x` | Solo modo `graph` (`/api/graph`) | Variable independiente. El motor de gráficos la itera en `[x_min, x_max]` con paso `step`. |

`ANS` y `x` son **reservadas** y no pueden usarse como nombres de función ni como etiquetas.

## 8. Catálogo de Funciones

### 8.1. Firmas, aridad y semántica

| Función | Aridad | Firma | Semántica | Notas |
|---|---|---|---|---|
| `sqrt` | 1 | `sqrt(x)` | Raíz cuadrada | `x < 0` → complejo en `scientific`, error en `standard`/`graph` |
| `root` | 2 | `root(x, n)` | Raíz n-ésima de `x` | `n = 0` → error; `n` par y `x < 0` → complejo en `scientific`, error en otros |
| `abs` | 1 | `abs(x)` | Valor absoluto | — |
| `sin` | 1 | `sin(θ)` | Seno | `θ` en unidad de `angle_mode` |
| `cos` | 1 | `cos(θ)` | Coseno | `θ` en unidad de `angle_mode` |
| `tan` | 1 | `tan(θ)` | Tangente | Asíntotas → `42201 MATH_DOMAIN_ERROR` |
| `asin` | 1 | `asin(x)` | Arco seno | `|x| > 1` → error de dominio |
| `acos` | 1 | `acos(x)` | Arco coseno | `|x| > 1` → error de dominio |
| `atan` | 1 | `atan(x)` | Arco tangente | — |
| `sinh` | 1 | `sinh(x)` | Seno hiperbólico | — |
| `cosh` | 1 | `cosh(x)` | Coseno hiperbólico | — |
| `tanh` | 1 | `tanh(x)` | Tangente hiperbólica | — |
| `asinh` | 1 | `asinh(x)` | Arco seno hiperbólico | — |
| `acosh` | 1 | `acosh(x)` | Arco coseno hiperbólico | `x < 1` → error de dominio |
| `atanh` | 1 | `atanh(x)` | Arco tangente hiperbólica | `|x| ≥ 1` → error de dominio |
| `log` | 1 o 2 | `log(x)` o `log(x, base)` | Logaritmo base 10 o base arbitraria | `x ≤ 0` → error; `base ≤ 0` o `base = 1` → error |
| `ln` | 1 | `ln(x)` | Logaritmo natural | `x ≤ 0` → error |
| `exp` | 1 | `exp(x)` | `e ^ x` | Desbordamiento → `42203 UNREPRESENTABLE_RESULT` |
| `factorial` | 1 | `factorial(n)` | `n!` | `n` entero `≥ 0`; límite `n ≤ 1000` (RNF-03) |
| `perm` | 2 | `perm(n, k)` | `n! / (n − k)!` | `n ≥ k ≥ 0`, enteros |
| `comb` | 2 | `comb(n, k)` | `n! / (k! · (n − k)!)` | `n ≥ k ≥ 0`, enteros |
| `round` | 1 o 2 | `round(x)` o `round(x, n)` | Redondeo con `ROUND_HALF_UP` | Ver §8.3 |
| `floor` | 1 | `floor(x)` | Redondeo hacia abajo | — |
| `ceil` | 1 | `ceil(x)` | Redondeo hacia arriba | — |
| `trunc` | 1 | `trunc(x)` | Truncamiento hacia cero | — |

### 8.2. Whitelist por modo

| Función | `STANDARD` (`/api/calculate`) | `SCIENTIFIC` (`/api/scientific`) | `GRAPH` (`/api/graph`) |
|---|:---:|:---:|:---:|
| `sqrt`, `root`, `abs` | ✓ | ✓ | ✓ |
| `sin`, `cos`, `tan` | — | ✓ | ✓ |
| `asin`, `acos`, `atan` | — | ✓ | — |
| `sinh`, `cosh`, `tanh` | — | ✓ | — |
| `asinh`, `acosh`, `atanh` | — | ✓ | — |
| `log`, `ln`, `exp` | — | ✓ | ✓ |
| `factorial`, `perm`, `comb` | — | ✓ | — |
| `round`, `floor`, `ceil`, `trunc` | — | ✓ | — |

**Regla de rechazo:** invocar una función no habilitada en el modo activo produce `40003 UNSUPPORTED_OPERATION` (no es un error de sintaxis: la función existe en el lenguaje, pero no está permitida en ese contexto).

### 8.3. `round` y la política de redondeo

Para mantener consistencia con `especificacion-matematica.md` §3.1 (redondeo financiero y de presentación), `round(x)` y `round(x, n)` utilizan **`ROUND_HALF_UP`**, no el redondeo bancario de Python:

| Expresión | Resultado | Nota |
|---|---|---|
| `round(2.5)` | `3` | HALF_UP, no `2` (Python usaría `2`) |
| `round(-2.5)` | `-3` | HALF_UP en magnitud |
| `round(3.14159, 2)` | `3.14` | — |
| `round(3.145, 2)` | `3.15` | — |

`floor`, `ceil` y `trunc` se comportan según la definición matemática estándar y coinciden con `math.floor`, `math.ceil` y `math.trunc`.

### 8.4. Comportamiento de números complejos

En modo `scientific` (`/api/scientific`), ciertas operaciones que en el dominio real son inválidas retornan un resultado complejo en lugar de lanzar error:

| Expresión | `standard` | `scientific` |
|---|---|---|
| `sqrt(-4)` | `42201 MATH_DOMAIN_ERROR` | `{"real": 0, "imag": 2}` |
| `root(-1, 2)` | `42201 MATH_DOMAIN_ERROR` | `{"real": 0, "imag": 1}` |
| `root(-8, 3)` | `-2` (raíz impar, real) | `-2` (raíz impar, real) |
| `ln(-1)` | — | `42201 MATH_DOMAIN_ERROR` |
| `asin(2)` | — | `42201 MATH_DOMAIN_ERROR` |

**Nota de consistencia:** las funciones trigonométricas (directas e inversas) y los logaritmos **no** aceptan argumentos en el dominio complejo en la V1, incluso en modo científico. Solo `sqrt` y `root` promueven a complejo cuando el resultado no tiene representación real. Esta es una decisión explícita de la V1 y se revisará en la fase de expansión con SymPy.

### 8.5. `log(x)` vs `log(x, base)`

- `log(x)` (una arg) → **base 10**.
- `log(x, base)` (dos args) → base arbitraria.
- `ln(x)` → base `e`.
- `log(x, e)` es equivalente a `ln(x)`.
- `log(x, 10)` es equivalente a `log(x)`.
- Si `base` no es constante en el AST (ej. `log(100, x)` en modo gráfico), se evalúa en tiempo de evaluación; el resultado sigue requiriendo `base > 0` y `base ≠ 1` en el punto de evaluación.

### 8.6. `angle_mode` y evaluación trigonométrica

El modo `scientific` recibe un parámetro `angle_mode: "DEG" | "RAD"` en la solicitud (documentado en `cientifica.md`). Este parámetro **no altera la gramática**: la expresión `sin(30)` es léxicamente idéntica en ambos modos; lo que cambia es la semántica de evaluación:

| `angle_mode` | Expresión | Resultado |
|---|---|---|
| `"DEG"` | `sin(30)` | `0.5` |
| `"RAD"` | `sin(30)` | `-0.988...` |

Lo mismo aplica a la salida de las funciones inversas: `asin(1)` en `"DEG"` devuelve `90`, en `"RAD"` devuelve `π/2`.

## 9. Nodos AST Permitidos y Seguridad

El parser convierte la cadena de expresión en un AST de Python mediante `ast.parse(expression, mode="eval")`, y luego lo recorre aplicando las siguientes reglas. Es responsabilidad del `ExpressionParser` **rechazar cualquier nodo que no esté en la lista blanca** antes de pasar el AST al `MathEvaluator`.

### 9.1. Lista blanca de nodos AST

| Nodo Python | Uso | Validación adicional |
|---|---|---|
| `ast.Expression` | Raíz del árbol | Debe ser el único nodo raíz. |
| `ast.BinOp` | `+`, `-`, `*`, `/`, `%`, `^` | `op` debe ser uno de: `Add`, `Sub`, `Mult`, `Div`, `Mod`, `Pow`. Cualquier otro (`FloorDiv`, `LShift`, `BitAnd`, etc.) → `42205 SECURITY_VIOLATION`. |
| `ast.UnaryOp` | `+x`, `-x` | `op` debe ser `UAdd` o `USub`. `Not`, `Invert` → `42205 SECURITY_VIOLATION`. |
| `ast.Constant` | Literales numéricos | `isinstance(value, (int, float))` y **no** `bool`. `bool`, `str`, `None`, `bytes`, `Ellipsis` → `42205 SECURITY_VIOLATION`. |
| `ast.Name` | Constantes, `ANS`, `x` | `id` debe pertenecer a los conjuntos permitidos en el modo activo. Nombres fuera de lista → `40002 MALFORMED_EXPRESSION`. |
| `ast.Call` | Llamadas a función | `func` debe ser `ast.Name` con `id` en la whitelist del modo activo; número de argumentos debe coincidir con la aridad declarada; no se permiten `*args` ni `**kwargs`. |
| `ast.Load` | Contexto de lectura | Contexto único permitido para `Name` y `Call`. |

### 9.2. Lista negra (nodos prohibidos)

Cualquier nodo AST fuera de la lista blanca se rechaza con `42205 SECURITY_VIOLATION`. Los casos más relevantes y su intención:

| Categoría | Nodos | Vector de ataque bloqueado |
|---|---|---|
| Acceso a atributos | `ast.Attribute` | `().__class__.__bases__`, sandbox escape. |
| Subíndices | `ast.Subscript` | Acceso a elementos de estructuras internas. |
| Importaciones | `ast.Import`, `ast.ImportFrom` | Cargar módulos arbitrarios. |
| Definiciones | `ast.Lambda`, `ast.FunctionDef`, `ast.ClassDef` | Crear código en tiempo de evaluación. |
| Comprensiones | `ast.ListComp`, `ast.SetComp`, `ast.DictComp`, `ast.GeneratorExp` | Bucles implícitos y consumo de recursos. |
| Comparaciones y booleanos | `ast.Compare`, `ast.BoolOp`, `ast.IfExp` | Lógica condicional no admitida. |
| Asignaciones | `ast.Assign`, `ast.AugAssign`, `ast.NamedExpr` | Cambio de estado en el AST. |
| Estructuras de datos | `ast.List`, `ast.Tuple`, `ast.Dict`, `ast.Set` | Objetos mutables en el dominio. |
| F-strings y formateo | `ast.JoinedStr`, `ast.FormattedValue` | Evaluación de código embebido. |
| Indexado/slices | `ast.Slice` | Acceso arbitrario. |
| `walrus` y otros operadores | `ast.NamedExpr`, `ast.Starred` | Expresiones no matemáticas. |

### 9.3. Reglas de validación en el parser

El `ExpressionParser` ejecuta las siguientes validaciones en este orden, abortando en la primera que falle:

1.  **Longitud:** `len(expression) <= 500` (RNF-03). Si excede → `41301 EXPRESSION_TOO_LONG`.
2.  **No vacía:** `expression.strip() != ""`. Si está vacía → `40002 MALFORMED_EXPRESSION`.
3.  **Caracteres:** todos los caracteres pertenecen al conjunto léxico (§5). Si hay un carácter prohibido → `40002 MALFORMED_EXPRESSION`.
4.  **Parseo:** `ast.parse(expression, mode="eval")`. Si falla → `40002 MALFORMED_EXPRESSION`.
5.  **Profundidad:** profundidad máxima del AST ≤ 50 (RNF-03). Si excede → `42202 LIMIT_EXCEEDED`.
6.  **Recorrido de nodos:** para cada nodo del AST:
    - Si el nodo no está en la lista blanca (§9.1) → `42205 SECURITY_VIOLATION`.
    - Si es `ast.BinOp` con `op` no permitido → `42205 SECURITY_VIOLATION`.
    - Si es `ast.UnaryOp` con `op` no permitido → `42205 SECURITY_VIOLATION`.
    - Si es `ast.Constant` con valor no numérico o `bool` → `42205 SECURITY_VIOLATION`.
    - Si es `ast.Name` con `id` fuera de las entidades permitidas en el modo → `40002 MALFORMED_EXPRESSION`.
    - Si es `ast.Call`:
      - `func` no es `ast.Name` → `42205 SECURITY_VIOLATION`.
      - `func.id` no está en la whitelist del modo → `40003 UNSUPPORTED_OPERATION`.
      - Número de argumentos no coincide con la aridad → `40002 MALFORMED_EXPRESSION`.
      - Presencia de `*args` o `**kwargs` → `42205 SECURITY_VIOLATION`.
7.  **Evaluación:** el `MathEvaluator` recorre el AST ya validado y aplica las operaciones. Cualquier error de dominio en esta etapa → `42201 MATH_DOMAIN_ERROR` (o `42204 UNDEFINED_OPERATION` si corresponde).

### 9.4. Regla de profundidad de AST

La profundidad se cuenta como el **número máximo de aristas desde la raíz `ast.Expression` hasta el nodo hoja más lejano**. Ejemplos:

| Expresión | Profundidad |
|---|---|
| `42` | 2 (`Expression` → `Constant`) |
| `2 + 3` | 3 (`Expression` → `BinOp` → `Constant`) |
| `2 + 3 * 4` | 5 (`Expression` → `BinOp(+)` → `BinOp(*)` → `Constant`) |
| `((((1))))` | 2 (los paréntesis no generan nodos en el AST) |

El límite de 50 permite expresiones razonablemente complejas sin abrir la puerta a ataques de denegación de servicio por árboles profundos.

## 10. Límites Operativos

| Límite | Valor | Referencia |
|---|---|---|
| Longitud máxima de la expresión | 500 caracteres | RNF-03 |
| Profundidad máxima del AST | 50 nodos | RNF-03 |
| Argumentos máximos por llamada a función | Definido por la aridad de cada función (máx. 2 en V1) | §8.1 |
| Factorial máximo | `n ≤ 1000` | RNF-03, espec. §6.3 |
| Exponente en `^` | Sin límite explícito, pero resultados `Inf`/`NaN` → `42203 UNREPRESENTABLE_RESULT` | RNF-03 |
| Longitud de identificador | Sin límite explícito; los identificadores fuera de lista se rechazan en validación | §9.3 |
| Número de funciones distintas en una expresión | Sin límite explícito (acotado por la longitud y profundidad) | — |

## 11. Mapeo de Errores

| Situación | HTTP | Código de negocio | Excepción Python |
|---|---|---|---|
| Expresión vacía | 400 | `40002` | `MalformedExpressionError` |
| Carácter prohibido | 400 | `40002` | `MalformedExpressionError` |
| Sintaxis inválida (paréntesis desbalanceados, operador huérfano) | 400 | `40002` | `MalformedExpressionError` |
| Identificador desconocido (`foo`) | 400 | `40002` | `MalformedExpressionError` |
| Número de argumentos incorrecto | 400 | `40002` | `MalformedExpressionError` |
| Función válida pero no habilitada en el modo (ej. `sin` en `standard`) | 400 | `40003` | `UnsupportedOperationError` |
| Expresión supera longitud máxima | 413 | `41301` | `LimitExceededError` |
| AST supera profundidad máxima | 422 | `42202` | `LimitExceededError` |
| Nodo AST prohibido (`Attribute`, `Subscript`, etc.) | 422 | `42205` | `SecurityViolationError` |
| Operador binario/unario prohibido (`//`, `&`, `not`) | 422 | `42205` | `SecurityViolationError` |
| Literal no numérico o `bool` | 422 | `42205` | `SecurityViolationError` |
| Uso de `*args` o `**kwargs` en llamada | 422 | `42205` | `SecurityViolationError` |
| División por cero, raíz inválida, log no positivo, etc. | 422 | `42201` | `MathDomainError` |
| `ANS` usado cuando no hay valor previo | 422 | `42201` | `MathDomainError` |
| Resultado `Inf`/`NaN`/desbordamiento | 422 | `42203` | `UnrepresentableResultError` |
| Operación indeterminada (ej. `0^0` en modo estricto) | 422 | `42204` | `MathDomainError` |

## 12. Ejemplos

### 12.1. Expresiones válidas

| Expresión | Modo | Resultado | Comentario |
|---|---|---|---|
| `2 + 3 * 4` | `standard` | `14` | Precedencia estándar |
| `(2 + 3) * 4` | `standard` | `20` | Paréntesis |
| `2 ^ 3 ^ 2` | `standard` | `512` | Asociatividad derecha de `^` |
| `-2 ^ 2` | `standard` | `-4` | Menos unario más laxo que `^` |
| `(-2) ^ 2` | `standard` | `4` | Paréntesis fuerza base negativa |
| `2 ^ -3` | `standard` | `0.125` | Exponente negativo |
| `10 % 3` | `standard` | `1` | Módulo |
| `-7 % 3` | `standard` | `2` | Signo del divisor |
| `2 * pi` | `standard` | `6.283...` | Constante `pi` |
| `e ^ 1` | `standard` | `2.718...` | Constante `e` |
| `sqrt(16)` | `standard` | `4` | Raíz cuadrada |
| `root(27, 3)` | `standard` | `3` | Raíz cúbica |
| `ANS + 1` | `standard` (con `ANS=41`) | `42` | Uso de `ANS` |
| `1.5e3 + 2E-2` | `standard` | `1500.02` | Notación científica |
| `sin(30)` | `scientific` (`DEG`) | `0.5` | Trigonometría en grados |
| `sin(pi / 6)` | `scientific` (`RAD`) | `0.5` | Trigonometría en radianes |
| `log(100)` | `scientific` | `2` | Logaritmo base 10 |
| `log(8, 2)` | `scientific` | `3` | Logaritmo base arbitraria |
| `ln(e)` | `scientific` | `1` | Logaritmo natural |
| `factorial(5)` | `scientific` | `120` | Factorial |
| `comb(5, 2)` | `scientific` | `10` | Combinaciones |
| `perm(5, 2)` | `scientific` | `20` | Permutaciones |
| `round(2.5)` | `scientific` | `3` | HALF_UP explícito |
| `x ^ 2 - 4` | `graph` | (evaluado por paso) | Variable `x` |
| `sin(x)` | `graph` | (evaluado por paso) | Trigonometría en gráficos |
| `sqrt(-4)` | `scientific` | `{"real": 0, "imag": 2}` | Promoción a complejo |

### 12.2. Expresiones inválidas

| Expresión | Modo | HTTP | Código | Motivo |
|---|---|---|---|---|
| `` (vacía) | cualquiera | 400 | `40002` | Expresión vacía |
| `2 +` | `standard` | 400 | `40002` | Operador huérfano |
| `(2 + 3` | `standard` | 400 | `40002` | Paréntesis desbalanceados |
| `2 + * 3` | `standard` | 400 | `40002` | Operadores consecutivos inválidos |
| `2pi` | `standard` | 400 | `40002` | Multiplicación implícita no permitida |
| `2**3` | `standard` | 400 | `40002` | `**` no es operador válido; usar `^` |
| `5!` | `scientific` | 400 | `40002` | Postfijo `!` no soportado; usar `factorial(5)` |
| `√16` | cualquiera | 400 | `40002` | Símbolo Unicode `√` prohibido; usar `sqrt(16)` |
| `sin(30)` | `standard` | 400 | `40003` | Función válida pero no habilitada en `standard` |
| `x + 1` | `standard` | 400 | `40002` | `x` no es variable en modo estándar |
| `ANS + 1` | `graph` | 400 | `40002` | `ANS` no es válido en modo gráfico |
| `foo(1)` | cualquiera | 400 | `40002` | Función desconocida |
| `sqrt(1, 2)` | cualquiera | 400 | `40002` | Aridad incorrecta (`sqrt` acepta 1 arg) |
| `log(100, 2, 3)` | `scientific` | 400 | `40002` | Aridad incorrecta (`log` acepta 1 o 2 args) |
| `().__class__` | cualquiera | 422 | `42205` | Nodo `Attribute` prohibido |
| `[1, 2][0]` | cualquiera | 422 | `42205` | Nodos `List` y `Subscript` prohibidos |
| `__import__('os')` | cualquiera | 422 | `42205` | Nodo `Call` a función no whitelisted y `Attribute` |
| `True + 1` | cualquiera | 422 | `42205` | Literal booleano prohibido |
| `1 / 0` | `standard` | 422 | `42201` | División por cero |
| `sqrt(-4)` | `standard` | 422 | `42201` | Raíz par de negativo (no hay promoción a complejo en `standard`) |
| `ln(-1)` | `scientific` | 422 | `42201` | Logaritmo de no positivo |
| `asin(2)` | `scientific` | 422 | `42201` | Dominio inválido de arco seno |
| `factorial(-1)` | `scientific` | 422 | `42201` | Factorial de negativo |
| `factorial(1001)` | `scientific` | 422 | `42202` | Límite de factorial excedido |
| `9 ^ 9 ^ 9` | `standard` | 422 | `42203` | Resultado no representable (`Inf`/desbordamiento) |
| `1 + 2 + 3 + ...` (>500 chars) | cualquiera | 413 | `41301` | Longitud excedida |

## 13. Diferencias con Python

Para evitar sorpresas a quienes vengan de Python, se documentan explícitamente las divergencias:

| Aspecto | Python | ProCalc V1 |
|---|---|---|
| Operador de potencia | `**` | `^` (solo `^`; `**` se rechaza) |
| División entera | `//` | No existe; `/` es división real |
| Operadores booleanos | `and`, `or`, `not` | No existen (no hay nodos `BoolOp` ni `Not`) |
| Condicional | `a if c else b` | No existe (`IfExp` prohibido) |
| Asignación | `=`, `:=` | No existe |
| Cadenas | `"texto"` | No existen (`Constant` solo numérico) |
| Comentarios | `#` | No existen |
| Multiplicación implícita | No aplica | Explícitamente prohibida |
| Factorial | `math.factorial(n)` | `factorial(n)` (misma forma, namespace propio) |
| `round` | Redondeo bancario | `ROUND_HALF_UP` (especificación §8.3) |
| Módulo `%` | `-7 % 3 = 2` | Igual: signo del divisor |
| `2 ^ -3` | No aplica (`^` es XOR) | `0.125` |

## 14. Extensiones Futuras (Fuera de V1)

Documentadas para evitar que se asuman como parte del contrato actual:

- Multiplicación implícita (`2π`, `2sin(x)`).
- Operador `**` como alias de `^`.
- Factorial postfijo (`5!`).
- Símbolos Unicode matemáticos (`×`, `÷`, `−`, `√`).
- Funciones adicionales: `sec`, `csc`, `cot`, `sech`, `csch`, `coth`, `gamma`, `lgamma`, `erf`, `min`, `max`, `sum`, `mean`.
- Variables adicionales (`y`, `t`, `n`).
- Índices y subíndices (`a_1`, `x_0`).
- Expresiones con `if` y comparaciones.
- Simplificación simbólica (requiere SymPy, ver README §2.2).
- Notación factorial generalizada y gamma.
- Modo de precisión configurable (Decimal vs float) seleccionable por el cliente.

## 15. Referencias

- `docs/requisitos/requisitos-funcionales.md`
- `docs/requisitos/requisitos-no-funcionales.md`
- `docs/requisitos/especificacion-matematica.md`
- `docs/api/vision-general-api.md`
- `docs/arquitectura/estructura-del-proyecto.md`
- `docs/arquitectura/arquitectura-del-backend.md`

## 16. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición de la estructura léxica, gramática EBNF, precedencia y asociatividad, catálogo de funciones y whitelist por modo, lista blanca de nodos AST, reglas de seguridad, límites operativos, mapeo de errores y ejemplos. |