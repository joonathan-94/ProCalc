# Contrato de API — Conversiones (Divisas y Unidades)

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Contrato de API: Conversiones |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-14 |
| **Última actualización** | 2026-12-14 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento define los contratos completos de los dos endpoints que componen el dominio de conversiones de ProCalc:

1.  **`POST /api/convert`** — Conversión de un valor entre unidades o entre divisas (Módulos 06 y 07). Cubre **RF-055 a RF-057** (divisas) y **RF-061 a RF-068** (unidades).
2.  **`GET /api/rates`** — Consulta del estado de los indicadores económicos chilenos (Módulo 06). Cubre **RF-058, RF-059 y RF-060**.

El endpoint `/api/convert` utiliza un patrón de **unión discriminada** por el campo `category` (divisas vs. unidades), mientras que `/api/rates` es un endpoint de solo lectura que expone el estado de la caché de indicadores. Ambos comparten el catálogo de errores, el envelope uniforme y la política de *fallback* ante fallos de Mindicador.

## 3. Definición de los endpoints

| Atributo | `POST /api/convert` | `GET /api/rates` |
|---|---|---|
| **Método HTTP** | `POST` | `GET` |
| **Ruta** | `/api/convert` | `/api/rates` |
| **Blueprint** | `conversion_bp` | `conversion_bp` |
| **Servicio** | `ConversionService` / `CurrencyService` | `CurrencyService` |
| **Autenticación** | Ninguna (V1) | Ninguna (V1) |
| **Content-Type (request)** | `application/json; charset=utf-8` | — (sin cuerpo) |
| **Content-Type (response)** | `application/json; charset=utf-8` | `application/json; charset=utf-8` |
| **Rate limit** | 60 solicitudes/minuto por IP | 60 solicitudes/minuto por IP |
| **Idempotencia** | Sí (no hay estado) | Sí (caché con TTL) |
| **Requisitos cubiertos** | RF-055 a RF-057, RF-061 a RF-068 | RF-058 a RF-060 |

### 3.1. Flujo de `POST /api/convert`

```mermaid
flowchart LR
    A[Cliente JS] -->|POST /api/convert| B[conversion_bp]
    B -->|Validación de esquema| C{category}
    C -->|currency| D[CurrencyService.convert]
    C -->|unit| E[ConversionService.convert]
    D --> F{¿Caché vigente?}
    F -->|Sí| G[Usar caché]
    F -->|No| H[GET mindicador.cl/api]
    H -->|200 OK| I[Actualizar caché]
    H -->|Timeout/Error| J{¿Caché previa?}
    J -->|Sí| K[Usar caché stale\nflag stale=true]
    J -->|No| L[50301 EXTERNAL_SERVICE_ERROR]
    G & I & K --> M[Envelope success 200]
    E --> N[Factores internos\nEnvelope success 200]
    L --> O[Envelope error 503]
```

### 3.2. Flujo de `GET /api/rates`

```mermaid
flowchart LR
    A[Cliente JS] -->|GET /api/rates| B[conversion_bp]
    B --> C[CurrencyService.get_rates]
    C --> D{¿Caché vigente?}
    D -->|Sí| E[Devolver caché\nfreshness=fresh]
    D -->|No| F[GET mindicador.cl/api]
    F -->|200 OK| G[Actualizar caché\nfreshness=fresh]
    F -->|Timeout/Error| H{¿Caché previa?}
    H -->|Sí| I[Devolver caché\nfreshness=stale\nmeta.warnings]
    H -->|No| J[50301 EXTERNAL_SERVICE_ERROR]
```

## 4. `GET /api/rates` — Estado de indicadores económicos

### 4.1. Propósito

Expone el estado actual de los indicadores económicos chilenos obtenidos desde Mindicador, incluyendo metadatos de la caché (fecha de actualización, *freshness*, TTL restante) para que el frontend pueda informar al usuario sobre la vigencia de los datos.

### 4.2. Request

`GET /api/rates` no requiere cuerpo ni parámetros. Es una solicitud de solo lectura.

### 4.3. Response

**Estructura general:**

```json
{
    "status": "success",
    "data": {
        "source": "mindicador.cl",
        "fetched_at": "2026-12-14T10:30:00-03:00",
        "freshness": "fresh",
        "cache_ttl_seconds": 3600,
        "cache_age_seconds": 120,
        "cache_expires_in_seconds": 3480,
        "indicators": {
            "dolar": {
                "value": 940.53,
                "unit": "CLP",
                "reference_date": "2026-12-13",
                "source": "mindicador.cl"
            },
            "uf": {
                "value": 39618.08,
                "unit": "CLP",
                "reference_date": "2026-12-13",
                "source": "mindicador.cl"
            }
        }
    },
    "meta": {
        "request_id": "req_01JF8Z9K2M7Q4X1V6B3N0C5P8T",
        "timestamp": "2026-12-14T10:32:00-03:00"
    }
}
```

