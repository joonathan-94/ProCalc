# Guía de Instalación — ProCalc

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Guía de Instalación |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento describe el procedimiento para **clonar, instalar, ejecutar y verificar** ProCalc en un entorno local. Está dirigido a cualquier desarrollador que quiera ejecutar el proyecto, incluido el propio autor en una máquina nueva.

**Nota de estado:** al momento de escribir este documento, el proyecto se encuentra en Fase 0 (planificación y diseño técnico). Los comandos aquí descritos corresponden al procedimiento previsto y se validarán y actualizarán al completar la Fase 1 (fundamentos del motor matemático) y la Fase 9 (API REST). Cualquier ajuste se reflejará en el historial de cambios.

## 3. Requisitos previos

### 3.1. Software requerido

| Herramienta | Versión mínima | Verificación | Notas |
|---|---|---|---|
| **Python** | 3.12 | `python --version` | En Linux/macOS puede ser `python3`. |
| **pip** | Incluido con Python | `pip --version` | Se usa para instalar dependencias. |
| **Git** | Cualquier versión reciente | `git --version` | Para clonar el repositorio. |
| **Editor de código** | — | — | Recomendado: Visual Studio Code. |
| **Navegador web** | Última versión | — | Chrome, Firefox, Edge o Safari. |

### 3.2. Software opcional

| Herramienta | Uso |
|---|---|
| **Git Bash** (Windows) | Terminal Unix-like en Windows; recomendada para seguir los comandos de esta guía. |
| **curl** | Verificación de endpoints desde terminal. |
| **httpie** | Alternativa a `curl` con sintaxis más legible. |

### 3.3. Conocimientos previos

- Uso básico de terminal (navegación de directorios, ejecución de comandos).
- Nociones de Python y entornos virtuales.
- Nociones de Git (clonar, cambiar de rama).

## 4. Inicio rápido (TL;DR)

Para quien quiera ejecutar sin leer todo:

```bash
# 1. Clonar
git clone https://github.com/joonathan-94/ProCalc.git
cd ProCalc

# 2. Crear y activar entorno virtual (Linux/macOS)
python3 -m venv venv
source venv/bin/activate

# 2b. En Windows Git Bash
# python -m venv venv
# source venv/Scripts/activate

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Ejecutar pruebas
pytest

# 5. Ejecutar la aplicación
python run.py

# 6. Abrir en el navegador
# http://127.0.0.1:5000
```

## 5. Procedimiento detallado

### 5.1. Clonar el repositorio

```bash
git clone https://github.com/joonathan-94/ProCalc.git
cd ProCalc
```

**Verificación:** el directorio actual debe contener `README.md` y la carpeta `docs/`.

```bash
ls
```

Salida esperada (aproximada, según el estado de implementación):

```text
README.md  docs/  requirements.txt  ...
```

### 5.2. Crear y activar el entorno virtual

El entorno virtual aísla las dependencias del proyecto de las del sistema.

#### 5.2.1. Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

#### 5.2.2. Windows — Git Bash

```bash
python -m venv venv
source venv/Scripts/activate
```

#### 5.2.3. Windows — PowerShell

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

> **Nota:** si PowerShell bloquea la ejecución de scripts, ejecutar una vez:
> `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`

#### 5.2.4. Windows — CMD

```cmd
python -m venv venv
venv\Scripts\activate.bat
```

**Verificación:** el prompt debe mostrar el prefijo `(venv)`.

```text
(venv) user@host:~/ProCalc$
```

Para desactivar el entorno virtual en cualquier momento:

```bash
deactivate
```

### 5.3. Instalar dependencias

Con el entorno virtual activo:

```bash
pip install -r requirements.txt
```

**Verificación:**

```bash
pip list
```

Debe incluir, como mínimo, las dependencias declaradas en `requirements.txt`. En la V1 se esperan:

| Paquete | Uso |
|---|---|
| `Flask` | Framework backend y API REST |
| `requests` | Consumo de Mindicador |
| `pytest` | Framework de pruebas |
| `pytest-cov` | Cobertura de pruebas |
| `pytest-mock` | Mocking en pruebas |
| `flask-limiter` | Rate limiting (si se incluye en la implementación) |
| `pydantic` o `marshmallow` | Validación de esquemas (según decisión de implementación) |

### 5.4. Configuración opcional (variables de entorno)

ProCalc funciona con valores por defecto para la V1. Si se desea personalizar, se pueden definir variables de entorno o un archivo `.env` en la raíz del proyecto.

| Variable | Default | Descripción |
|---|---|---|
| `FLASK_ENV` | `development` | Entorno de ejecución (`development`, `testing`, `production`). |
| `RATES_CACHE_TTL` | `3600` | TTL de la caché de indicadores (segundos). |
| `RATES_TIMEOUT` | `3` | Timeout de conexión a Mindicador (segundos). |
| `SECRET_KEY` | *(generada en desarrollo)* | Clave secreta de Flask (no usada en V1, reservada). |

