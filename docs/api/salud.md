# Contrato de API — Salud del Sistema

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Contrato de API: Salud del Sistema |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define el contrato del endpoint `GET /api/health`, responsable de exponer el estado operativo de la aplicación ProCalc. Cubre el requisito no funcional **RNF-07** (disponibilidad y resiliencia) y sirve como punto de entrada para herramientas de monitoreo, orquestadores de contenedores (Kubernetes, Docker health checks) y operadores humanos.

El endpoint es de **solo lectura**, **idempotente** y **no requiere autenticación**. Está diseñado para ser consultado con alta frecuencia (cada 10–30 segundos en producción) sin impactar el rendimiento del sistema.

## 3. Definición del endpoint

| Atributo | Valor |
|---|---|
| **Método HTTP** | `GET` |
| **Ruta** | `/api/health` |
| **Blueprint** | `health_bp` |
| **Servicio** | Consulta directa del estado de la app y de `CurrencyService` |
| **Autenticación** | Ninguna |
| **Content-Type (response)** | `application/json; charset=utf-8` |
| **Rate limit** | **Exento** (los monitores necesitan sondear frecuentemente) |
| **Idempotencia** | Sí |
| **Requisitos cubiertos** | RNF-07 |

## 4. Request

### 4.1. Parámetros

`GET /api/health` no requiere cuerpo ni parámetros obligatorios. Acepta un parámetro de query opcional:

| Parámetro | Tipo | Default | Descripción |
|---|---|---|---|
| `detailed` | `boolean` (query string: `true` / `false`) | `false` | Si es `true`, la respuesta incluye información adicional de entorno y versión de Python. Ver §5.4. |

### 4.2. Reglas de validación

| Situación | Comportamiento |
|---|---|
| Sin query params | Modo estándar (respuesta mínima). |
| `?detailed=true` | Modo detallado. |
| `?detailed=false` o cualquier otro valor | Modo estándar (tolerancia: no se rechaza, se asume `false`). |
| Método distinto de `GET` | `405 Method Not Allowed` (estándar HTTP, no personalizado). |

## 5. Response

### 5.1. Estructura general (modo estándar)

```json
{
    "status": "success",
    "data": {
        "app_status": "ok",
        "version": "1.0.0",
        "uptime_seconds": 3600,
        "timestamp": "2026-12-14T10:30:00-03:00",
        "components": {
            "currency_cache": {
                "status": "fresh",
                "has_data": true,
                "last_successful_fetch": "2026-12-14T10:00:00-03:00",
                "age_seconds": 1800,
                "ttl_seconds": 3600
            }
        }
    }
}
```

### 5.2. Campos de `data`

| Campo | Tipo | Descripción |
|---|---|---|
| `app_status` | `string` enum | Estado general de la aplicación: `"ok"` o `"degraded"`. Ver §6.2. |
| `version` | `string` | Versión de la aplicación (formato SemVer, ej. `"1.0.0"`). Definida en `app/config.py` como `APP_VERSION`. |
| `uptime_seconds` | `integer` | Tiempo transcurrido (en segundos) desde el arranque del proceso. |
| `timestamp` | `string` | Marca temporal ISO 8601 del momento de la respuesta. |
| `components` | `object` | Estado de componentes internos. Ver §5.3. |

### 5.3. Objeto `components.currency_cache`

| Campo | Tipo | Descripción |
|---|---|---|
| `status` | `string` enum | Estado de la caché de indicadores de Mindicador: `"empty"`, `"fresh"` o `"stale"`. Ver §6.1. |
| `has_data` | `boolean` | `true` si la caché contiene datos; `false` si está vacía. |
| `last_successful_fetch` | `string \| null` | Marca temporal ISO 8601 de la última consulta exitosa a Mindicador. `null` si nunca se ha consultado con éxito. |
| `age_seconds` | `integer \| null` | Antigüedad de los datos en caché (segundos desde `last_successful_fetch`). `null` si `has_data == false`. |
| `ttl_seconds` | `integer` | TTL configurado de la caché (en segundos). |

