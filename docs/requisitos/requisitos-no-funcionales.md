# Requisitos No Funcionales — ProCalc

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Requisitos No Funcionales |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-11 |
| **Última actualización** | 2026-12-11 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define los requisitos no funcionales (RNF) de la primera versión (V1) de **ProCalc**. Mientras que los requisitos funcionales describen *qué* hace el sistema, los requisitos no funcionales describen *cómo* lo hace, estableciendo criterios de calidad, restricciones técnicas y estándares de arquitectura.

Estos requerimientos garantizan que ProCalc sea seguro, preciso, mantenible, rápido y fácil de extender en el futuro.

## 3. Convenciones

- **RNF-XX**: Identificador del Requisito No Funcional (numeración correlativa de dos dígitos).
- **CA-RNF-XX.Y**: Criterio de Aceptación asociado al requisito `RNF-XX`.
- Todos los requisitos aquí descritos son de cumplimiento obligatorio para la V1.

---

## 4. Requisitos No Funcionales

### 4.1. RNF-01 — Seguridad

El sistema debe garantizar que la entrada de los usuarios no comprometa la integridad del servidor ni permita la ejecución de código arbitrario.

**Especificaciones:**
- **Prohibición de `eval()` y `exec()`:** Queda estrictamente prohibido el uso de estas funciones nativas de Python para evaluar expresiones.
- **Uso de AST:** Toda expresión matemática debe ser parseada utilizando el módulo `ast` de Python.
- **Lista Blanca (Whitelist):** Solo se permitirán nodos AST relacionados con matemáticas (ej. `ast.Expression`, `ast.BinOp`, `ast.UnaryOp`, `ast.Call`, `ast.Name`, `ast.Constant`).
- **Prevención de acceso a atributos:** Se debe bloquear el nodo `ast.Attribute` para evitar ataques de tipo *sandbox escape* (ej. `().__class__.__bases__`).

**Criterios de Aceptación:**
- CA-RNF-01.1: El código fuente no contiene las funciones `eval` ni `exec`.
- CA-RNF-01.2: Una expresión maliciosa (ej. `__import__('os').system('ls')`) es rechazada con un error controlado.
- CA-RNF-01.3: Las funciones permitidas están limitadas a un diccionario explícito de operaciones matemáticas seguras.

### 4.2. RNF-02 — Precisión Numérica

El sistema debe manejar los números de manera adecuada según el contexto (financiero vs. científico) para evitar errores de redondeo.

**Especificaciones:**
- **Operaciones financieras (divisas, porcentajes):** Deben usar el módulo `decimal.Decimal` para evitar errores de punto flotante (ej. `0.1 + 0.2`).
- **Operaciones científicas:** Pueden usar `float` de Python para aprovechar las funciones de la librería `math`.
- **Redondeo:** Se debe definir una regla de redondeo explícita (ej. `ROUND_HALF_UP`) para las operaciones financieras.
- **Formato de salida:** Los resultados deben formatearse de manera consistente, limitando la cantidad de decimales mostrados según la configuración de la calculadora.

**Criterios de Aceptación:**
- CA-RNF-02.1: El cálculo `0.1 + 0.2` en modo financiero devuelve exactamente `0.3`, no `0.30000000000000004`.
- CA-RNF-02.2: La conversión de divisas respeta la precisión establecida (ej. 2 decimales para CLP/USD).
- CA-RNF-02.3: La API expone en el JSON la naturaleza del tipo de dato devuelto cuando sea relevante.

### 4.3. RNF-03 — Rendimiento y Límites

El sistema debe protegerse contra expresiones excesivamente complejas o bucles infinitos generados por el usuario.

**Especificaciones:**
- **Límite de longitud:** Las expresiones de texto no deben superar los 500 caracteres.
- **Límite de anidación:** El árbol AST no debe superar una profundidad de 50 nodos.
- **Límite de evaluación:** El tiempo máximo de procesamiento para una solicitud matemática es de 1 segundo.
- **Límite en gráficos:** La generación de coordenadas no debe superar los 10.000 puntos por función.
- **Límite en factoriales/exponentes:** El motor debe rechazar factoriales mayores a 1000 y exponentes que generen números gigantescos de forma inmediata.