**Nota:** en la V1 no se requiere `.env` para ejecutar localmente. Las variables se documentan para futuras configuraciones.

### 5.5. Ejecutar la aplicación

```bash
python run.py
```

**Salida esperada (aproximada):**

```text
 * Serving Flask app 'app' (lazy loading)
 * Environment: development
 * Debug mode: on
 * Running on http://127.0.0.1:5000 (Press CTRL+C to quit)
 * Restarting with stat
 * Debugger is active!
```

Abrir en el navegador:

```text
http://127.0.0.1:5000
```

**Alternativa con el comando `flask`:**

```bash
flask --app run run --debug
```

### 5.6. Verificar que la aplicación responde

#### 5.6.1. Desde el navegador

Abrir `http://127.0.0.1:5000/api/health`. Debe devolver un JSON similar a:

```json
{
    "status": "success",
    "data": {
        "app_status": "ok",
        "version": "1.0.0",
        "uptime_seconds": 12,
        "timestamp": "2026-12-14T10:30:00-03:00",
        "components": {
            "currency_cache": {
                "status": "empty",
                "has_data": false,
                "last_successful_fetch": null,
                "age_seconds": null,
                "ttl_seconds": 3600
            }
        }
    }
}
```

#### 5.6.2. Desde terminal con `curl`

```bash
curl http://127.0.0.1:5000/api/health
```

#### 5.6.3. Probar un cálculo

```bash
curl -X POST http://127.0.0.1:5000/api/calculate \
  -H "Content-Type: application/json" \
  -d '{"expression": "2 + 3 * 4"}'
```

**Respuesta esperada:**

```json
{
    "status": "success",
    "data": {
        "expression": "2 + 3 * 4",
        "result": 14,
        "result_type": "integer"
    }
}
```

## 6. Ejecutar las pruebas

Con el entorno virtual activo:

```bash
pytest
```

**Salida esperada (resumen):**

```text
============================= test session starts ==============================
collected N items
...
============================== N passed in X.XXs ==============================
```

Para ver cobertura:

```bash
pytest --cov=app --cov-report=html
```

Abrir el reporte HTML:

| Sistema | Comando |
|---|---|
| Linux | `xdg-open htmlcov/index.html` |
| macOS | `open htmlcov/index.html` |
| Windows (Git Bash) | `start htmlcov/index.html` |
| Windows (PowerShell) | `Invoke-Item htmlcov/index.html` |

**Referencia completa de comandos de testing:** `docs/desarrollo/estrategia-de-pruebas.md` §10.

## 7. Estructura del proyecto (referencia rápida)

```text
ProCalc/
├── app/                  # Código backend
│   ├── api/              # Blueprints (endpoints HTTP)
│   ├── core/             # Núcleo matemático (Python puro)
│   ├── engines/          # Motores de cálculo
│   ├── services/         # Orquestación y servicios externos
│   ├── config.py         # Configuración
│   └── __init__.py       # Application Factory
├── tests/                # Pruebas automatizadas
├── docs/                 # Documentación técnica
├── static/               # CSS, JS, assets
├── templates/            # Plantillas HTML
├── requirements.txt      # Dependencias
├── run.py                # Punto de entrada
└── README.md
```

**Referencia detallada:** `docs/arquitectura/estructura-del-proyecto.md`.

## 8. Solución de problemas comunes

### 8.1. `python: command not found` o `python3: command not found`

**Causa:** Python no está instalado o no está en el `PATH`.

**Solución:**
- Verificar instalación: `python --version` o `python3 --version`.
- En Windows, reinstalar Python marcando "Add Python to PATH".
- En Linux/macOS, instalar Python 3.12+ mediante el gestor de paquetes del sistema o `pyenv`.

### 8.2. Error al activar el entorno virtual en PowerShell

**Síntoma:** `cannot be loaded because running scripts is disabled on this system`.

**Solución:**

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Luego reintentar la activación.

### 8.3. `pip install` falla por permisos

**Causa:** se está instalando fuera del entorno virtual o sin permisos.

**Solución:**
- Verificar que el prompt muestre `(venv)`.
- Si no, activar el entorno virtual (§5.2).
- Evitar `sudo pip install`; siempre instalar dentro del venv.

### 8.4. Puerto 5000 ocupado

**Síntoma:** `OSError: [Errno 98] Address already in use` (Linux) o similar.

**Solución:**
- Detener el proceso que usa el puerto 5000.
- O ejecutar en otro puerto:

```bash
flask --app run run --port 5001
```

### 8.5. Mindicador no responde

**Síntoma:** las conversiones de divisas devuelven `50301` o `stale: true`.

