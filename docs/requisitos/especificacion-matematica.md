# Especificación Matemática — ProCalc

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Especificación Matemática |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-11 |
| **Última actualización** | 2026-12-11 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento establece las bases matemáticas, fórmulas, dominios de definición y reglas de negocio numéricas para la V1 de **ProCalc**. Su objetivo es servir como la "fuente de la verdad" para los desarrolladores encargados de implementar los motores de cálculo (`app/engines/`) y para los testers al momento de escribir los casos de prueba.

## 3. Reglas Generales

### 3.1. Precisión Numérica y Redondeo
- **Cálculos Financieros (Divisas, Porcentajes simples):** Se utilizará `decimal.Decimal`.
  - La precisión por defecto será de **28 dígitos** (configuración estándar de Python).
  - Regla de redondeo: `ROUND_HALF_UP` (Redondeo comercial: 0.5 sube al siguiente dígito).
  - Los resultados finales se redondearán a **2 decimales** para CLP y USD, y **4 decimales** para la UF (a menos que se especifique lo contrario en la API).
- **Cálculos Científicos y Gráficos:** Se utilizará `float` (punto flotante de 64 bits) para aprovechar la librería `math` y `cmath` de Python.
- **Números Enteros (Programador):** Se utilizará `int`.

### 3.2. Notación Científica
- Se activará automáticamente cuando el valor absoluto del resultado sea:
  - Muy grande: `≥ 1e15` (1 seguido de 15 ceros).
  - Muy pequeño: `≤ 1e-9` (distinto de cero).
- Formato de salida: `x.xxxxx e±n` (ej. `1.523e+16`).

### 3.3. Manejo de Errores (Dominios)
Cualquier operación que salga del dominio matemático válido debe detener el cálculo y devolver un error controlado (HTTP 400 o 422) con un mensaje claro, en lugar de fallar a nivel de servidor (HTTP 500).
- Errores comunes: División por cero, raíz de índice par de número negativo, logaritmo de número no positivo, factorial de número negativo.

---

## 4. Especificación del Motor Estándar

### 4.1. Jerarquía de Operadores (Precedencia)
De mayor a menor prioridad:
1. Paréntesis `( )`
2. Potencias `^` (Asociatividad: **de derecha a izquierda**, ej. `2^3^2 = 2^(3^2) = 512`).
3. Multiplicación `*`, División `/`, Módulo `%`.
4. Suma `+`, Resta `-`.

### 4.2. Operador Módulo `%`
- **Regla estricta:** En el motor estándar, el símbolo `%` representa **exclusivamente el resto de una división** (operador módulo).
- No se debe confundir con el cálculo de porcentajes. Para porcentajes, el usuario debe usar el módulo específico (Módulo 02).
- Ejemplo: `10 % 3 = 1`. `-7 % 3 = 2` (Se seguirá el comportamiento de Python donde el resultado tiene el mismo signo que el divisor).
- `x % 0` → Error de dominio.

### 4.3. Variable `ANS`
- Almacena el resultado del último cálculo exitoso en la sesión actual (en el frontend).
- Si el usuario intenta usar `ANS` sin haber realizado un cálculo previo, el backend devolverá un error controlado.

---

## 5. Especificación del Motor Porcentual

Las siguientes fórmulas definen el comportamiento de cada escenario porcentual del Módulo 02.
*Variables:* `C` (Cantidad Base), `P` (Porcentaje), `F` (Valor Final), `D` (Descuento/Incremento).

### 5.1. Porcentaje de una cantidad (RF-015)
- **Fórmula:** `Resultado = C * (P / 100)`
- *Ejemplo:* 15% de 200 = `200 * (15 / 100) = 30`.

### 5.2. Descuento (RF-016)
- **Fórmula:** `D = C * (P / 100)` | `F = C - D`
- *Ejemplo:* 50.000 con 20% descuento = `50.000 - (50.000 * 0.20) = 40.000`.

### 5.3. Incremento / Recargo (RF-017)
- **Fórmula:** `D = C * (P / 100)` | `F = C + D`
- *Ejemplo:* 50.000 con 20% incremento = `50.000 + (50.000 * 0.20) = 60.000`.

### 5.4. Diferencia Porcentual (RF-018)
- Mide la diferencia entre dos números respecto a su promedio.
- **Fórmula:** `Diferencia% = (|A - B| / ((A + B) / 2)) * 100`

### 5.5. Variación entre dos cantidades (RF-019)
- Mide cuánto cambió un valor respecto a su valor inicial.
- **Fórmula:** `Variación% = ((Final - Inicial) / Inicial) * 100`
- *Nota:* Si `Inicial = 0`, el cálculo es indeterminado (Error de dominio).

### 5.6. Valor Original (RF-020)
- Recupera el valor base sabiendo el valor final y el porcentaje aplicado.
- **Descuento:** `C = F / (1 - P/100)`
- **Incremento:** `C = F / (1 + P/100)`
- *Nota:* Si `P = 100` en descuento, el divisor es `0` (Error de dominio).

