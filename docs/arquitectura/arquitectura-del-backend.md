# Arquitectura del Backend — ProCalc

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Arquitectura del Backend |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-11 |
| **Última actualización** | 2026-12-11 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento detalla la **arquitectura interna del backend** de ProCalc: cómo se ensambla la aplicación Flask, cómo se organizan las rutas, cómo fluye una petición desde el controlador hasta el motor de cálculo, y cómo se gestionan las dependencias, los errores y la seguridad. El objetivo es que cualquier desarrollador que se incorpore al proyecto (o el yo del futuro) pueda entender el diseño y extenderlo sin fricción.

La arquitectura sigue un enfoque de **Clean Architecture pragmática** adaptada a las necesidades reales de ProCalc: sin capa de persistencia (no hay base de datos en la V1), pero con una separación estricta entre la **capa de exposición HTTP** (`api/`), la **capa de orquestación** (`services/`), y la **capa de dominio puro** (`core/` y `engines/`)[reference:1].

## 3. Principios de Diseño del Backend

1.  **Application Factory como único punto de ensamblaje.** La aplicación se crea mediante `create_app(config_object)` en `app/__init__.py`. No existe una instancia global `app = Flask(__name__)` a nivel de módulo, porque eso impediría instanciar la aplicación con diferentes configuraciones para las pruebas y generaría problemas de importaciones circulares[reference:2].
2.  **Blueprints organizados por dominio, no por verbo HTTP.** Cada módulo funcional (estándar, porcentual, científico, etc.) tiene su propio Blueprint con su prefijo de URL. Esto mantiene las rutas cohesionadas y permite registrar o desregistrar módulos de forma aislada[reference:3].
3.  **Inyección de dependencias explícita.** Los servicios que necesitan configuración (como `CurrencyService` con su TTL de caché) se instancian dentro de `create_app()` y se pasan a los Blueprints mediante una función de registro (`register_routes(app, service)`). Esto evita el estado global y hace que las pruebas puedan inyectar dobles controlados[reference:4].
4.  **El núcleo matemático no conoce HTTP.** `core/` y `engines/` son Python puro. No importan `flask`, no acceden a `request`, no devuelven `jsonify`. Esto garantiza que las pruebas unitarias sean ultrarrápidas y que la lógica pueda reutilizarse en una CLI o en un script sin cambios.
5.  **Los errores son ciudadanos de primera clase.** Existe una jerarquía de excepciones de dominio (`core/exceptions.py`) que se traduce a respuestas JSON estructuradas mediante manejadores globales registrados en la Application Factory[reference:5].

## 4. Application Factory: el punto de ensamblaje

La función `create_app` es el corazón del backend. Su responsabilidad es **configurar y ensamblar** todos los componentes, sin contener lógica de negocio.

### 4.1. Firma y configuración

```python
# app/__init__.py
from flask import Flask
from .config import Config
from .api import register_blueprints
from .core.exceptions import register_error_handlers
from .services import (
    MathService,
    CurrencyService,
    ConversionService,
    GraphService,
)

def create_app(config_object: type = Config) -> Flask:
    app = Flask(__name__)
    app.config.from_object(config_object)

    # --- Ensamblaje de servicios (inyección de dependencias) ---
    math_service = MathService()
    currency_service = CurrencyService(
        ttl_seconds=app.config["RATES_CACHE_TTL"],
        timeout_seconds=app.config["RATES_TIMEOUT"],
    )
    conversion_service = ConversionService()
    graph_service = GraphService()

    # --- Registro de Blueprints con sus dependencias ---
    register_blueprints(
        app,
        math_service=math_service,
        currency_service=currency_service,
        conversion_service=conversion_service,
        graph_service=graph_service,
    )

    # --- Manejadores globales de error ---
    register_error_handlers(app)

    return app
```

### 4.2. ¿Por qué este diseño?

- **Testabilidad:** En una prueba de integración, puedes llamar `create_app(TestingConfig)` y obtener una instancia aislada con configuración de pruebas (por ejemplo, TTL de caché en 0 para forzar consultas frescas, o un timeout reducido).
- **Sin estado global:** Los servicios viven dentro del cierre de `create_app`. No hay variables de módulo mutables que se contaminen entre pruebas.
- **Extensible:** Añadir un nuevo servicio (por ejemplo, `StatisticsService` en el futuro) solo requiere instanciarlo aquí y pasarlo al Blueprint correspondiente.