**Campos de `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `source` | `string` | Fuente de los datos. Siempre `"mindicador.cl"` en V1. |
| `fetched_at` | `string` | Fecha y hora ISO 8601 de la última consulta exitosa a Mindicador. |
| `freshness` | `string` enum | `"fresh"` si los datos provienen de una consulta reciente dentro del TTL; `"stale"` si provienen de caché vencida por fallo de Mindicador. |
| `cache_ttl_seconds` | `integer` | TTL configurado de la caché (en segundos). |
| `cache_age_seconds` | `integer` | Antigüedad de los datos en caché (segundos desde `fetched_at`). |
| `cache_expires_in_seconds` | `integer` | Segundos restantes antes de que la caché expire. Puede ser `0` o negativo si está *stale*. |
| `indicators` | `object` | Mapa de indicadores disponibles. Claves: `"dolar"`, `"uf"`. Ver §4.4. |

**Campos de cada indicador en `indicators`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `value` | `number` | Valor del indicador en pesos chilenos (CLP). |
| `unit` | `string` | Unidad del valor. Siempre `"CLP"` para dólares y UF. |
| `reference_date` | `string` | Fecha de referencia del indicador (ISO 8601, formato `YYYY-MM-DD`). **Cada indicador tiene su propia fecha**; no asumir que es la misma que `fetched_at`. |
| `source` | `string` | Fuente del indicador. Siempre `"mindicador.cl"`. |

### 4.4. Indicadores soportados en V1

| Clave | Nombre | Unidad | Frecuencia de actualización |
|---|---|---|---|
| `dolar` | Dólar observado | CLP | Diaria hábil |
| `uf` | Unidad de Fomento | CLP | Diaria |

**Nota sobre `reference_date`:** según la documentación de Mindicador, cada indicador incluye su propia fecha de referencia, y estas no son necesariamente iguales entre sí ni iguales a la fecha de la respuesta. El backend debe propagar la fecha de cada indicador tal como la entrega Mindicador, sin normalizarla ni unificarla.[reference:0]

### 4.5. Respuesta con datos *stale*

Si Mindicador falla pero existe una caché previa, el endpoint responde con `200 OK`, `freshness = "stale"`, y `meta.warnings` con el código `RATES_STALE`:

```json
{
    "status": "success",
    "data": {
        "source": "mindicador.cl",
        "fetched_at": "2026-12-14T09:00:00-03:00",
        "freshness": "stale",
        "cache_ttl_seconds": 3600,
        "cache_age_seconds": 5400,
        "cache_expires_in_seconds": -1800,
        "indicators": {
            "dolar": { "value": 940.53, "unit": "CLP", "reference_date": "2026-12-13", "source": "mindicador.cl" },
            "uf": { "value": 39618.08, "unit": "CLP", "reference_date": "2026-12-13", "source": "mindicador.cl" }
        }
    },
    "meta": {
        "request_id": "req_01JF8Z9K2M7Q4X1V6B3N0C5P8T",
        "timestamp": "2026-12-14T10:30:00-03:00",
        "warnings": ["RATES_STALE"]
    }
}
```

**Regla para el frontend:** cuando `freshness == "stale"` o `meta.warnings` contiene `"RATES_STALE"`, el frontend debe mostrar un indicador visual (icono de advertencia, texto "datos podrían no estar actualizados") junto a los valores.

### 4.6. Error sin caché disponible

Si Mindicador falla y no existe caché previa:

```json
{
    "status": "error",
    "error": {
        "code": 50301,
        "message": "No se pudieron obtener los indicadores económicos y no hay datos en caché disponibles."
    }
}
```

### 4.7. Ejemplos de respuesta

**Datos frescos (caché vigente):**
```json
{
    "status": "success",
    "data": {
        "source": "mindicador.cl",
        "fetched_at": "2026-12-14T10:00:00-03:00",
        "freshness": "fresh",
        "cache_ttl_seconds": 3600,
        "cache_age_seconds": 60,
        "cache_expires_in_seconds": 3540,
        "indicators": {
            "dolar": { "value": 940.53, "unit": "CLP", "reference_date": "2026-12-13", "source": "mindicador.cl" },
            "uf": { "value": 39618.08, "unit": "CLP", "reference_date": "2026-12-13", "source": "mindicador.cl" }
        }
    }
}
```

## 5. `POST /api/convert` — Conversión de valores

### 5.1. El campo `category` — unión discriminada

La solicitud incluye un campo obligatorio `category` que determina el dominio de la conversión:

| `category` | Descripción | Requisitos |
|---|---|---|
| `"currency"` | Conversión entre divisas (CLP, USD, UF). | RF-055, RF-056, RF-057 |
| `"unit"` | Conversión entre unidades de medida (longitud, masa, temperatura, etc.). | RF-061 a RF-068 |

### 5.2. Reglas del campo

1.  `category` es **obligatorio**, tipo `string`, **sensible a mayúsculas**. Si falta o tipo incorrecto → `40001 VALIDATION_ERROR`.
2.  Si `category` no es `"currency"` ni `"unit"` → `40003 UNSUPPORTED_OPERATION`.

### 5.3. Estructura general del request

```json
{
    "category": "currency | unit",
    "...": "campos específicos según category"
}
```

### 5.4. Flujo de validación (en orden)

1.  **`Content-Type`:** si no es `application/json` → `41501 UNSUPPORTED_MEDIA_TYPE`.
2.  **JSON válido:** si el cuerpo no es JSON válido → `40001 VALIDATION_ERROR`.
3.  **`category`:** obligatorio, tipo `string`, valor en `{"currency", "unit"}`. Si falta → `40001`; si es desconocido → `40003`.
4.  **Campos específicos de la categoría:** ver §6 (currency) y §7 (unit).
5.  **Validación de dominio:** según la categoría.

## 6. `category: "currency"` — Conversión de divisas (RF-055 a RF-057)

### 6.1. Request

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `category` | `string` | Sí | `"currency"` |
| `amount` | `number` | Sí | Cantidad a convertir. Número finito. |
| `from` | `string` enum | Sí | Moneda de origen: `"CLP"`, `"USD"`, `"UF"`. |
| `to` | `string` enum | Sí | Moneda de destino: `"CLP"`, `"USD"`, `"UF"`. |

**Reglas de validación:**

| Situación | Comportamiento |
|---|---|
| `amount` ausente, no numérico o no finito | `40001 VALIDATION_ERROR` |
| `amount = 0` | Válido. Resultado `0`. |
| `amount < 0` | Válido (conversión de deuda, por ejemplo). |
| `from` o `to` ausente o tipo incorrecto | `40001` |
| `from` o `to` no es `"CLP"`, `"USD"` o `"UF"` | `40003 UNSUPPORTED_OPERATION` con detalle |
| `from == to` | `40001 VALIDATION_ERROR` ("La moneda de origen y destino deben ser distintas.") |

### 6.2. Fórmulas de conversión

Las conversiones se realizan **a través de CLP** como moneda pivote, utilizando los valores de Mindicador:

| Conversión | Fórmula |
|---|---|
| `CLP → USD` | `result = amount / valor_dolar` |
| `USD → CLP` | `result = amount * valor_dolar` |
| `CLP → UF` | `result = amount / valor_uf` |
| `UF → CLP` | `result = amount * valor_uf` |
| `USD → UF` | `result = (amount * valor_dolar) / valor_uf` |
| `UF → USD` | `result = (amount * valor_uf) / valor_dolar` |

Donde `valor_dolar` y `valor_uf` son los valores vigentes obtenidos de Mindicador (o de la caché).

**Precisión:** se utiliza `Decimal` con `ROUND_HALF_UP` a **2 decimales** para CLP y **4 decimales** para UF, según `especificacion-matematica.md` §3.1.

### 6.3. Response

```json
{
    "status": "success",
    "data": {
        "category": "currency",
        "amount": 1000,
        "from": "USD",
        "to": "CLP",
        "result": 940530.0,
        "rate_used": 940.53,
        "rate_source": "mindicador.cl",
        "rate_reference_date": "2026-12-13",
        "stale": false
    }
}
```

**Campos de `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `category` | `string` | `"currency"` (eco). |
| `amount` | `number` | Cantidad original (eco). |
| `from` | `string` | Moneda de origen (eco). |
| `to` | `string` | Moneda de destino (eco). |
| `result` | `number` | Resultado de la conversión, redondeado a 2 decimales para CLP o 4 para UF. |
| `rate_used` | `number` | Tipo de cambio utilizado (valor del dólar o de la UF en CLP). |
| `rate_source` | `string` | Fuente del tipo de cambio (`"mindicador.cl"`). |
| `rate_reference_date` | `string` | Fecha de referencia del indicador utilizado (ISO 8601). |
| `stale` | `boolean` | `true` si el tipo de cambio proviene de caché vencida por fallo de Mindicador; `false` si es fresco. |

