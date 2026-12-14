# Estrategia de Pruebas — ProCalc

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Estrategia de Pruebas |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define la **estrategia de pruebas de ProCalc**: qué se prueba, cómo se prueba, con qué herramientas, con qué criterios de éxito, y cómo se documentan visualmente los resultados. Es la guía operativa para el desarrollador (tú, yo del futuro) al escribir código y al verificar el progreso de cada fase.

**Objetivos:**

1.  Garantizar que todos los motores matemáticos, servicios y endpoints de la API cumplan con los requisitos funcionales y no funcionales.
2.  Prevenir regresiones mediante pruebas automatizadas ejecutables en cualquier momento.
3.  Verificar la seguridad del motor de evaluación AST (RNF-01).
4.  Documentar visualmente el resultado del proyecto mediante capturas de la aplicación que se incorporarán al `README.md`.
5.  Servir como referencia ejecutable: cada comando en este documento se puede copiar y ejecutar tal cual.

## 3. Filosofía de testing en ProCalc

### 3.1. Principios

1.  **Las pruebas se escriben junto al código, no después.** Cada función o módulo se implementa con sus pruebas correspondientes en la misma sesión de trabajo.
2.  **Testear comportamiento, no implementación.** Las pruebas verifican el *qué* (resultado esperado, código de error) y no el *cómo* (nombres de funciones internas, estructura privada).
3.  **Los motores son Python puro y se prueban sin Flask.** Las pruebas unitarias no requieren levantar el servidor. Esto las hace ultrarrápidas y aisladas.
4.  **Los errores son parte del contrato.** Toda prueba de un caso de error verifica el código de negocio específico (ej. `42201`), no solo un mensaje genérico.
5.  **Los servicios externos se mockean siempre.** Ninguna prueba automatizada depende de `mindicador.cl` real. El mocking aísla la lógica de los cambios del exterior.
6.  **Cobertura ≥ 80 % como piso, no como techo.** Se mide cobertura para detectar zonas sin pruebas, pero no se persigue el 100 % a costa de pruebas frágiles.
7.  **Los recursos visuales se producen en la fase de QA.** Las capturas de la app se generan al final, cuando la UI está estable, y se integran en el README como documentación del resultado.

### 3.2. Lo que NO se testea (explícitamente fuera de alcance)

- **Detalles de implementación privada:** métodos con prefijo `_` que no exponen contrato.
- **Werkzeug/Flask internals:** el framework ya está probado; no se testea que `jsonify` funcione.
- **Rendimiento micro:** no se escribe benchmark de cada función; solo se verifica que los límites de RNF-03 se cumplan.
- **Estética de la UI:** no se testea visualmente con herramientas como Percy/Chromatic en V1. La verificación visual es manual.

## 4. Pirámide de pruebas de ProCalc

```mermaid
graph TD
    A["🔺 Pruebas Unitarias (70%)\ncore/ + engines/ + services/ sin Flask"]
    B["🔺 Pruebas de Integración (25%)\napi/ + Blueprints + envelope JSON"]
    C["🔺 Pruebas de Seguridad (5%)\nAST + límites + inyección"]
    D["🔺 Pruebas Manuales / Visuales\ndocumentadas con capturas"]

    A --> B
    B --> C
    C --> D

    style A fill:#2d5,stroke:#1a3,color:#fff
    style B fill:#49b,stroke:#237,color:#fff
    style C fill:#c47,stroke:#824,color:#fff
    style D fill:#888,stroke:#555,color:#fff
```

| Nivel | Cantidad esperada | Velocidad | Propósito |
|---|---|---|---|
| **Unitarias** | ~200 tests | < 1 s total | Verificar la lógica de motores y núcleo |
| **Integración** | ~80 tests | 2–5 s total | Verificar endpoints HTTP y contratos |
| **Seguridad** | ~30 tests | < 1 s total | Verificar que el parser rechaza ataques |
| **Manuales / Visuales** | Checklist manual | Minutos | Verificar UI y generar capturas |

## 5. Categorías de pruebas

### 5.1. Pruebas unitarias (`tests/unit/`)

**Objetivo:** verificar la lógica pura de `core/`, `engines/` y `services/` sin levantar Flask.

**Qué se prueba:**
- Funciones individuales de `core/` (parser, evaluador, validadores).
- Cada método de cada motor (`StandardEngine`, `PercentageEngine`, `ScientificEngine`, `ProgrammerEngine`, `StatisticsEngine`, `GraphEngine`).
- Métodos de `services/` con dependencias mockeadas (ej. `CurrencyService` con `requests` mockeado).

**Qué NO se prueba aquí:**
- Endpoints HTTP (eso es integración).
- Serialización JSON de respuestas (eso es integración).
- Códigos de estado HTTP (eso es integración).

**Estructura:**

```text
tests/unit/
├── test_expression_parser.py
├── test_math_evaluator.py
├── test_precision.py
├── test_validators.py
├── test_standard_engine.py
├── test_percentage_engine.py
├── test_scientific_engine.py
├── test_programmer_engine.py
├── test_statistics_engine.py
├── test_graph_engine.py
├── test_currency_service.py
└── test_conversion_service.py
```

### 5.2. Pruebas de integración (`tests/integration/`)

**Objetivo:** verificar el contrato HTTP completo de cada endpoint.

**Qué se prueba:**
- Cada Blueprint con `client.post()` / `client.get()`.
- Códigos de estado HTTP (`200`, `400`, `422`, `503`).
- Estructura del envelope JSON (`status`, `data`, `error`, `meta`).
- Códigos de negocio de error (`40001`, `42201`, etc.).
- Cabeceras de seguridad (`X-Content-Type-Options`, `X-Frame-Options`).
- Comportamiento del `Content-Type` (rechazo de `text/plain`).
- Rate limiting en endpoints costosos (si aplica).

**Estructura:**