### 5.4. Modo detallado (`?detailed=true`)

Además de los campos anteriores, incluye:

```json
{
    "status": "success",
    "data": {
        "app_status": "ok",
        "version": "1.0.0",
        "uptime_seconds": 3600,
        "timestamp": "2026-12-14T10:30:00-03:00",
        "environment": "production",
        "python_version": "3.12.1",
        "platform": "Linux-6.5.0-x86_64",
        "components": {
            "currency_cache": {
                "status": "fresh",
                "has_data": true,
                "last_successful_fetch": "2026-12-14T10:00:00-03:00",
                "age_seconds": 1800,
                "ttl_seconds": 3600
            }
        }
    }
}
```

**Campos adicionales en modo detallado:**

| Campo | Tipo | Descripción |
|---|---|---|
| `environment` | `string` enum | Entorno de ejecución: `"development"`, `"testing"` o `"production"`. |
| `python_version` | `string` | Versión de Python en ejecución (`platform.python_version()`). |
| `platform` | `string` | Plataforma (`platform.platform()`). |

**Advertencia de seguridad:** estos campos revelan información sobre el entorno. En producción pública, se recomienda restringir `?detailed=true` o no exponerlo (ver §9.2).

### 5.5. Ejemplos de respuesta

**Aplicación recién iniciada (caché vacía):**
```json
{
    "status": "success",
    "data": {
        "app_status": "ok",
        "version": "1.0.0",
        "uptime_seconds": 5,
        "timestamp": "2026-12-14T10:00:05-03:00",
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

**Caché fresca:**
```json
{
    "status": "success",
    "data": {
        "app_status": "ok",
        "version": "1.0.0",
        "uptime_seconds": 3600,
        "timestamp": "2026-12-14T11:00:00-03:00",
        "components": {
            "currency_cache": {
                "status": "fresh",
                "has_data": true,
                "last_successful_fetch": "2026-12-14T10:30:00-03:00",
                "age_seconds": 1800,
                "ttl_seconds": 3600
            }
        }
    }
}
```

**Caché *stale* (Mindicador no disponible, pero con datos previos):**
```json
{
    "status": "success",
    "data": {
        "app_status": "degraded",
        "version": "1.0.0",
        "uptime_seconds": 7200,
        "timestamp": "2026-12-14T12:00:00-03:00",
        "components": {
            "currency_cache": {
                "status": "stale",
                "has_data": true,
                "last_successful_fetch": "2026-12-14T10:00:00-03:00",
                "age_seconds": 7200,
                "ttl_seconds": 3600
            }
        }
    }
}
```

## 6. Semántica de estados

### 6.1. Estados de `currency_cache.status`

| Estado | Significado | `has_data` | `age_seconds` |
|---|---|---|---|
| `"empty"` | No hay datos en caché. Nunca se ha consultado a Mindicador con éxito, o todos los intentos fallaron sin caché previa. | `false` | `null` |
| `"fresh"` | Caché con datos dentro del TTL. Los datos se consideran vigentes y no requieren nueva consulta. | `true` | `< ttl_seconds` |
| `"stale"` | Caché con datos pasados del TTL. La próxima solicitud a `/api/convert` o `/api/rates` intentará refrescar; si Mindicador falla, se usará la caché y se marcará `stale: true`. | `true` | `>= ttl_seconds` |

**Cálculo al vuelo:** el estado se calcula al momento de responder el health check, sin necesidad de tareas de limpieza en background. La transición `"fresh"` → `"stale"` ocurre implícitamente cuando `age_seconds >= ttl_seconds`.

**Diferencia con `stale` en `/api/convert` y `/api/rates`:** son conceptos relacionados pero no idénticos:

| Concepto | Endpoint | Significado |
|---|---|---|
| `stale: true` / `freshness: "stale"` | `/api/convert` / `/api/rates` | La última consulta a Mindicador **falló**; se usó caché previa como fallback. |
| `currency_cache.status: "stale"` | `/api/health` | La caché superó su TTL (por cualquier razón: no se ha refrescado, o el último intento falló). |

Un health check con `currency_cache.status: "stale"` seguido de un `/api/convert` con `stale: false` indica que el refresh funcionó y la caché está fresca de nuevo. Un health check `"stale"` seguido de `/api/convert` con `stale: true` confirma que Mindicador sigue caído.

### 6.2. Estados de `app_status`

| Estado | Condición | Significado |
|---|---|---|
| `"ok"` | `currency_cache.status` ∈ `{"fresh", "empty"}` | La aplicación opera con normalidad. La caché está fresca o aún no se ha inicializado (comportamiento normal al arranque). |
| `"degraded"` | `currency_cache.status == "stale"` | La aplicación está operativa pero uno de sus componentes (caché de Mindicador) está desactualizado. Las funcionalidades que no dependen de Mindicador (cálculo, científico, gráficos, estadística, programador, conversión de unidades) siguen funcionando con normalidad. Las conversiones de divisas usarán la caché *stale* como fallback. |

**No existe estado `"error"` en `app_status` para V1.** Si el proceso responde al health check, está vivo. Un estado `"error"` solo se manifestaría a nivel HTTP (503), lo cual ocurre únicamente ante fallos catastróficos del framework (raros y fuera del control del código de la aplicación).

## 7. Códigos de estado HTTP

| HTTP | Cuándo se devuelve |
|---|---|
| **200 OK** | La aplicación está viva y responde. Incluye los estados `app_status: "ok"` y `app_status: "degraded"`. **Siempre** 200 si el proceso responde. |
| **405 Method Not Allowed** | Métodos distintos de `GET` (ej. `POST /api/health`). |
| **500 Internal Server Error** | Fallo catastrófico del framework (no capturado). No es un caso esperado en operación normal. |
| **503 Service Unavailable** | **No se utiliza en V1.** Reservado para futuras extensiones (ej. modo mantenimiento, shutdown controlado). |

**Justificación del 200 en estado `"degraded"`:** el estándar de facto para health checks (Kubernetes, AWS ELB, GCP LB) es que un *liveness probe* devuelva 200 si el proceso está vivo. Los *readiness probes* (503 si no puede servir) solo aplican cuando hay dependencias críticas para servir la petición. En ProCalc, **ninguna funcionalidad requiere Mindicador para funcionar** (las conversiones de divisas tienen fallback). Por tanto, la aplicación es siempre *ready*. El estado `"degraded"` es informativo, no un fallo de readiness.

## 8. Consideraciones de monitoreo y operación

### 8.1. No se pinga a Mindicador

El health check **no realiza una petición a Mindicador**. Reporta el estado actual de la caché en memoria. Esto es intencional:

- **Rate limits:** Mindicador podría bloquear consultas excesivas si cada health check disparara una petición externa.
- **Latencia:** una petición externa añadiría hasta 3 segundos de timeout al health check, arruinando su propósito (debe responder en milisegundos).
- **Caché:** pingar activamente derrotaría el propósito de la caché (que existe precisamente para no consultar Mindicador en cada solicitud).

**Implicación:** el health check refleja el estado *conocido* de la caché. Si la caché está `"stale"` y nadie ha hecho una solicitud a `/api/convert` o `/api/rates` recientemente, el health seguirá mostrando `"stale"` aunque Mindicador podría estar disponible. Esto es aceptable: la próxima solicitud de un usuario disparará el refresh, y el siguiente health check mostrará `"fresh"`.

### 8.2. Frecuencia recomendada de sondeo

| Escenario | Frecuencia |
|---|---|
| Kubernetes liveness probe | Cada 10–30 segundos, timeout 1s, failure threshold 3 |
| Kubernetes readiness probe | Cada 5–10 segundos, timeout 1s, failure threshold 3 |
| Monitor externo (UptimeRobot, Pingdom) | Cada 60 segundos |
| Operador humano | Bajo demanda |

### 8.3. Integración con orquestadores

El endpoint cumple con los requisitos de health checks de:

- **Kubernetes:** expone HTTP 200 en `/api/health`. No requiere autenticación. Responde rápidamente (< 100 ms típicamente).
- **Docker:** `HEALTHCHECK --interval=30s --timeout=3s CMD curl -f http://localhost:5000/api/health || exit 1`.
- **AWS ALB / GCP LB:** target group health check con path `/api/health`, expected HTTP 200.

