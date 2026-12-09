# 🧮 ProCalc — Calculadora Web Híbrida

> **Una calculadora web modular, segura y extensible, diseñada para resolver operaciones matemáticas cotidianas y científicas, cálculos porcentuales, conversiones, operaciones de programación y representación gráfica de funciones.**

ProCalc es un proyecto personal de desarrollo de software enfocado en Python, arquitectura de aplicaciones, diseño de APIs RESTful, procesamiento seguro de expresiones matemáticas y desarrollo frontend con tecnologías web nativas.

El proyecto tiene un doble propósito: servir como herramienta de cálculo para uso cotidiano y como proyecto de aprendizaje y portafolio, aplicando buenas prácticas de ingeniería de software durante todo su desarrollo.

---

## 1. Visión general

ProCalc busca combinar la simplicidad de una calculadora tradicional con las capacidades de una herramienta matemática más avanzada.

La aplicación contará con diferentes módulos especializados que permitirán realizar desde operaciones aritméticas sencillas hasta cálculos científicos, estadísticos, conversiones numéricas y representación gráfica de funciones.

A diferencia de una calculadora tradicional ejecutada completamente en el navegador, ProCalc utilizará una arquitectura cliente-servidor:

- **Backend:** Python y Flask para el procesamiento matemático, validaciones, servicios y exposición de APIs REST.
- **Frontend:** HTML5, CSS3 y JavaScript Vanilla para la interfaz, interacción y visualización de resultados.
- **Motor matemático:** evaluación segura de expresiones mediante AST y motores especializados por categoría.
- **Testing:** pruebas automatizadas con pytest para validar operaciones, seguridad, precisión e integración.

### Objetivos del proyecto

1. Desarrollar una calculadora modular capaz de resolver operaciones matemáticas básicas y avanzadas.
2. Implementar un motor de evaluación de expresiones matemáticas seguro, sin utilizar `eval()` ni `exec()`.
3. Incorporar funcionalidades especializadas para porcentajes, matemáticas científicas, estadística y programación.
4. Implementar un graficador matemático para representar funciones mediante coordenadas generadas desde Python.
5. Desarrollar servicios de conversión de divisas y unidades.
6. Aplicar arquitectura desacoplada, separación de responsabilidades y buenas prácticas de desarrollo.
7. Implementar pruebas automatizadas desde las primeras etapas.
8. Construir una aplicación funcional y documentada que pueda presentarse como proyecto de portafolio.

## 2. Alcance funcional

El desarrollo se organizará en dos niveles: funcionalidades contempladas para la primera versión (V1) y futuras expansiones.

### 2.1. Funcionalidades de la primera versión (V1)

#### 01. Calculadora estándar

Orientada a operaciones cotidianas y cálculos generales.

- Operaciones aritméticas: suma, resta, multiplicación y división.
- Operaciones combinadas y expresiones anidadas.
- Paréntesis y precedencia matemática.
- Números negativos y decimales.
- Potencias y raíces.
- Operaciones de módulo y resto.
- Constantes matemáticas.
- Variable `ANS` para recuperar el último resultado.
- Notación científica.
- Control de errores matemáticos.

#### 02. Calculadora porcentual

Módulo especializado para resolver diferentes escenarios de cálculo porcentual.

- Calcular un porcentaje de una cantidad.
- Aplicar descuentos.
- Aplicar incrementos y recargos.
- Calcular diferencias porcentuales.
- Calcular variaciones entre dos cantidades.
- Obtener el valor original antes de un descuento o incremento.
- Aplicar porcentajes sucesivos.
- Resolver operaciones porcentuales combinadas.

**Ejemplos de resultados esperados:**

| Operación | Resultado |
|---|---:|
| 40% de 50.000 | 20.000 |
| 50.000 con 40% de descuento | 30.000 |
| 50.000 con 19% de incremento | 59.500 |
| Variación de 40.000 a 50.000 | +25% |
| Precio final 30.000 después de 40% de descuento | 50.000 |

El comportamiento del operador `%` se definirá explícitamente para diferenciar el resto de una división de los cálculos porcentuales.

#### 03. Calculadora científica

Orientada a operaciones matemáticas de mayor complejidad.

