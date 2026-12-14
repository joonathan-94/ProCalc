# Arquitectura del Sistema — ProCalc

## 1. Información del documento

| Campo | Valor |
|---|---|
| **Proyecto** | ProCalc |
| **Documento** | Arquitectura del Sistema |
| **Versión** | 1.0.0 |
| **Estado** | Borrador |
| **Autor** | Jonathan (joonathan-94) |
| **Fecha de creación** | 2026-12-11 |
| **Última actualización** | 2026-12-11 |
| **Fase del roadmap** | Fase 0 — Planificación y diseño técnico |

## 2. Propósito

Este documento describe la arquitectura de alto nivel de ProCalc. Define la topología del sistema, la interacción entre sus componentes principales (cliente y servidor), el flujo de datos y las decisiones de diseño tecnológico que sustentan la aplicación. Su objetivo es proporcionar una visión global que guíe la implementación y garantice que el sistema cumpla con los requisitos funcionales y no funcionales establecidos.

## 3. Visión General de la Arquitectura

ProCalc se concibe como una **arquitectura cliente-servidor** desacoplada, basada en un **Monolito Modular** en el backend y una **Single Page Application (SPA)** ligera en el frontend. 

La decisión de utilizar un monolito modular (en lugar de microservicios) responde a un principio de pragmatismo arquitectónico: para el alcance de la V1, la complejidad operativa de los microservicios (orquestación, comunicación inter-servicios, despliegue distribuido) superaría los beneficios. Sin embargo, la estricta separación de responsabilidades internas (definida en la estructura del proyecto) permite que, si el proyecto escala, cualquier módulo pueda ser extraído a un servicio independiente con un esfuerzo mínimo.

### 3.1. Principios de Diseño

1.  **Stateless Backend:** El servidor no guarda estado de sesión del usuario. El historial (ANS) y las preferencias residen en el cliente (`sessionStorage`). Esto garantiza que el backend pueda escalar horizontalmente sin necesidad de sesiones pegajosas (sticky sessions).
2.  **Seguridad por Diseño (Security by Design):** El motor de evaluación asume que toda entrada es maliciosa. La validación y el parseo estricto ocurren en la capa más profunda (backend).
3.  **Contratos de API Claros:** La comunicación se realiza exclusivamente mediante JSON sobre HTTP, utilizando códigos de estado semánticos.
4.  **Resiliencia en Integraciones:** El sistema tolera fallos de servicios externos (Mindicador) mediante patrones de caché y *fallback*.

## 4. Topología del Sistema

El siguiente diagrama ilustra los contenedores principales del sistema y sus interacciones.

```mermaid
graph TD
    subgraph "Cliente (Navegador Web)"
        UI[Interfaz de Usuario]
        State[Estado Local / sessionStorage]
        JS[JavaScript Vanilla / Fetch API]
        UI <--> JS
        JS <--> State
    end

    subgraph "Servidor (Python / Flask)"
        API[Capa API / Blueprints]
        Core[Core / Lógica Matemática]
        Services[Capa de Servicios]
        
        API <--> Services
        Services <--> Core
    end

    subgraph "Servicios Externos"
        Mindicador[API Mindicador.cl]
    end

    JS -- "Peticiones HTTP (JSON)" --> API
    API -- "Respuestas HTTP (JSON)" --> JS
    Services -- "Peticiones HTTP (REST)" --> Mindicador
```

## 5. Flujo de una Petición Típica

Para comprender la interacción entre las capas, analicemos el ciclo de vida de una solicitud de cálculo científico (ej. `sin(30) + log(100)`):

