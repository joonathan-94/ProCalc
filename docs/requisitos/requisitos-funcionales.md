# Requisitos Funcionales — ProCalc

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Requisitos Funcionales |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-09 |
| **Última actualización** | 2026-12-09 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define los requisitos funcionales de la primera versión (V1) de **ProCalc**, una calculadora web híbrida con arquitectura cliente-servidor. Su objetivo es convertir el alcance descrito en el `README.md` en una lista **verificable, trazable y medible** de funcionalidades, que sirva de base para:

- La implementación del backend y de los motores matemáticos.
- La definición de los contratos de API.
- La construcción de los casos de prueba.
- La validación del proyecto en la fase de QA.

## 3. Alcance

Este documento cubre exclusivamente los requisitos funcionales de la **V1**. Las funcionalidades contempladas como futuras expansiones (SymPy, álgebra simbólica, derivadas, integrales, matrices, etc.) quedan explícitamente **fuera de alcance** y se listan en la sección 9.

## 4. Convenciones

### 4.1. Identificadores

- **RF-XXX**: Requisito Funcional. Numeración secuencial de tres dígitos, correlativa a lo largo de todos los módulos.
- **CA-XXX.Y**: Criterio de Aceptación asociado al requisito `RF-XXX`, numerado desde `1`.
- **RFN-XX**: Requisito No Funcional (documentado en `requisitos-no-funcionales.md`).

### 4.2. Prioridad

Todos los requisitos funcionales de este documento pertenecen a la **V1** y comparten la **misma prioridad**. No se aplica una escala de prioridad por módulo ni por requisito individual. Cualquier cambio de prioridad deberá reflejarse como una nueva versión del presente documento.

### 4.3. Criterios de aceptación

Cada requisito incluye criterios de aceptación verificables. Un requisito se considera cumplido únicamente cuando **todos** sus criterios de aceptación son validados por pruebas automatizadas o verificación manual documentada.

### 4.4. Referencias matemáticas

Cuando un requisito involucra fórmulas, reglas de dominio o restricciones numéricas, se referencia explícitamente el documento `especificacion-matematica.md`. Para los casos críticos (porcentajes, estadística, dominios científicos), las fórmulas se incluyen inline en este documento para mantener autosuficiencia.

## 5. Referencias

| Documento | Ubicación |
|---|---|
| Visión general del proyecto | `README.md` |
| Requisitos no funcionales | `docs/requisitos/requisitos-no-funcionales.md` |
| Especificación matemática | `docs/requisitos/especificacion-matematica.md` |
| Visión general de API | `docs/api/vision-general-api.md` |
| Estrategia de pruebas | `docs/desarrollo/estrategia-de-pruebas.md` |

## 6. Visión general de módulos

```mermaid
graph TD
    A[ProCalc V1] --> B[01. Calculadora Estándar]
    A --> C[02. Calculadora Porcentual]
    A --> D[03. Calculadora Científica]
    A --> E[04. Calculadora Programador]
    A --> F[05. Graficador Matemático]
    A --> G[06. Conversor de Divisas]
    A --> H[07. Conversor de Unidades]
    A --> I[08. Estadística Descriptiva]
```

| Módulo | Requisitos | API asociada |
|---|---|---|
| 01. Calculadora Estándar | RF-001 – RF-014 | `POST /api/calculate` |
| 02. Calculadora Porcentual | RF-015 – RF-022 | `POST /api/percentage` |
| 03. Calculadora Científica | RF-023 – RF-037 | `POST /api/scientific` |
| 04. Calculadora Programador | RF-038 – RF-044 | `POST /api/programmer` |
| 05. Graficador Matemático | RF-045 – RF-054 | `POST /api/graph` |
| 06. Conversor de Divisas | RF-055 – RF-060 | `POST /api/convert`, `GET /api/rates` |
| 07. Conversor de Unidades | RF-061 – RF-068 | `POST /api/convert` |
| 08. Estadística Descriptiva | RF-069 – RF-076 | `POST /api/statistics` |

---

## 7. Requisitos funcionales

### 7.1. Módulo 01 — Calculadora Estándar

Módulo orientado a operaciones aritméticas cotidianas y expresiones combinadas. Toda expresión se procesa en el backend mediante el motor seguro basado en AST (ver `RN-01` en requisitos no funcionales).