```text
tests/integration/
├── conftest.py              # Fixtures: client, app, config de testing
├── test_health_endpoint.py
├── test_calculate_endpoint.py
├── test_percentage_endpoint.py
├── test_scientific_endpoint.py
├── test_programmer_endpoint.py
├── test_statistics_endpoint.py
├── test_graph_endpoint.py
├── test_conversion_endpoint.py
└── test_error_envelope.py    # Consistencia del envelope en todos los endpoints
```

### 5.3. Pruebas de seguridad (`tests/security/`)

**Objetivo:** verificar que el parser AST y los validadores resisten ataques.

**Qué se prueba:**
- Expresiones maliciosas (`__import__('os')`, `().__class__`, etc.).
- Nodos AST prohibidos (`Attribute`, `Subscript`, `Lambda`, `List`, `Dict`).
- Límites de seguridad (longitud > 500, profundidad > 50, factorial > 1000).
- Intentos de bypass con unicode (`π` es válido, `√` no).
- Rechazo de operadores no permitidos (`//`, `**`, `and`, `or`).
- Rechazo de funciones no whitelisted en cada modo.
- Payloads con tipos incorrectos (bool como número, `NaN` en JSON, etc.).

**Estructura:**

```text
tests/security/
├── test_ast_whitelist.py
├── test_expression_injection.py
├── test_limits_enforcement.py
├── test_input_validation.py
└── test_dos_prevention.py
```

**Referencia:** casos concretos de `gramatica-expresiones.md` §9 y §12.2.

### 5.4. Pruebas de casos límite (transversales)

Se distribuyen entre `unit/`, `integration/` y `security/` según corresponda. Cubren:

| Categoría | Ejemplos |
|---|---|
| **División por cero** | `10 / 0`, `10 % 0`, `-7 % 0` → `42201` |
| **Dominios inválidos** | `sqrt(-4)` en modo estándar → `42201`; `ln(-1)` → `42201` |
| **Valores extremos** | `2^100` (result_str), `exp(1000)` → `42203`, `factorial(1001)` → `42202` |
| **Precisión** | `0.1 + 0.2` en Decimal = `0.3`; `round(2.5) = 3` (no `2`) |
| **ANS sin valor** | `expression: "ANS + 1"` sin `ans` → `42201` |
| **Rangos inválidos** | `x_min >= x_max`, `step <= 0` → `40001` |
| **Límites de payload** | Expresión de 501 caracteres → `41301` |
| **Discontinuidades** | `1/x` con `x=0` → `excluded_count: 1` |

### 5.5. Pruebas manuales / visuales (fase de QA)

**Objetivo:** verificar la UI que no puede testearse automáticamente y producir los recursos visuales para el `README.md`.

**Ver `§11. Manual testing checklist` y `§12. Recursos visuales`.**

## 6. Herramientas y configuración

### 6.1. Stack de testing

| Herramienta | Rol | Referencia |
|---|---|---|
| **`pytest`** | Framework principal de pruebas | `requirements.txt` |
| **`pytest-cov`** | Medición de cobertura | `requirements.txt` |
| **`pytest-mock`** | Mocking (alternativa a `unittest.mock`) | `requirements.txt` |
| **`coverage`** | Backend de cobertura (dependencia de `pytest-cov`) | `requirements.txt` |
| **`unittest.mock`** | Mocking (stdlib de Python) | Estándar |

### 6.2. Configuración de pytest

Crear `pytest.ini` en la raíz del proyecto:

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts =
    -ra
    --strict-markers
    --cov=app
    --cov-report=term-missing
    --cov-report=html:htmlcov
    --cov-fail-under=80
markers =
    unit: pruebas unitarias de core, engines y services
    integration: pruebas de endpoints Flask
    security: pruebas de seguridad AST y límites
```

**Explicación de flags:**
- `-ra`: muestra resumen de todas las pruebas no pasadas.
- `--strict-markers`: rechaza marcadores no definidos (evita typos).
- `--cov=app`: mide cobertura del paquete `app/`.
- `--cov-report=term-missing`: muestra líneas no cubiertas en terminal.
- `--cov-report=html:htmlcov`: genera reporte HTML en `htmlcov/`.
- `--cov-fail-under=80`: falla el run si la cobertura baja de 80 %.

### 6.3. Configuración de `TestingConfig`

En `app/config.py`:

```python
class TestingConfig(BaseConfig):
    TESTING = True
    RATES_CACHE_TTL = 0            # Forzar refresh en cada request para tests
    RATES_TIMEOUT = 1              # Timeout corto
    MINDIcador_BASE_URL = "http://mock.local/api"  # Será mockeado
    RATE_LIMIT_ENABLED = False     # Deshabilitar rate limiting en tests
    WTF_CSRF_ENABLED = False
```

`RATES_CACHE_TTL = 0` es especialmente importante: permite que las pruebas de `CurrencyService` controlen explícitamente cuándo se simula caché *fresh* vs. *stale*, sin depender de tiempo real.

## 7. Estructura de `tests/`

```text
tests/
├── __init__.py
├── conftest.py                    # Fixtures globales
├── unit/
│   ├── __init__.py
│   ├── test_expression_parser.py
│   ├── test_math_evaluator.py
│   ├── test_precision.py
│   ├── test_validators.py
│   ├── test_standard_engine.py
│   ├── test_percentage_engine.py
│   ├── test_scientific_engine.py
│   ├── test_programmer_engine.py
│   ├── test_statistics_engine.py
│   ├── test_graph_engine.py
│   ├── test_currency_service.py
│   └── test_conversion_service.py
├── integration/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_health_endpoint.py
│   ├── test_calculate_endpoint.py
│   ├── test_percentage_endpoint.py
│   ├── test_scientific_endpoint.py
│   ├── test_programmer_endpoint.py
│   ├── test_statistics_endpoint.py
│   ├── test_graph_endpoint.py
│   ├── test_conversion_endpoint.py
│   └── test_error_envelope.py
└── security/
    ├── __init__.py
    ├── test_ast_whitelist.py
    ├── test_expression_injection.py
    ├── test_limits_enforcement.py
    ├── test_input_validation.py
    └── test_dos_prevention.py
