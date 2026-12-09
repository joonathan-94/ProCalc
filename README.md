# 🧮 ProCalc — Calculadora Web Híbrida (Estándar, Científica, Programador & Divisas CL)

> **Propósito:** Proyecto de portafolio enfocado en ingeniería de software con Python, diseño de APIs RESTful, evaluación segura de expresiones matemáticas y frontend moderno en CSS puro y JavaScript Vanilla.

## 1. Visión General y Propuesta de Valor

**ProCalc** es una calculadora web moderna, ligera y sin base de datos que delega el procesamiento matemático y financiero a un backend construido en **Python (Flask)**.

A diferencia de las calculadoras tradicionales ejecutadas 100% en el navegador, este proyecto demuestra:

1. **Arquitectura Cliente-Servidor desacoplada:** El frontend gestiona la experiencia de usuario, atajos de teclado e historial efímero, mientras que Python actúa como motor de cálculo seguro y servicio de integración financiera.
2. **Evaluación segura sin `eval()`:** Uso del módulo nativo `ast` (*Abstract Syntax Trees*) de Python para parsear y resolver operaciones complejas sin vulnerabilidades de ejecución de código arbitrario.
3. **Integración con indicadores económicos de Chile:** Conversión en tiempo real entre **CLP, USD y UF** consumiendo APIs públicas con sistema de caché en memoria y respaldo (*fallback*).

## 2. Stack Tecnológico

* **Backend:** Python 3.14+ y Flask (API REST).
* **Motor Matemático:** Módulo `ast` + `math` (Python Standard Library).
* **Consumo API Externa:** Librería `requests` + caché en memoria con TTL (*Time-To-Live*).
* **Frontend:** HTML5 semántico, **CSS3 puro** (CSS Grid, Flexbox, Custom Properties / Variables CSS) y **JavaScript Vanilla (ES6+)** con `Fetch API`.
* **Testing:** `pytest` para pruebas unitarias del motor matemático y conversores.

## 3. Arquitectura del Proyecto

```text
ProCalc/
├── app/
│   ├── __init__.py              # Factory de la aplicación Flask
│   ├── routes.py                # Rutas HTML y endpoints REST (/api/calculate, /api/rates)
│   └── services/
│       ├── math_engine.py       # Evaluador seguro con AST (Estándar, Científica, Programador)
│       └── currency_service.py  # Cliente de mindicador.cl con caché en memoria y fallback
├── static/
│   ├── css/
│   │   ├── variables.css        # Paleta de colores (Dark/Light theme), tipografías y espaciados
│   │   └── main.css             # Layout con CSS Grid, animaciones de teclas y drawer de historial
│   └── js/
│       ├── app.js               # Controlador principal y estado de la calculadora
│       ├── keyboard.js          # Mapeo de teclado físico y feedback visual en pantalla
│       └── history.js           # Gestión de cola FIFO (máx. 15 items) en sessionStorage
├── templates/
│   └── index.html               # Interfaz principal de pestañas dinámicas
├── tests/
│   ├── test_math_engine.py      # Pruebas unitarias de operaciones, errores y seguridad
│   └── test_currency.py         # Pruebas de conversión CLP/USD/UF y manejo de caché
├── .gitignore
├── requirements.txt
└── README.md
```

## 4. Requerimientos Funcionales

### RF-01: Modos de Operación (Pestañas Dinámicas)
La interfaz contará con un selector superior para alternar sin recargar la página entre tres modos:

1. **Modo Estándar + Conversor Chile:**
   * Operaciones aritméticas básicas (`+`, `-`, `*`, `/`, `%`), paréntesis, cambio de signo (`+/-`) y variable `ANS` (último resultado).
   * **Módulo Divisas CL:** Widget integrado que muestra la cotización del día de **Dólar Observado (USD)** y **Unidad de Fomento (UF)**. Permite convertir montos bidireccionalmente (`CLP ⇄ USD`, `CLP ⇄ UF`, `USD ⇄ UF`) e insertar el resultado directo en el visor principal.
2. **Modo Científico:**
   * Funciones trigonométricas (`sin`, `cos`, `tan` con selector `DEG` / `RAD`), logaritmos (`log10`, `ln`), potencias (`x^y`, `x^2`), raíces (`√`), factorial (`n!`) y constantes (`π`, `e`).
3. **Modo Programador:**
   * Selector de base activa: **DEC** (Base 10), **HEX** (Base 16), **BIN** (Base 2) y **OCT** (Base 8).
   * **Visor Multi-base en tiempo real:** Muestra simultáneamente el equivalente del número actual en las 4 bases.
   * Habilitación/deshabilitación dinámica de teclas según la base activa (ej. en `BIN` solo se habilitan `0` y `1`; en `HEX` se habilitan `A-F`).
   * Operaciones bit a bit esenciales: `AND`, `OR`, `XOR`, `<<` (desplazamiento izquierda) y `>>` (desplazamiento derecha).