| ID | Requisito | Descripción | Criterios de aceptación | API |
|---|---|---|---|---|
| **RF-001** | Suma | Resolver la suma de dos o más operandos numéricos. | CA-001.1: `2 + 3 = 5`.<br>CA-001.2: Encadenamiento `1 + 2 + 3 = 6`.<br>CA-001.3: Operandos decimales soportados. | `POST /api/calculate` |
| **RF-002** | Resta | Resolver la resta entre operandos numéricos, incluyendo resultados negativos. | CA-002.1: `10 − 3 = 7`.<br>CA-002.2: `3 − 10 = −7`.<br>CA-002.3: Encadenamiento `10 − 3 − 2 = 5`. | `POST /api/calculate` |
| **RF-003** | Multiplicación | Resolver el producto de dos o más operandos. | CA-003.1: `6 × 7 = 42`.<br>CA-003.2: Soporta `*` como operador.<br>CA-003.3: Producto con decimales y negativos. | `POST /api/calculate` |
| **RF-004** | División | Resolver el cociente entre operandos, detectando división por cero. | CA-004.1: `10 / 2 = 5`.<br>CA-004.2: `10 / 0` devuelve error controlado.<br>CA-004.3: Resultado decimal cuando corresponda. | `POST /api/calculate` |
| **RF-005** | Operaciones combinadas | Resolver expresiones con dos o más operadores distintos respetando precedencia. | CA-005.1: `2 + 3 × 4 = 14`.<br>CA-005.2: `(2 + 3) × 4 = 20`.<br>CA-005.3: `10 / 2 + 3 = 8`. | `POST /api/calculate` |
| **RF-006** | Paréntesis y precedencia | Interpretar paréntesis anidados y respetar la precedencia matemática estándar. | CA-006.1: `((2 + 3) × (4 − 1)) = 15`.<br>CA-006.2: Precedencia `^ > ×,÷ > +,−`.<br>CA-006.3: Paréntesis desbalanceados → error controlado. | `POST /api/calculate` |
| **RF-007** | Números negativos y decimales | Aceptar operandos negativos y decimales en cualquier posición. | CA-007.1: `−5 + 3 = −2`.<br>CA-007.2: `3.14 × 2 = 6.28`.<br>CA-007.3: `−2.5 × −4 = 10`. | `POST /api/calculate` |
| **RF-008** | Potencias | Resolver potencias con base y exponente numéricos. | CA-008.1: `2 ^ 10 = 1024`.<br>CA-008.2: `2 ^ −2 = 0.25`.<br>CA-008.3: Exponente excesivo → error controlado (ver límites en especificación matemática). | `POST /api/calculate` |
| **RF-009** | Raíces | Resolver raíces cuadradas y de índice arbitrario. | CA-009.1: `√16 = 4`.<br>CA-009.2: `∛27 = 3`.<br>CA-009.3: Raíz par de número negativo → error de dominio. | `POST /api/calculate` |
| **RF-010** | Módulo y resto | Resolver la operación módulo sobre enteros y decimales. | CA-010.1: `10 % 3 = 1`.<br>CA-010.2: `−7 % 3 = 2` (según regla documentada).<br>CA-010.3: `% 0` → error controlado. | `POST /api/calculate` |
| **RF-011** | Constantes matemáticas | Reconocer `π` y `e` en expresiones estándar. | CA-011.1: `π` evaluado con al menos 10 decimales.<br>CA-011.2: `2 × π` funcional.<br>CA-011.3: `e ^ 1 = e`. | `POST /api/calculate` |
| **RF-012** | Variable `ANS` | Permitir referenciar el último resultado obtenido dentro de la sesión. | CA-012.1: `ANS + 1` usa el resultado previo.<br>CA-012.2: `ANS` sin resultado previo → error controlado.<br>CA-012.3: `ANS` se actualiza tras cada cálculo exitoso. | `POST /api/calculate` |
| **RF-013** | Notación científica | Aceptar y devolver números en notación científica. | CA-013.1: `1.5e3 = 1500`.<br>CA-013.2: `2E−4 = 0.0002`.<br>CA-013.3: Resultados muy grandes/muy pequeños se presentan en notación científica. | `POST /api/calculate` |
| **RF-014** | Control de errores matemáticos | Devolver errores descriptivos ante operaciones inválidas. | CA-014.1: División por cero, raíz inválida, expresión vacía, paréntesis desbalanceados.<br>CA-014.2: Cada error incluye código, mensaje y (opcionalmente) posición.<br>CA-014.3: La API responde con código HTTP 4xx y JSON estructurado. | `POST /api/calculate` |

