# Visión General de la API — ProCalc

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Visión General de la API |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito y Alcance

Este documento establece las **convenciones transversales, el contrato de transporte y la semántica común** de todos los endpoints REST de la V1 de ProCalc. Los detalles específicos de cada operación (payloads, reglas de validación particulares y ejemplos de respuesta) se documentan en los archivos dedicados por dominio dentro de `docs/api/`.

**Alcance de la V1:** todos los endpoints expuestos bajo el prefijo `/api/` definidos en `requisitos-funcionales.md` (RF-001 a RF-076) y en la arquitectura del backend.

## 3. Principios de Diseño de la API

La API de ProCalc sigue un enfoque de **REST pragmático orientado a operaciones de dominio**, diseñado para ser consumido por un frontend SPA en JavaScript Vanilla mediante `Fetch API`.

1.  **Contract-First:** Los contratos se definen antes de la implementación. La validación de entrada en la capa API (Pydantic/Marshmallow) es la encarnación viva de estos contratos.
2.  **Stateless:** Ninguna solicitud depende de estado previo en el servidor. Variables como `ANS` o el historial residen en el cliente (`sessionStorage`).
3.  **Fail-Fast y Errores Semánticos:** Toda entrada inválida, violación de dominio o exceso de límites se rechaza en la capa más temprana posible con un código HTTP y un código de negocio específicos.
4.  **Envelope Uniforme:** Todas las respuestas (éxito o error) comparten una estructura predecible que simplifica el consumo y el manejo de errores en el frontend.
5.  **Seguridad por Defecto:** JSON estricto, límites de tamaño, validación de profundidad AST, cabeceras de seguridad y CORS restrictivo.
6.  **Precisión Consciente:** Aunque JSON transporta números en IEEE-754, el backend ejecuta los cálculos financieros con `Decimal` y redondea explícitamente antes de serializar, evitando artefactos de punto flotante en la respuesta.

## 4. Convenciones de Transporte y Formato

| Aspecto | Especificación |
|---|---|
| **Protocolo** | HTTP/1.1+ (compatible con HTTP/2) |
| **URL Base (V1)** | `/api` (mismo origen en producción; `http://127.0.0.1:5000/api` en desarrollo) |
| **Content-Type (Request)** | `application/json; charset=utf-8` en todos los métodos `POST` |
| **Content-Type (Response)** | `application/json; charset=utf-8` |
| **Codificación** | UTF-8 |
| **Nomenclatura de claves JSON** | `snake_case` (ej. `original_amount`, `final_amount`, `angle_mode`) |
| **Fechas y horas** | ISO 8601 con zona horaria explícita (ej. `2026-12-14T10:30:00-03:00` o `Z`) |
| **Booleanos** | `true` / `false` estrictos (no `"true"`, no `1`/`0`) |
| **Enums de modo angular** | `"DEG"` / `"RAD"` (mayúsculas por convención matemática) |
| **Enums de operación** | `snake_case` en minúsculas (ej. `"discount"`, `"increment"`, `"variation"`) |
| **Tamaño máximo de payload** | 16 KB por solicitud (`MAX_CONTENT_LENGTH`) |

### 4.1. Representación de Números y Precisión

- Los resultados numéricos estándar y científicos se serializan como `number` JSON.
- En operaciones financieras y porcentuales, el backend calcula con `Decimal` y redondea con `ROUND_HALF_UP` antes de convertir a `number` para el transporte (por interoperabilidad directa con JavaScript).
- Si un resultado excede el rango seguro de enteros de IEEE-754 (`|x| > 9,007,199,254,740,991`) o requiere preservación exacta de precisión arbitraria, la respuesta incluye adicionalmente un campo `*_str` (cadena decimal) o `raw` según el contrato del endpoint.
- Los **números complejos** se representan como objeto estructurado: `{"real": <number>, "imag": <number>}`.
- Los valores `NaN` o `Infinity` **nunca** se serializan como `null` silencioso en operaciones escalares; se traducen a error de dominio (`42203`). En el graficador, los puntos no representables se omiten o se marcan con `{"x": <number>, "y": null}` según `RF-051` y `RF-054`.

