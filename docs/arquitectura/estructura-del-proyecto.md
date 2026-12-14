# Estructura del Proyecto — ProCalc

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Estructura del Proyecto |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-11 |
| **Última actualización** | 2026-12-11 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define la **estructura de directorios y la organización del código** para la V1 de ProCalc. No se trata de una simple lista de carpetas, sino de la **materialización de la arquitectura de software** en el sistema de archivos. Cada decisión de organización responde a un principio de diseño: separación de responsabilidades, bajo acoplamiento, alta cohesión y facilidad para las pruebas automatizadas.

El objetivo es que cualquier desarrollador (incluido el yo del futuro) pueda abrir el repositorio y entender, en menos de cinco minutos, dónde vive cada tipo de lógica y por qué está ahí.

## 3. Principios Rectores de la Estructura

La organización de ProCalc se rige por los siguientes principios, alineados con las prácticas recomendadas para aplicaciones Flask modernas[reference:0]:

1.  **Application Factory Pattern:** La aplicación se crea mediante una función `create_app()` en `app/__init__.py`. Esto permite instanciar la aplicación con diferentes configuraciones (desarrollo, pruebas, producción) y evita los problemas de importaciones circulares y estado global[reference:1].
2.  **Blueprints como unidad de modularidad:** Cada grupo de endpoints (estándar, porcentual, científico, etc.) se encapsula en un Blueprint. Esto mantiene las rutas organizadas y permite registrar o desregistrar módulos de forma limpia[reference:2].
3.  **Aislamiento del núcleo matemático:** Los motores (`engines/`) y el núcleo (`core/`) son **Python puro**. No importan Flask, ni conocen la existencia de HTTP. Esto garantiza que las pruebas unitarias sean ultrarrápidas y que la lógica matemática pueda reutilizarse en cualquier otro contexto (CLI, scripts, etc.).
4.  **Separación de capas estricta:** La API (`api/`) solo se encarga de recibir peticiones, validar la entrada, delegar al servicio correspondiente y formatear la respuesta. Los servicios (`services/`) orquestan la lógica de negocio. Los motores (`engines/`) ejecutan el cálculo puro. Esta es una variación del patrón MVC adaptada a una API REST, recomendada para proyectos que priorizan la testeabilidad y la extensibilidad[reference:3].
5.  **Configuración centralizada y explícita:** Los parámetros (límites de seguridad, TTL de caché, claves de API) residen en `app/config.py` y se cargan mediante variables de entorno. Nada de valores mágicos dispersos por el código[reference:4].

## 4. Estructura de Directorios Detallada

A continuación se presenta el árbol de directorios definitivo para la V1, con la responsabilidad de cada componente.

```text
ProCalc/
│
├── app/
│   ├── __init__.py              # Application Factory: create_app()
│   ├── config.py                # Configuraciones (Base, Development, Testing, Production)
│   ├── extensions.py            # (Opcional) Inicialización de extensiones (ej. CORS)
│   │
│   ├── api/                     # Capa de exposición HTTP (Blueprints)
│   │   ├── __init__.py
│   │   ├── calculate_routes.py  # Blueprint para /api/calculate
│   │   ├── percentage_routes.py # Blueprint para /api/percentage
│   │   ├── scientific_routes.py # Blueprint para /api/scientific
│   │   ├── programmer_routes.py # Blueprint para /api/programmer
│   │   ├── statistics_routes.py # Blueprint para /api/statistics
│   │   ├── graph_routes.py      # Blueprint para /api/graph
│   │   └── conversion_routes.py # Blueprint para /api/convert y /api/rates
│   │
│   ├── core/                    # Núcleo del motor matemático (Python puro)
│   │   ├── __init__.py
│   │   ├── expression_parser.py # Parseo de expresiones a AST
│   │   ├── math_evaluator.py    # Evaluación segura del AST
│   │   ├── precision.py         # Utilidades para Decimal y redondeo
│   │   ├── validators.py        # Validación de entradas y límites (RNF-03)
│   │   └── exceptions.py        # Excepciones personalizadas del dominio
│   │
│   ├── engines/                 # Motores de cálculo especializados (Python puro)
│   │   ├── __init__.py
│   │   ├── standard_engine.py
│   │   ├── percentage_engine.py
│   │   ├── scientific_engine.py
│   │   ├── programmer_engine.py
│   │   ├── statistics_engine.py
│   │   └── graph_engine.py
│   │
│   ├── services/                # Orquestación de lógica de negocio
│   │   ├── __init__.py
│   │   ├── math_service.py      # Orquesta los motores de cálculo
│   │   ├── currency_service.py  # Integración con Mindicador y caché
│   │   ├── conversion_service.py# Conversión de unidades
│   │   └── graph_service.py     # Preparación de datos para gráficos
│   │
│   └── __init__.py
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py              # Fixtures de pytest (ej. cliente de prueba)
│   ├── unit/                    # Pruebas de motores y núcleo
│   ├── integration/             # Pruebas de endpoints y servicios
│   └── security/                # Pruebas de inyección y límites
│
├── docs/                        # Documentación técnica (este directorio)
├── static/                      # Archivos estáticos (CSS, JS, assets)
├── templates/                   # Plantillas HTML (Jinja2)
│
├── .gitignore
├── requirements.txt
├── run.py                       # Punto de entrada para desarrollo (app = create_app())
└── README.md
```