```

## 8. Fixtures y helpers

### 8.1. `tests/conftest.py` (raíz)

Fixtures globales accesibles a todos los niveles:

```python
import pytest
from app import create_app
from app.config import TestingConfig


@pytest.fixture
def app():
    """Instancia de Flask configurada para testing."""
    app = create_app(TestingConfig)
    yield app


@pytest.fixture
def client(app):
    """Cliente HTTP de pruebas para Flask."""
    return app.test_client()


@pytest.fixture
def mock_mindicador(mocker):
    """Mock por defecto de Mindicador con datos válidos."""
    mock_response = mocker.Mock()
    mock_response.raise_for_status = mocker.Mock()
    mock_response.json.return_value = {
        "version": "1.3.0",
        "fecha": "2026-12-14",
        "dolar": {
            "codigo": "dolar",
            "nombre": "Dólar observado",
            "unidad_medida": "Pesos",
            "fecha": "2026-12-13",
            "valor": 940.53,
        },
        "uf": {
            "codigo": "uf",
            "nombre": "Unidad de fomento (UF)",
            "unidad_medida": "Pesos",
            "fecha": "2026-12-13",
            "valor": 39618.08,
        },
    }
    mocker.patch("requests.get", return_value=mock_response)
    return mock_response
```

### 8.2. `tests/integration/conftest.py`

Fixtures específicas de integración:

```python
import pytest


@pytest.fixture
def json_headers():
    """Headers estándar para solicitudes JSON."""
    return {"Content-Type": "application/json", "Accept": "application/json"}
```

## 9. Convenciones de escritura de pruebas

### 9.1. Nomenclatura

| Elemento | Convención | Ejemplo |
|---|---|---|
| Archivo | `test_<modulo>.py` | `test_standard_engine.py` |
| Clase (opcional) | `Test<Concepto>` | `TestDivisionByZero` |
| Función | `test_<comportamiento_esperado>` | `test_returns_zero_for_empty_sum` |
| Fixture | `<nombre_descriptivo>` | `mock_mindicador`, `client` |
| Constante de prueba | `UPPER_SNAKE_CASE` | `SAMPLE_DATA = [1, 2, 3]` |

### 9.2. Patrón Arrange-Act-Assert

Todas las pruebas siguen el patrón AAA:

```python
def test_discount_applies_40_percent():
    # Arrange
    engine = PercentageEngine()
    amount = Decimal("50000")
    percentage = Decimal("40")

    # Act
    result = engine.execute("discount", amount=amount, percentage=percentage)

    # Assert
    assert result["final_amount"] == 30000
    assert result["discount_amount"] == 20000
```

### 9.3. Un assert por concepto

Se prefieren varios `assert` en la misma prueba cuando verifican **el mismo concepto** (como arriba). Se evita un `assert` por función cuando la prueba es corta y clara.

### 9.4. Nombres descriptivos

**Mal:** `test_calculate_1`, `test_discount`, `test_error`.
**Bien:** `test_discount_applies_40_percent`, `test_division_by_zero_returns_42201`, `test_ans_without_value_raises_math_domain_error`.

### 9.5. Agrupación con clases (opcional)

Para pruebas numerosas sobre el mismo concepto, se agrupa:

```python
class TestStandardEngineDivision:
    def test_exact_division(self):
        ...
    def test_decimal_division(self):
        ...
    def test_division_by_zero_raises(self):
        ...
```

### 9.6. Parametrización

Para pruebas con múltiples casos del mismo patrón:

```python
import pytest

@pytest.mark.parametrize("expression,expected", [
    ("2 + 3", 5),
    ("10 - 3", 7),
    ("6 * 7", 42),
    ("10 / 2", 5.0),
    ("2 ^ 10", 1024),
])
def test_standard_operations(expression, expected):
    result = evaluate_standard(expression)
    assert result == expected
```

**Ventaja:** una sola prueba ejecutada N veces con casos distintos, con reporte individual en `pytest`.

## 10. Ejecución de pruebas — Comandos y salidas esperadas

Esta sección es **operativa**: los comandos se pueden copiar y ejecutar.

### 10.1. Ejecución completa

```bash
pytest
```

**Salida esperada (ejemplo de un proyecto maduro):**

```text
============================= test session starts ==============================
platform linux -- Python 3.12.1, pytest-8.3.4, pluggy-1.5.0
rootdir: /home/user/ProCalc
configfile: pytest.ini
testpaths: tests
plugins: cov-6.0.0, mock-3.14.0
collected 310 items

tests/unit/test_expression_parser.py ...................... [  7%]
tests/unit/test_math_evaluator.py .......................... [ 15%]
tests/unit/test_precision.py ............................... [ 22%]
tests/unit/test_validators.py .............................. [ 28%]
tests/unit/test_standard_engine.py ......................... [ 36%]
tests/unit/test_percentage_engine.py ....................... [ 42%]
tests/unit/test_scientific_engine.py ....................... [ 52%]
tests/unit/test_programmer_engine.py ....................... [ 60%]
tests/unit/test_statistics_engine.py ....................... [ 67%]
tests/unit/test_graph_engine.py ............................ [ 72%]
tests/unit/test_currency_service.py ........................ [ 76%]
tests/unit/test_conversion_service.py ...................... [ 80%]
tests/integration/test_calculate_endpoint.py ............... [ 83%]
tests/integration/test_percentage_endpoint.py .............. [ 85%]
tests/integration/test_scientific_endpoint.py .............. [ 87%]
tests/integration/test_programmer_endpoint.py .............. [ 89%]
tests/integration/test_statistics_endpoint.py .............. [ 91%]
tests/integration/test_graph_endpoint.py ................... [ 93%]
tests/integration/test_conversion_endpoint.py .............. [ 95%]
tests/integration/test_health_endpoint.py .................. [ 96%]
tests/integration/test_error_envelope.py ................... [ 97%]
tests/security/test_ast_whitelist.py ....................... [ 98%]
tests/security/test_expression_injection.py ................ [ 99%]
tests/security/test_limits_enforcement.py .................. [100%]