## 5. Estructura Uniforme de Respuestas (Envelope)

Todas las respuestas de la API utilizan un envelope JSON de dos variantes: **éxito** y **error**.

### 5.1. Respuesta Exitosa

```json
{
    "status": "success",
    "data": {
        "...": "payload específico del endpoint"
    },
    "meta": {
        "request_id": "req_01JF8Z9K2M7Q4X1V6B3N0C5P8T",
        "timestamp": "2026-12-14T10:30:00-03:00"
    }
}
```

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `status` | `string` | Sí | Siempre `"success"`. |
| `data` | `object` | Sí | Resultado específico del endpoint. |
| `meta` | `object` | No | Metadatos de trazabilidad. Puede incluir `warnings` cuando aplica (ej. datos *stale* de Mindicador). |
| `meta.request_id` | `string` | No | Identificador único de correlación por solicitud. |
| `meta.timestamp` | `string` | No | Marca temporal ISO 8601 generada por el servidor. |
| `meta.warnings` | `array<string>` | No | Advertencias no fatales (ej. `["RATES_STALE"]`). |

### 5.2. Respuesta de Error

```json
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "La operación está fuera del dominio matemático.",
        "details": [
            {
                "field": "expression",
                "reason": "División por cero en el operando derecho."
            }
        ],
        "request_id": "req_01JF8Z9K2M7Q4X1V6B3N0C5P8T"
    }
}
```

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `status` | `string` | Sí | Siempre `"error"`. |
| `error.code` | `integer` | Sí | Código de negocio de 5 dígitos (ver §6.2). |
| `error.message` | `string` | Sí | Mensaje legible y seguro para el usuario final (no expone trazas internas). |
| `error.details` | `array<object>` | No | Lista de detalles por campo o causa específica. |
| `error.details[].field` | `string` | No | Campo de la solicitud asociado al error. |
| `error.details[].reason` | `string` | Sí | Explicación específica. |
| `error.request_id` | `string` | No | Correlación con el log del servidor. |

> **Regla de oro:** El campo `error.message` nunca revela rutas del sistema de archivos, trazas de pila, nombres de clases internas ni fragmentos de código Python. Para depuración, el `request_id` vincula la respuesta con el log estructurado del servidor.

### 5.3. Ciclo de Vida de una Solicitud y el Envelope

```mermaid
flowchart LR
    A[Cliente JS Fetch] -->|POST JSON| B[Blueprint / Ruta]
    B -->|Validación de esquema| C{¿Payload válido?}
    C -->|No| D[ValidationError 40001]
    C -->|Sí| E[Servicio de Dominio]
    E -->|Valida límites| F{¿Dentro de límites?}
    F -->|No| G[LimitExceeded 42202]
    F -->|Sí| H[Motor / Core Puro]
    H -->|Éxito| I[Envelope success 200]
    H -->|Dominio inválido| J[MathDomainError 42201]
    H -->|Fallo externo| K[ExternalServiceError 50301]
    I --> L[Cliente JS]
    D & G & J & K -->|Manejador Global| M[Envelope error 4xx/5xx]
    M --> L
```

## 6. Códigos de Estado HTTP y Catálogo de Códigos de Negocio

### 6.1. Códigos de Estado HTTP