- Funciones trigonométricas: `sin`, `cos` y `tan`.
- Funciones trigonométricas inversas.
- Funciones hiperbólicas y sus inversas.
- Selector de grados y radianes (`DEG` / `RAD`).
- Logaritmos: `log`, `ln` y logaritmos de base arbitraria.
- Funciones exponenciales.
- Potencias y raíces de cualquier índice.
- Factoriales.
- Permutaciones y combinaciones.
- Constantes matemáticas como π y e.
- Valor absoluto.
- Redondeos y funciones auxiliares.
- Números complejos.
- Notación científica.

#### 04. Calculadora programador

Orientada a operaciones con sistemas numéricos y lógica binaria.

- Conversión entre bases DEC, HEX, BIN y OCT.
- Representación simultánea del número en las cuatro bases.
- Operaciones aritméticas con enteros.
- Operadores bit a bit: AND, OR, XOR y NOT.
- Desplazamientos de bits (`<<` y `>>`).
- Representación de números negativos.
- Validación de caracteres según la base seleccionada.

#### 05. Graficador matemático

Permite introducir funciones matemáticas y visualizar su representación gráfica.

- Ingreso de expresiones mediante la variable `x`.
- Representación de funciones lineales.
- Funciones cuadráticas y polinómicas.
- Funciones exponenciales y logarítmicas.
- Funciones trigonométricas.
- Configuración de intervalos del eje X.
- Generación de coordenadas mediante evaluación numérica.
- Visualización de puntos y coordenadas.
- Representación simultánea de múltiples funciones.
- Manejo de discontinuidades y valores indefinidos.

El backend será responsable de interpretar y evaluar las funciones de forma segura, generando los conjuntos de coordenadas que posteriormente consumirá el frontend.

La tecnología de visualización se definirá durante la fase de frontend, evaluando alternativas como Chart.js o SVG nativo.

#### 06. Conversor de divisas chilenas

Integración con indicadores económicos de Chile.

- Peso chileno (CLP).
- Dólar estadounidense (USD).
- Unidad de Fomento (UF).
- Conversiones bidireccionales.
- Consulta de indicadores mediante Mindicador.
- Caché en memoria con TTL.
- Registro de fecha de actualización.
- Respaldo ante fallos de conexión.

Los valores deberán mostrar su fuente y fecha de referencia. Se considerará que los indicadores publicados no necesariamente representan cotizaciones bursátiles en tiempo real.

#### 07. Conversor de unidades

Conversión entre diferentes unidades de medida.

- Longitud.
- Masa y peso.
- Temperatura.
- Superficie.
- Volumen.
- Velocidad.
- Tiempo.
- Almacenamiento digital.

#### 08. Estadística descriptiva

Herramientas para analizar conjuntos de datos numéricos.

- Media aritmética.
- Mediana.
- Moda.
- Rango.
- Varianza poblacional y muestral.
- Desviación estándar poblacional y muestral.
- Cuartiles.
- Percentiles.

### 2.2. Futuras expansiones

Las siguientes funcionalidades quedan fuera del alcance inicial de V1, pero se contemplan como posibilidades de crecimiento:

- Integración de SymPy para matemáticas simbólicas.
- Simplificación algebraica.
- Resolución simbólica de ecuaciones.
- Derivadas e integrales.
- Límites y series matemáticas.
- Sistemas de ecuaciones.
- Matrices y determinantes.
- Vectores y álgebra lineal.
- Análisis avanzado de funciones y gráficos.
- Historial persistente de cálculos.
- Exportación de resultados.

La arquitectura deberá facilitar la incorporación de estos módulos sin necesidad de reestructurar completamente el proyecto.

---

## 3. Stack tecnológico

| Tecnología | Responsabilidad |
|---|---|
| Python 3.12+ | Lógica matemática y procesamiento backend |
| Flask | Framework backend y API REST |
| AST | Análisis seguro de expresiones |
| math / cmath | Funciones matemáticas |
| Decimal | Precisión decimal y operaciones financieras |
| statistics | Estadística descriptiva |
| requests | Consumo de servicios externos |
| pytest | Pruebas automatizadas |
| coverage | Medición de cobertura de pruebas |
| HTML5 | Estructura de la interfaz |
| CSS3 | Diseño y presentación |
| JavaScript ES6+ | Interactividad y comunicación con la API |
| Fetch API | Consumo de endpoints REST |
| sessionStorage | Historial temporal |
| Git / GitHub | Control de versiones |