---------- coverage: platform linux, python 3.12.1-final-0 -----------
Name                                    Stmts   Miss  Cover   Missing
---------------------------------------------------------------------
app/__init__.py                            42      3    93%   28-30
app/config.py                              25      1    96%   14
app/api/__init__.py                        18      0   100%
app/api/calculate_routes.py                38      2    95%   45, 67
app/api/percentage_routes.py               42      2    95%   52, 78
app/api/scientific_routes.py               45      3    93%   58-60
app/api/programmer_routes.py               40      2    95%   51, 73
app/api/statistics_routes.py               35      1    97%   42
app/api/graph_routes.py                    50      4    92%   67-70
app/api/conversion_routes.py               55      5    91%   78-82
app/api/health_routes.py                   22      0   100%
app/core/expression_parser.py              88      4    95%   112-115
app/core/math_evaluator.py                 76      3    96%   89-91
app/core/precision.py                      34      1    97%   22
app/core/validators.py                     52      2    96%   34, 67
app/core/exceptions.py                     46      0   100%
app/engines/standard_engine.py             68      2    97%   45, 88
app/engines/percentage_engine.py           74      3    96%   56-58
app/engines/scientific_engine.py          112      6    95%   123-128
app/engines/programmer_engine.py           86      4    95%   67-70
app/engines/statistics_engine.py           64      2    97%   44, 78
app/engines/graph_engine.py                82      5    94%   90-94
app/services/math_service.py               54      2    96%   34, 78
app/services/currency_service.py           78      4    95%   89-92
app/services/conversion_service.py         96      5    95%   134-138
app/services/graph_service.py              44      1    98%   32
---------------------------------------------------------------------
TOTAL                                    1521     70    95%
Coverage HTML written to dir: /home/user/ProCalc/htmlcov
Required test coverage of 80% reached. Total coverage: 95.40%

============================== 310 passed in 4.23s ==============================
```

**Observaciones:**
- 310 pruebas pasando en ~4 segundos es señal de una suite bien estructurada.
- Cobertura total ≥ 80 % (aquí 95 %), con `--cov-fail-under=80` garantizando que no baje.
- El reporte HTML en `htmlcov/index.html` permite inspeccionar líneas no cubiertas visualmente.

### 10.2. Ejecución por nivel

```bash
# Solo unitarias
pytest tests/unit/

# Solo integración
pytest tests/integration/

# Solo seguridad
pytest tests/security/
```

**Salida esperada (solo unitarias):**

```text
tests/unit/test_expression_parser.py ...................... [ 10%]
tests/unit/test_math_evaluator.py .......................... [ 22%]
...
==================================== 210 passed in 1.85s ====================================
```

### 10.3. Ejecución con filtro por marcador

```bash
pytest -m unit
pytest -m integration
pytest -m security
```

### 10.4. Ejecución de un archivo específico

```bash
pytest tests/unit/test_standard_engine.py
```

**Salida esperada:**

```text
============================= test session starts ==============================
collected 28 items

tests/unit/test_standard_engine.py .......................... [100%]

---------- coverage: platform linux, python 3.12.1-final-0 -----------
...
============================== 28 passed in 0.42s ==============================
```

### 10.5. Ejecución de una prueba específica

```bash
pytest tests/unit/test_standard_engine.py::TestStandardEngineDivision::test_division_by_zero_raises
```

**Salida esperada:**

```text
============================= test session starts ==============================
collected 1 item

tests/unit/test_standard_engine.py::TestStandardEngineDivision::test_division_by_zero_raises PASSED [100%]

============================== 1 passed in 0.31s ==============================
```

### 10.6. Ejecución con modo verbose

```bash
pytest -v
```

**Salida esperada (extracto):**

```text
tests/unit/test_standard_engine.py::test_addition PASSED                  [  1%]
tests/unit/test_standard_engine.py::test_subtraction PASSED               [  2%]
tests/unit/test_standard_engine.py::test_multiplication PASSED            [  3%]
tests/unit/test_standard_engine.py::test_division PASSED                  [  4%]
tests/unit/test_standard_engine.py::test_division_by_zero PASSED          [  5%]
...
```

### 10.7. Ejecución con reporte de cobertura HTML

```bash
pytest --cov=app --cov-report=html
```

Abre `htmlcov/index.html` en el navegador para ver el reporte visual con líneas resaltadas en rojo (no cubiertas) y verde (cubiertas).

**Salida en terminal (adicional):**

```text
Coverage HTML written to dir: /home/user/ProCalc/htmlcov
```

### 10.8. Ejecución con output detallado de fallos

```bash
pytest --tb=long
```

Útil para debug de fallos. Para salida mínima en CI: `pytest --tb=short`.

### 10.9. Ejecución paralela (opcional, futuro)

Si la suite crece por encima de 10 segundos:

```bash
pip install pytest-xdist
pytest -n auto
```

**No se incluye en V1**, pero se contempla si el tiempo total de pruebas lo justifica.

### 10.10. Verificación rápida antes de commit

```bash
pytest -q --tb=line
```

**Salida esperada (modo silencioso):**

```text
.................................................. [100%]
310 passed in 4.23s
```

## 11. Estrategia de mocking de Mindicador

### 11.1. Principios

1.  **Nunca se hace una llamada HTTP real en las pruebas.** `requests.get` se mockea con `pytest-mock`.
2.  **Cada prueba controla el escenario de Mindicador.** Éxito, timeout, error 500, JSON malformado, falta de indicadores.
3.  **El estado de la caché se controla con el fixture `CurrencyService`.** Se puede inyectar un servicio con caché *fresh*, *stale* o *empty*.

### 11.2. Patrones de mocking

**Escenario 1: Mindicador responde OK.**

```python
def test_currency_service_fetches_fresh_data(mocker):
    mock_response = mocker.Mock()
    mock_response.raise_for_status = mocker.Mock()
    mock_response.json.return_value = {
        "dolar": {"valor": 940.53, "fecha": "2026-12-13"},
        "uf": {"valor": 39618.08, "fecha": "2026-12-13"},
    }
    mocker.patch("requests.get", return_value=mock_response)

    service = CurrencyService(ttl_seconds=3600, timeout_seconds=3)
    rates = service.get_rates()

    assert rates["indicators"]["dolar"]["value"] == 940.53
    assert rates["freshness"] == "fresh"