### 5.7. Porcentajes Sucesivos (RF-021)
- No se suman los porcentajes, se multiplican los factores.
- **Fórmula:** `F = C * (1 ± P1/100) * (1 ± P2/100) * ...`
- *Ejemplo:* Aumento del 10% y luego aumento del 20% sobre 100: `100 * (1.1) * (1.2) = 132`.

---

## 6. Especificación del Motor Científico

### 6.1. Trigonometría (DEG / RAD)
- El backend recibirá un parámetro `angle_mode` con valores `"DEG"` o `"RAD"`.
- **RAD (Radianes):** Se usarán las funciones nativas de `math` directamente.
- **DEG (Grados):** Se convertirá el ángulo a radianes antes de llamar a la función de Python: `radianes = grados * (math.pi / 180)`.
- **Dominios de tangente:** `tan(x)` no está definida para `x = (π/2) + kπ` en RAD, o `90° + k*180°` en DEG. Se debe validar y retornar error de dominio.

### 6.2. Logaritmos
- **Logaritmo base 10 (`log`):** `math.log10(x)` -> Requiere `x > 0`.
- **Logaritmo natural (`ln`):** `math.log(x)` -> Requiere `x > 0`.
- **Logaritmo base arbitraria (`log_b`):** `math.log(x) / math.log(b)` -> Requiere `x > 0`, `b > 0`, `b != 1`.

### 6.3. Factoriales, Permutaciones y Combinaciones
- **Factorial (`n!`):** Solo para `n` entero y `n ≥ 0`. Por seguridad (RNF-03), el límite superior es `n = 1000`.
- **Permutaciones `P(n, k)`:** `n! / (n - k)!`. Requiere `n ≥ k` y ambos enteros `≥ 0`.
- **Combinaciones `C(n, k)`:** `n! / (k! * (n - k)!)`. Requiere `n ≥ k` y ambos enteros `≥ 0`.

### 6.4. Números Complejos
- Si una operación resulta en un número complejo (ej. `sqrt(-4)`), el motor científico debe manejar el resultado usando la librería `cmath`.
- Representación de salida en JSON: `{"real": 0.0, "imag": 2.0}`.

---

## 7. Especificación del Motor Programador

### 7.1. Bases Numéricas
- El sistema operará internamente con enteros de Python.
- Las bases permitidas son: `DEC` (10), `HEX` (16), `BIN` (2), `OCT` (8).
- Validación estricta de caracteres:
  - BIN: `[0-1]`
  - OCT: `[0-7]`
  - DEC: `[0-9]`
  - HEX: `[0-9A-F]`

### 7.2. Representación de Números Negativos
- **Regla:** Se utilizará la representación en **Complemento a Dos (Two's Complement)** sobre un ancho de palabra de **32 bits** (configurable a 64 bits si se requiere en el futuro).
- *Ejemplo:* El número `-1` en DEC se representa como `11111111 11111111 11111111 11111111` en BIN.
- Las operaciones bit a bit (AND, OR, XOR, NOT) se realizarán sobre estos valores binarios de 32 bits.

---

## 8. Especificación del Motor de Gráficos

### 8.1. Generación de Puntos
- La variable independiente es estrictamente `x` (minúscula).
- El backend iterará desde `x_min` hasta `x_max` sumando el `step`.
- Si un valor evaluado da como resultado `NaN` (Not a Number) o `Infinity` (ej. `1/x` cuando `x=0`), el punto **se omite** de la lista o se marca con un flag `{"x": 0, "y": null}` para que el frontend no dibuje una línea conectando discontinuidades.

### 8.2. Límites del Graficador
- Para prevenir ataques DoS (RNF-03), el backend rechazará solicitudes donde:
  - `step <= 0`
  - La cantidad de puntos calculada `((x_max - x_min) / step) > 10.000`.

---

## 9. Especificación del Motor Estadístico

*Variables:* `X = {x₁, x₂, ..., xₙ}` conjunto de `N` datos.

### 9.1. Medidas de Tendencia Central
- **Media:** `Σx / N`
- **Mediana:** Valor central de los datos ordenados. Si `N` es par, es el promedio de los dos valores centrales.
- **Moda:** El valor (o valores) que más se repiten. Si todos los valores se repiten la misma cantidad de veces, se considera que no hay moda (o moda multimodal).

### 9.2. Medidas de Dispersión
- **Varianza Poblacional (`σ²`):** `Σ(x - μ)² / N`
- **Varianza Muestral (`s²`):** `Σ(x - x̄)² / (N - 1)` (Requiere `N > 1`).
- **Desviación Estándar:** `√Varianza` (en sus versiones poblacional y muestral).

### 9.3. Cuartiles y Percentiles
- Para calcular percentiles y cuartiles se utilizará el método de **Interpolación Lineal** (equivalente al método `inclusive` de la librería `statistics` de Python o la función `PERCENTIL.INC` de Excel).
- `Q1 = Percentil 25`, `Q2 = Percentil 50` (Mediana), `Q3 = Percentil 75`.
- `P0 = min(X)`, `P100 = max(X)`.

---

## 10. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-11 | Jonathan (joonathan-94) | Creación inicial del documento. Definición de reglas de precisión, dominios matemáticos, fórmulas porcentuales, lógicas de programador (32 bits) y estadísticas. |