### 8.4. Métricas derivables

Un sistema de monitoreo puede derivar las siguientes métricas de salud sin instrumentación adicional:

| Métrica | Cómo se obtiene |
|---|---|
| Uptime del proceso | `uptime_seconds` |
| Estado de la caché de Mindicador | `components.currency_cache.status` |
| Antigüedad de los datos | `components.currency_cache.age_seconds` |
| Última consulta exitosa a Mindicador | `components.currency_cache.last_successful_fetch` |

### 8.5. Logs recomendados

El backend debe registrar en cada solicitud a `/api/health`:
- Nivel `INFO`: método, path, código de estado, duración.
- Nivel `DEBUG`: estado devuelto (`app_status`, `currency_cache.status`).

Esto permite construir dashboards de uptime y disponibilidad a partir de los logs, sin instrumentación adicional en la V1.

## 9. Consideraciones de seguridad

### 9.1. Información expuesta por defecto

El modo estándar (sin `?detailed=true`) expone:
- Versión de la aplicación (bajo riesgo).
- Uptime (bajo riesgo).
- Timestamp (bajo riesgo).
- Estado de la caché de Mindicador (bajo riesgo; es información de operación).

**No expone:**
- Variables de entorno.
- Rutas del sistema de archivos.
- Versión exacta de Python.
- Versión de Flask.
- Nombres de host o IPs internas.
- Stack traces.
- Credenciales o secretos.