---

### 7.2. Módulo 02 — Calculadora Porcentual

Módulo especializado en cálculos porcentuales. Las fórmulas a continuación deben implementarse con `Decimal` para evitar errores de redondeo en operaciones financieras (ver `RN-02`).

**Convención de variables:** `C` = cantidad base, `P` = porcentaje (0–100), `F` = valor final, `D` = descuento/recargo.

| ID | Requisito | Descripción / Fórmula | Criterios de aceptación | API |
|---|---|---|---|---|
| **RF-015** | Porcentaje de una cantidad | Calcular `P%` de `C`. **Fórmula:** `resultado = C × (P / 100)`. | CA-015.1: `40% de 50.000 = 20.000`.<br>CA-015.2: `0% de C = 0`.<br>CA-015.3: `100% de C = C`. | `POST /api/percentage` |
| **RF-016** | Descuento | Aplicar `P%` de descuento a `C`. **Fórmulas:** `D = C × (P / 100)`; `F = C − D`. | CA-016.1: `50.000 con 40% descuento = 30.000`.<br>CA-016.2: `P = 0` → `F = C`.<br>CA-016.3: `P = 100` → `F = 0`. | `POST /api/percentage` |
| **RF-017** | Incremento / recargo | Aplicar `P%` de incremento a `C`. **Fórmulas:** `D = C × (P / 100)`; `F = C + D`. | CA-017.1: `50.000 con 19% incremento = 59.500`.<br>CA-017.2: `P = 0` → `F = C`.<br>CA-017.3: `P` negativo se trata como descuento (o error, según especificación matemática). | `POST /api/percentage` |
| **RF-018** | Diferencia porcentual | Calcular la diferencia relativa entre dos cantidades `A` y `B` respecto a su promedio. **Fórmula:** `dif% = |A − B| / ((A + B)/2) × 100`. | CA-018.1: `A = 100, B = 120 → 18.18%` (según fórmula).<br>CA-018.2: `A = B → 0%`.<br>CA-018.3: Distingue explícitamente de "variación" (RF-019). | `POST /api/percentage` |
| **RF-019** | Variación entre dos cantidades | Calcular la variación porcentual de `inicial` a `final`. **Fórmula:** `var% = ((final − inicial) / inicial) × 100`. | CA-019.1: `40.000 → 50.000 = +25%`.<br>CA-019.2: `50.000 → 40.000 = −20%`.<br>CA-019.3: `inicial = 0` → error controlado. | `POST /api/percentage` |
| **RF-020** | Valor original antes de descuento / incremento | Dado `F` y `P`, recuperar `C`. **Fórmulas:** descuento `C = F / (1 − P/100)`; incremento `C = F / (1 + P/100)`. | CA-020.1: `F = 30.000, P = 40% descuento → C = 50.000`.<br>CA-020.2: `F = 59.500, P = 19% incremento → C = 50.000`.<br>CA-020.3: `P = 100%` descuento → error (indefinido). | `POST /api/percentage` |
| **RF-021** | Porcentajes sucesivos | Aplicar dos o más porcentajes sucesivos. **Fórmula:** `F = C × Π (1 + Pi/100)`. | CA-021.1: `10% + 20%` sobre `100 → 132`.<br>CA-021.2: `10% descuento + 20% descuento` sobre `100 → 72`.<br>CA-021.3: Se documenta explícitamente que **no es equivalente a la suma aritmética** de porcentajes. | `POST /api/percentage` |
| **RF-022** | Operaciones porcentuales combinadas | Resolver expresiones que combinen varios escenarios porcentuales encadenados. | CA-022.1: Descuento seguido de incremento produce resultado compuesto correcto.<br>CA-022.2: Orden de aplicación respetado.<br>CA-022.3: Resultados verificados con `Decimal`. | `POST /api/percentage` |

---

### 7.3. Módulo 03 — Calculadora Científica

Módulo con funciones matemáticas avanzadas. Los dominios y rangos de cada función se especifican en `especificacion-matematica.md`. Salvo indicación, se opera con `float`.

