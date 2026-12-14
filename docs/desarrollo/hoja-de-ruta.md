# Hoja de Ruta — ProCalc

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Hoja de Ruta |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento es el **plan operativo de ejecución** de ProCalc. Traduce la visión de alto nivel del `README.md` en una secuencia accionable de fases, cada una con objetivos claros, actividades verificables (con checkboxes de progreso), entregables concretos y criterios de aceptación medibles.

**Estrategia general: backend-first.** ProCalc se construye de dentro hacia fuera: primero el núcleo matemático puro (Fases 1–7), luego la capa de servicios y la API REST (Fases 8–9), después el frontend (Fase 10) y, finalmente, la fase de QA, documentación y presentación (Fase 11). Esta secuencia respeta el principio de dependencias de la arquitectura (`arquitectura-del-backend.md`): el frontend consume contratos ya validados por pruebas, y cada fase se apoya en la anterior sin retrabajo.

## 3. Metodología de trabajo

### 3.1. Ciclo de una fase

Cada fase sigue el mismo ciclo:

1.  **Planificación:** revisar el alcance y los criterios de aceptación.
2.  **Implementación:** escribir código y pruebas en paralelo (no "primero código, después pruebas").
3.  **Verificación local:** ejecutar `pytest` y validar los criterios de aceptación.
4.  **Documentación:** actualizar documentación si la implementación revela decisiones nuevas.
5.  **Commit:** cerrar la fase con commit(s) atómicos que reflejen el progreso.
6.  **Revisión:** marcar los checkboxes completados en este documento y validar la fase.

### 3.2. Convención de ramas y commits

- **Ramas:** `feature/<nombre-fase>` (ej. `feature/standard-engine`, `feature/flask-api`).
- **Commits:** Conventional Commits en inglés (ej. `feat: implement standard engine`, `test: add percentage engine tests`).
- **Merge:** al completar una fase, PR a `main` con descripción en español, título en español.

### 3.3. Definition of Done (DoD) por fase

Una fase se considera **completa** cuando:

- [ ] Todas las actividades de la fase están marcadas como completadas.
- [ ] Los criterios de aceptación se cumplen y son verificables.
- [ ] Las pruebas automatizadas correspondientes pasan (`pytest`).
- [ ] La documentación relevante está actualizada.
- [ ] Los commits están integrados en `main` mediante PR.
- [ ] La sección "Estado de la fase" en este documento está actualizada.

### 3.4. Estimación de esfuerzo

Se utiliza **estimación por tallas** (T-shirt sizing), no por horas exactas, porque en un proyecto personal el tiempo real varía y lo importante es la complejidad relativa.

| Talla | Esfuerzo típico | Descripción |
|---|---|---|
| **XS** | < 2 horas | Tarea trivial, pocas líneas de código. |
| **S** | 2–4 horas | Tarea pequeña, un módulo o unas pocas funciones. |
| **M** | 4–8 horas | Tarea mediana, un motor completo con pruebas. |
| **L** | 8–16 horas | Tarea grande, un conjunto de módulos relacionados. |
| **XL** | 16+ horas | Tarea muy grande, una fase compleja. |

Las estimaciones son orientativas. Si una tarea estimada como `S` toma `L`, no es un problema: es información para recalibrar las siguientes.

## 4. Visión general de las fases

| Fase | Nombre | Capa | Esfuerzo | Depende de |
|---|---|---|---|---|
| **0** | Planificación y diseño técnico | Documentación | L | — |
| **1** | Fundamentos del motor matemático | `core/` | M | 0 |
| **2** | Motor estándar | `engines/standard_engine.py` | M | 1 |
| **3** | Motor porcentual | `engines/percentage_engine.py` | S | 1 |
| **4** | Motor científico | `engines/scientific_engine.py` | L | 1 |
| **5** | Motor programador | `engines/programmer_engine.py` | M | 1 |
| **6** | Motor estadístico | `engines/statistics_engine.py` | S | 1 |
| **7** | Motor de gráficos | `engines/graph_engine.py` | M | 1 |
| **8** | Servicios de conversión y divisas | `services/` | L | 1 |
| **9** | Integración y API REST Flask | `api/`, `app/` | XL | 2–8 |
| **10** | Frontend | `templates/`, `static/` | XL | 9 |
| **11** | QA, documentación y presentación | Transversal | L | 10 |

### 4.1. Grafo de dependencias

```mermaid
graph LR
    F0[Fase 0<br/>Docs] --> F1[Fase 1<br/>Core]
    F1 --> F2[Fase 2<br/>Standard]
    F1 --> F3[Fase 3<br/>Percentage]
    F1 --> F4[Fase 4<br/>Scientific]
    F1 --> F5[Fase 5<br/>Programmer]
    F1 --> F6[Fase 6<br/>Statistics]
    F1 --> F7[Fase 7<br/>Graph]
    F1 --> F8[Fase 8<br/>Services]
    F2 --> F9[Fase 9<br/>Flask API]
    F3 --> F9
    F4 --> F9
    F5 --> F9
    F6 --> F9
    F7 --> F9
    F8 --> F9
    F9 --> F10[Fase 10<br/>Frontend]
    F10 --> F11[Fase 11<br/>QA + Docs]
```

### 4.2. Orden de ejecución recomendado

Las fases 2–8 pueden ejecutarse en **cualquier orden** una vez completada la Fase 1, porque cada motor es independiente del resto (todos dependen solo de `core/`). El orden sugerido a continuación optimiza el flujo de aprendizaje y validación:

1.  **Fase 2 (Standard)** — motor más simple; valida el diseño de `core/` completo.
2.  **Fase 3 (Percentage)** — valida la integración con `Decimal`.
3.  **Fase 4 (Scientific)** — valida la promoción a complejo y `angle_mode`.
4.  **Fase 6 (Statistics)** — valida la capa `services/` con lógica de dominio.
5.  **Fase 5 (Programmer)** — valida la aritmética de 32 bits.
6.  **Fase 7 (Graph)** — valida la generación masiva de puntos.
7.  **Fase 8 (Services)** — valida la integración con servicios externos y caché.