**Criterios de Aceptación:**
- CA-RNF-03.1: Una expresión con 10.000 paréntesis anidados es rechazada antes de colapsar el servidor.
- CA-RNF-03.2: Una solicitud a `/api/graph` con un `step` muy pequeño que genere 1.000.000 de puntos es rechazada o truncada al límite establecido.
- CA-RNF-03.3: La evaluación de `9^9^9` devuelve un error controlado por exceder límites computacionales.

### 4.4. RNF-04 — Modularidad y Arquitectura

El sistema debe estar diseñado con bajo acoplamiento y alta cohesión, facilitando el reemplazo o la ampliación de sus componentes.

**Especificaciones:**
- **Independencia del motor:** Las clases en `app/engines/` y `app/core/` no deben importar `flask`. Deben ser Python puro.
- **Patrón Application Factory:** La instancia de Flask debe ser creada mediante una función `create_app()` en `app/__init__.py`.
- **Blueprints:** Las rutas de la API deben estar organizadas por módulos funcionales utilizando Blueprints.

**Criterios de Aceptación:**
- CA-RNF-04.1: Es posible ejecutar pruebas unitarias a los motores matemáticos sin levantar el servidor web.
- CA-RNF-04.2: Un cambio en la interfaz de la API (capa `api/`) no afecta la lógica interna del motor (`engines/`).
- CA-RNF-04.3: La estructura de directorios refleja la separación de responsabilidades definida en la arquitectura.

### 4.5. RNF-05 — Mantenibilidad

El código debe ser legible, documentado y fácil de mantener a largo plazo.

**Especificaciones:**
- **PEP 8:** Todo el código Python debe seguir la guía de estilo PEP 8.
- **Type Hints:** Las funciones públicas deben incluir anotaciones de tipos (Type Hinting).
- **Docstrings:** Uso de formato estándar (ej. Google Style) para documentar módulos, clases y funciones.
- **Git:** Uso de Conventional Commits y ramas descriptivas.

**Criterios de Aceptación:**
- CA-RNF-05.1: La base de código no contiene código muerto o comentarios obsoletos.
- CA-RNF-05.2: Todos los módulos principales cuentan con docstrings descriptivos.
- CA-RNF-05.3: El historial de Git refleja commits atómicos y con mensajes claros.

### 4.6. RNF-06 — Testing y Calidad

El sistema debe contar con una suite de pruebas automatizadas robusta que asegure la regresión.

**Especificaciones:**
- **Framework:** Uso de `pytest`.
- **Cobertura:** Objetivo mínimo de cobertura de código del 80% para los motores matemáticos.
- **Pruebas de Seguridad:** Obligatorio incluir pruebas que intenten inyectar código malicioso.
- **Aislamiento:** Las pruebas de integración no deben realizar peticiones reales a Mindicador (uso de mocks).

**Criterios de Aceptación:**
- CA-RNF-06.1: El comando `pytest` se ejecuta sin errores en un entorno limpio.
- CA-RNF-06.2: Los motores matemáticos tienen pruebas unitarias para casos límite (ej. división por cero, factorial de negativos).
- CA-RNF-06.3: Las solicitudes a APIs externas están mockeadas en el entorno de pruebas.

### 4.7. RNF-07 — Disponibilidad y Resiliencia

El sistema debe manejar adecuadamente las fallas de servicios de terceros.

**Especificaciones:**
- **Manejo de Timeouts:** Las peticiones a Mindicador deben tener un timeout explícito (ej. 3 segundos).
- **Fallback:** Si falla la API de divisas, el sistema debe devolver datos en caché si están disponibles, informando la fecha de esos datos.
- **Códigos HTTP:** Uso correcto de códigos de estado (200, 400, 404, 500, 503).