### 6.4. Ejemplos

**USD → CLP (RF-055):**
```json
// Request
{ "category": "currency", "amount": 1000, "from": "USD", "to": "CLP" }

// Response
{
    "status": "success",
    "data": {
        "category": "currency",
        "amount": 1000,
        "from": "USD",
        "to": "CLP",
        "result": 940530.0,
        "rate_used": 940.53,
        "rate_source": "mindicador.cl",
        "rate_reference_date": "2026-12-13",
        "stale": false
    }
}
```

**UF → CLP (RF-056):**
```json
// Request
{ "category": "currency", "amount": 2.5, "from": "UF", "to": "CLP" }

// Response
{
    "status": "success",
    "data": {
        "category": "currency",
        "amount": 2.5,
        "from": "UF",
        "to": "CLP",
        "result": 99045.2,
        "rate_used": 39618.08,
        "rate_source": "mindicador.cl",
        "rate_reference_date": "2026-12-13",
        "stale": false
    }
}
```

**USD → UF (RF-057):**
```json
// Request
{ "category": "currency", "amount": 100, "from": "USD", "to": "UF" }

// Response
{
    "status": "success",
    "data": {
        "category": "currency",
        "amount": 100,
        "from": "USD",
        "to": "UF",
        "result": 2.3745,
        "rate_used": 940.53,
        "rate_source": "mindicador.cl",
        "rate_reference_date": "2026-12-13",
        "stale": false
    }
}
```