Este orden va de "menor a mayor complejidad de integración" y permite reutilizar patrones ya validados.

---

## 5. Fases

### Fase 0 — Planificación y diseño técnico

**Esfuerzo:** L (8–16 h)  
**Estado:** 🟡 En progreso  
**Depende de:** —

**Objetivo:** definir los fundamentos del proyecto (requerimientos, arquitectura, contratos de API, estrategia de pruebas) antes de escribir código de producción.

**Actividades:**

- [x] Configuración inicial del repositorio (`.gitignore`, `README.md`).
- [x] Definición de visión, objetivos y alcance V1 (en `README.md`).
- [ ] `docs/requisitos/requisitos-funcionales.md` (RF-001 a RF-076).
- [ ] `docs/requisitos/requisitos-no-funcionales.md` (RNF-01 a RNF-10).
- [ ] `docs/requisitos/especificacion-matematica.md` (fórmulas y dominios).
- [ ] `docs/arquitectura/estructura-del-proyecto.md`.
- [ ] `docs/arquitectura/arquitectura-del-sistema.md`.
- [ ] `docs/arquitectura/arquitectura-del-backend.md`.
- [ ] `docs/api/vision-general-api.md`.
- [ ] `docs/api/gramatica-expresiones.md`.
- [ ] `docs/api/calculo.md`.
- [ ] `docs/api/porcentaje.md`.
- [ ] `docs/api/cientifica.md`.
- [ ] `docs/api/programador.md`.
- [ ] `docs/api/estadistica.md`.
- [ ] `docs/api/graficos.md`.
- [ ] `docs/api/conversiones.md`.
- [ ] `docs/api/salud.md`.
- [ ] `docs/desarrollo/hoja-de-ruta.md` (este documento).
- [ ] `docs/desarrollo/estrategia-de-pruebas.md`.
- [ ] `docs/desarrollo/guia-de-instalacion.md`.
- [ ] Preparación del entorno local (Python 3.12+, venv, VSCode).
- [ ] Configuración de `requirements.txt` (pytest, flask, requests, etc.).
- [ ] Commits y PR de la rama de documentación a `main`.

**Entregables:**
- Documentación técnica completa en `docs/`.
- Entorno local listo.
- `requirements.txt` inicial.

**Criterios de aceptación:**
- Todos los documentos de `docs/` están aprobados.
- La rama `docs/initial-documentation` está integrada en `main` con un PR.
- El proyecto está listo para iniciar la Fase 1.

---

### Fase 1 — Fundamentos del motor matemático

**Esfuerzo:** M (4–8 h)  
**Estado:** ⏸️ Pendiente  
**Depende de:** Fase 0

**Objetivo:** construir el núcleo seguro de evaluación de expresiones (`app/core/`) que servirá de base a todos los motores.

**Actividades:**

- [ ] Crear la estructura de directorios `app/`, `app/core/`, `app/engines/`, `app/services/`, `app/api/`, `tests/`.
- [ ] Crear `app/__init__.py` con `create_app()` mínimo (aún sin Blueprints).
- [ ] Crear `app/config.py` con clases `BaseConfig`, `DevelopmentConfig`, `TestingConfig`, `ProductionConfig`.
- [ ] Crear `app/core/exceptions.py` con la jerarquía de excepciones (`ProCalcError`, `ValidationError`, `MalformedExpressionError`, `MathDomainError`, `LimitExceededError`, `UnrepresentableResultError`, `SecurityViolationError`, `ExternalServiceError`, `UnsupportedOperationError`, `InvalidNumericBaseError`).
- [ ] Implementar `register_error_handlers(app)` en `exceptions.py`.
- [ ] Crear `app/core/validators.py` con validaciones de longitud de expresión, profundidad AST, límites de exponentes.
- [ ] Implementar `app/core/expression_parser.py` con:
  - [ ] Tokenización léxica básica.
  - [ ] Parseo con `ast.parse(expression, mode="eval")`.
  - [ ] Recorrido del AST y validación contra lista blanca (§9 de `gramatica-expresiones.md`).
  - [ ] Rechazo de nodos prohibidos (`Attribute`, `Subscript`, `Call` a no-whitelisted, etc.).
  - [ ] Validación de profundidad máxima.
  - [ ] Validación de identificadores permitidos por modo.
- [ ] Implementar `app/core/math_evaluator.py` con:
  - [ ] Evaluación de `BinOp` (`+`, `-`, `*`, `/`, `%`, `^`).
  - [ ] Evaluación de `UnaryOp` (`+`, `-`).
  - [ ] Evaluación de `Constant` numérico.
  - [ ] Evaluación de `Name` (constantes `pi`, `e`; variables según contexto).
  - [ ] Evaluación de `Call` a funciones whitelisted.
  - [ ] Manejo de errores de dominio.
- [ ] Implementar `app/core/precision.py` con utilidades de `Decimal` y redondeo `ROUND_HALF_UP`.
- [ ] Configurar `pytest` en `tests/conftest.py` con fixtures (`client`, `config`).
- [ ] Escribir pruebas unitarias de `core/`:
  - [ ] Parseo de expresiones válidas.
  - [ ] Rechazo de expresiones maliciosas (`__import__`, `().__class__`, etc.).
  - [ ] Límites de seguridad (longitud, profundidad).
- [ ] Escribir pruebas de seguridad en `tests/security/`:
  - [ ] Intentos de sandbox escape.
  - [ ] Inyección de código.
  - [ ] Nodos AST prohibidos.

**Entregables:**
- `app/core/` completo y funcional.
- Suite de pruebas de `core/` y `security/` pasando.
- `app/__init__.py` mínimo con `create_app()`.