| ID | Requisito | Descripción | Criterios de aceptación | API |
|---|---|---|---|---|
| **RF-023** | Trigonométricas directas | Calcular `sin`, `cos`, `tan` en modo DEG o RAD. | CA-023.1: `sin(0°) = 0`; `cos(0°) = 1`.<br>CA-023.2: `sin(π/2 rad) = 1`.<br>CA-023.3: `tan(90°)` → error de dominio. | `POST /api/scientific` |
| **RF-024** | Trigonométricas inversas | Calcular `asin`, `acos`, `atan` con resultado en DEG o RAD. | CA-024.1: `asin(1)` corresponde al ángulo correcto según modo.<br>CA-024.2: Argumento fuera de `[−1, 1]` → error de dominio.<br>CA-024.3: Modo de salida consistente con `RF-026`. | `POST /api/scientific` |
| **RF-025** | Hiperbólicas e inversas | Calcular `sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh`. | CA-025.1: `sinh(0) = 0`; `cosh(0) = 1`.<br>CA-025.2: `acosh(x)` requiere `x ≥ 1`.<br>CA-025.3: `atanh(x)` requiere `|x| < 1`. | `POST /api/scientific` |
| **RF-026** | Selector DEG / RAD | Permitir alternar entre grados y radianes y aplicar la unidad correcta a todas las funciones trigonométricas. | CA-026.1: Cambio de modo reflejado en todos los cálculos trigonométricos.<br>CA-026.2: Modo por defecto documentado (RAD o DEG, a definir en especificación).<br>CA-026.3: El modo viaja explícitamente en cada solicitud a la API. | `POST /api/scientific` |
| **RF-027** | Logaritmos | Calcular `log` (base 10), `ln` (base e) y logaritmo de base arbitraria. | CA-027.1: `log(100) = 2`; `ln(e) = 1`.<br>CA-027.2: `log_b(x)` con `b > 0, b ≠ 1, x > 0`.<br>CA-027.3: Argumento no positivo o base inválida → error de dominio. | `POST /api/scientific` |
| **RF-028** | Exponenciales | Calcular `e^x` y potencias de base arbitraria. | CA-028.1: `e^0 = 1`.<br>CA-028.2: Desbordamiento controlado (`OverflowError` traducido a error de dominio).<br>CA-028.3: Resultados en notación científica cuando aplique. | `POST /api/scientific` |
| **RF-029** | Potencias y raíces de índice arbitrario | Resolver `a^b` y `ⁿ√a` para exponentes e índices reales. | CA-029.1: `ⁿ√a` para `n` positivo entero y `a ≥ 0`.<br>CA-029.2: `n` par e `a < 0` → error de dominio.<br>CA-029.3: Exponentes negativos y fraccionarios soportados. | `POST /api/scientific` |
| **RF-030** | Factorial | Calcular `n!` para `n` entero no negativo. | CA-030.1: `0! = 1`; `5! = 120`.<br>CA-030.2: `n` negativo o no entero → error de dominio.<br>CA-030.3: Límite superior documentado (por rendimiento) → error controlado. | `POST /api/scientific` |
| **RF-031** | Permutaciones | Calcular `P(n, k) = n! / (n − k)!`. | CA-031.1: `P(5, 2) = 20`.<br>CA-031.2: `k > n` → error de dominio.<br>CA-031.3: `k = 0` → `1`. | `POST /api/scientific` |
| **RF-032** | Combinaciones | Calcular `C(n, k) = n! / (k! × (n − k)!)`. | CA-032.1: `C(5, 2) = 10`.<br>CA-032.2: `k > n` → error de dominio.<br>CA-032.3: Simetría `C(n,k) = C(n, n−k)` verificada. | `POST /api/scientific` |
| **RF-033** | Constantes matemáticas | Exponer `π` y `e` con precisión suficiente. | CA-033.1: `π` con al menos 15 dígitos significativos.<br>CA-033.2: `e` con al menos 15 dígitos significativos.<br>CA-033.3: Disponibles como operandos en expresiones. | `POST /api/scientific` |
| **RF-034** | Valor absoluto | Calcular `|x|`. | CA-034.1: `|−5| = 5`; `|5| = 5`.<br>CA-034.2: `|0| = 0`.<br>CA-034.3: Acepta expresiones como argumento. | `POST /api/scientific` |
| **RF-035** | Redondeos y auxiliares | Proveer `round`, `floor`, `ceil`, `trunc`. | CA-035.1: `round(2.5)` con semántica documentada.<br>CA-035.2: `floor(−1.5) = −2`.<br>CA-035.3: `ceil(1.1) = 2`. | `POST /api/scientific` |
| **RF-036** | Números complejos | Resolver operaciones con números complejos. | CA-036.1: `√−1 = i` en modo complejo.<br>CA-036.2: Suma, resta, multiplicación y división de complejos.<br>CA-036.3: Resultados representados en formato `a + bi`. | `POST /api/scientific` |
| **RF-037** | Notación científica (científica) | Devolver resultados en notación científica cuando el valor lo requiera. | CA-037.1: Valores fuera del rango decimal se presentan en `x.yz e±n`.<br>CA-037.2: Umbrales documentados en especificación matemática.<br>CA-037.3: La notación es consistente en todos los motores. | `POST /api/scientific` |