## 5. Justificación Arquitectónica de Cada Capa

### 5.1. `app/__init__.py` — El Orquestador (Application Factory)

Aquí vive `create_app()`. Su única responsabilidad es **ensamblar** la aplicación: cargar configuración, inicializar extensiones (si las hay), registrar los Blueprints y configurar el manejo de errores globales. No contiene lógica de negocio ni rutas. Es el punto de entrada que utilizan tanto `run.py` para desarrollo como `pytest` para las pruebas.

### 5.2. `app/core/` — El Corazón Seguro

Es la capa más fundamental. Contiene el parser de expresiones basado en AST (`expression_parser.py`), el evaluador seguro (`math_evaluator.py`) y las utilidades de precisión (`precision.py`). **Regla de oro:** ningún archivo en `core/` importa `flask` ni nada de `app/api/` o `app/engines/`. Esto permite probar el parser y el evaluador con simples llamadas a funciones, sin levantar un servidor.

### 5.3. `app/engines/` — La Lógica Matemática Especializada

Cada motor (`standard_engine.py`, `percentage_engine.py`, etc.) implementa las operaciones de su dominio. Reciben datos ya parseados o tipos primitivos, aplican las fórmulas definidas en `especificacion-matematica.md` y devuelven resultados. Al igual que `core/`, **son Python puro**. Dependen de `core/` para el parsing y las utilidades de precisión, pero nunca de Flask.

### 5.4. `app/services/` — La Capa de Orquestación

Los servicios son el **pegamento** entre la API y los motores. Por ejemplo, `math_service.py` puede recibir una solicitud de cálculo estándar, llamar al `expression_parser`, luego al `standard_engine`, y formatear el resultado. `currency_service.py` maneja la lógica de caché, timeouts y fallback de Mindicador. Esta capa es la que conoce el "flujo" de una operación, pero delega el cálculo puro a los motores.

### 5.5. `app/api/` — La Puerta de Entrada HTTP

Los Blueprints son los controladores de la API REST. Su responsabilidad es:
1.  Recibir la petición HTTP.
2.  Validar la presencia y el tipo de los parámetros (usando `validators.py`).
3.  Delegar en el servicio correspondiente.
4.  Traducir las excepciones del dominio (`core/exceptions.py`) a códigos de estado HTTP (400, 422, 500) y a un JSON estructurado.
5.  Devolver la respuesta.

No contienen fórmulas matemáticas ni lógica de negocio compleja.

### 5.6. `tests/` — La Red de Seguridad

La estructura de pruebas refleja la arquitectura:
- `unit/`: Pruebas de `core/` y `engines/`. Rápidas, sin Flask.
- `integration/`: Pruebas de los endpoints de `api/` y de la orquestación de `services/`.
- `security/`: Pruebas específicas de los límites de `core/validators.py` y del parser AST (intentos de inyección, expresiones maliciosas).

El archivo `conftest.py` proporciona fixtures compartidas, como un cliente de pruebas de Flask que utiliza `create_app()` con la configuración de testing.

## 6. Flujo de Dependencias (Diagrama)

El siguiente diagrama ilustra la dirección de las dependencias. La flecha apunta desde el componente que **depende** hacia el componente del que **es dependiente**. El objetivo es que las dependencias siempre apunten hacia el núcleo (`core/`), nunca hacia la periferia (`api/`).

```mermaid
graph TD
    subgraph "Capa de Presentación (HTTP)"
        API[app/api/]
    end

    subgraph "Capa de Aplicación (Orquestación)"
        SVC[app/services/]
    end

    subgraph "Capa de Dominio (Cálculo)"
        ENG[app/engines/]
        CORE[app/core/]
    end

    subgraph "Infraestructura"
        CONFIG[app/config.py]
        EXT[app/extensions.py]
    end

    API --> SVC
    SVC --> ENG
    ENG --> CORE
    API -.->|Configuración| CONFIG
    SVC -.->|Configuración| CONFIG
    SVC -.->|Extensiones| EXT
```

**Regla de dependencia:** `api/` puede importar de `services/`, `services/` de `engines/` y `engines/` de `core/`. Lo contrario está estrictamente prohibido. `core/` no importa nada fuera de la biblioteca estándar y de sí mismo.

## 7. Convenciones de Nomenclatura

Para mantener la consistencia y la legibilidad, se adoptan las siguientes convenciones:

| Tipo | Convención | Ejemplo |
|---|---|---|
| Archivos y módulos | `snake_case` | `percentage_engine.py` |
| Clases | `PascalCase` | `StandardEngine` |
| Funciones y variables | `snake_case` | `calculate_percentage()` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_EXPRESSION_LENGTH` |
| Endpoints de API | `kebab-case` | `/api/scientific` |
| Blueprints | `snake_case` + `_bp` | `percentage_bp` |

## 8. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-11 | Jonathan (joonathan-94) | Creación inicial del documento. Definición de la estructura de directorios y justificación arquitectónica basada en Application Factory, Blueprints y separación estricta de capas. |