Las dependencias adicionales se incorporarán cuando sean necesarias y estarán documentadas en `requirements.txt`.

---

## 4. Arquitectura del proyecto

ProCalc utilizará una arquitectura modular con separación de responsabilidades entre la capa de API, los componentes centrales de procesamiento, los motores matemáticos y los servicios externos.

### 4.1. Estructura de directorios propuesta

```text
ProCalc/
│
├── app/
│   ├── __init__.py
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── calculate_routes.py
│   │   ├── percentage_routes.py
│   │   ├── scientific_routes.py
│   │   ├── programmer_routes.py
│   │   ├── graph_routes.py
│   │   └── conversion_routes.py
│   │
│   ├── core/
│   │   ├── expression_parser.py
│   │   ├── math_evaluator.py
│   │   ├── precision.py
│   │   ├── validators.py
│   │   └── exceptions.py
│   │
│   ├── engines/
│   │   ├── standard_engine.py
│   │   ├── percentage_engine.py
│   │   ├── scientific_engine.py
│   │   ├── programmer_engine.py
│   │   ├── statistics_engine.py
│   │   └── graph_engine.py
│   │
│   ├── services/
│   │   ├── math_service.py
│   │   ├── currency_service.py
│   │   ├── conversion_service.py
│   │   └── graph_service.py
│   │
│   └── config.py
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── security/
│
├── docs/
│   ├── requirements/
│   ├── architecture/
│   ├── api/
│   └── development/
│
├── static/
│   ├── css/
│   ├── js/
│   └── assets/
│
├── templates/
│   └── index.html
│
├── .gitignore
├── requirements.txt
├── run.py
└── README.md
```

La estructura es una referencia de organización. Los directorios y archivos se crearán progresivamente según las necesidades de cada fase.

### 4.2. Responsabilidades principales

| Componente | Responsabilidad |
|---|---|
| Expression Parser | Analizar y validar expresiones matemáticas |
| Math Evaluator | Evaluar expresiones mediante operaciones permitidas |
| Precision | Controlar precisión y redondeos |
| Validators | Validar entradas y parámetros |
| Standard Engine | Resolver operaciones aritméticas |
| Percentage Engine | Resolver cálculos porcentuales |
| Scientific Engine | Ejecutar funciones científicas |
| Programmer Engine | Conversiones y operaciones bit a bit |
| Statistics Engine | Calcular estadísticas descriptivas |
| Graph Engine | Evaluar funciones y generar coordenadas |
| Math Service | Coordinar operaciones matemáticas |
| Currency Service | Obtener indicadores económicos y gestionar caché |
| Conversion Service | Ejecutar conversiones de unidades |
| API | Exponer las funcionalidades mediante HTTP |

### 4.3. Arquitectura Flask

La aplicación utilizará el patrón **Application Factory** para crear instancias configurables de Flask.

Se utilizarán Blueprints para organizar los endpoints por responsabilidad y facilitar las pruebas y el mantenimiento.

Los motores matemáticos no dependerán de Flask ni de la interfaz visual. Cada componente deberá poder ejecutarse y probarse de manera independiente.

---

## 5. Seguridad y procesamiento matemático

Uno de los principales objetivos técnicos de ProCalc es implementar un evaluador de expresiones matemáticas seguro.

Se utilizará el módulo `ast` de Python para analizar las expresiones y permitir exclusivamente las estructuras matemáticas definidas.

No se utilizarán `eval()` ni `exec()`.

### Medidas de seguridad previstas

- Lista blanca de operadores y nodos AST.
- Lista blanca de funciones matemáticas.
- Validación de expresiones.
- Restricciones de longitud y profundidad.
- Límites para exponentes y factoriales.
- Control del número de argumentos.
- Límites de procesamiento.
- Validación de dominios matemáticos.
- Manejo de división por cero.
- Control de resultados infinitos y no representables.
- Validación de entradas recibidas por la API.
- Restricciones sobre cantidad de puntos generados por el graficador.

El objetivo es impedir que las expresiones introducidas por los usuarios puedan ejecutar código arbitrario o consumir recursos excesivos.