```

**Escenario 2: Mindicador da timeout, hay caché previa.**

```python
def test_currency_service_fallback_to_stale(mocker):
    # Primero: mock exitoso para poblar caché
    ok_response = mocker.Mock()
    ok_response.json.return_value = {
        "dolar": {"valor": 940.53, "fecha": "2026-12-13"},
        "uf": {"valor": 39618.08, "fecha": "2026-12-13"},
    }
    mocker.patch("requests.get", return_value=ok_response)

    service = CurrencyService(ttl_seconds=0, timeout_seconds=3)
    service.get_rates()  # Pobla caché

    # Segundo: mock con timeout
    mocker.patch(
        "requests.get",
        side_effect=requests.exceptions.Timeout("Timeout"),
    )

    rates = service.get_rates()

    assert rates["freshness"] == "stale"
    assert rates["indicators"]["dolar"]["value"] == 940.53
```

**Escenario 3: Mindicador da timeout sin caché.**

```python
def test_currency_service_raises_without_cache(mocker):
    mocker.patch(
        "requests.get",
        side_effect=requests.exceptions.Timeout("Timeout"),
    )

    service = CurrencyService(ttl_seconds=3600, timeout_seconds=3)

    with pytest.raises(ExternalServiceError):
        service.get_rates()
```

## 12. Cobertura de código

### 12.1. Objetivo mínimo

**80 % de cobertura global.** Se exige por defecto en `pytest.ini` con `--cov-fail-under=80`.

### 12.2. Objetivo por módulo (recomendado)

| Módulo | Objetivo | Justificación |
|---|---:|---|
| `app/core/` | ≥ 90 % | Es el núcleo crítico; casi todo debe estar cubierto. |
| `app/engines/` | ≥ 90 % | Motores matemáticos: la lógica se testea exhaustivamente. |
| `app/services/` | ≥ 80 % | Servicios con dependencias externas mockeadas. |
| `app/api/` | ≥ 80 % | Endpoints con casos válidos e inválidos. |
| `app/__init__.py` y `config.py` | ≥ 70 % | Código de bootstrap; parte es boilerplate. |

### 12.3. Exclusiones legítimas

Se permite excluir con `# pragma: no cover`:

- Ramas defensivas imposibles (ej. `raise` de fallback que no debería alcanzarse).
- Código de `if __name__ == "__main__":`.
- Manjeadores de `sys.excepthook` o logging de debug.

**Regla:** toda exclusión debe tener un comentario justificando por qué.

### 12.4. Interpretación del reporte

- **Líneas rojas en `htmlcov/`:** código no ejecutado por ninguna prueba.
- **Líneas amarillas (parciales):** ramas dentro de un `if/else` no cubiertas.
- **Archivos 100 %:** ideal para `core/` y `engines/`; difícil para `api/` (algunas rutas de error son difíciles de alcanzar sin código de test complejo).

### 12.5. Cuándo revisar cobertura

- **Al finalizar cada fase:** verificar que el módulo nuevo tiene ≥ 80 %.
- **Antes de cada PR:** verificar que la cobertura global no bajó.
- **En la fase de QA final:** verificar que todos los módulos cumplen sus objetivos.

## 13. Workflow de testing durante el desarrollo

### 13.1. Ciclo por fase

```mermaid
flowchart TD
    A[Implementar función<br/>o módulo] --> B[Escribir pruebas<br/>en paralelo]
    B --> C[Ejecutar pytest<br/>del módulo]
    C --> D{¿Pasan?}
    D -->|No| E[Debug y corregir]
    E --> C
    D -->|Sí| F[Verificar cobertura<br/>del módulo]
    F --> G{¿≥ 80%?}
    G -->|No| H[Escribir más pruebas<br/>para cubrir]
    H --> C
    G -->|Sí| I[Commit con<br/>pruebas incluidas]
    I --> J[Siguiente<br/>función/módulo]
```

### 13.2. Antes de cada commit

```bash
pytest -q
```

Verificar que todo pasa. Si hay fallos, no commitear.

### 13.3. Antes de cada PR a `main`

```bash
pytest --cov=app --cov-report=html
pytest -m security
```

Verificar:
- [ ] Todos los tests pasan.
- [ ] Cobertura ≥ 80 % global.
- [ ] Cobertura ≥ 90 % en el módulo nuevo (si aplica).
- [ ] Cero warnings de `pytest`.
- [ ] Cero `print()` de debug en el código de producción.

### 13.4. Convención de commits de tests

```text
test: add standard engine unit tests
test: add integration tests for percentage endpoint
test: add security tests for AST whitelist
fix: correct precision in percentage engine (regression test added)
```

Los commits de tests pueden ir junto al código (`feat: implement standard engine with tests`) o separados (`test: ...`). Se prefiere **junto al código** en la misma rama.

## 14. Pruebas de integración — patrón de referencia

### 14.1. Estructura típica