**Comportamiento esperado:** es un fallo controlado. La aplicación sigue funcionando; las conversiones de unidades y el resto de módulos no dependen de Mindicador. Si hay caché previa, se devuelve con `stale: true` y advertencia.

**Solución:** verificar conectividad a `https://mindicador.cl/api`. Si el servicio está caído, esperar y reintentar.

### 8.6. Las pruebas fallan por timeout de Mindicador

**Causa:** alguna prueba no está mockeando `requests.get`.

**Solución:** revisar `tests/unit/test_currency_service.py` y `tests/integration/test_conversion_endpoint.py`; todas las llamadas externas deben estar mockeadas (`docs/desarrollo/estrategia-de-pruebas.md` §11).

### 8.7. `ModuleNotFoundError: No module named 'app'`

**Causa:** se está ejecutando desde un directorio incorrecto o sin el `PYTHONPATH` adecuado.

**Solución:**
- Ejecutar desde la raíz del proyecto (`ProCalc/`).
- Verificar que `app/__init__.py` existe.
- En algunos casos, ejecutar `python -m pytest` en lugar de `pytest`.

### 8.8. El navegador muestra la página pero los estilos no cargan

**Causa:** problemas de caché del navegador o rutas estáticas mal configuradas.

**Solución:**
- Recargar con `Ctrl+Shift+R` (hard reload).
- Verificar que `static/` está en la raíz del proyecto y que Flask sirve archivos estáticos correctamente.

## 9. Actualizar dependencias

Para actualizar las dependencias a sus últimas versiones compatibles:

```bash
pip install --upgrade -r requirements.txt
```

Para congelar las versiones actuales (si se decide fijar versiones):

```bash
pip freeze > requirements.txt
```

**Nota:** en V1 se recomienda mantener versiones flexibles (`Flask>=3.0`, etc.) y fijar solo cuando sea necesario por compatibilidad.

## 10. Limpiar el entorno

### 10.1. Desactivar el entorno virtual

```bash
deactivate
```

### 10.2. Eliminar el entorno virtual

```bash
rm -rf venv        # Linux/macOS/Git Bash
```

```powershell
Remove-Item -Recurse -Force venv   # PowerShell
```

### 10.3. Limpiar cachés de pruebas

```bash
rm -rf .pytest_cache htmlcov .coverage
```

## 11. Uso básico de ProCalc

Una vez ejecutando la aplicación, se puede usar desde el navegador. La interfaz incluye los siguientes modos:

| Modo | Descripción | Ejemplo |
|---|---|---|
| **Estándar** | Operaciones aritméticas con precedencia | `2 + 3 * 4 = 14` |
| **Porcentual** | Descuentos, incrementos, variaciones | `50000` con `40%` descuento = `30000` |
| **Científico** | Trigonometría, logaritmos, factoriales | `sin(30)` en DEG = `0.5` |
| **Programador** | Bases numéricas y operaciones bit a bit | `255 DEC = FF HEX = 11111111 BIN` |
| **Estadística** | Media, mediana, varianza, cuartiles | `[1,2,3,4,5]` → media `3.0` |
| **Gráficos** | Representación de funciones | `x^2`, `sin(x)` |
| **Conversiones** | Divisas (CLP/USD/UF) y unidades | `100 USD → CLP` |

**Documentación de uso detallada:** se incorporará al `README.md` en la Fase 11 con capturas de pantalla y GIFs de demostración. Los contratos técnicos de cada modo están en `docs/api/`.

## 12. Próximos pasos

Una vez verificada la instalación:

1.  Revisar `docs/desarrollo/hoja-de-ruta.md` para conocer el estado de las fases.
2.  Revisar `docs/arquitectura/estructura-del-proyecto.md` para entender la organización del código.
3.  Revisar `docs/desarrollo/estrategia-de-pruebas.md` para conocer cómo se testea.
4.  Si se va a contribuir, seguir las convenciones de ramas y commits de `hoja-de-ruta.md` §3.2.

## 13. Referencias

- `README.md` (visión general y alcance)
- `docs/desarrollo/hoja-de-ruta.md` (fases y estado)
- `docs/desarrollo/estrategia-de-pruebas.md` (comandos de testing)
- `docs/arquitectura/estructura-del-proyecto.md` (organización del código)
- `docs/arquitectura/arquitectura-del-backend.md` (Application Factory y Blueprints)
- `docs/api/vision-general-api.md` (endpoints y contratos)
- `docs/api/salud.md` (verificación con `/api/health`)

## 14. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición de requisitos previos, procedimiento de clonado, entorno virtual (Linux/macOS/Windows), instalación de dependencias, ejecución, verificación con `/api/health` y `curl`, ejecución de pruebas, solución de problemas comunes, uso básico y próximos pasos. |