### 6.5. Comportamiento ante fallos de Mindicador

| Escenario | Comportamiento |
|---|---|
| Mindicador responde 200 con datos | Se actualiza la caché y se devuelve `stale: false`. |
| Mindicador falla (timeout, 5xx, red) y hay caché previa | Se usa la caché y se devuelve `stale: true` con `meta.warnings: ["RATES_STALE"]`. |
| Mindicador falla y no hay caché | `50301 EXTERNAL_SERVICE_ERROR`. |

Cuando `stale: true`, el frontend debe mostrar una advertencia visual al usuario de que el tipo de cambio puede no estar actualizado.

## 7. `category: "unit"` — Conversión de unidades (RF-061 a RF-068)

### 7.1. Request

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `category` | `string` | Sí | `"unit"` |
| `amount` | `number` | Sí | Valor a convertir. Número finito. |
| `from_unit` | `string` | Sí | Unidad de origen (según tabla §7.3). |
| `to_unit` | `string` | Sí | Unidad de destino (según tabla §7.3). |
| `unit_type` | `string` | Sí | Tipo de magnitud: `"length"`, `"mass"`, `"temperature"`, `"area"`, `"volume"`, `"speed"`, `"time"`, `"digital_storage"`. |

**Reglas de validación:**

| Situación | Comportamiento |
|---|---|
| `amount` ausente, no numérico o no finito | `40001` |
| `from_unit` o `to_unit` ausente o tipo incorrecto | `40001` |
| `unit_type` ausente o tipo incorrecto | `40001` |
| `unit_type` no es uno de los 8 tipos soportados | `40003 UNSUPPORTED_OPERATION` |
| `from_unit` o `to_unit` no pertenece al conjunto de unidades del `unit_type` | `40001 VALIDATION_ERROR` con detalle |
| `from_unit == to_unit` | `40001 VALIDATION_ERROR` ("La unidad de origen y destino deben ser distintas.") |

### 7.2. Método de conversión

| Tipo de magnitud | Método |
|---|---|
| **Longitud, masa, superficie, volumen, velocidad, tiempo, almacenamiento digital** | Factores de conversión multiplicativos: `result = amount * (factor_from / factor_to)`. |
| **Temperatura** | Fórmulas no lineales (ver §7.4). |

### 7.3. Unidades soportadas por tipo

**Longitud (`length`) — RF-061:**

| Unidad | Símbolo | Equivalencia en metros |
|---|---|---|
| `mm` | milímetro | `0.001` |
| `cm` | centímetro | `0.01` |
| `m` | metro | `1` |
| `km` | kilómetro | `1000` |
| `in` | pulgada | `0.0254` |
| `ft` | pie | `0.3048` |
| `yd` | yarda | `0.9144` |
| `mi` | milla | `1609.344` |

**Masa (`mass`) — RF-062:**

| Unidad | Símbolo | Equivalencia en kilogramos |
|---|---|---|
| `g` | gramo | `0.001` |
| `kg` | kilogramo | `1` |
| `t` | tonelada | `1000` |
| `oz` | onza | `0.0283495` |
| `lb` | libra | `0.453592` |

**Temperatura (`temperature`) — RF-063:** ver §7.4.

**Superficie (`area`) — RF-064:**

| Unidad | Símbolo | Equivalencia en metros cuadrados |
|---|---|---|
| `cm2` | centímetro cuadrado | `0.0001` |
| `m2` | metro cuadrado | `1` |
| `km2` | kilómetro cuadrado | `1000000` |
| `ha` | hectárea | `10000` |
| `acre` | acre | `4046.8564224` |
| `ft2` | pie cuadrado | `0.09290304` |

**Volumen (`volume`) — RF-065:**

| Unidad | Símbolo | Equivalencia en litros |
|---|---|---|
| `ml` | mililitro | `0.001` |
| `l` | litro | `1` |
| `m3` | metro cúbico | `1000` |
| `cm3` | centímetro cúbico | `0.001` |
| `gal` | galón (US) | `3.785411784` |
| `fl_oz` | onza líquida (US) | `0.0295735295625` |

**Velocidad (`speed`) — RF-066:**

| Unidad | Símbolo | Equivalencia en m/s |
|---|---|---|
| `m/s` | metro por segundo | `1` |
| `km/h` | kilómetro por hora | `0.277777778` |
| `mph` | milla por hora | `0.44704` |
| `knot` | nudo | `0.514444444` |

**Tiempo (`time`) — RF-067:**

| Unidad | Símbolo | Equivalencia en segundos |
|---|---|---|
| `s` | segundo | `1` |
| `min` | minuto | `60` |
| `h` | hora | `3600` |
| `day` | día | `86400` |
| `week` | semana | `604800` |

**Almacenamiento digital (`digital_storage`) — RF-068:**