---

## 6. Precisión numérica

Se diferenciará el tratamiento numérico según la naturaleza de cada operación.

- `float`: operaciones científicas que requieran funciones matemáticas de punto flotante.
- `Decimal`: operaciones financieras y cálculos que necesiten control decimal.
- `complex`: operaciones con números complejos.
- `int`: operaciones con enteros y sistemas numéricos.

Se definirán reglas específicas para:

- Precisión decimal.
- Redondeos.
- Presentación de resultados.
- Conversión entre tipos numéricos.
- Valores especiales.
- Resultados no representables.

No se mezclarán tipos numéricos arbitrariamente. Cada motor deberá definir y documentar sus reglas de entrada, procesamiento y salida.

---

## 7. Contratos de API

La comunicación entre frontend y backend se realizará mediante solicitudes HTTP y respuestas JSON.

### 7.1. Endpoints previstos

| Endpoint | Método | Responsabilidad |
|---|---|---|
| `/api/health` | GET | Verificar estado de la aplicación |
| `/api/calculate` | POST | Operaciones estándar |
| `/api/percentage` | POST | Cálculos porcentuales |
| `/api/scientific` | POST | Funciones científicas |
| `/api/programmer` | POST | Operaciones de programación |
| `/api/statistics` | POST | Estadística descriptiva |
| `/api/graph` | POST | Evaluación de funciones y generación de coordenadas |
| `/api/convert` | POST | Conversión de unidades y divisas |
| `/api/rates` | GET | Indicadores económicos |

Los contratos definitivos, validaciones, parámetros y respuestas se documentarán durante la fase de diseño de API.

### 7.2. Ejemplo: POST /api/calculate

**Request JSON:**

```json
{
    "expression": "1500000 / 985.5",
    "mode": "standard"
}
```

**Response JSON ilustrativo:**

```json
{
    "status": "success",
    "data": {
        "expression": "1500000 / 985.5",
        "result": 1522.07
    }
}
```

### 7.3. Ejemplo: POST /api/percentage

**Request JSON:**

```json
{
    "operation": "discount",
    "amount": 50000,
    "percentage": 40
}
```

**Response JSON ilustrativo:**