## 5. Blueprints: la capa de exposición HTTP

Los Blueprints son **controladores delgados**. Su única responsabilidad es recibir la petición, validar la entrada, delegar en el servicio y formatear la respuesta. No contienen fórmulas ni lógica de negocio.

### 5.1. Estructura de un Blueprint típico

```python
# app/api/calculate_routes.py
from flask import Blueprint, request, jsonify
from ..services.math_service import MathService
from ..core.exceptions import ValidationError

calculate_bp = Blueprint("calculate", __name__, url_prefix="/api/calculate")

def init_calculate_routes(math_service: MathService) -> Blueprint:
    @calculate_bp.route("", methods=["POST"])
    def calculate():
        data = request.get_json(silent=True)
        if not data or "expression" not in data:
            raise ValidationError("El campo 'expression' es obligatorio.")
        result = math_service.evaluate_standard(
            expression=data["expression"],
            mode=data.get("mode", "standard"),
        )
        return jsonify({"status": "success", "data": result}), 200
    return calculate_bp
```

### 5.2. Convenciones de los Blueprints

| Convención | Decisión | Razón |
|---|---|---|
| **Prefijo de URL** | `/api/<dominio>` | Consistencia y separación clara de la capa HTTP. |
| **Registro** | Función `init_*_routes(dependencies)` | Permite inyectar servicios sin importar instancias globales. |
| **Validación de payload** | Esquema Pydantic o Marshmallow | Evita cadenas manuales de `request.json.get()` y centraliza las reglas de entrada[reference:6]. |
| **Respuesta exitosa** | `{"status": "success", "data": {...}}` | Contrato uniforme que el frontend puede consumir sin ramificaciones. |
| **Errores** | Lanzar excepción de dominio, no devolver `jsonify` de error | El manejador global se encarga de la traducción a HTTP y JSON. |

### 5.3. Blueprints de la V1

| Blueprint | Prefijo | Servicio inyectado |
|---|---|---|
| `calculate_bp` | `/api/calculate` | `MathService` |
| `percentage_bp` | `/api/percentage` | `MathService` |
| `scientific_bp` | `/api/scientific` | `MathService` |
| `programmer_bp` | `/api/programmer` | `MathService` |
| `statistics_bp` | `/api/statistics` | `MathService` |
| `graph_bp` | `/api/graph` | `GraphService` |
| `conversion_bp` | `/api/convert`, `/api/rates` | `ConversionService`, `CurrencyService` |

## 6. Capa de Servicios: orquestación sin acoplamiento

Los servicios son el **pegamento** entre la capa HTTP y los motores. Su responsabilidad es coordinar el flujo de una operación: parsear, evaluar, formatear, y manejar dependencias externas (como la caché de Mindicador).

### 6.1. `MathService`

Orquesta todas las operaciones de cálculo. No contiene fórmulas; delega en los motores.

```python
# app/services/math_service.py
from ..core.expression_parser import ExpressionParser
from ..core.math_evaluator import MathEvaluator
from ..engines.standard_engine import StandardEngine
from ..engines.percentage_engine import PercentageEngine

class MathService:
    def __init__(self):
        self.parser = ExpressionParser()
        self.evaluator = MathEvaluator()
        self.standard = StandardEngine()
        self.percentage = PercentageEngine()

    def evaluate_standard(self, expression: str, mode: str) -> dict:
        ast = self.parser.parse(expression)
        result = self.standard.evaluate(ast, self.evaluator)
        return {"expression": expression, "result": result}

    def calculate_percentage(self, operation: str, **kwargs) -> dict:
        return self.percentage.execute(operation, **kwargs)
```

### 6.2. `CurrencyService`

Gestiona la integración con Mindicador. Es el único servicio que conoce el mundo exterior.