| Unidad | Símbolo | Equivalencia en bytes (base 1000) |
|---|---|---|
| `B` | byte | `1` |
| `KB` | kilobyte | `1000` |
| `MB` | megabyte | `1000000` |
| `GB` | gigabyte | `1000000000` |
| `TB` | terabyte | `1000000000000` |

> **Nota sobre la base de almacenamiento digital:** ProCalc V1 utiliza la **base 1000** (SI) para las unidades de almacenamiento, coherente con la convención de los fabricantes de discos y la norma IEC. La base 1024 (KiB, MiB, GiB) se contempla como extensión futura. Esta decisión está documentada explícitamente en `especificacion-matematica.md` §6 (ampliación) y se refleja en la respuesta con el campo `digital_storage_base: 1000`.

### 7.4. Conversión de temperatura (RF-063)

Las conversiones de temperatura no son multiplicativas. El backend implementa las fórmulas estándar:

**Fórmulas de conversión (siempre a través de Celsius como pivote):**

| De | A | Fórmula |
|---|---|---|
| °C | °F | `F = C * 9/5 + 32` |
| °F | °C | `C = (F - 32) * 5/9` |
| °C | K | `K = C + 273.15` |
| K | °C | `C = K - 273.15` |
| °F | K | `K = (F - 32) * 5/9 + 273.15` |
| K | °F | `F = (K - 273.15) * 9/5 + 32` |

**Unidades de temperatura soportadas:**

| Unidad | Símbolo |
|---|---|
| Celsius | `C` |
| Fahrenheit | `F` |
| Kelvin | `K` |

**Validaciones de dominio:**

| Situación | Comportamiento |
|---|---|
| `K < 0` (temperatura bajo cero absoluto) | `42201 MATH_DOMAIN_ERROR` ("La temperatura en Kelvin no puede ser negativa.") |
| `C < -273.15` | `42201 MATH_DOMAIN_ERROR` ("La temperatura en Celsius no puede ser menor que -273.15.") |
| `F < -459.67` | `42201 MATH_DOMAIN_ERROR` ("La temperatura en Fahrenheit no puede ser menor que -459.67.") |

### 7.5. Response

```json
{
    "status": "success",
    "data": {
        "category": "unit",
        "unit_type": "length",
        "amount": 100,
        "from_unit": "cm",
        "to_unit": "m",
        "result": 1.0,
        "conversion_factor": 0.01
    }
}
```

**Campos de `data`:**

| Campo | Tipo | Descripción |
|---|---|---|
| `category` | `string` | `"unit"` (eco). |
| `unit_type` | `string` | Tipo de magnitud (eco). |
| `amount` | `number` | Valor original (eco). |
| `from_unit` | `string` | Unidad de origen (eco). |
| `to_unit` | `string` | Unidad de destino (eco). |
| `result` | `number` | Resultado de la conversión. |
| `conversion_factor` | `number` | Factor multiplicativo aplicado (`result / amount`). No aplica para temperatura (se omite o se establece en `null`). |
| `digital_storage_base` | `integer` | Solo presente cuando `unit_type == "digital_storage"`. Valor `1000`. |

### 7.6. Ejemplos por requisito funcional

**Longitud (RF-061):**
```json
// 100 cm → m
{ "category": "unit", "unit_type": "length", "amount": 100, "from_unit": "cm", "to_unit": "m" }
// → result: 1.0

// 1 in → cm
{ "category": "unit", "unit_type": "length", "amount": 1, "from_unit": "in", "to_unit": "cm" }
// → result: 2.54
```

**Masa (RF-062):**
```json
// 1 kg → g
{ "category": "unit", "unit_type": "mass", "amount": 1, "from_unit": "kg", "to_unit": "g" }
// → result: 1000

// 1 lb → kg
{ "category": "unit", "unit_type": "mass", "amount": 1, "from_unit": "lb", "to_unit": "kg" }
// → result: 0.453592
```

**Temperatura (RF-063):**
```json
// 0 °C → °F
{ "category": "unit", "unit_type": "temperature", "amount": 0, "from_unit": "C", "to_unit": "F" }
// → result: 32.0

// 0 °C → K
{ "category": "unit", "unit_type": "temperature", "amount": 0, "from_unit": "C", "to_unit": "K" }
// → result: 273.15

// 32 °F → °C
{ "category": "unit", "unit_type": "temperature", "amount": 32, "from_unit": "F", "to_unit": "C" }
// → result: 0.0
```

**Superficie (RF-064):**
```json
// 1 ha → m²
{ "category": "unit", "unit_type": "area", "amount": 1, "from_unit": "ha", "to_unit": "m2" }
// → result: 10000

// 1 acre → m²
{ "category": "unit", "unit_type": "area", "amount": 1, "from_unit": "acre", "to_unit": "m2" }
// → result: 4046.8564224
```

**Volumen (RF-065):**
```json
// 1 L → mL
{ "category": "unit", "unit_type": "volume", "amount": 1, "from_unit": "l", "to_unit": "ml" }
// → result: 1000

// 1 gal (US) → L
{ "category": "unit", "unit_type": "volume", "amount": 1, "from_unit": "gal", "to_unit": "l" }
// → result: 3.785411784
```