```json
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

### 7.4. Ejemplo: POST /api/graph

**Request JSON:**

```json
{
    "functions": ["x**2"],
    "x_min": -10,
    "x_max": 10,
    "step": 0.1
}
```

**Response JSON ilustrativo:**

```json
{
    "status": "success",
    "data": {
        "functions": [
            {
                "expression": "x**2",
                "points": [
                    {"x": -2, "y": 4},
                    {"x": -1, "y": 1},
                    {"x": 0, "y": 0}
                ]
            }
        ]
    }
}
```

Los ejemplos representan el comportamiento esperado y podrán ajustarse durante la especificación técnica.

---

## 8. Integraciones externas

### 8.1. Mindicador

Se utilizará la API pública de Mindicador:

https://mindicador.cl/api

El servicio permitirá consultar indicadores económicos chilenos, inicialmente dólar y UF.

Características:

- Consulta mediante HTTP.
- Uso de `requests`.
- Timeout de conexión.
- Caché en memoria.
- TTL inicial de 3600 segundos.
- Respaldo mediante último valor disponible.
- Identificación de la fuente.
- Registro de fecha de actualización.
- Manejo de errores externos.

La disponibilidad de indicadores y su fecha de publicación deberán reflejarse correctamente en la respuesta de la API.

### 8.2. Conversión de unidades

Las conversiones de unidades se implementarán inicialmente mediante factores de conversión y reglas matemáticas internas, sin depender de servicios externos.

Se priorizará que las conversiones sean verificables, consistentes y fáciles de ampliar.

---

## 9. Experiencia de usuario y frontend

El frontend se desarrollará una vez finalizadas las fases de backend y validada la API.

### 9.1. Diseño visual

- Estética minimalista y tecnológica.
- Tema oscuro por defecto.
- Alternativa de tema claro.
- Tipografía sans-serif para etiquetas.
- Tipografía monoespaciada para resultados.
- Diseño responsive.
- Jerarquía visual clara.
- Interacciones sencillas y consistentes.

### 9.2. Componentes de interfaz

- Display principal para expresiones y resultados.
- Teclado virtual.
- Selector de modos.
- Panel de funciones científicas.
- Panel de operaciones porcentuales.
- Panel de programación.
- Graficador de funciones.
- Conversores.
- Panel estadístico.
- Drawer lateral de historial.
- Selector de tema.

### 9.3. Historial

El historial será temporal y utilizará `sessionStorage`.

- Capacidad máxima de 15 registros.
- Comportamiento FIFO.
- Carga de resultados anteriores.
- Limpieza manual del historial.
- Eliminación automática al finalizar la sesión de navegación.

### 9.4. Teclado físico

La aplicación permitirá operar la calculadora mediante teclado.

Se contemplarán:

- Números.
- Operadores.
- Paréntesis.
- Funciones compatibles con el modo seleccionado.
- Enter para calcular.
- Backspace para borrar.
- Escape para limpiar.
- Caracteres hexadecimales en modo programador.

La correspondencia entre teclas y botones deberá adaptarse dinámicamente al modo activo.

---

## 10. Requerimientos no funcionales

| ID | Requerimiento | Descripción |
|---|---|---|
| RNF-01 | Seguridad | Evitar ejecución de código arbitrario |
| RNF-02 | Precisión | Controlar precisión y redondeos |
| RNF-03 | Rendimiento | Limitar expresiones y operaciones costosas |
| RNF-04 | Modularidad | Separar responsabilidades |
| RNF-05 | Mantenibilidad | Mantener código legible y organizado |
| RNF-06 | Testing | Incorporar pruebas automatizadas |
| RNF-07 | Disponibilidad | Manejar fallos de servicios externos |
| RNF-08 | Usabilidad | Interfaz intuitiva y accesible |
| RNF-09 | Compatibilidad | Adaptación a escritorio y móviles |
| RNF-10 | Extensibilidad | Facilitar la incorporación de funcionalidades |

---

## 11. Estrategia de testing

Las pruebas automatizadas serán parte del proceso de desarrollo desde las primeras fases.

Se utilizará `pytest` como framework principal.

### Tipos de pruebas

**Pruebas unitarias**
- Validación de funciones individuales.
- Operaciones matemáticas.
- Cálculos porcentuales.
- Funciones científicas.
- Conversiones.
- Precisión numérica.

**Pruebas de integración**
- Comunicación entre servicios.
- Integración de motores.
- Endpoints Flask.
- Respuestas JSON.
- Consumo de servicios externos mediante pruebas controladas.

**Pruebas de seguridad**
- Expresiones inválidas.
- Intentos de ejecución de código.
- Acceso a atributos no permitidos.
- Exponentes excesivos.
- Entradas malformadas.
- Límites de procesamiento.

**Pruebas de casos límite**
- División por cero.
- Valores negativos.
- Números extremadamente grandes.
- Precisión decimal.
- Dominios matemáticos inválidos.
- Discontinuidades en gráficos.

Se evaluará incorporar `coverage` para medir la cobertura de código y Hypothesis para pruebas basadas en propiedades.

---

## 12. Roadmap de desarrollo

El desarrollo seguirá un enfoque progresivo, priorizando completamente el backend antes de iniciar la construcción del frontend.

### Fase 0 — Planificación y diseño técnico

**Objetivo:** definir los fundamentos del proyecto.

Actividades:
- Requerimientos funcionales y no funcionales.
- Definición del alcance V1.
- Arquitectura técnica.
- Estructura de directorios.
- Especificación matemática.
- Contratos de API.
- Estrategia de pruebas.
- Configuración del entorno.

**Entregables:** documentación de requerimientos, arquitectura y planificación.

### Fase 1 — Fundamentos del motor matemático

**Objetivo:** preparar la infraestructura de procesamiento.

Actividades:
- Configuración del entorno Python.
- Excepciones personalizadas.
- Parser AST.
- Operadores y nodos permitidos.
- Validaciones.
- Restricciones de seguridad.
- Gestión de precisión.
- Pruebas iniciales.

**Criterio de aceptación:** infraestructura matemática segura y comprobable.

### Fase 2 — Motor estándar

**Objetivo:** implementar las operaciones aritméticas.

Actividades:
- Operaciones básicas.
- Operaciones combinadas.
- Precedencia matemática.
- Paréntesis.
- Potencias y raíces.
- Números negativos y decimales.
- Constantes.
- Variable ANS.
- Notación científica.

**Criterio de aceptación:** resolución correcta de expresiones estándar y combinadas.

### Fase 3 — Motor porcentual

**Objetivo:** implementar operaciones porcentuales especializadas.

Actividades:
- Porcentajes.
- Descuentos.
- Incrementos.
- Recargos.
- Variaciones.
- Diferencias porcentuales.
- Cálculos inversos.
- Porcentajes sucesivos.

**Criterio de aceptación:** resultados correctos para todos los escenarios definidos.

### Fase 4 — Motor científico y estadístico

**Objetivo:** incorporar capacidades matemáticas avanzadas.

Actividades:
- Trigonometría.
- Funciones inversas.
- Grados y radianes.
- Logaritmos.
- Exponenciales.
- Factoriales.
- Permutaciones y combinaciones.
- Funciones hiperbólicas.
- Números complejos.
- Constantes matemáticas.
- Estadística descriptiva.

**Criterio de aceptación:** funcionalidades científicas y estadísticas probadas.

### Fase 5 — Motor programador

**Objetivo:** implementar conversiones y operaciones entre bases numéricas.

Actividades:
- DEC, HEX, BIN y OCT.
- Conversiones.
- Operaciones aritméticas.
- Operaciones bit a bit.
- Desplazamientos.
- Números negativos.
- Representaciones numéricas.

**Criterio de aceptación:** operaciones consistentes entre las bases admitidas.

### Fase 6 — Motor de gráficos matemáticos

**Objetivo:** generar coordenadas para representar funciones.

Actividades:
- Sintaxis de funciones.
- Variable X.
- Evaluación segura.
- Generación de coordenadas.
- Intervalos.
- Resolución.
- Discontinuidades.
- Dominios.
- Múltiples funciones.
- Respuestas JSON.

**Criterio de aceptación:** generación correcta de conjuntos de puntos para diferentes familias de funciones.

### Fase 7 — Conversores y servicios externos

**Objetivo:** incorporar servicios financieros y conversiones.

Actividades:
- Integración con Mindicador.
- CLP, USD y UF.
- Caché y fallback.
- Conversión de unidades.
- Longitud.
- Masa.
- Temperatura.
- Superficie.
- Volumen.
- Velocidad.
- Tiempo.
- Almacenamiento digital.

**Criterio de aceptación:** conversiones verificables y manejo adecuado de errores externos.

### Fase 8 — Integración y API REST Flask

**Objetivo:** exponer las funcionalidades mediante endpoints.

Actividades:
- Application Factory.
- Blueprints.
- Endpoints REST.
- Validación de solicitudes.
- Respuestas JSON.
- Códigos HTTP.
- Excepciones centralizadas.
- Pruebas de integración.
- Documentación de API.

**Criterio de aceptación:** backend funcional, probado y utilizable independientemente del frontend.

### Fase 9 — Desarrollo frontend

**Objetivo:** construir la interfaz e integrar todos los módulos.

Actividades:
- HTML semántico.
- CSS y sistema visual.
- Display principal.
- Teclado virtual.
- Modo estándar.
- Modo porcentual.
- Modo científico.
- Modo programador.
- Graficador.
- Conversores.
- Estadística.
- Integración mediante Fetch API.
- Historial en sessionStorage.
- Teclado físico.
- Tema oscuro y claro.
- Diseño responsive.

**Criterio de aceptación:** interfaz funcional conectada a los servicios backend.

### Fase 10 — QA, documentación y presentación

**Objetivo:** preparar ProCalc para su publicación como proyecto de portafolio.

Actividades:
- Pruebas generales.
- Validación matemática.
- Pruebas de seguridad.
- Compatibilidad.
- Accesibilidad.
- Optimización.
- Corrección de errores.
- README definitivo.
- Documentación técnica.
- Guía de instalación.
- Capturas de pantalla.
- GIF de demostración.
- Revisión final del repositorio.

**Criterio de aceptación:** aplicación funcional, documentada, probada y reproducible en un entorno limpio.

---

## 13. Metodología de trabajo y control de versiones

El desarrollo se realizará de manera incremental, utilizando Git y GitHub para mantener un historial organizado de cambios.

### Flujo de trabajo

1. Definir la tarea.
2. Investigar documentación y alternativas.
3. Diseñar la solución.
4. Implementar la funcionalidad.
5. Ejecutar pruebas.
6. Revisar el código.
7. Registrar cambios mediante commits.
8. Integrar los cambios en la rama principal.

### Convención de ramas

```text
main
feature/*
fix/*
docs/*
```

Ejemplos:

```text
feature/math-parser
feature/standard-engine
feature/percentage-engine
feature/scientific-engine
feature/programmer-engine
feature/graph-engine
feature/currency-service
feature/flask-api
feature/frontend
```

### Convención de commits

Se utilizarán mensajes en inglés siguiendo una convención basada en Conventional Commits.

```text
feat: implement standard calculator engine
test: add percentage engine tests
fix: handle division by zero
refactor: separate expression parser
docs: update API documentation
```

---

## 14. Documentación del proyecto

Se mantendrá documentación técnica durante el desarrollo.

Estructura prevista:

```text
docs/
│
├── requirements/
│   ├── functional-requirements.md
│   └── non-functional-requirements.md
│
├── architecture/
│   ├── system-architecture.md
│   ├── backend-architecture.md
│   └── project-structure.md
│
├── api/
│   ├── api-overview.md
│   ├── calculate.md
│   ├── percentage.md
│   ├── scientific.md
│   ├── programmer.md
│   ├── graph.md
│   └── conversions.md
│
└── development/
    ├── development-roadmap.md
    ├── testing-strategy.md
    └── setup-guide.md
```

---

## 15. Instalación y ejecución

Los siguientes pasos representan el procedimiento previsto para ejecutar el proyecto una vez implementada la estructura inicial.

### Requisitos previos

- Python 3.12 o superior.
- Git.
- Un editor de código, recomendado Visual Studio Code.

### Clonar el repositorio

```bash
git clone https://github.com/joonathan-94/ProCalc.git
cd ProCalc
```

### Crear entorno virtual

Windows:

```bash
python -m venv venv
```

Activar:

```bash
venv\Scripts\activate
```

### Instalar dependencias

```bash
pip install -r requirements.txt
```

### Ejecutar la aplicación

```bash
python run.py
```

La dirección local prevista será:

```text
http://127.0.0.1:5000
```

**Nota:** las instrucciones de ejecución se completarán y validarán a medida que se implemente la aplicación. El proyecto se encuentra actualmente en etapa de planificación.

---

## 16. Futuras mejoras

Una vez completada y validada la primera versión, se evaluará ampliar ProCalc mediante nuevas capacidades.

Entre las posibilidades se encuentran:

- Integración de SymPy.
- Álgebra simbólica.
- Derivadas e integrales.
- Resolución avanzada de ecuaciones.
- Límites y series.
- Álgebra lineal.
- Análisis matemático avanzado.
- Herramientas adicionales de graficación.
- Persistencia opcional de resultados.
- Exportación de cálculos.

Estas funcionalidades se incorporarán de forma progresiva, manteniendo la arquitectura modular existente.

---

## 17. Estado del proyecto

**Etapa actual:** planificación y definición técnica.

| Componente | Estado |
|---|---|
| Visión y objetivos | Definidos |
| Alcance funcional | Definido |
| Arquitectura propuesta | Definida |
| Roadmap | Definido |
| Requerimientos técnicos | Definidos |
| Backend | Pendiente |
| Pruebas automatizadas | Pendientes |
| API REST | Pendiente |
| Frontend | Pendiente |
| Documentación final | Pendiente |

El desarrollo comenzará por la Fase 0, consolidando la documentación técnica y preparando el entorno antes de implementar el primer componente del backend.

---

## 18. Autor y repositorio

**Proyecto:** ProCalc  
**Repositorio:** [github.com/joonathan-94/ProCalc](https://github.com/joonathan-94/ProCalc)

Proyecto personal desarrollado con fines de aprendizaje, exploración tecnológica y demostración de conocimientos de ingeniería de software.

**Tecnologías principales:** Python · Flask · HTML5 · CSS3 · JavaScript

---

*ProCalc — De las operaciones cotidianas a las matemáticas avanzadas.*