### RF-02: Experiencia de Teclado Físico Total
* El usuario podrá operar toda la calculadora sin usar el ratón.
* Mapeo de teclas: números (`0-9`), letras hexadecimales (`A-F` en modo programador), operadores (`+`, `-`, `*`, `/`, `%`, `^`), paréntesis `( )`, `Enter` o `=` (calcular), `Backspace` (borrar último dígito `CE`) y `Escape` o `Supr` (limpiar todo `C`).
* **Feedback Visual:** Al presionar una tecla física, el botón correspondiente en la interfaz web debe activar su estado `:active` brevemente para confirmar la pulsación.

### RF-03: Historial Efímero de Sesión (Diseño Moderno)
* Implementado como un **panel lateral desplegable (Drawer)** con estilo minimalista (inspirado en *Raycast / Linear*).
* Almacenado exclusivamente en `sessionStorage` del navegador: **se borra automáticamente al cerrar la pestaña o ventana**, sin persistencia en disco ni base de datos.
* **Límite de memoria (Cola FIFO):** Almacena un máximo de **15 cálculos**. Al ingresar el cálculo #16, el más antiguo se elimina automáticamente.
* Permite hacer clic sobre cualquier registro para cargar su resultado en el visor actual, o presionar un botón "Limpiar historial".

### RF-04: Integración Financiera y Caché (Backend)
* Endpoint `GET /api/rates` que consulta `https://mindicador.cl/api` para obtener los valores diarios de `dolar` y `uf`.
* **Optimización con Caché en Memoria:** Flask almacenará las tasas obtenidas con una marca de tiempo (*timestamp*) durante **1 hora (3600 segundos)** para evitar latencia y sobrecargar la API externa en cada cálculo.
* **Tolerancia a fallos:** Si la API externa no responde o tarda más de 3 segundos (*timeout*), el backend devolverá el último valor cacheado indicando en la interfaz la fecha de actualización.

## 5. Diseño UI/UX (CSS Puro)

* **Estética:** Minimalismo técnico (*Fintech Dark Mode* por defecto, con botón opcional para *Light Mode*).
* **Tipografía:** Fuente sans-serif limpia (`Inter` o `system-ui`) para etiquetas y fuente monoespaciada (`JetBrains Mono`) con `font-variant-numeric: tabular-nums` para evitar que los números "salten" al cambiar.
* **Layout:** Uso de **CSS Grid** para la matriz de botones y **CSS Custom Properties** (`--bg-primary`, `--accent-color`, `--key-shadow`) para mantener un código limpio, escalable y fácil de mantener.

## 6. Contratos de API (Backend Flask)

### `POST /api/calculate`
Evalúa expresiones matemáticas de forma segura.

* **Request JSON:**
  ```json
  {
    "expression": "1500000 / 985.5",
    "mode": "standard",
    "base": "DEC",
    "angle_unit": "DEG"
  }
  ```
* **Response JSON (200 OK):**
  ```json
  {
    "status": "success",
    "result": "1522.07",
    "representations": {
      "DEC": "1522",
      "HEX": "5F2",
      "BIN": "0101 1111 0010",
      "OCT": "2762"
    }
  }
  ```

### `GET /api/rates`
Entrega indicadores económicos actualizados de Chile.

* **Response JSON (200 OK):**
  ```json
  {
    "status": "success",
    "source": "mindicador.cl (cached)",
    "updated_at": "2026-12-09 12:00:00",
    "rates": {
      "CLP": 1.0,
      "USD": 985.40,
      "UF": 38450.15
    }
  }
  ```

## 7. Plan de Ejecución Sugerido (Roadmap)

1. **Fase 1 — Core en Python (Días 1-2):** Desarrollar `math_engine.py` usando `ast` y validar todas las operaciones (estándar, científicas y bases numéricas) mediante pruebas unitarias en `pytest`.
2. **Fase 2 — Backend Flask & API Chile (Día 3):** Implementar `currency_service.py` con caché en memoria, levantar los endpoints `/api/calculate` y `/api/rates` y probarlos (ej. con Postman, Thunder Client o `curl`).
3. **Fase 3 — Maquetación CSS Puro (Días 4-5):** Construir la estructura en `index.html` y estilizar con CSS Grid, variables nativas, estados hover/active y el drawer de historial.
4. **Fase 4 — Interactividad JS & Teclado (Días 6-7):** Conectar el frontend con `fetch`, implementar `keyboard.js` para soporte total de teclado físico y `history.js` con `sessionStorage`.
5. **Fase 5 — Pulido y Documentación (Día 8):** Revisar casos borde (división por cero, números muy grandes, desconexión de API), grabar un GIF corto mostrando los 3 modos en acción y actualizar el `README.md` final en GitHub.