**Velocidad (RF-066):**
```json
// 1 m/s → km/h
{ "category": "unit", "unit_type": "speed", "amount": 1, "from_unit": "m/s", "to_unit": "km/h" }
// → result: 3.6

// 1 mph → km/h
{ "category": "unit", "unit_type": "speed", "amount": 1, "from_unit": "mph", "to_unit": "km/h" }
// → result: 1.609344
```

**Tiempo (RF-067):**
```json
// 1 h → min
{ "category": "unit", "unit_type": "time", "amount": 1, "from_unit": "h", "to_unit": "min" }
// → result: 60

// 1 día → s
{ "category": "unit", "unit_type": "time", "amount": 1, "from_unit": "day", "to_unit": "s" }
// → result: 86400
```

**Almacenamiento digital (RF-068):**
```json
// 1 KB → B (base 1000)
{ "category": "unit", "unit_type": "digital_storage", "amount": 1, "from_unit": "KB", "to_unit": "B" }
// → result: 1000, digital_storage_base: 1000

// 1 GB → MB
{ "category": "unit", "unit_type": "digital_storage", "amount": 1, "from_unit": "GB", "to_unit": "MB" }
// → result: 1000
```

## 8. Política de caché y *fallback* de `CurrencyService` (RF-058 a RF-060)

### 8.1. Configuración

| Parámetro | Valor por defecto | Configurable |
|---|---|---|
| TTL de caché (`RATES_CACHE_TTL`) | `3600` segundos (1 hora) | Sí, en `app/config.py` |
| Timeout de conexión (`RATES_TIMEOUT`) | `3` segundos | Sí, en `app/config.py` |
| URL base de Mindicador | `https://mindicador.cl/api` | Sí, en `app/config.py` |

### 8.2. Ciclo de vida de la caché

```mermaid
stateDiagram-v2
    [*] --> Empty: Inicio
    Empty --> Fresh: Primera consulta exitosa
    Fresh --> Fresh: Consulta dentro del TTL\n(no se llama a Mindicador)
    Fresh --> Expired: TTL vencido
    Expired --> Fresh: Nueva consulta exitosa
    Expired --> Stale: Mindicador falla\npero hay caché previa
    Stale --> Fresh: Nueva consulta exitosa
    Stale --> Stale: Mindicador sigue fallando
    Empty --> Error: Mindicador falla\nsin caché previa
    Error --> Fresh: Siguiente consulta exitosa
```

**Comportamiento por estado:**

| Estado | Al recibir solicitud | Respuesta |
|---|---|---|
| **Empty** | Consulta a Mindicador. Si éxito → `Fresh`. Si fallo → `Error`. | `50301` si falla; `200 OK` si éxito. |
| **Fresh** | No se llama a Mindicador. Se devuelve la caché. | `200 OK`, `freshness: "fresh"`. |
| **Expired** | Consulta a Mindicador. Si éxito → `Fresh`. Si fallo → `Stale` (usa caché previa). | `200 OK` con `freshness: "fresh"` o `"stale"`. |
| **Stale** | Consulta a Mindicador (reintento). Si éxito → `Fresh`. Si fallo → `Stale`. | `200 OK` con `freshness: "stale"`, `meta.warnings: ["RATES_STALE"]`. |
| **Error** | Consulta a Mindicador. Si éxito → `Fresh`. Si fallo → `Error`. | `50301` si falla; `200 OK` si éxito. |

### 8.3. Caché en memoria

La caché es un diccionario en memoria dentro de `CurrencyService`:

```python
class CurrencyService:
    def __init__(self, ttl_seconds: int, timeout_seconds: int):
        self._ttl = ttl_seconds
        self._timeout = timeout_seconds
        self._cache: dict | None = None
        self._cache_timestamp: float = 0.0

    def _is_fresh(self) -> bool:
        if self._cache is None:
            return False
        return (time() - self._cache_timestamp) < self._ttl
```

**Nota sobre concurrencia:** en V1 (despliegue de instancia única), la caché en memoria es suficiente. Si el proyecto escala a múltiples instancias (horizontal scaling), se deberá migrar a una caché compartida (Redis/Memcached), según las prácticas recomendadas para TTL caches.[reference:1]

### 8.4. Timeout y reintentos

- **Timeout de conexión:** `3` segundos (configurable). Si Mindicador no responde en ese tiempo, se considera fallo.
- **Reintentos:** **No se realizan reintentos automáticos** en V1. Un fallo de Mindicador se traduce inmediatamente a *fallback* (si hay caché) o error (si no). Esto evita latencias excesivas y efectos de cascada.
- **Excepciones capturadas:** `requests.exceptions.Timeout`, `requests.exceptions.ConnectionError`, `requests.exceptions.HTTPError` (4xx/5xx). Cualquiera de estas activa el *fallback*.

### 8.5. Estructura de la respuesta de Mindicador