**Criterios de aceptación:**
- El parser rechaza expresiones maliciosas con `SecurityViolationError`.
- El parser acepta expresiones aritméticas básicas y produce un AST validado.
- El evaluador resuelve expresiones como `2 + 3`, `2 ^ 10`, `10 % 3`.
- La suite de pruebas pasa con cobertura ≥ 80 % en `core/`.

---

### Fase 2 — Motor estándar

**Esfuerzo:** M (4–8 h)  
**Estado:** ⏸️ Pendiente  
**Depende de:** Fase 1

**Objetivo:** implementar el `StandardEngine` y su servicio (`MathService.evaluate_standard`), cubriendo los RF-001 a RF-014.

**Actividades:**

- [ ] Crear `app/engines/standard_engine.py` con la lógica de evaluación aritmética.
- [ ] Implementar soporte para `ANS` (recibido como contexto desde la API).
- [ ] Implementar soporte para constantes `pi`, `e`.
- [ ] Implementar soporte para notación científica en entrada.
- [ ] Implementar el cálculo de `result_type` (`integer` o `float`) y `result_str`.
- [ ] Implementar `MathService.evaluate_standard(expression, ans)` en `app/services/math_service.py`.
- [ ] Escribir pruebas unitarias en `tests/unit/test_standard_engine.py`:
  - [ ] Operaciones básicas (`+`, `-`, `*`, `/`).
  - [ ] Operaciones combinadas y precedencia.
  - [ ] Paréntesis.
  - [ ] Potencias y raíces.
  - [ ] Módulo y resto (incluyendo signos).
  - [ ] Constantes.
  - [ ] `ANS` (con y sin valor).
  - [ ] Notación científica.
  - [ ] Resultados enteros grandes (`2^100`, `result_str`).
  - [ ] Errores de dominio (división por cero, raíz de negativo).
  - [ ] Errores de seguridad (reutilizando casos de Fase 1).

**Entregables:**
- `app/engines/standard_engine.py`.
- `app/services/math_service.py` con `evaluate_standard`.
- Suite de pruebas del motor estándar.

**Criterios de aceptación:**
- Todos los ejemplos de `docs/api/calculo.md` §9 producen los resultados esperados.
- Los códigos de error coinciden con el catálogo de `calculo.md` §8.
- Cobertura ≥ 80 % en `standard_engine.py`.

---

### Fase 3 — Motor porcentual

**Esfuerzo:** S (2–4 h)  
**Estado:** ⏸️ Pendiente  
**Depende de:** Fase 1

**Objetivo:** implementar el `PercentageEngine` con las 7 operaciones porcentuales (RF-015 a RF-022) usando `Decimal` para precisión financiera.

**Actividades:**

- [ ] Crear `app/engines/percentage_engine.py` con:
  - [ ] `percentage_of`.
  - [ ] `discount`.
  - [ ] `increment`.
  - [ ] `percentage_difference`.
  - [ ] `variation`.
  - [ ] `original_value` (con `type = "discount" | "increment"`).
  - [ ] `successive` (con array `steps`).
- [ ] Implementar el cálculo con `Decimal` y redondeo `ROUND_HALF_UP` a 4 decimales.
- [ ] Implementar la dirección en `variation` (`increase` / `decrease` / `no_change`).
- [ ] Implementar la traza de `steps` en `successive` (con `order`, `factor`, `amount_after`).
- [ ] Añadir `MathService.calculate_percentage(operation, **kwargs)`.
- [ ] Escribir pruebas unitarias en `tests/unit/test_percentage_engine.py`:
  - [ ] Cada operación con su ejemplo canónico de `docs/api/porcentaje.md` §8.
  - [ ] Casos de borde (porcentaje 0, 100; valores negativos).
  - [ ] Validación de dominio (variación con inicial 0, descuento 100 % en inverso).
  - [ ] Precisión `Decimal` (`0.1 + 0.2 = 0.3` en contexto financiero).

**Entregables:**
- `app/engines/percentage_engine.py`.
- `MathService.calculate_percentage`.
- Suite de pruebas.

**Criterios de aceptación:**
- Todos los ejemplos de `docs/api/porcentaje.md` §8 producen los resultados esperados.
- Los cálculos con `Decimal` no presentan errores de redondeo.
- Cobertura ≥ 80 % en `percentage_engine.py`.

---

### Fase 4 — Motor científico

**Esfuerzo:** L (8–16 h)  
**Estado:** ⏸️ Pendiente  
**Depende de:** Fase 1

**Objetivo:** implementar el `ScientificEngine` con trigonometría, logaritmos, hiperbólicas, combinatoria, complejos y redondeos (RF-023 a RF-037).

**Actividades:**

- [ ] Crear `app/engines/scientific_engine.py` con:
  - [ ] Trigonométricas directas (`sin`, `cos`, `tan`) con detección de asíntotas (`|cos(x_rad)| < 1e-10`).
  - [ ] Trigonométricas inversas (`asin`, `acos`, `atan`).
  - [ ] Hiperbólicas e inversas (`sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh`).
  - [ ] Logaritmos (`log` 1-arg y 2-arg, `ln`).
  - [ ] Exponenciales (`exp`).
  - [ ] Potencias y raíces (`sqrt`, `root`).
  - [ ] Factorial (`factorial`) con límite `n ≤ 1000`.
  - [ ] Permutaciones (`perm`) y combinaciones (`comb`).
  - [ ] Valor absoluto (`abs`).
  - [ ] Redondeos (`round`, `floor`, `ceil`, `trunc`).
  - [ ] Notación científica en salida.