| HTTP | Significado | Uso en ProCalc |
|---|---|---|
| **200 OK** | Solicitud exitosa | Todas las operaciones de cálculo, consulta y conversión exitosas. |
| **400 Bad Request** | Solicitud malformada o parámetros inválidos | JSON inválido, campos faltantes, tipos incorrectos, expresiones con sintaxis inválida, caracteres no válidos para la base seleccionada. |
| **404 Not Found** | Recurso inexistente | Ruta no registrada o indicador no soportado. |
| **405 Method Not Allowed** | Método HTTP no permitido | Uso de `GET` en endpoints `POST` o viceversa. |
| **413 Payload Too Large** | Cuerpo excede el límite | Payload > 16 KB o expresión que supera el límite de longitud. |
| **415 Unsupported Media Type** | `Content-Type` no soportado | Envío de `text/plain` o `multipart/form-data` en endpoints JSON. |
| **422 Unprocessable Entity** | Solicitud bien formada pero matemáticamente inválida | División por cero, raíz par de negativo, logaritmo no positivo, `ANS` inexistente, variación con inicial `0`, violación de seguridad AST, límites de dominio excedidos. |
| **429 Too Many Requests** | Límite de tasa excedido | Endpoints costosos (`/api/graph`, `/api/scientific`) bajo *rate limiting*. |
| **500 Internal Server Error** | Error no controlado | Fallo inesperado en el servidor; siempre con `request_id` para trazabilidad. |
| **503 Service Unavailable** | Servicio externo no disponible | Mindicador caído y sin caché disponible (`50301`). |

### 6.2. Catálogo Centralizado de Códigos de Negocio

Los códigos de negocio tienen 5 dígitos: los 3 primeros reflejan la familia HTTP y los 2 últimos el subcódigo específico. Este catálogo es la fuente de verdad para el backend y para el frontend.

| Código | Nombre técnico | HTTP | Excepción Python | Descripción |
|---|---|---|---|---|
| **40001** | `VALIDATION_ERROR` | 400 | `ValidationError` | Estructura JSON inválida, campos obligatorios ausentes, tipos incorrectos o valores fuera de rango básico. |
| **40002** | `MALFORMED_EXPRESSION` | 400 | `MalformedExpressionError` | Expresión matemática con sintaxis inválida o paréntesis desbalanceados. |
| **40003** | `UNSUPPORTED_OPERATION` | 400 | `UnsupportedOperationError` | Operación porcentual, modo o indicador no soportado. |
| **40004** | `INVALID_NUMERIC_BASE` | 400 | `InvalidNumericBaseError` | Base numérica inválida o carácter no permitido para la base activa. |
| **40401** | `RESOURCE_NOT_FOUND` | 404 | `NotFoundError` | Ruta, recurso o indicador solicitado inexistente. |
| **41301** | `EXPRESSION_TOO_LONG` | 413 | `LimitExceededError` | Expresión o payload supera el límite de tamaño configurado. |
| **41501** | `UNSUPPORTED_MEDIA_TYPE` | 415 | `ValidationError` | `Content-Type` distinto de `application/json`. |
| **42201** | `MATH_DOMAIN_ERROR` | 422 | `MathDomainError` | División por cero, raíz par de negativo, `log(x ≤ 0)`, `tan(90°)`, factorial negativo, etc. |
| **42202** | `LIMIT_EXCEEDED` | 422 | `LimitExceededError` | Profundidad AST, exponente/factorial excesivo, cantidad de puntos de gráfico fuera de límite. |
| **42203** | `UNREPRESENTABLE_RESULT` | 422 | `UnrepresentableResultError` | Resultado `NaN`, `Infinity`, desbordamiento no representable o pérdida de precisión inaceptable. |
| **42204** | `UNDEFINED_OPERATION` | 422 | `MathDomainError` | Operación indeterminada (ej. variación con `inicial = 0`, descuento con `P = 100%` en cálculo inverso). |
| **42205** | `SECURITY_VIOLATION` | 422 | `SecurityViolationError` | Nodo AST prohibido, intento de acceso a atributos, función no incluida en la lista blanca o inyección detectada. |
| **42901** | `RATE_LIMIT_EXCEEDED` | 429 | `RateLimitError` | Se superó el límite de solicitudes por ventana de tiempo. |
| **50000** | `INTERNAL_SERVER_ERROR` | 500 | `ProCalcError` | Error no controlado. Nunca expone detalles internos. |
| **50301** | `EXTERNAL_SERVICE_ERROR` | 503 | `ExternalServiceError` | Mindicador no disponible y sin datos en caché. |
| **50302** | `EXTERNAL_SERVICE_STALE` | 200* | — | Mindicador no disponible, pero se devuelve caché previa. **No es un error HTTP**: se responde `200 OK` con `data.stale = true` y `meta.warnings = ["RATES_STALE"]`. |