Mindicador devuelve un objeto JSON con la siguiente estructura (simplificada para los indicadores que ProCalc consume):

```json
{
    "version": "1.3.0",
    "autor": "mindicador.cl",
    "fecha": "2026-12-14",
    "dolar": {
        "codigo": "dolar",
        "nombre": "Dólar observado",
        "unidad_medida": "Pesos",
        "fecha": "2026-12-13",
        "valor": 940.53
    },
    "uf": {
        "codigo": "uf",
        "nombre": "Unidad de fomento (UF)",
        "unidad_medida": "Pesos",
        "fecha": "2026-12-13",
        "valor": 39618.08
    }
}
```

**Campos relevantes:**

| Campo en Mindicador | Campo en ProCalc | Notas |
|---|---|---|
| `dolar.valor` | `indicators.dolar.value` | Valor en CLP. |
| `dolar.fecha` | `indicators.dolar.reference_date` | Fecha de referencia del dólar. |
| `uf.valor` | `indicators.uf.value` | Valor en CLP. |
| `uf.fecha` | `indicators.uf.reference_date` | Fecha de referencia de la UF. |
| `fecha` (raíz) | `fetched_at` (aproximado) | Fecha de la respuesta de Mindicador. El backend usa su propio `time()` para `fetched_at`. |

**Nota sobre fechas por indicador:** según la documentación de Mindicador, cada indicador tiene su propia fecha de referencia, y estas pueden no coincidir entre sí ni con la fecha de la respuesta. ProCalc propaga la fecha de cada indicador sin modificarla.[reference:2]

### 8.6. Códigos de error asociados a Mindicador

| Situación | HTTP | Código | Descripción |
|---|---|---|---|
| Mindicador no responde (timeout) | 503 | `50301` | `EXTERNAL_SERVICE_ERROR` |
| Mindicador devuelve error de red | 503 | `50301` | `EXTERNAL_SERVICE_ERROR` |
| Mindicador devuelve 4xx/5xx | 503 | `50301` | `EXTERNAL_SERVICE_ERROR` |
| Mindicador responde con JSON malformado | 503 | `50301` | `EXTERNAL_SERVICE_ERROR` (se registra en logs como error interno) |
| Mindicador responde OK pero falta un indicador esperado | 503 | `50301` | `EXTERNAL_SERVICE_ERROR` |
| Fallo de Mindicador con caché previa | 200 | — | `freshness: "stale"`, `meta.warnings: ["RATES_STALE"]` |

## 9. Catálogo de errores específicos

### 9.1. Tabla de errores para `POST /api/convert`

| Situación | HTTP | Código | Excepción Python | Origen |
|---|---|---|---|---|
| `Content-Type` no JSON | 415 | `41501` | `ValidationError` | Capa API |
| Cuerpo no es JSON válido | 400 | `40001` | `ValidationError` | Capa API |
| `category` ausente o tipo incorrecto | 400 | `40001` | `ValidationError` | Capa API |
| `category` desconocida | 400 | `40003` | `UnsupportedOperationError` | Capa API |
| `amount` ausente, no numérico o no finito | 400 | `40001` | `ValidationError` | Capa API |
| `from`/`to` (currency) ausentes o tipo incorrecto | 400 | `40001` | `ValidationError` | Capa API |
| `from`/`to` (currency) no es CLP/USD/UF | 400 | `40003` | `UnsupportedOperationError` | Capa API |
| `from == to` (currency) | 400 | `40001` | `ValidationError` | Capa API |
| `unit_type` ausente o tipo incorrecto | 400 | `40001` | `ValidationError` | Capa API |
| `unit_type` desconocido | 400 | `40003` | `UnsupportedOperationError` | Capa API |
| `from_unit`/`to_unit` ausentes o tipo incorrecto | 400 | `40001` | `ValidationError` | Capa API |
| `from_unit`/`to_unit` no pertenece al `unit_type` | 400 | `40001` | `ValidationError` | Capa API |
| `from_unit == to_unit` | 400 | `40001` | `ValidationError` | Capa API |
| Temperatura Kelvin negativa | 422 | `42201` | `MathDomainError` | `ConversionService` |
| Temperatura Celsius < -273.15 | 422 | `42201` | `MathDomainError` | `ConversionService` |
| Temperatura Fahrenheit < -459.67 | 422 | `42201` | `MathDomainError` | `ConversionService` |
| Mindicador no disponible sin caché | 503 | `50301` | `ExternalServiceError` | `CurrencyService` |

### 9.2. Tabla de errores para `GET /api/rates`

| Situación | HTTP | Código | Excepción Python | Origen |
|---|---|---|---|---|
| Mindicador no disponible sin caché | 503 | `50301` | `ExternalServiceError` | `CurrencyService` |
| Mindicador no disponible con caché previa | 200 | — | — | Respuesta `freshness: "stale"`, `meta.warnings: ["RATES_STALE"]` |

### 9.3. Ejemplos de respuestas de error