```python
# app/services/currency_service.py
import requests
from time import time
from ..core.exceptions import ExternalServiceError

class CurrencyService:
    def __init__(self, ttl_seconds: int, timeout_seconds: int):
        self._ttl = ttl_seconds
        self._timeout = timeout_seconds
        self._cache: dict | None = None
        self._cache_timestamp: float = 0

    def get_rates(self) -> dict:
        if self._cache and (time() - self._cache_timestamp) < self._ttl:
            return self._cache
        try:
            response = requests.get(
                "https://mindicador.cl/api",
                timeout=self._timeout,
            )
            response.raise_for_status()
            self._cache = response.json()
            self._cache_timestamp = time()
            return self._cache
        except requests.RequestException as exc:
            if self._cache:
                # Fallback: datos obsoletos pero disponibles
                return {**self._cache, "_stale": True}
            raise ExternalServiceError(
                "No se pudieron obtener los indicadores económicos."
            ) from exc
```

### 6.3. Regla de dependencia

```mermaid
graph LR
    API[api/ Blueprints] --> SVC[services/]
    SVC --> ENG[engines/]
    SVC --> CORE[core/]
    SVC -.->|HTTP externo| EXT[APIs externas]
    ENG --> CORE
```

Ningún archivo en `api/` importa directamente de `engines/` o `core/` (salvo excepciones para validación de tipos). Ningún archivo en `engines/` o `core/` importa de `api/` ni de `services/`. Las dependencias siempre apuntan hacia el núcleo.

## 7. Núcleo matemático: el dominio puro

### 7.1. `core/` — Infraestructura de evaluación

| Módulo | Responsabilidad |
|---|---|
| `expression_parser.py` | Convierte una cadena en un AST validado. Aplica la lista blanca de nodos y rechaza cualquier estructura no matemática. |
| `math_evaluator.py` | Recorre el AST y ejecuta las operaciones permitidas. No conoce Flask ni los motores. |
| `precision.py` | Utilidades para `Decimal`, redondeo (`ROUND_HALF_UP`), y conversión entre tipos numéricos. |
| `validators.py` | Validaciones de límites: longitud de expresión, profundidad del AST, número de puntos en gráficos, etc. |
| `exceptions.py` | Jerarquía de excepciones de dominio. |

### 7.2. `engines/` — Lógica matemática especializada

Cada motor implementa las operaciones de su dominio. Reciben datos ya parseados o primitivos, aplican las fórmulas de `especificacion-matematica.md` y devuelven resultados.

```python
# app/engines/percentage_engine.py
from decimal import Decimal, ROUND_HALF_UP

class PercentageEngine:
    def execute(self, operation: str, **kwargs) -> dict:
        if operation == "discount":
            return self._discount(
                Decimal(str(kwargs["amount"])),
                Decimal(str(kwargs["percentage"])),
            )
        raise ValueError(f"Operación porcentual no soportada: {operation}")

    def _discount(self, amount: Decimal, percentage: Decimal) -> dict:
        discount = (amount * percentage / Decimal("100")).quantize(
            Decimal("0.01"), rounding=ROUND_HALF_UP
        )
        final = (amount - discount).quantize(
            Decimal("0.01"), rounding=ROUND_HALF_UP
        )
        return {
            "original_amount": float(amount),
            "percentage": float(percentage),
            "discount_amount": float(discount),
            "final_amount": float(final),
        }
```

### 7.3. Excepciones de dominio

La jerarquía de excepciones permite que la API traduzca cada tipo de error a un código HTTP y un código de negocio específico, sin que los motores conozcan HTTP[reference:7].

```python
# app/core/exceptions.py
class ProCalcError(Exception):
    """Base de todas las excepciones de dominio."""
    status_code = 500
    biz_code = 50000
    message = "Error interno del servidor."

class ValidationError(ProCalcError):
    status_code = 400
    biz_code = 40001
    message = "La solicitud contiene datos inválidos."

class MathDomainError(ProCalcError):
    status_code = 422
    biz_code = 42201
    message = "La operación está fuera del dominio matemático."

class ExternalServiceError(ProCalcError):
    status_code = 503
    biz_code = 50301
    message = "El servicio externo no está disponible."
```

## 8. Manejo centralizado de errores