> \* `50302` se documenta en el catálogo como código de estado de negocio informativo para trazabilidad y telemetría, pero la respuesta HTTP es `200 OK` con advertencia explícita, cumpliendo `RF-060` y `RNF-07`.

## 7. Catálogo General de Endpoints V1

| Método | Endpoint | Blueprint | Servicio / Motor | Requisitos | Documento específico |
|---|---|---|---|---|---|
| `GET` | `/api/health` | `health_bp` | Estado de la app y dependencias | RNF-07 | `salud.md` |
| `POST` | `/api/calculate` | `calculate_bp` | `MathService` → `StandardEngine` | RF-001 – RF-014 | `calculo.md` |
| `POST` | `/api/percentage` | `percentage_bp` | `MathService` → `PercentageEngine` | RF-015 – RF-022 | `porcentaje.md` |
| `POST` | `/api/scientific` | `scientific_bp` | `MathService` → `ScientificEngine` | RF-023 – RF-037 | `cientifica.md` |
| `POST` | `/api/programmer` | `programmer_bp` | `MathService` → `ProgrammerEngine` | RF-038 – RF-044 | `programador.md` |
| `POST` | `/api/statistics` | `statistics_bp` | `MathService` → `StatisticsEngine` | RF-069 – RF-076 | `estadistica.md` |
| `POST` | `/api/graph` | `graph_bp` | `GraphService` → `GraphEngine` | RF-045 – RF-054 | `graficos.md` |
| `POST` | `/api/convert` | `conversion_bp` | `ConversionService` / `CurrencyService` | RF-055 – RF-068 | `conversiones.md` |
| `GET` | `/api/rates` | `conversion_bp` | `CurrencyService` | RF-058 – RF-060 | `conversiones.md` |

> **Nota sobre `estadistica.md` y `salud.md`:** Se añaden como documentos específicos para mantener cobertura 100 % de todos los endpoints de la V1 y de los requisitos RF-069 a RF-076 y RNF-07, respectivamente.

## 8. Cabeceras HTTP, Seguridad y Límites Operativos

### 8.1. Cabeceras de Solicitud

| Cabecera | Obligatoria | Descripción |
|---|---|---|
| `Content-Type` | Sí (en `POST`) | `application/json; charset=utf-8`. |
| `Accept` | Recomendada | `application/json`. |
| `X-Request-Id` | Opcional | Si el cliente lo envía, el servidor lo respeta y lo devuelve en `meta.request_id` / `error.request_id`; si no, lo genera. |

### 8.2. Cabeceras de Respuesta

| Cabecera | Valor |
|---|---|
| `Content-Type` | `application/json; charset=utf-8` |
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `SAMEORIGIN` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `X-Request-Id` | Identificador de correlación de la solicitud |
| `Cache-Control` | `no-store` en endpoints de cálculo; `private, max-age=<ttl>` en `/api/rates` según política de caché del cliente |
| `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` | Presentes cuando aplica rate limiting |

### 8.3. Política de Límites Operativos (V1)

| Recurso | Límite | Referencia |
|---|---|---|
| Tamaño máximo de payload | 16 KB | RNF-03 |
| Longitud máxima de expresión | 500 caracteres | RNF-03 |
| Profundidad máxima de AST | 50 nodos | RNF-03 |
| Puntos máximos por función en `/api/graph` | 10 000 puntos | RNF-03 / RF-050 |
| Funciones máximas simultáneas en `/api/graph` | 5 funciones | RF-053 |
| Factorial máximo | `n ≤ 1000` | Especificación matemática §6.3 |
| Timeout de Mindicador | Configurable (por defecto 3 s) | RNF-07 |
| TTL de caché de indicadores | 3600 s (configurable) | RF-059 |
| Rate limiting (V1) | 60 req/min general; 20 req/min en `/api/graph` y `/api/scientific` | RNF-03 |