**Categoría desconocida:**
```json
// Request
{ "category": "weight", "amount": 100, "from_unit": "kg", "to_unit": "lb" }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40003,
        "message": "La categoría 'weight' no está soportada.",
        "details": [
            { "field": "category", "reason": "Valores permitidos: currency, unit." }
        ]
    }
}
```

**Unidad no pertenece al tipo:**
```json
// Request
{ "category": "unit", "unit_type": "length", "amount": 100, "from_unit": "kg", "to_unit": "m" }

// Response (400)
{
    "status": "error",
    "error": {
        "code": 40001,
        "message": "La unidad 'kg' no pertenece al tipo 'length'.",
        "details": [
            { "field": "from_unit", "reason": "Unidades válidas para length: mm, cm, m, km, in, ft, yd, mi." }
        ]
    }
}
```

**Temperatura Kelvin negativa:**
```json
// Request
{ "category": "unit", "unit_type": "temperature", "amount": -5, "from_unit": "K", "to_unit": "C" }

// Response (422)
{
    "status": "error",
    "error": {
        "code": 42201,
        "message": "La temperatura en Kelvin no puede ser negativa.",
        "details": [
            { "field": "amount", "reason": "El valor -5 K está por debajo del cero absoluto." }
        ]
    }
}
```

**Mindicador no disponible y sin caché:**
```json
// Request
{ "category": "currency", "amount": 100, "from": "USD", "to": "CLP" }

// Response (503)
{
    "status": "error",
    "error": {
        "code": 50301,
        "message": "No se pudieron obtener los indicadores económicos y no hay datos en caché disponibles."
    }
}
```

**Mindicador no disponible pero con caché previa (datos *stale*):**
```json
// Request
{ "category": "currency", "amount": 100, "from": "USD", "to": "CLP" }

// Response (200)
{
    "status": "success",
    "data": {
        "category": "currency",
        "amount": 100,
        "from": "USD",
        "to": "CLP",
        "result": 94053.0,
        "rate_used": 940.53,
        "rate_source": "mindicador.cl",
        "rate_reference_date": "2026-12-13",
        "stale": true
    },
    "meta": {
        "warnings": ["RATES_STALE"]
    }
}
```

## 10. Consideraciones de UX habilitadas por este contrato

- **Indicador de *freshness* en divisas:** con `freshness` en `/api/rates` y `stale` en `/api/convert`, el frontend puede mostrar un badge de "datos actualizados" vs. "datos podrían no estar actualizados".
- **Fecha de referencia visible:** `rate_reference_date` y `indicators.*.reference_date` permiten mostrar la fecha exacta del tipo de cambio utilizado.
- **Fuente transparente:** `rate_source` y `data.source` informan que los datos provienen de `mindicador.cl`.
- **Conversión unificada:** un solo endpoint `/api/convert` con `category` permite al frontend tener un único punto de entrada para todas las conversiones (divisas y unidades).
- **Factores de conversión explícitos:** `conversion_factor` permite al frontend mostrar la relación aplicada (ej. "1 cm = 0.01 m").
- **Base de almacenamiento digital explícita:** `digital_storage_base: 1000` elimina ambigüedad sobre si se usó base 1000 o 1024.

## 11. Futuras extensiones (fuera de V1)

Documentadas para evitar que se asuman como parte del contrato actual:

- **Más indicadores de Mindicador:** UTM, IPC, euro, bitcoin (el backend puede extenderse para incluirlos).
- **Conversión con fecha histórica:** `/api/convert` con un parámetro `date` para usar el tipo de cambio de una fecha específica.
- **Base 1024 para almacenamiento digital:** unidades `KiB`, `MiB`, `GiB`, `TiB` como alternativa a la base 1000.
- **Más unidades:** presión, energía, potencia, ángulo, frecuencia.
- **Conversión de monedas internacionales:** USD ↔ EUR, USD ↔ JPY (requiere fuente de datos adicional).
- **Conversión bidireccional automática:** devolver `result` y `reverse_result` en una sola llamada.
- **Historial de tipos de cambio:** gráfico de evolución del dólar/UF (Mindicador expone series históricas).

## 12. Referencias

- `docs/requisitos/requisitos-funcionales.md` (RF-055 a RF-068)
- `docs/requisitos/requisitos-no-funcionales.md` (RNF-01, RNF-02, RNF-03, RNF-07)
- `docs/requisitos/especificacion-matematica.md` (§3.1)
- `docs/arquitectura/estructura-del-proyecto.md`
- `docs/arquitectura/arquitectura-del-backend.md`
- `docs/api/vision-general-api.md`
- `docs/api/porcentaje.md` (patrón de unión discriminada)
- `docs/api/cientifica.md` (precisión `Decimal`)
- Documentación de Mindicador.cl: `https://mindicador.cl/api`[reference:3]

## 13. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-14 | Jonathan (joonathan-94) | Creación inicial. Definición de los contratos de `POST /api/convert` y `GET /api/rates`: unión discriminada por `category` (currency/unit), política de caché con TTL y *fallback* *stale*, catálogo de unidades por tipo, fórmulas de conversión de temperatura, catálogo de errores específicos y ejemplos por requisito funcional. |