```python
# tests/integration/test_calculate_endpoint.py
class TestCalculateEndpoint:
    def test_addition_returns_200_with_result(self, client, json_headers):
        response = client.post(
            "/api/calculate",
            json={"expression": "2 + 3"},
            headers=json_headers,
        )

        assert response.status_code == 200
        body = response.get_json()
        assert body["status"] == "success"
        assert body["data"]["expression"] == "2 + 3"
        assert body["data"]["result"] == 5
        assert body["data"]["result_type"] == "integer"

    def test_division_by_zero_returns_42201(self, client, json_headers):
        response = client.post(
            "/api/calculate",
            json={"expression": "10 / 0"},
            headers=json_headers,
        )

        assert response.status_code == 422
        body = response.get_json()
        assert body["status"] == "error"
        assert body["error"]["code"] == 42201

    def test_missing_expression_returns_40001(self, client, json_headers):
        response = client.post(
            "/api/calculate",
            json={},
            headers=json_headers,
        )

        assert response.status_code == 400
        body = response.get_json()
        assert body["error"]["code"] == 40001

    def test_malicious_expression_returns_42205(self, client, json_headers):
        response = client.post(
            "/api/calculate",
            json={"expression": "().__class__.__bases__"},
            headers=json_headers,
        )

        assert response.status_code == 422
        body = response.get_json()
        assert body["error"]["code"] == 42205
```

**Observaciones:**
- Cada test verifica código HTTP **y** código de negocio **y** estructura del body.
- Se usan fixtures (`client`, `json_headers`) para evitar setup repetido.
- Los casos de error son ciudadanos de primera clase.

### 14.2. Estructura de tests de envelope

```python
# tests/integration/test_error_envelope.py
import pytest

ENDPOINTS = [
    ("/api/calculate", {"expression": "1/0"}),
    ("/api/percentage", {"operation": "unknown"}),
    ("/api/scientific", {"expression": "asin(2)"}),
    ("/api/programmer", {"operation": "convert", "base": "INVALID", "operand_a": "1"}),
    ("/api/statistics", {"operation": "mean", "data": []}),
    ("/api/graph", {"functions": [], "x_min": 0, "x_max": 1, "step": 0.5}),
    ("/api/convert", {"category": "invalid"}),
]

@pytest.mark.parametrize("endpoint,payload", ENDPOINTS)
def test_error_envelope_consistency(client, json_headers, endpoint, payload):
    response = client.post(endpoint, json=payload, headers=json_headers)
    body = response.get_json()

    # Estructura consistente
    assert body["status"] == "error"
    assert "code" in body["error"]
    assert "message" in body["error"]
    assert isinstance(body["error"]["code"], int)
    assert isinstance(body["error"]["message"], str)
    assert len(body["error"]["message"]) > 0
```

**Propósito:** garantizar que **todos** los endpoints devuelven el envelope de error consistente, sin importar qué tipo de error sea.

## 15. Checklist de pruebas manuales para frontend (Fase 10)

Una vez que la UI esté construida, se ejecuta el siguiente checklist **en el navegador real**, no automatizado.

### 15.1. Checklist por modo

**Modo estándar:**
- [ ] Escribir `2 + 3` en display → resultado `5` visible.
- [ ] `2 + 3 * 4` → `14` (precedencia respetada).
- [ ] `(2 + 3) * 4` → `20`.
- [ ] `2 ^ 10` → `1024` (o notación científica `1.024e3`).
- [ ] `10 / 0` → mensaje de error `"División por cero."` visible.
- [ ] `ANS + 1` sin valor previo → error `"ANS no está definida"`.
- [ ] Realizar `2 + 3 = 5`, luego `ANS * 2 = 10` (ANS funciona).
- [ ] Notación científica `1.5e3` → `1500`.

**Modo porcentual:**
- [ ] Descuento: `amount=50000, percentage=40` → `final_amount=30000`.
- [ ] Incremento: `amount=50000, percentage=19` → `final_amount=59500`.
- [ ] Variación: `40000 → 50000` → `+25%` y `direction: increase`.
- [ ] Operación inválida → mensaje de error claro.

**Modo científico:**
- [ ] Cambiar `angle_mode` de RAD a DEG → `sin(30)` cambia de `-0.988` a `0.5`.
- [ ] `tan(90)` en DEG → error "asíntota".
- [ ] `log(100)` → `2.0`.
- [ ] `factorial(5)` → `120`.
- [ ] `sqrt(-4)` → resultado complejo `0+2i`.

**Modo programador:**
- [ ] Introducir `255` en DEC → panel muestra `FF` (HEX), `11111111` (BIN), `377` (OCT) simultáneamente.
- [ ] Patrón de 32 bits visible: `00000000000000000000000011111111`.
- [ ] Introducir `-1` en DEC → `FFFFFFFF` en HEX, 32 `1`s en BIN.
- [ ] Operación `AND` con `1100` y `1010` → `1000`.
- [ ] Carácter inválido `G` en HEX → error visible.

**Modo estadística:**
- [ ] Array `[1, 2, 3, 4, 5]` → media `3.0`.
- [ ] Mismo array → varianza poblacional `2.0`, muestral `2.5` (ambas visibles).
- [ ] Array con multimodal → modos múltiples listados.
- [ ] Percentil 90 → valor correcto.

**Modo gráficos:**
- [ ] Añadir función `x^2` → parábola visible.
- [ ] Añadir segunda función `sin(x)` → dos curvas superpuestas con colores distintos.
- [ ] Ajustar `x_min = -5, x_max = 5, step = 0.1` → gráfico actualizado.
- [ ] Función `1/x` → discontinuidad visible en `x=0` (no se dibuja línea vertical).
- [ ] Función inválida `y + 1` → mensaje de error claro.