---

### 7.4. Módulo 04 — Calculadora Programador

Módulo de operaciones con bases numéricas y lógica binaria. Se opera con enteros. La semántica exacta (ancho de palabra, representación de negativos, complemento) se define en `especificacion-matematica.md`.

| ID | Requisito | Descripción | Criterios de aceptación | API |
|---|---|---|---|---|
| **RF-038** | Conversión entre bases | Convertir un valor entre DEC, HEX, BIN y OCT. | CA-038.1: `255 DEC → FF HEX → 11111111 BIN → 377 OCT`.<br>CA-038.2: `FF HEX → 255 DEC`.<br>CA-038.3: Base inválida → error controlado. | `POST /api/programmer` |
| **RF-039** | Representación simultánea en 4 bases | Devolver, para un valor de entrada, su representación en DEC, HEX, BIN y OCT. | CA-039.1: La respuesta incluye las 4 representaciones.<br>CA-039.2: Coherencia entre bases verificada.<br>CA-039.3: Negativos documentados (ver RF-043). | `POST /api/programmer` |
| **RF-040** | Operaciones aritméticas con enteros | Sumar, restar, multiplicar y dividir enteros en la base seleccionada. | CA-040.1: `0xFF + 0x01 = 0x100`.<br>CA-040.2: División entera (no flotante).<br>CA-040.3: Resultado expresado en la base activa. | `POST /api/programmer` |
| **RF-041** | Operadores bit a bit | Aplicar `AND`, `OR`, `XOR` y `NOT`. | CA-041.1: `0b1100 AND 0b1010 = 0b1000`.<br>CA-041.2: `NOT 0b0101` según semántica documentada (complemento a dos o ancho fijo).<br>CA-041.3: Operaciones respetan la base activa. | `POST /api/programmer` |
| **RF-042** | Desplazamientos de bits | Aplicar `<<` y `>>`. | CA-042.1: `1 << 4 = 16`.<br>CA-042.2: `16 >> 2 = 4`.<br>CA-042.3: Desplazamiento negativo → error controlado. | `POST /api/programmer` |
| **RF-043** | Representación de negativos | Definir y aplicar una representación consistente de números negativos. | CA-043.1: Representación en complemento a dos o signo-magnitud documentada explícitamente.<br>CA-043.2: `−1` en BIN se muestra según la convención.<br>CA-043.3: Idempotencia: `dec(−1) → bin → dec` conserva el valor. | `POST /api/programmer` |
| **RF-044** | Validación de caracteres por base | Rechazar entradas con caracteres no válidos para la base activa. | CA-044.1: `G` en HEX → error.<br>CA-044.2: `2` en BIN → error.<br>CA-044.3: `8` en OCT → error. | `POST /api/programmer` |

---

### 7.5. Módulo 05 — Graficador Matemático

Módulo que recibe una o varias expresiones con variable `x` y devuelve conjuntos de coordenadas para visualización. La evaluación se realiza en backend con el mismo motor AST seguro.