El registro de manejadores globales en la Application Factory garantiza que **todas** las respuestas de error sigan el mismo contrato JSON, sin importar dónde se origine la excepción.

```python
# app/core/exceptions.py (continuación)
from flask import jsonify

def register_error_handlers(app):
    @app.errorhandler(ProCalcError)
    def handle_procalc_error(error: ProCalcError):
        return jsonify({
            "status": "error",
            "error": {
                "code": error.biz_code,
                "message": error.message,
            },
        }), error.status_code

    @app.errorhandler(404)
    def handle_not_found(_):
        return jsonify({
            "status": "error",
            "error": {
                "code": 40401,
                "message": "El recurso solicitado no existe.",
            },
        }), 404

    @app.errorhandler(500)
    def handle_internal_error(_):
        return jsonify({
            "status": "error",
            "error": {
                "code": 50000,
                "message": "Error interno no controlado.",
            },
        }), 500
```

### 8.1. Contrato de error unificado

Todas las respuestas de error, independientemente de su origen, siguen esta estructura:

```json
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "La operación está fuera del dominio matemático."
    }
}
```

### 8.2. Flujo de una excepción

```mermaid
sequenceDiagram
    participant Route as Blueprint (ruta)
    participant Service as MathService
    participant Engine as PercentageEngine
    participant Handler as Global Error Handler

    Route->>Service: calculate_percentage("discount", ...)
    Service->>Engine: execute("discount", ...)
    Engine->>Engine: Detecta división por cero
    Engine->>Service: raise MathDomainError("División por cero")
    Service->>Route: propaga la excepción
    Route->>Handler: Flask captura la excepción no manejada
    Handler->>Handler: handle_procalc_error(error)
    Handler-->>Cliente: HTTP 422 + JSON estructurado
```

## 9. Validación de entrada

La validación se realiza en **dos niveles**:

### 9.1. Validación de esquema (capa API)

Se utiliza un esquema declarativo (Pydantic o Marshmallow) para validar la presencia, tipo y restricciones básicas de los campos del payload antes de que lleguen al servicio[reference:8]. Esto evita que un payload malformado provoque errores crípticos en capas profundas.

```python
# app/api/schemas.py (ejemplo con Pydantic)
from pydantic import BaseModel, Field

class PercentageRequest(BaseModel):
    operation: str = Field(..., pattern="^(discount|increment|variation)$")
    amount: float = Field(..., gt=0)
    percentage: float = Field(..., ge=0, le=100)
```

### 9.2. Validación de dominio (capa Core)

Los validadores de `core/validators.py` aplican las restricciones de seguridad y dominio definidas en `especificacion-matematica.md`: longitud máxima de expresión, profundidad máxima del AST, límites de exponentes y factoriales, número máximo de puntos en gráficos. Estas validaciones ocurren **antes** de que el evaluador o el motor ejecuten cualquier operación costosa.

## 10. Seguridad en el backend

Más allá del aislamiento del motor AST (documentado en `estructura-del-proyecto.md`), el backend aplica las siguientes medidas:

| Medida | Implementación | Referencia |
|---|---|---|
| **Encabezados de seguridad** | `after_request` que añade `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin` | [reference:9] |
| **CORS restrictivo** | Orígenes permitidos configurados por entorno (solo `localhost` en desarrollo) | [reference:10] |
| **Límite de tasa (rate limiting)** | Aplicado a endpoints costosos (`/api/graph`, `/api/scientific`) mediante `flask-limiter` o middleware equivalente | [reference:11] |
| **Validación estricta de JSON** | `request.get_json(silent=True)` y validación de esquema; payloads no JSON o vacíos se rechazan con `ValidationError` | [reference:12] |
| **Timeout en servicios externos** | `requests.get(..., timeout=...)` en `CurrencyService` para evitar bloqueos indefinidos | `RNF-07` |

## 11. Estrategia de pruebas del backend

La arquitectura está diseñada para que cada capa sea **testeable de forma aislada**.

### 11.1. Pruebas unitarias (sin Flask)

- **Objetivo:** `core/` y `engines/`.
- **Herramienta:** `pytest` puro.
- **Ejemplo:** Probar que `PercentageEngine().execute("discount", amount=50000, percentage=40)` devuelve `final_amount=30000` sin levantar ningún servidor.