```mermaid
sequenceDiagram
    participant User as Usuario (Navegador)
    participant API as API Flask (Blueprint)
    participant Svc as MathService
    participant Parser as ExpressionParser
    participant Eval as MathEvaluator
    participant Eng as ScientificEngine

    User->>API: POST /api/scientific {"expression": "sin(30) + log(100)", "mode": "DEG"}
    API->>API: Validar payload (JSON válido, parámetros requeridos)
    API->>Svc: process_scientific(expression, mode)
    
    Svc->>Parser: parse(expression)
    Parser-->>Svc: AST (Árbol de sintaxis abstracta)
    
    Svc->>Eval: evaluate(AST, context)
    Eval->>Eng: ejecutar_sin(30, "DEG")
    Eng-->>Eval: 0.5
    Eval->>Eng: ejecutar_log(100)
    Eng-->>Eval: 2.0
    Eval-->>Svc: Resultado (2.5)
    
    Svc-->>API: {"result": 2.5, "status": "success"}
    API-->>User: HTTP 200 (JSON estructurado)
```

**Análisis del Flujo:**
1.  **Desacoplamiento:** La API no sabe cómo calcular `sin(30)`; simplemente delega. El servicio no sabe cómo parsear el texto a AST; delega en el parser.
2.  **Seguridad:** El parser (`ExpressionParser`) actúa como un guardián. Si la expresión contiene un nodo no permitido (ej. `__import__`), lanza una excepción antes de que el evaluador intente ejecutar nada.
3.  **Independencia del Frontend:** El cliente solo necesita saber qué enviar y qué esperar. No necesita interpretar expresiones matemáticas, liberando de carga al navegador.

## 6. Stack Tecnológico y Justificación

| Tecnología | Rol | Justificación Arquitectónica |
|---|---|---|
| **Python 3.12+** | Lenguaje Backend | Ecosistema inigualable para matemáticas (`math`, `cmath`, `decimal`, `statistics`) y seguridad (manejo nativo de AST). |
| **Flask** | Framework Web | Micro-framework que no impone una estructura rígida. Ideal para arquitecturas limpias y APIs REST. Menor sobrecarga que Django para este caso de uso. |
| **HTML/CSS/JS Vanilla** | Frontend | Elimina la necesidad de un proceso de build (Webpack, Vite) en la V1. Mantiene el proyecto accesible y el rendimiento óptimo. |
| **`ast` (Módulo estándar)** | Análisis de Expresiones | El estándar de oro en Python para evaluación segura de código. Permite construir un motor a medida sin depender de librerías externas. |
| **`decimal` (Módulo estándar)** | Precisión Numérica | Evita los errores de redondeo de punto flotante en operaciones financieras. |
| **`sessionStorage`** | Persistencia Cliente | Mantiene el backend *stateless*. El historial es efímero y seguro. |
| **`requests`** | Cliente HTTP | Estándar de facto en Python para consumo de APIs externas (Mindicador). |

## 7. Atributos de Calidad (Cross-Cutting Concerns)

La arquitectura está diseñada para satisfacer los atributos de calidad definidos en los Requisitos No Funcionales:

*   **Seguridad (RNF-01):** Lograda mediante el aislamiento del entorno de evaluación (AST) y la validación estricta de entradas en la capa API.
*   **Rendimiento (RNF-03):** Logrado evitando el procesamiento innecesario en el cliente y aplicando límites estrictos en el backend (RNF-03).
*   **Mantenibilidad (RNF-05):** Lograda mediante la separación de capas (API, Servicios, Motores, Core) y la aplicación del patrón Application Factory.
*   **Disponibilidad (RNF-07):** Lograda en el consumo de APIs externas mediante el uso de caché en memoria con TTL y mecanismos de *fallback*.

## 8. Consideraciones de Despliegue (V1)

Para el entorno de desarrollo y la V1, la arquitectura se despliega como una única instancia:
-   El servidor Flask (usando el servidor de desarrollo o un WSGI de producción como `gunicorn` o `waitress`) sirve tanto la API como los archivos estáticos.
-   No se requiere una base de datos relacional (RDBMS) ni NoSQL para la V1.
-   La configuración se maneja por variables de entorno (`.env`).

## 9. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-12-11 | Jonathan (joonathan-94) | Creación inicial del documento. Definición de la arquitectura cliente-servidor, topología, flujo de datos y justificación del stack tecnológico. |