| ID | Requisito | Descripción | Criterios de aceptación | API |
|---|---|---|---|---|
| **RF-045** | Ingreso de expresiones con variable `x` | Aceptar expresiones que utilicen `x` como variable independiente. | CA-045.1: `x**2` evaluado en `x = 2` retorna `4`.<br>CA-045.2: Expresiones sin `x` se tratan como constantes.<br>CA-045.3: Variables distintas de `x` → error controlado. | `POST /api/graph` |
| **RF-046** | Funciones lineales | Graficar funciones de la forma `mx + b`. | CA-046.1: `2*x + 1` genera puntos correctos.<br>CA-046.2: Pendiente negativa soportada.<br>CA-046.3: Continuidad en todo el dominio. | `POST /api/graph` |
| **RF-047** | Funciones cuadráticas y polinómicas | Graficar polinomios de grado `n` dentro de un rango razonable. | CA-047.1: `x**2 − 4` genera parábola correcta.<br>CA-047.2: Polinomios de grado ≤ 10 soportados.<br>CA-047.3: Grado excesivo → error controlado. | `POST /api/graph` |
| **RF-048** | Funciones exponenciales y logarítmicas | Graficar `e^x`, `a^x`, `log(x)`, `ln(x)`. | CA-048.1: `exp(x)` genera curva correcta.<br>CA-048.2: `log(x)` omite puntos con `x ≤ 0`.<br>CA-048.3: Discontinuidades manejadas (ver RF-054). | `POST /api/graph` |
| **RF-049** | Funciones trigonométricas | Graficar `sin`, `cos`, `tan` y combinaciones. | CA-049.1: `sin(x)` genera onda correcta en RAD.<br>CA-049.2: `tan(x)` omite asíntotas.<br>CA-049.3: Modo DEG/RAD viaja en la solicitud. | `POST /api/graph` |
| **RF-050** | Configuración de intervalos del eje X | Permitir configurar `x_min`, `x_max` y `step`. | CA-050.1: `x_min < x_max` validado.<br>CA-050.2: `step > 0` validado.<br>CA-050.3: Cantidad de puntos limitada por seguridad (ver RFN). | `POST /api/graph` |
| **RF-051** | Generación de coordenadas | Generar la lista de puntos `{x, y}` evaluando la expresión en cada paso. | CA-051.1: Puntos devueltos en orden creciente de `x`.<br>CA-051.2: Estructura `[{"x": ..., "y": ...}]`.<br>CA-051.3: Valores `NaN`/`Inf` excluidos. | `POST /api/graph` |
| **RF-052** | Visualización de puntos y coordenadas | Devolver puntos en formato que el frontend pueda graficar directamente. | CA-052.1: Estructura de respuesta estable y documentada.<br>CA-052.2: Compatible con Chart.js o SVG.<br>CA-052.3: Incluye metadatos: expresión, rango, paso. | `POST /api/graph` |
| **RF-053** | Múltiples funciones simultáneas | Permitir graficar 2 o más funciones en la misma solicitud. | CA-053.1: Cada función devuelve su propio conjunto de puntos.<br>CA-053.2: Límite de funciones documentado (p. ej., 5).<br>CA-053.3: Respuesta etiqueta cada función. | `POST /api/graph` |
| **RF-054** | Manejo de discontinuidades | Omitir o marcar puntos indefinidos o no representables. | CA-054.1: `1/x` omite `x = 0`.<br>CA-054.2: `tan(x)` omite asíntotas.<br>CA-054.3: El frontend recibe información suficiente para no conectar segmentos discontinuos. | `POST /api/graph` |

---

### 7.6. Módulo 06 — Conversor de Divisas

Módulo que consulta indicadores económicos chilenos desde Mindicador y realiza conversiones. Requiere caché y fallback (ver RF-059 y RF-060).

| ID | Requisito | Descripción | Criterios de aceptación | API |
|---|---|---|---|---|
| **RF-055** | Conversión CLP ↔ USD | Convertir entre peso chileno y dólar estadounidense. | CA-055.1: `CLP → USD` y `USD → CLP` funcionales.<br>CA-055.2: Usa valor vigente del dólar (Mindicador).<br>CA-055.3: Resultado incluye fecha y fuente del indicador. | `POST /api/convert` |
| **RF-056** | Conversión CLP ↔ UF | Convertir entre peso chileno y Unidad de Fomento. | CA-056.1: `CLP → UF` y `UF → CLP` funcionales.<br>CA-056.2: Usa valor vigente de la UF.<br>CA-056.3: Resultado incluye fecha y fuente. | `POST /api/convert` |
| **RF-057** | Conversión USD ↔ UF | Convertir entre dólar y UF (vía CLP si aplica). | CA-057.1: Conversión consistente con CLP.<br>CA-057.2: Redondeo documentado.<br>CA-057.3: Resultado incluye fecha y fuente. | `POST /api/convert` |
| **RF-058** | Consulta a Mindicador | Consultar indicadores en `https://mindicador.cl/api`. | CA-058.1: Timeout de conexión configurado.<br>CA-058.2: Errores HTTP traducidos a error controlado.<br>CA-058.3: Respuesta de la API incluye `fuente` y `fecha_actualizacion`. | `GET /api/rates` |
| **RF-059** | Caché en memoria con TTL | Almacenar indicadores en memoria con TTL (inicialmente 3600 s). | CA-059.1: Consultas repetidas dentro del TTL no llaman a Mindicador.<br>CA-059.2: Expiración del TTL fuerza nueva consulta.<br>CA-059.3: TTL configurable. | `GET /api/rates` |
| **RF-060** | Respaldo ante fallos | Si Mindicador falla, usar el último valor disponible en caché y advertir al cliente. | CA-060.1: Sin caché y sin conexión → error controlado.<br>CA-060.2: Con caché previa → respuesta con flag `stale=true`.<br>CA-060.3: La advertencia es visible en la respuesta JSON. | `GET /api/rates` |