**Modo conversiones:**
- [ ] `100 USD → CLP` → resultado + `rate_used` + `rate_reference_date` visibles.
- [ ] Cambiar `from` y `to` funciona en ambas direcciones.
- [ ] `1 ha → m2` → `10000`.
- [ ] `0 C → F` → `32.0`.
- [ ] Temperatura Kelvin negativa → error de dominio visible.

**Historial:**
- [ ] Realizar 3 cálculos → historial muestra 3 entradas en orden inverso.
- [ ] Hacer clic en una entrada → recupera la expresión y resultado.
- [ ] Realizar 20 cálculos → historial mantiene solo 15 (FIFO verificado).
- [ ] Cerrar pestaña y abrir nueva → historial vacío (`sessionStorage`).

**Temas:**
- [ ] Cambiar a tema claro → todos los componentes se ven correctamente.
- [ ] Cambiar a tema oscuro → idem.
- [ ] Preferencia de tema persiste durante la sesión.

### 15.2. Checklist de usabilidad

- [ ] Todos los botones son clicables (sin áreas muertas).
- [ ] El foco es visible al navegar con `Tab`.
- [ ] Los errores se muestran de forma comprensible (no stack traces).
- [ ] La UI es responsive en 320 px, 768 px, 1440 px.
- [ ] Los controles son accesibles con teclado físico (números, operadores, Enter, Backspace, Escape).
- [ ] No hay scroll horizontal no deseado en móvil.
- [ ] Los textos son legibles (contraste suficiente).

### 15.3. Checklist por navegador

- [ ] Chrome (última versión).
- [ ] Firefox (última versión).
- [ ] Edge (última versión).
- [ ] Safari (última versión, si hay acceso a macOS).

## 16. Recursos visuales — Estrategia de capturas y demos

Los recursos visuales son **parte integral de la documentación del proyecto**. Se producen en la fase de QA (Fase 11) y se integran en el `README.md` para que cualquiera que visite el repositorio pueda ver el resultado final.

### 16.1. Objetivo

- **Demostrar visualmente** que ProCalc funciona como se describe.
- **Mostrar la UI** en cada modo principal (estándar, porcentual, científico, programador, estadística, gráficos, conversiones).
- **Evidenciar la calidad** del proyecto como pieza de portafolio.

### 16.2. Ubicación de los recursos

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

**Convención:** prefijo numérico en el nombre (`01-`, `02-`, ...) para ordenar por relevancia en la galería del README.

### 16.3. Especificaciones de capturas

| Aspecto | Recomendación |
|---|---|
| **Resolución** | 1280×720 (HD) o 1920×1080 (Full HD) |
| **Formato** | PNG (lossless, buena compresión para UI) |
| **Tamaño** | < 300 KB por imagen (optimizar con TinyPNG o similares) |
| **Contenido** | UI limpia, sin datos de usuario reales, con tema oscuro (por defecto) |
| **Datos de ejemplo** | Usar valores representativos (`50000` para montos, `[1,2,3,4,5]` para estadística) |
| **Foco** | El display principal del modo debe ser el elemento más prominente |

### 16.4. Capturas planificadas

| ID | Nombre | Contenido | Modo |
|---|---|---|---|
| 01 | `01-standard-mode.png` | `2 + 3 * 4 = 14`, teclado visible | Estándar |
| 02 | `02-percentage-mode.png` | Descuento `50000, 40%` → `30000` | Porcentual |
| 03 | `03-scientific-mode.png` | `sin(30)` en DEG → `0.5`, panel de funciones visible | Científico |
| 04 | `04-programmer-mode.png` | Panel 4 bases simultáneas con `255 DEC` y patrón de 32 bits | Programador |
| 05 | `05-statistics-mode.png` | `[1,2,3,4,5]` con media `3.0`, varianza pob/muest | Estadística |
| 06 | `06-graph-mode.png` | `x^2` y `sin(x)` graficados en el mismo canvas | Gráficos |
| 07 | `07-conversion-mode.png` | `100 USD → CLP` con tasa y fecha visibles | Conversiones |
| 08 | `08-history-drawer.png` | Drawer abierto con 5–10 entradas | Transversal |
| 09 | `09-theme-light.png` | Modo estándar en tema claro | Transversal |
| 10 | `10-error-handling.png` | Mensaje de error `10 / 0` → `"División por cero."` | Estándar |
| 11 | `11-mobile-responsive.png` | Vista estándar en viewport 375×667 | Transversal |

### 16.5. GIFs de demostración

| ID | Nombre | Duración | Contenido |
|---|---|---|---|
| demo-1 | `demo-standard.gif` | 5–8 s | Escribir `2 + 3 * 4` → Enter → resultado `14` → historial se actualiza |
| demo-2 | `demo-graph.gif` | 5–8 s | Ir a gráficos → escribir `x^2` → ajustar rango → ver gráfico |

**Especificaciones:**

| Aspecto | Recomendación |
|---|---|
| **Resolución** | 1280×720 |
| **Frame rate** | 15–20 fps (suficiente para UI, menor tamaño) |
| **Duración** | 5–8 segundos (loop infinito) |
| **Formato** | GIF (compatibilidad universal) o WebM/MP4 (mejor compresión, pero menos soportado en README) |
| **Tamaño** | < 3 MB (GitHub renderiza GIFs grandes sin problemas, pero el tamaño afecta el clon) |

**Herramientas sugeridas:**

| Sistema | Herramienta |
|---|---|
| Linux | `Peek`, `SimpleScreenRecorder` |
| macOS | `Kap`, `QuickTime` + `gifski` |
| Windows | `ScreenToGif`, `ShareX` |
| Multiplataforma | `OBS Studio` con conversión posterior |

### 16.6. Integración con el `README.md`

Al finalizar la Fase 11, el `README.md` se actualiza con una **sección de capturas** y una **sección de demo GIF** al inicio del documento. Estructura propuesta:

```markdown
# 🧮 ProCalc — Calculadora Web Híbrida

> Una calculadora web modular, segura y extensible...

![Modo estándar](docs/assets/screenshots/01-standard-mode.png)

## 🎬 Demo

![Demo modo estándar](docs/assets/demos/demo-standard.gif)

## 📸 Capturas

### Modo estándar
![Modo estándar](docs/assets/screenshots/01-standard-mode.png)

### Modo porcentual
![Modo porcentual](docs/assets/screenshots/02-percentage-mode.png)

### Modo científico
![Modo científico](docs/assets/screenshots/03-scientific-mode.png)

### Modo programador
![Modo programador](docs/assets/screenshots/04-programmer-mode.png)

### Modo estadística
![Modo estadística](docs/assets/screenshots/05-statistics-mode.png)

### Modo gráficos
![Modo gráficos](docs/assets/screenshots/06-graph-mode.png)

### Modo conversiones
![Modo conversiones](docs/assets/screenshots/07-conversion-mode.png)

### Historial
![Historial](docs/assets/screenshots/08-history-drawer.png)
```

**Nota sobre rutas:** las rutas son relativas al `README.md` (raíz del proyecto). GitHub las renderiza correctamente.

### 16.7. Sección "Cómo usar" en el README

Junto con las capturas, el README incluirá una sección **"Cómo usar ProCalc"** que explique brevemente cada modo. Ejemplo:

```markdown
## 🚀 Cómo usar ProCalc

### Modo estándar
Realiza operaciones aritméticas con precedencia matemática.
Ejemplos: `2 + 3 * 4`, `2 ^ 10`, `(2 + 3) * 4`, `sqrt(16)`.

### Modo porcentual
Calcula descuentos, incrementos, variaciones y porcentajes sucesivos.
Ejemplo: descuento del 40% sobre 50000 = 30000.

### Modo científico
Funciones trigonométricas (DEG/RAD), logaritmos, factoriales, combinatoria y números complejos.
Ejemplo: `sin(30)` en DEG = `0.5`.

### Modo programador
Conversión entre DEC/HEX/BIN/OCT, operaciones bit a bit y desplazamientos en 32 bits.
Ejemplo: `255 DEC` = `FF HEX` = `11111111 BIN` = `377 OCT`.

### Modo estadística
Media, mediana, moda, rango, varianza (poblacional y muestral), desviación estándar, cuartiles y percentiles.
Ejemplo: `[1, 2, 3, 4, 5]` → media `3.0`, varianza poblacional `2.0`.

### Modo gráficos
Grafica una o varias funciones con variable `x`.
Ejemplo: `x^2`, `sin(x)`, `1/x`.

### Conversiones
Convierte entre divisas (CLP, USD, UF) y unidades de medida (longitud, masa, temperatura, etc.).
Ejemplo: `100 USD → CLP`, `1 ha → m²`, `0 °C → 32 °F`.
```

**Beneficio:** cualquier persona que abra el repositorio puede entender qué hace ProCalc y cómo usarlo, sin necesidad de instalar ni ejecutar.

## 17. Integración continua (CI) — Consideraciones V1

### 17.1. Estado en V1

**No se configura CI en la V1.** El proyecto se ejecuta y testea localmente. Esta decisión es intencional:

- **Simplicidad inicial:** el proyecto es personal y está en fase de desarrollo activo.
- **Iteración rápida:** sin CI, el ciclo de feedback es inmediato (correr `pytest` localmente).
- **Cero dependencias de servicios externos** para el desarrollo.

### 17.2. Consideración futura (post-V1)

Si el proyecto se publica y recibe contribuciones, se puede añadir GitHub Actions con:

```yaml
# .github/workflows/tests.yml
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: pytest --cov=app --cov-fail-under=80
```

**No se incluye en V1**, pero se documenta como extensión natural.

## 18. Resumen de comandos de referencia

| Propósito | Comando |
|---|---|
| Correr toda la suite | `pytest` |
| Correr con cobertura HTML | `pytest --cov=app --cov-report=html` |
| Correr solo unitarias | `pytest tests/unit/` |
| Correr solo integración | `pytest tests/integration/` |
| Correr solo seguridad | `pytest tests/security/` |
| Correr por marcador | `pytest -m unit` |
| Correr un archivo | `pytest tests/unit/test_standard_engine.py` |
| Correr una prueba | `pytest tests/unit/test_standard_engine.py::test_addition` |
| Modo verbose | `pytest -v` |
| Modo silencioso | `pytest -q` |
| Fallar rápido | `pytest -x` |
| Ver traceback completo | `pytest --tb=long` |
| Solo traceback mínimo | `pytest --tb=line` |
| Abrir reporte HTML | `xdg-open htmlcov/index.html` (Linux) / `open` (macOS) / `start` (Windows) |
| Limpiar caché de pytest | `rm -rf .pytest_cache` |

## 19. Referencias

- `docs/requisitos/requisitos-funcionales.md`
- `docs/requisitos/requisitos-no-funcionales.md` (RNF-06)
- `docs/requisitos/especificacion-matematica.md`
- `docs/arquitectura/estructura-del-proyecto.md`
- `docs/arquitectura/arquitectura-del-backend.md`
- `docs/api/vision-general-api.md`
- `docs/api/gramatica-expresiones.md` (§9 y §12.2 — casos de seguridad)
- `docs/desarrollo/hoja-de-ruta.md` (fases y criterios de aceptación)
- `docs/desarrollo/guia-de-instalacion.md`

## 20. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición de la pirámide de pruebas, categorías (unit/integration/security/manual), herramientas (`pytest`, `pytest-cov`, `pytest-mock`), estructura de `tests/`, fixtures, convenciones de escritura, comandos de ejecución con salidas esperadas, mocking de Mindicador, cobertura objetivo, checklist de pruebas manuales para frontend, y estrategia de recursos visuales (capturas y GIFs) para el `README.md`. |