**Criterios de Aceptación:**
- CA-RNF-07.1: Si el servicio externo cae, la aplicación no lanza un error 500, sino un error controlado indicando la falta de conexión.
- CA-RNF-07.2: La información entregada desde caché incluye un flag o mensaje que indica que los datos podrían no estar actualizados en tiempo real.

### 4.8. RNF-08 — Usabilidad (Interfaz de Usuario)

La interfaz debe ser intuitiva, accesible y agradable a la vista.

**Especificaciones:**
- **Temas:** Soporte para tema oscuro (por defecto) y tema claro.
- **Tipografía:** Fuentes sans-serif para la interfaz y monoespaciadas para los resultados y el display.
- **Responsive Design:** La interfaz debe adaptarse a pantallas de escritorio y dispositivos móviles.
- **Teclado:** Soporte completo para operar la calculadora usando el teclado físico (números, operadores, `Enter`, `Backspace`, `Escape`).

**Criterios de Aceptación:**
- CA-RNF-08.1: La aplicación es funcional y no presenta desbordamientos visuales en pantallas de 320px de ancho.
- CA-RNF-08.2: El foco (focus) es visible al navegar con la tecla `Tab`.
- CA-RNF-08.3: Presionar `Enter` en el teclado físico ejecuta el cálculo actual.

### 4.9. RNF-09 — Compatibilidad

La aplicación debe funcionar correctamente en los principales navegadores modernos.

**Especificaciones:**
- **Navegadores:** Soporte garantizado para las últimas 2 versiones de Chrome, Firefox, Edge y Safari.
- **Frontend:** Uso de estándares web nativos (HTML5, CSS3, ES6+). No se requiere transpilador (Webpack/Babel) para la V1.
- **Backend:** Python 3.12 o superior.

**Criterios de Aceptación:**
- CA-RNF-09.1: El uso de `fetch` en JS maneja correctamente los errores de red.
- CA-RNF-09.2: La aplicación no depende de librerías de frontend pesadas (como React o Angular) para funcionar.

### 4.10. RNF-10 — Extensibilidad

El sistema debe estar preparado para incorporar las futuras expansiones (SymPy, derivadas, etc.) sin reescribir la base.

**Especificaciones:**
- **Registro de Endpoints:** Los Blueprints deben permitir añadir nuevos endpoints de forma sencilla.
- **Motores desacoplados:** La incorporación de un nuevo motor (ej. `algebraic_engine.py`) debe requerir solo la creación del archivo y su registro en las rutas.
- **Configuración centralizada:** Los parámetros como TTL de caché o límites de seguridad deben residir en `app/config.py`.

**Criterios de Aceptación:**
- CA-RNF-10.1: La creación de un nuevo modo de cálculo no requiere modificar el código de los motores existentes.
- CA-RNF-10.2: La configuración de límites y TTL se lee desde variables de entorno o desde `config.py`.

---

## 5. Matriz de Trazabilidad (RNF vs Arquitectura)

| RNF | Componente principal afectado | Fase del Roadmap |
|---|---|---|
| RNF-01 Seguridad | `core/expression_parser.py`, `core/math_evaluator.py` | Fase 1 |
| RNF-02 Precisión | `core/precision.py`, `engines/percentage_engine.py` | Fase 1 y 3 |
| RNF-03 Rendimiento | `core/validators.py`, `engines/graph_engine.py` | Fase 1 y 6 |
| RNF-04 Modularidad | Estructura completa del proyecto | Fase 0 y 8 |
| RNF-05 Mantenibilidad | Todo el código backend | Fases 1-8 |
| RNF-06 Testing | Directorio `tests/` | Fases 1-10 |
| RNF-07 Disponibilidad | `services/currency_service.py` | Fase 7 |
| RNF-08 Usabilidad | `templates/`, `static/` | Fase 9 |
| RNF-09 Compatibilidad | `static/js/`, `static/css/` | Fase 9 |
| RNF-10 Extensibilidad | Arquitectura Flask (Blueprints) | Fase 8 |

## 6. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-11 | Jonathan (joonathan-94) | Creación inicial del documento. Expansión de los 10 RNF base del README con criterios de aceptación verificables y matriz de trazabilidad. |