### 9.2. Información expuesta en modo detallado

El modo `?detailed=true` añade:
- `environment` (bajo riesgo).
- `python_version` (riesgo medio: podría facilitar ataques dirigidos si se conoce una CVE específica).
- `platform` (riesgo medio: revela el sistema operativo y kernel).

**Recomendación para producción:** si ProCalc se despliega en un entorno público, se recomienda:
- **Opción A:** no exponer `?detailed=true` en producción (rechazar con 404 o restringir a IPs internas).
- **Opción B:** permitir `?detailed=true` solo con autenticación.
- **Opción C (V1 actual):** aceptar el riesgo en V1 (proyecto personal), documentando la decisión y revisando en producción seria.

Para V1, se acepta la Opción C con la recomendación de migrar a Opción A o B si el proyecto se despliega públicamente.

### 9.3. Rate limiting

El endpoint `/api/health` está **exento de rate limiting** (ver §3). Esto es necesario para permitir sondeos frecuentes por parte de sistemas de monitoreo. El endpoint es extremadamente ligero (no hace I/O, no procesa cálculos), por lo que el riesgo de DoS es insignificante.

Si en el futuro se añade autenticación o detalles adicionales, se deberá reconsiderar esta exención.

## 10. Referencias

- `docs/requisitos/requisitos-no-funcionales.md` (RNF-07)
- `docs/arquitectura/estructura-del-proyecto.md`
- `docs/arquitectura/arquitectura-del-backend.md`
- `docs/api/vision-general-api.md` (§6 código `50302` *stale*)
- `docs/api/conversiones.md` (§8 política de caché)

## 11. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición del contrato de `GET /api/health`: campos de respuesta, semántica de estados de caché, integración con orquestadores, consideraciones de seguridad y modo `?detailed=true`. |