---

### 7.7. Módulo 07 — Conversor de Unidades

Módulo de conversiones mediante factores internos. No depende de servicios externos.

| ID | Requisito | Descripción | Criterios de aceptación | API |
|---|---|---|---|---|
| **RF-061** | Conversión de longitud | Convertir entre m, cm, mm, km, in, ft, yd, mi. | CA-061.1: `1 m = 100 cm`.<br>CA-061.2: `1 in = 2.54 cm`.<br>CA-061.3: Conversión bidireccional. | `POST /api/convert` |
| **RF-062** | Conversión de masa y peso | Convertir entre g, kg, t, oz, lb. | CA-062.1: `1 kg = 1000 g`.<br>CA-062.2: `1 lb ≈ 0.453592 kg`.<br>CA-062.3: Conversión bidireccional. | `POST /api/convert` |
| **RF-063** | Conversión de temperatura | Convertir entre °C, °F y K. | CA-063.1: `0 °C = 32 °F = 273.15 K`.<br>CA-063.2: Fórmulas no lineales implementadas correctamente.<br>CA-063.3: Bidireccional. | `POST /api/convert` |
| **RF-064** | Conversión de superficie | Convertir entre m², cm², km², ha, acre, ft². | CA-064.1: `1 ha = 10.000 m²`.<br>CA-064.2: `1 acre ≈ 4046.86 m²`.<br>CA-064.3: Bidireccional. | `POST /api/convert` |
| **RF-065** | Conversión de volumen | Convertir entre L, mL, m³, cm³, gal (US), fl oz (US). | CA-065.1: `1 L = 1000 mL`.<br>CA-065.2: `1 gal (US) ≈ 3.78541 L`.<br>CA-065.3: Bidireccional. | `POST /api/convert` |
| **RF-066** | Conversión de velocidad | Convertir entre m/s, km/h, mph, nudos. | CA-066.1: `1 m/s = 3.6 km/h`.<br>CA-066.2: `1 mph ≈ 1.60934 km/h`.<br>CA-066.3: Bidireccional. | `POST /api/convert` |
| **RF-067** | Conversión de tiempo | Convertir entre s, min, h, día, semana. | CA-067.1: `1 h = 60 min`.<br>CA-067.2: `1 día = 86400 s`.<br>CA-067.3: Bidireccional. | `POST /api/convert` |
| **RF-068** | Conversión de almacenamiento digital | Convertir entre B, KB, MB, GB, TB (base 1000 y 1024 documentadas). | CA-068.1: Convención de base (1000 o 1024) explícita.<br>CA-068.2: `1 KB = 1000 B` o `1024 B` según convención.<br>CA-068.3: Bidireccional. | `POST /api/convert` |

---

### 7.8. Módulo 08 — Estadística Descriptiva

Módulo de estadística descriptiva sobre conjuntos numéricos. Métodos exactos (percentiles, cuartiles) se documentan en `especificacion-matematica.md`.

**Notación:** `X = {x₁, x₂, …, xₙ}` conjunto de `n` datos; `x̄` = media; `μ` = media poblacional; `N` = tamaño poblacional; `n` = tamaño muestral.