### 11.2. Pruebas de integración (con Flask)

- **Objetivo:** Blueprints + servicios + manejadores de error.
- **Herramienta:** Cliente de pruebas de Flask obtenido mediante `create_app(TestingConfig)`.
- **Fixture clave (`conftest.py`):**

```python
import pytest
from app import create_app
from app.config import TestingConfig

@pytest.fixture
def client():
    app = create_app(TestingConfig)
    with app.test_client() as client:
        yield client
```

- **Ejemplo:** `client.post("/api/percentage", json={...})` y verificar el código de estado y el cuerpo JSON.

### 11.3. Pruebas de seguridad

- **Objetivo:** Validadores de `core/` y parser AST.
- **Casos:** Expresiones con `__import__`, nodos `Attribute`, profundidad excesiva, payloads con tipos incorrectos.
- **Ubicación:** `tests/security/`.

### 11.4. Pruebas de servicios externos

- **Objetivo:** `CurrencyService`.
- **Herramienta:** `pytest-mock` o `unittest.mock.patch` para simular respuestas de Mindicador y forzar escenarios de timeout, error HTTP y fallback a caché.

## 12. Diagrama de componentes del backend

```mermaid
graph TB
    subgraph "Capa HTTP (api/)"
        BP1[calculate_bp]
        BP2[percentage_bp]
        BP3[scientific_bp]
        BP4[programmer_bp]
        BP5[statistics_bp]
        BP6[graph_bp]
        BP7[conversion_bp]
    end

    subgraph "Capa de Servicios (services/)"
        MS[MathService]
        GS[GraphService]
        CS[ConversionService]
        CUR[CurrencyService]
    end

    subgraph "Capa de Dominio (engines/)"
        SE[StandardEngine]
        PE[PercentageEngine]
        SCE[ScientificEngine]
        PGE[ProgrammerEngine]
        STE[StatisticsEngine]
        GE[GraphEngine]
    end

    subgraph "Núcleo (core/)"
        PARSER[ExpressionParser]
        EVAL[MathEvaluator]
        PREC[Precision]
        VAL[Validators]
        EXC[Exceptions]
    end

    BP1 & BP2 & BP3 & BP4 & BP5 --> MS
    BP6 --> GS
    BP7 --> CS & CUR
    MS --> SE & PE & SCE & PGE & STE
    GS --> GE
    SE & PE & SCE & PGE & STE & GE --> PARSER & EVAL & PREC
    PARSER & EVAL --> VAL
    VAL --> EXC
```

## 13. Decisiones arquitectónicas y su justificación

| Decisión | Alternativa descartada | Razón |
|---|---|---|
| **Application Factory** | `app = Flask(__name__)` global | Permite múltiples instancias para pruebas y evita estado global[reference:13]. |
| **Inyección de dependencias manual en `create_app`** | Contenedor DI (e.g., `dependency-injector`) | Para el tamaño de ProCalc, un contenedor añade complejidad sin beneficio proporcional. La inyección explícita es transparente y suficiente[reference:14]. |
| **Servicios sin herencia ni interfaces abstractas** | Repository pattern con ABC | No hay persistencia de datos en la V1. El patrón Repository no aporta valor y añadiría capas innecesarias. |
| **Excepciones de dominio + manejadores globales** | Devolver `jsonify({"error": ...}), 400` en cada ruta | Centraliza el contrato de error, evita duplicación y mantiene las rutas limpias[reference:15]. |
| **Validación con Pydantic/Marshmallow** | `request.json.get()` manual | Elimina código repetitivo y errores sutiles de validación; el esquema es la documentación viva del contrato[reference:16]. |
| **CORS restrictivo y rate limiting** | CORS abierto y sin límites | Reduce la superficie de ataque en endpoints costosos como el graficador[reference:17]. |

## 14. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-11 | Jonathan (joonathan-94) | Creación inicial del documento. Definición de la Application Factory, Blueprints con inyección de dependencias, capa de servicios, núcleo puro, manejo centralizado de errores, validación en dos niveles, seguridad y estrategia de pruebas. |