### 8.4. Política CORS

- **Desarrollo:** orígenes permitidos `http://127.0.0.1:5000` y `http://localhost:5000` (mismo origen por defecto).
- **Producción V1:** mismo origen; CORS deshabilitado si frontend y backend se sirven desde la misma instancia Flask, o restringido explícitamente por variable de entorno si se separan.

## 9. Estrategia de Versionado y Compatibilidad

### 9.1. Versionado en V1

La V1 expone sus endpoints bajo `/api/<dominio>` sin segmento de versión en la URL. Esta decisión reduce fricción en el desarrollo inicial y es adecuada mientras no existan consumidores externos estables.

### 9.2. Reglas de Evolución

- **Cambios compatibles hacia atrás (no rompen contrato):**
  - Añadir nuevos campos opcionales en `data` o `meta`.
  - Añadir nuevos endpoints.
  - Añadir nuevos valores de operación manteniendo los existentes.
- **Cambios incompatibles (breaking changes):**
  - Eliminar o renombrar campos existentes.
  - Cambiar tipos de datos o códigos de negocio.
  - Alterar la semántica de un parámetro obligatorio.
  - En caso de breaking change, se introducirá `/api/v2/` o una cabecera `X-API-Version` según evaluación en su momento.
- **Deprecación:** cuando aplique, se notificará mediante cabeceras `Deprecation` y `Sunset` (RFC 9745 / RFC 8594) y se documentará en el historial de cambios del endpoint.

## 10. Convenciones de Nomenclatura y Semántica JSON

| Elemento | Convención | Ejemplo |
|---|---|---|
| Claves de objetos JSON | `snake_case` | `original_amount`, `final_amount`, `x_min`, `angle_mode` |
| Enums de operación | `snake_case` en minúsculas | `"discount"`, `"increment"`, `"variation"`, `"original_value"` |
| Enums de modo angular | Mayúsculas | `"DEG"`, `"RAD"` |
| Bases numéricas | Mayúsculas | `"DEC"`, `"HEX"`, `"BIN"`, `"OCT"` |
| Booleanos | `true` / `false` | `"stale": true` |
| Ausencia de valor | Omitir el campo o `null` solo cuando el contrato lo defina explícitamente | `{"x": 0, "y": null}` en discontinuidades de gráficos |
| Identificadores de función en gráficos | Etiqueta opcional `label` o índice de array | `functions: [{"expression": "x**2"}]` |

## 11. Índice de Documentos Específicos por Endpoint

| Documento | Endpoint(s) | Estado |
|---|---|---|
| `salud.md` | `GET /api/health` | Pendiente |
| `calculo.md` | `POST /api/calculate` | Pendiente |
| `porcentaje.md` | `POST /api/percentage` | Pendiente |
| `cientifica.md` | `POST /api/scientific` | Pendiente |
| `programador.md` | `POST /api/programmer` | Pendiente |
| `estadistica.md` | `POST /api/statistics` | Pendiente |
| `graficos.md` | `POST /api/graph` | Pendiente |
| `conversiones.md` | `POST /api/convert`, `GET /api/rates` | Pendiente |

## 12. Referencias

- `docs/requisitos/requisitos-funcionales.md`
- `docs/requisitos/requisitos-no-funcionales.md`
- `docs/requisitos/especificacion-matematica.md`
- `docs/arquitectura/estructura-del-proyecto.md`
- `docs/arquitectura/arquitectura-del-sistema.md`
- `docs/arquitectura/arquitectura-del-backend.md`

## 13. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición de principios de API, envelope uniforme, catálogo de códigos HTTP y de negocio, catálogo de endpoints V1, cabeceras de seguridad, límites operativos, estrategia de versionado y convenciones JSON. |