| ID | Requisito | Descripción / Fórmula | Criterios de aceptación | API |
|---|---|---|---|---|
| **RF-069** | Media aritmética | Calcular `x̄ = Σxᵢ / n`. | CA-069.1: `[1,2,3,4,5] → 3`.<br>CA-069.2: Conjunto vacío → error controlado.<br>CA-069.3: Acepta decimales y negativos. | `POST /api/statistics` |
| **RF-070** | Mediana | Calcular el valor central. Si `n` es par, promedio de los dos centrales. | CA-070.1: `[1,2,3] → 2`.<br>CA-070.2: `[1,2,3,4] → 2.5`.<br>CA-070.3: No requiere orden previo. | `POST /api/statistics` |
| **RF-071** | Moda | Calcular el valor (o valores) más frecuente(s). | CA-071.1: `[1,2,2,3] → 2`.<br>CA-071.2: Multimodal devuelve lista.<br>CA-071.3: Sin moda (todos con misma frecuencia) documentado. | `POST /api/statistics` |
| **RF-072** | Rango | Calcular `max(X) − min(X)`. | CA-072.1: `[1,2,3,4,5] → 4`.<br>CA-072.2: Un solo dato → `0`.<br>CA-072.3: Conjunto vacío → error. | `POST /api/statistics` |
| **RF-073** | Varianza | Calcular varianza poblacional `σ² = Σ(xᵢ − μ)² / N` y muestral `s² = Σ(xᵢ − x̄)² / (n − 1)`. | CA-073.1: `[1,2,3,4,5]` con `σ² = 2`.<br>CA-073.2: `s² = 2.5` para el mismo conjunto.<br>CA-073.3: La respuesta distingue ambos tipos. | `POST /api/statistics` |
| **RF-074** | Desviación estándar | Calcular `σ = √σ²` y `s = √s²`. | CA-074.1: `[1,2,3,4,5]` → `σ ≈ 1.4142`.<br>CA-074.2: `s ≈ 1.5811`.<br>CA-074.3: La respuesta distingue ambos tipos. | `POST /api/statistics` |
| **RF-075** | Cuartiles | Calcular Q1, Q2 (mediana) y Q3. | CA-075.1: Método de cálculo documentado.<br>CA-075.2: `Q2 = mediana` verificable.<br>CA-075.3: `Q1 ≤ Q2 ≤ Q3` siempre. | `POST /api/statistics` |
| **RF-076** | Percentiles | Calcular el percentil `p` (`0 ≤ p ≤ 100`) según método documentado. | CA-076.1: `P50 = mediana`.<br>CA-076.2: `P0 = min`, `P100 = max`.<br>CA-076.3: `p` fuera de rango → error controlado. | `POST /api/statistics` |

---

## 8. Matriz de trazabilidad

| Módulo | Requisitos | API | Motor / Servicio |
|---|---|---|---|
| 01. Calculadora Estándar | RF-001 – RF-014 | `POST /api/calculate` | `standard_engine.py` |
| 02. Calculadora Porcentual | RF-015 – RF-022 | `POST /api/percentage` | `percentage_engine.py` |
| 03. Calculadora Científica | RF-023 – RF-037 | `POST /api/scientific` | `scientific_engine.py` |
| 04. Calculadora Programador | RF-038 – RF-044 | `POST /api/programmer` | `programmer_engine.py` |
| 05. Graficador Matemático | RF-045 – RF-054 | `POST /api/graph` | `graph_engine.py` + `graph_service.py` |
| 06. Conversor de Divisas | RF-055 – RF-060 | `POST /api/convert`, `GET /api/rates` | `currency_service.py` |
| 07. Conversor de Unidades | RF-061 – RF-068 | `POST /api/convert` | `conversion_service.py` |
| 08. Estadística Descriptiva | RF-069 – RF-076 | `POST /api/statistics` | `statistics_engine.py` |

Los contratos detallados de cada endpoint se definen en `docs/api/`.

## 9. Fuera de alcance (V1)

Los siguientes elementos **no** forman parte de la V1 y se listan para evitar ambigüedades. Se documentan como futuras expansiones en `README.md` §2.2:

- SymPy y matemáticas simbólicas.
- Simplificación algebraica.
- Resolución simbólica de ecuaciones.
- Derivadas, integrales, límites y series.
- Sistemas de ecuaciones.
- Matrices, determinantes, vectores y álgebra lineal.
- Historial persistente (solo `sessionStorage` en V1).
- Exportación de resultados.
- Cotizaciones bursátiles en tiempo real.
- Cuentas de usuario y sincronización.

## 10. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-09 | Jonathan (joonathan-94) | Creación inicial del documento con los 76 requisitos funcionales de la V1, agrupados por módulo, con criterios de aceptación y matriz de trazabilidad. |