- [ ] Implementar `angle_mode` (`DEG` / `RAD`) con conversión de argumentos y resultados.
- [ ] Implementar la promoción a complejo en `sqrt`/`root` (limitada, según `cientifica.md` §7).
- [ ] Implementar el `round` con `ROUND_HALF_UP` (no banker's rounding).
- [ ] Añadir `MathService.evaluate_scientific(expression, angle_mode)`.
- [ ] Escribir pruebas unitarias en `tests/unit/test_scientific_engine.py`:
  - [ ] Cada función con casos válidos.
  - [ ] Cada dominio con casos inválidos.
  - [ ] Ambas unidades angulares.
  - [ ] Promoción a complejo (`sqrt(-4)`, `root(-1, 2)`).
  - [ ] Raíces exactas (`root(27, 3) = 3.0`, no `3.0000000000000004`).
  - [ ] Redondeo `round(2.5) = 3`.
  - [ ] Overflow (`exp(1000)`).
  - [ ] Factorial con límite (`factorial(1001)` → error).

**Entregables:**
- `app/engines/scientific_engine.py`.
- `MathService.evaluate_scientific`.
- Suite de pruebas.

**Criterios de aceptación:**
- Todos los ejemplos de `docs/api/cientifica.md` §10 producen los resultados esperados.
- Todas las reglas de dominio de §8 se cumplen.
- Cobertura ≥ 80 % en `scientific_engine.py`.

---

### Fase 5 — Motor programador

**Esfuerzo:** M (4–8 h)  
**Estado:** ⏸️ Pendiente  
**Depende de:** Fase 1

**Objetivo:** implementar el `ProgrammerEngine` con aritmética de 32 bits, bases numéricas y operaciones bit a bit (RF-038 a RF-044).

**Actividades:**

- [ ] Crear `app/engines/programmer_engine.py` con las 11 operaciones de `programador.md` §4.1:
  - [ ] `convert`.
  - [ ] `add`, `subtract`, `multiply`, `divide`.
  - [ ] `and`, `or`, `xor`, `not`.
  - [ ] `shift_left`, `shift_right` (aritmético).
- [ ] Implementar aritmética de 32 bits con wrap-around (`& 0xFFFFFFFF`).
- [ ] Implementar conversión de patrón de bits a `signed_value` / `unsigned_value`.
- [ ] Implementar el parseo de operandos según base (`DEC`, `HEX`, `BIN`, `OCT`) con validación de caracteres.
- [ ] Implementar la división truncada hacia cero (`trunc_div`).
- [ ] Generar `representations.DEC/HEX/BIN/OCT` y `bits`.
- [ ] Implementar el campo `expression` (representación legible por operación).
- [ ] Añadir `MathService.evaluate_programmer(operation, **kwargs)`.
- [ ] Escribir pruebas unitarias en `tests/unit/test_programmer_engine.py`:
  - [ ] Cada operación con ejemplos de `programador.md` §11.
  - [ ] Wrap-around (`2147483647 + 1` → `-2147483648`).
  - [ ] Complemento a dos (`-1` → `FFFFFFFF`).
  - [ ] Idempotencia (`DEC → HEX → DEC`).
  - [ ] División truncada (`-7 / 2 = -3`).
  - [ ] Desplazamientos (aritmético sobre negativos).
  - [ ] Validación de caracteres por base (`G` en HEX, `2` en BIN, `8` en OCT).
  - [ ] Shift fuera de rango (`-1`, `32`).
  - [ ] División por cero.

**Entregables:**
- `app/engines/programmer_engine.py`.
- `MathService.evaluate_programmer`.
- Suite de pruebas.

**Criterios de aceptación:**
- Todos los ejemplos de `docs/api/programador.md` §11 producen los resultados esperados.
- La aritmética de 32 bits con wrap-around se comporta correctamente.
- Cobertura ≥ 80 % en `programmer_engine.py`.

---

### Fase 6 — Motor estadístico

**Esfuerzo:** S (2–4 h)  
**Estado:** ⏸️ Pendiente  
**Depende de:** Fase 1

**Objetivo:** implementar el `StatisticsEngine` con las 8 operaciones de estadística descriptiva (RF-069 a RF-076).

**Actividades:**

- [ ] Crear `app/engines/statistics_engine.py` con:
  - [ ] `mean`.
  - [ ] `median`.
  - [ ] `mode` (con `has_mode`, `modes`, `frequency`).
  - [ ] `range` (con `min`, `max`, `range`).
  - [ ] `variance` (poblacional **y** muestral simultáneamente).
  - [ ] `standard_deviation` (poblacional **y** muestral simultáneamente).
  - [ ] `quartiles` (resumen de 5 números + `iqr`).
  - [ ] `percentile` (con parámetro `p`).
- [ ] Implementar el método de interpolación lineal (`inclusive`) para cuartiles y percentiles (§7.2 de `estadistica.md`).
- [ ] Implementar la moda con la definición operativa de `estadistica.md` §7.3 (multimodal con `has_mode`).
- [ ] Validar mínimo de elementos por operación (`n ≥ 2` para `variance` y `standard_deviation`).
- [ ] Añadir `MathService.calculate_statistics(operation, data, p=None)`.
- [ ] Escribir pruebas unitarias en `tests/unit/test_statistics_engine.py`:
  - [ ] Cada operación con ejemplos de `estadistica.md` §9.
  - [ ] Invariantes (`q2 == median`, `q1 <= q2 <= q3`, `P0 = min`, `P100 = max`).
  - [ ] Moda multimodal y sin moda.
  - [ ] Varianza y desviación con ambos valores simultáneos.
  - [ ] Validaciones de mínimo de elementos.
  - [ ] Validaciones de `p` fuera de rango.

**Entregables:**
- `app/engines/statistics_engine.py`.
- `MathService.calculate_statistics`.
- Suite de pruebas.

**Criterios de aceptación:**
- Todos los ejemplos de `docs/api/estadistica.md` §9 producen los resultados esperados.
- Las invariantes estadísticas se cumplen y están cubiertas por pruebas.
- Cobertura ≥ 80 % en `statistics_engine.py`.

---

### Fase 7 — Motor de gráficos

**Esfuerzo:** M (4–8 h)  
**Estado:** ⏸️ Pendiente  
**Depende de:** Fase 1

**Objetivo:** implementar el `GraphEngine` y el `GraphService` que generan coordenadas para múltiples funciones con manejo de discontinuidades (RF-045 a RF-054).

**Actividades:**

- [ ] Crear `app/engines/graph_engine.py` con:
  - [ ] Parseo de AST con variable `x`.
  - [ ] Evaluación en modo `graph` (reutilizando `core/`).
  - [ ] Reutilización de `angle_mode` de `scientific_engine`.
  - [ ] Generación de puntos con `x = x_min + i * step`.
  - [ ] Exclusión de puntos con `NaN`/`Inf`/complejos/errores de dominio.
  - [ ] Detección de asíntotas de `tan` (reutilizando `ScientificEngine`).
  - [ ] Cálculo de `point_count`, `excluded_count`, `expected_total_points`.
- [ ] Crear `app/services/graph_service.py` que orquesta:
  - [ ] Validación de `x_min < x_max`, `step > 0`, `n <= 10000`.
  - [ ] Coordinación de hasta 5 funciones simultáneas.
  - [ ] Generación de la respuesta enriquecida (con `range`, `angle_mode`, `functions`).
- [ ] Escribir pruebas unitarias en `tests/unit/test_graph_engine.py`:
  - [ ] Funciones lineales, cuadráticas, polinómicas.
  - [ ] `1/x` (exclusión en `x = 0`).
  - [ ] `log(x)` (exclusión en `x <= 0`).
  - [ ] `tan(x)` en asíntotas.
  - [ ] Múltiples funciones simultáneas.
  - [ ] `angle_mode = DEG` vs `RAD`.
  - [ ] Invariante `point_count + excluded_count == expected_total_points`.
  - [ ] Límite de puntos (`n > 10000` → error).

**Entregables:**
- `app/engines/graph_engine.py`.
- `app/services/graph_service.py`.
- Suite de pruebas.

**Criterios de aceptación:**
- Todos los ejemplos de `docs/api/graficos.md` §9 producen los resultados esperados.
- La invariante `point_count + excluded_count == expected_total_points` se cumple.
- Cobertura ≥ 80 % en `graph_engine.py` y `graph_service.py`.

---

### Fase 8 — Servicios de conversión y divisas

**Esfuerzo:** L (8–16 h)  
**Estado:** ⏸️ Pendiente  
**Depende de:** Fase 1

**Objetivo:** implementar `CurrencyService` (con caché y fallback) y `ConversionService` (conversión de unidades), cubriendo RF-055 a RF-068.

**Actividades:**

- [ ] Crear `app/services/currency_service.py` con:
  - [ ] Consulta a Mindicador con `requests` y timeout configurable.
  - [ ] Caché en memoria con TTL.
  - [ ] Fallback a caché *stale* si Mindicador falla.
  - [ ] Extracción de indicadores `dolar` y `uf` con sus fechas de referencia.
  - [ ] Método `get_rates()` que devuelve el estado completo.
  - [ ] Método `convert(amount, from_currency, to_currency)`.
- [ ] Crear `app/services/conversion_service.py` con:
  - [ ] Factores de conversión para `length`, `mass`, `area`, `volume`, `speed`, `time`, `digital_storage`.
  - [ ] Fórmulas no lineales para `temperature` con validaciones de dominio (Kelvin ≥ 0, etc.).
  - [ ] Validación de unidades por `unit_type`.
- [ ] Añadir métodos al `MathService` o crear `ConversionService.convert(category, **kwargs)` para orquestar.
- [ ] Escribir pruebas unitarias en `tests/unit/test_currency_service.py`:
  - [ ] Mock de Mindicador con `pytest-mock`.
  - [ ] Caché: consultas dentro y fuera del TTL.
  - [ ] Fallback con caché *stale*.
  - [ ] Fallback sin caché → `ExternalServiceError`.
  - [ ] Timeout simulado.
- [ ] Escribir pruebas unitarias en `tests/unit/test_conversion_service.py`:
  - [ ] Cada tipo de magnitud con ejemplos de `conversiones.md` §7.6.
  - [ ] Temperatura con validaciones de dominio.
  - [ ] Almacenamiento digital con `digital_storage_base: 1000`.
  - [ ] Unidades inválidas por `unit_type`.

**Entregables:**
- `app/services/currency_service.py`.
- `app/services/conversion_service.py`.
- Suite de pruebas con mocks de Mindicador.

**Criterios de aceptación:**
- Todos los ejemplos de `docs/api/conversiones.md` §7.6 producen los resultados esperados.
- La caché respeta TTL y fallback correctamente.
- Los tests de Mindicador no realizan llamadas reales (todo con mocks).
- Cobertura ≥ 80 % en ambos servicios.

---

### Fase 9 — Integración y API REST Flask

**Esfuerzo:** XL (16+ h)  
**Estado:** ⏸️ Pendiente  
**Depende de:** Fases 2–8

**Objetivo:** exponer todos los motores y servicios a través de los Blueprints Flask, con validación, manejo centralizado de errores y respuestas JSON según los contratos de `docs/api/`.

**Actividades:**

- [ ] Refinar `app/__init__.py` con:
  - [ ] Registro de todos los Blueprints.
  - [ ] Inyección de servicios (`MathService`, `GraphService`, `ConversionService`, `CurrencyService`).
  - [ ] Registro de `register_error_handlers(app)`.
  - [ ] Configuración de CORS (restringido).
  - [ ] Cabeceras de seguridad (`after_request`).
  - [ ] Rate limiting (`flask-limiter` o equivalente).
  - [ ] `MAX_CONTENT_LENGTH = 16 * 1024`.
- [ ] Crear `app/api/__init__.py` con `register_blueprints(app, **services)`.
- [ ] Implementar cada Blueprint:
  - [ ] `calculate_routes.py` (`/api/calculate`).
  - [ ] `percentage_routes.py` (`/api/percentage`).
  - [ ] `scientific_routes.py` (`/api/scientific`).
  - [ ] `programmer_routes.py` (`/api/programmer`).
  - [ ] `statistics_routes.py` (`/api/statistics`).
  - [ ] `graph_routes.py` (`/api/graph`).
  - [ ] `conversion_routes.py` (`/api/convert`, `/api/rates`).
  - [ ] `health_routes.py` (`/api/health`).
- [ ] Implementar validación de esquemas (Pydantic o Marshmallow) en `app/api/schemas.py`.
- [ ] Crear `run.py` en la raíz (`from app import create_app; app = create_app(); app.run(debug=True)`).
- [ ] Escribir pruebas de integración en `tests/integration/`:
  - [ ] Cada endpoint con casos válidos e inválidos.
  - [ ] Verificación de códigos HTTP y estructura de envelope.
  - [ ] Verificación de códigos de negocio en respuestas de error.
  - [ ] Verificación de `Content-Type` y cabeceras de seguridad.
  - [ ] Verificación de rate limiting (si aplica).

**Entregables:**
- `app/api/` completo con todos los Blueprints.
- `app/__init__.py` con `create_app()` completo.
- `run.py`.
- Suite de pruebas de integración.

**Criterios de aceptación:**
- Todos los endpoints de `docs/api/vision-general-api.md` §7 responden correctamente.
- Todos los ejemplos de los contratos de API (`calculo.md`, `porcentaje.md`, `cientifica.md`, `programador.md`, `estadistica.md`, `graficos.md`, `conversiones.md`, `salud.md`) se pueden reproducir con `curl` y devuelven lo documentado.
- El backend es completamente utilizable independientemente del frontend.
- Cobertura ≥ 80 % en `api/` y servicios.

---

### Fase 10 — Frontend

**Esfuerzo:** XL (16+ h)  
**Estado:** ⏸️ Pendiente  
**Depende de:** Fase 9

**Objetivo:** construir la interfaz de usuario en HTML5, CSS3 y JavaScript Vanilla que consume la API REST, cubriendo todos los módulos de la V1.

**Actividades:**

#### 10.1. Estructura base

- [ ] Crear `templates/index.html` con la estructura semántica (`<header>`, `<main>`, `<aside>`).
- [ ] Crear `static/css/` con:
  - [ ] `reset.css` o normalización.
  - [ ] `variables.css` (colores, tipografía, tema oscuro/claro).
  - [ ] `layout.css` (grid, responsive).
  - [ ] `components.css` (botones, display, teclado).
  - [ ] `themes.css` (dark/light).
- [ ] Crear `static/js/` con:
  - [ ] `api.js` (cliente HTTP con `fetch`, manejo de errores).
  - [ ] `state.js` (gestión de estado en `sessionStorage`, historial FIFO).
  - [ ] `calculator.js` (lógica de display, teclado virtual).
  - [ ] `keyboard.js` (mapeo de teclado físico).
  - [ ] `modes/` (un archivo por modo: `standard.js`, `percentage.js`, `scientific.js`, `programmer.js`, `statistics.js`, `graph.js`, `conversion.js`).
  - [ ] `main.js` (bootstrap de la app).

#### 10.2. Componentes de interfaz

- [ ] Display principal (expresión y resultado, monoespaciada).
- [ ] Teclado virtual (números, operadores, paréntesis).
- [ ] Selector de modos (pestañas o menú).
- [ ] Panel de funciones científicas (visible en modo científico).
- [ ] Panel de porcentuales (operaciones y formularios).
- [ ] Panel de programador (bases DEC/HEX/BIN/OCT, display de 4 bases simultáneas, `bits`).
- [ ] Panel de estadística (textarea para datos, resultados por operación).
- [ ] Graficador (canvas/SVG + controles de rango y funciones).
- [ ] Panel de conversiones (selector de categoría, unidad origen/destino, valor).
- [ ] Drawer de historial (FIFO de 15 elementos, carga de resultados).
- [ ] Selector de tema (oscuro/claro).

#### 10.3. Integración

- [ ] Conectar todos los modos con `fetch` a los endpoints correspondientes.
- [ ] Manejo de errores (mostrar `error.message` al usuario).
- [ ] Manejo de `ANS` (almacenar en `sessionStorage`, enviar en cada solicitud).
- [ ] Manejo de `stale` en conversiones de divisas (badge visual).
- [ ] Manejo de discontinuidades en el graficador (detectar gaps en `points`).
- [ ] Historial en `sessionStorage` (máx. 15, FIFO, limpieza al cerrar sesión).

#### 10.4. UX / Accesibilidad

- [ ] Responsive design (móvil y escritorio).
- [ ] Foco visible (accesibilidad).
- [ ] Navegación con teclado físico (números, operadores, Enter, Backspace, Escape).
- [ ] Manejo de errores visuales (toasts o paneles de error).
- [ ] Feedback de carga (`loading` mientras se espera respuesta).

#### 10.5. Pruebas manuales

- [ ] Verificar cada modo en Chrome, Firefox, Edge, Safari.
- [ ] Verificar responsive en anchos de 320px, 768px, 1440px.
- [ ] Verificar teclado físico en cada modo.
- [ ] Verificar historial FIFO (llenar a 15, verificar que se descarta el más antiguo).

**Entregables:**
- `templates/index.html`.
- `static/css/` completo.
- `static/js/` completo.
- `static/assets/` (iconos, logos).
- Aplicación funcionalmente completa en `http://127.0.0.1:5000`.

**Criterios de aceptación:**
- Todos los módulos funcionan desde el navegador y consumen la API correctamente.
- La interfaz se adapta a móvil y escritorio.
- Los modos oscuro y claro funcionan.
- El historial persiste en `sessionStorage` con FIFO de 15 elementos.
- El teclado físico funciona en todos los modos.
- Los errores de la API se muestran al usuario de forma comprensible.

---

### Fase 11 — QA, documentación y presentación

**Esfuerzo:** L (8–16 h)  
**Estado:** ⏸️ Pendiente  
**Depende de:** Fase 10

**Objetivo:** preparar ProCalc para su publicación como proyecto de portafolio: pruebas finales, documentación completa, capturas de pantalla, GIF de demostración y actualización del README.

**Actividades:**

#### 11.1. QA final

- [ ] Ejecutar suite completa de pruebas (`pytest`, `pytest --cov`).
- [ ] Verificar cobertura ≥ 80 % en `core/`, `engines/`, `services/`, `api/`.
- [ ] Pruebas de seguridad completas (todos los casos de `tests/security/`).
- [ ] Validación manual de cada módulo con casos borde (división por cero, `ANS` sin valor, `step <= 0`, etc.).
- [ ] Pruebas en múltiples navegadores (Chrome, Firefox, Edge, Safari).
- [ ] Pruebas responsive (móvil, tablet, escritorio).
- [ ] Pruebas de accesibilidad básicas (foco visible, contrastes).
- [ ] Corrección de bugs encontrados.

#### 11.2. Documentación final

- [ ] Revisión final de todos los documentos de `docs/`.
- [ ] Actualización de `README.md` con:
  - [ ] Descripción del proyecto y estado actualizado.
  - [ ] Capturas de pantalla de cada modo.
  - [ ] GIF de demostración (flujo de una operación completa).
  - [ ] Instrucciones de uso por módulo.
  - [ ] Instrucciones de instalación y ejecución.
  - [ ] Enlace a la documentación técnica en `docs/`.
  - [ ] Roadmap actualizado con el estado de cada fase.
  - [ ] Sección de capturas finales con la aplicación en uso.
- [ ] `docs/desarrollo/guia-de-instalacion.md` finalizada.
- [ ] `docs/desarrollo/estrategia-de-pruebas.md` finalizada.
- [ ] Actualizar `hoja-de-ruta.md` con todas las fases marcadas como completadas.

#### 11.3. Recursos visuales para README

Ver §7 de este documento para la estrategia detallada de capturas y demos.

- [ ] Capturas de los modos principales (estándar, porcentual, científico, programador, estadística, gráficos, conversiones).
- [ ] Captura del historial en uso.
- [ ] Captura de los temas (oscuro/claro).
- [ ] GIF de demostración de operación estándar (secuencia: escribir expresión → calcular → ver resultado → agregar al historial).
- [ ] GIF de demostración del graficador (introducir función → ver gráfico).
- [ ] Captura de la respuesta de error controlada (división por cero).

#### 11.4. Presentación final

- [ ] Verificar que el repositorio es clonable y ejecutable en un entorno limpio (clonar en otra carpeta, `pip install -r requirements.txt`, `python run.py`, probar la app).
- [ ] Revisar que el `.gitignore` excluye archivos temporales y `venv/`.
- [ ] Revisar que `requirements.txt` está actualizado.
- [ ] Revisar que no hay secretos hardcodeados.
- [ ] Verificar el historial de Git (commits atómicos, mensajes claros).
- [ ] Redactar presentación del proyecto (para LinkedIn, portafolio, etc.).

**Entregables:**
- Suite completa de pruebas pasando.
- Documentación técnica finalizada.
- `README.md` completo con capturas y GIFs.
- `hoja-de-ruta.md` actualizada.
- Repositorio listo para presentación.

**Criterios de aceptación:**
- El proyecto se ejecuta desde cero en un entorno limpio.
- La documentación cubre instalación, uso, arquitectura y decisiones técnicas.
- El README incluye capturas visuales del resultado final.
- Todas las fases de `hoja-de-ruta.md` están marcadas como completadas.

---

## 6. Hitos (Milestones)

Los siguientes hitos marcan progreso verificable entre fases:

| Hito | Descripción | Fase |
|---|---|---|
| **M0** | Documentación de Fase 0 completa | Fase 0 |
| **M1** | Núcleo matemático seguro (`core/`) operativo con pruebas | Fase 1 |
| **M2** | Motor estándar funcional con pruebas | Fase 2 |
| **M3** | Motor porcentual funcional con `Decimal` | Fase 3 |
| **M4** | Motor científico funcional con trigonometría y complejos | Fase 4 |
| **M5** | Motor programador con aritmética de 32 bits | Fase 5 |
| **M6** | Motor estadístico funcional | Fase 6 |
| **M7** | Motor de gráficos con discontinuidades | Fase 7 |
| **M8** | Servicios de conversión y divisas con caché | Fase 8 |
| **M9** | Backend utilizable end-to-end vía API REST | Fase 9 |
| **M10** | Frontend completo conectado al backend | Fase 10 |
| **M11** | Proyecto presentable como portafolio | Fase 11 |

## 7. Estrategia de recursos visuales (capturas y demos)

Los recursos visuales son **parte integral del proyecto**, no un añadido. Un portafolio con capturas claras y un GIF de demostración tiene un impacto desproporcionado en la percepción de calidad. Por ello, en la Fase 11 se reserva una sección dedicada a la producción de estos recursos, que se incorporarán al `README.md`.

### 7.1. Ubicación de los recursos

```text
docs/
└── assets/
    ├── screenshots/
    │   ├── 01-standard-mode.png
    │   ├── 02-percentage-mode.png
    │   ├── 03-scientific-mode.png
    │   ├── 04-programmer-mode.png
    │   ├── 05-statistics-mode.png
    │   ├── 06-graph-mode.png
    │   ├── 07-conversion-mode.png
    │   ├── 08-history-drawer.png
    │   ├── 09-theme-light.png
    │   ├── 10-error-handling.png
    │   └── 11-mobile-responsive.png
    └── demos/
        ├── demo-standard.gif
        └── demo-graph.gif
```

Los archivos se referencian desde el `README.md` con rutas relativas (`docs/assets/screenshots/01-standard-mode.png`).

### 7.2. Capturas requeridas

| ID | Captura | Contenido | Fase |
|---|---|---|---|
| 01 | Modo estándar | Display con expresión `2 + 3 * 4`, resultado `14`, teclado visible | 11 |
| 02 | Modo porcentual | Formulario de descuento (`amount=50000, percentage=40`) con resultado `30000` | 11 |
| 03 | Modo científico | Expresión `sin(30)` en DEG con resultado `0.5`, panel de funciones visible | 11 |
| 04 | Modo programador | Panel de 4 bases simultáneas con valor `255 DEC → FF HEX → 11111111 BIN → 377 OCT` y patrón de 32 bits | 11 |
| 05 | Modo estadística | Array `[1,2,3,4,5]` con media `3.0`, varianza poblacional `2.0` y muestral `2.5` | 11 |
| 06 | Modo gráficos | Parábola `x^2` y seno `sin(x)` graficados en el mismo canvas | 11 |
| 07 | Modo conversiones | Conversión `100 USD → CLP` con `rate_used` y `rate_reference_date` visibles | 11 |
| 08 | Historial | Drawer lateral con 5–10 entradas de cálculos recientes | 11 |
| 09 | Tema claro | Vista del modo estándar en tema claro (contraste con el oscuro) | 11 |
| 10 | Manejo de errores | Mensaje de error en UI: `10 / 0` → `"División por cero."` | 11 |
| 11 | Responsive móvil | Vista del modo estándar en viewport de 375×667 | 11 |

### 7.3. GIFs de demostración

| ID | GIF | Duración | Contenido |
|---|---|---|---|
| demo-standard | Flujo estándar | 5–8 s | Escribir `2 + 3 * 4` → Enter → ver resultado → historial se actualiza |
| demo-graph | Flujo gráficos | 5–8 s | Seleccionar modo gráficos → introducir `x^2` → ajustar rango → ver gráfico |

**Formato recomendado:** GIF animado, resolución 1280×720 (o 1920×1080 si el tamaño del archivo lo permite), duración 5–8 s, loop infinito, archivo < 3 MB.

**Herramienta sugerida:** `LICEcap`, `Peek` (Linux), `Kap` (macOS), o `OBS` con conversión a GIF.

### 7.4. Actualización del README

El `README.md` se actualizará en la Fase 11 con las siguientes secciones:

1.  **Encabezado** con logo y descripción breve.
2.  **Capturas de pantalla** (galería de 4–6 capturas principales).
3.  **GIF de demostración** (uno solo, el flujo estándar).
4.  **Tabla de contenidos**.
5.  **Descripción del proyecto** (resumen del README actual).
6.  **Características principales** (por módulo, con captura o GIF de apoyo).
7.  **Stack tecnológico** (con badges).
8.  **Instalación y ejecución** (referencia a `docs/desarrollo/guia-de-instalacion.md`).
9.  **Uso** (por módulo, con ejemplos de captura o texto).
10. **Arquitectura** (diagrama Mermaid + enlace a `docs/arquitectura/`).
11. **Documentación** (enlace a `docs/`).
12. **Roadmap** (fases completadas y estado actual).
13. **Contribuir / Contacto / Licencia** (si aplica).

## 8. Convenciones de progreso

- **Actualización de checkboxes:** al completar una actividad, marcar `[x]` en este documento y hacer commit (`docs: update roadmap - phase X progress`).
- **Estado de fase:** cada fase tiene un estado que se actualiza en este documento:
  - `⏸️ Pendiente` — no iniciada.
  - `🟡 En progreso` — iniciada, no completada.
  - `✅ Completada` — todas las actividades y criterios cumplidos.
  - `⚠️ Bloqueada` — hay un bloqueo identificado (documentar en una nota al pie de la fase).
- **Notas de desvío:** si una fase requiere más esfuerzo del estimado, o si se toman decisiones nuevas durante la implementación, se documentan en una subsección `Notas` dentro de la fase.
- **Refinamiento del roadmap:** si surge una nueva actividad no prevista, se añade a la fase correspondiente y se documenta en el historial de cambios.

## 9. Riesgos y mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|:---:|:---:|---|
| Mindicador cambia su formato de respuesta | Media | Medio | Tests con mocks aíslan la dependencia; `CurrencyService` centraliza la extracción; documentado en `conversiones.md` §8.5. |
| `flask-limiter` u otra dependencia no compatible con Python 3.12 | Baja | Medio | Verificar compatibilidad antes de instalar; alternativa: rate limiting manual en `before_request`. |
| Complejidad del parser AST excede lo previsto | Media | Medio | Fase 1 tiene esfuerzo M; si excede, dividir en sub-fases (parseo + evaluación). |
| Frontend subestimado (XL puede quedarse corto) | Alta | Alto | Considerar dividir Fase 10 en sub-fases (10.1 estructura, 10.2 componentes, 10.3 integración). |
| Cobertura de pruebas insuficiente | Media | Medio | Pruebas se escriben junto al código (no post-facto); `pytest --cov` en cada fase. |
| Regresión por cambios en `core/` durante fases posteriores | Baja | Alto | Suite de pruebas de `core/` se ejecuta en cada fase; cambios a `core/` requieren justificación y nueva validación. |

## 10. Referencias

- `README.md` (visión general y alcance V1)
- `docs/requisitos/requisitos-funcionales.md`
- `docs/requisitos/requisitos-no-funcionales.md`
- `docs/requisitos/especificacion-matematica.md`
- `docs/arquitectura/estructura-del-proyecto.md`
- `docs/arquitectura/arquitectura-del-sistema.md`
- `docs/arquitectura/arquitectura-del-backend.md`
- `docs/api/vision-general-api.md`
- `docs/desarrollo/estrategia-de-pruebas.md`
- `docs/desarrollo/guia-de-instalacion.md`

## 11. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición del plan operativo de Fase 0 a Fase 11 con estrategia backend-first, actividades con checkboxes de progreso, entregables, criterios de aceptación, hitos, estrategia de recursos visuales (capturas y GIFs para README) y matriz de riesgos. |