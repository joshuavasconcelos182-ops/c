# TaskFlow — Gestor de Tareas Full-Stack

> Aplicación web completa de gestión de tareas construida con HTML5, CSS3, JavaScript y Node.js + Express. Práctica Integradora de Fin de Curso — ISC 2º Semestre.

---

## Tabla de contenidos

- [Descripción general](#descripción-general)
- [Arquitectura del proyecto](#arquitectura-del-proyecto)
- [Estructura de archivos](#estructura-de-archivos)
- [Cómo funciona](#cómo-funciona)
  - [Backend — Node.js + Express](#backend--nodejs--express)
  - [Frontend — HTML5 semántico](#frontend--html5-semántico)
  - [Estilos — CSS3](#estilos--css3)
  - [Lógica del cliente — JavaScript](#lógica-del-cliente--javascript)
- [Instalación y uso](#instalación-y-uso)
- [API REST](#api-rest)
- [Tecnologías utilizadas](#tecnologías-utilizadas)

---

## Descripción general

**TaskFlow** es un gestor de tareas full-stack que integra:

- Un **servidor Express** que expone una API REST con operaciones CRUD completas sobre un arreglo en memoria.
- Un **frontend semántico** en HTML5 que consume la API mediante `fetch` con `async/await`, sin ninguna librería externa de JavaScript.
- Un sistema de **tarjetas visuales** con prioridad por color, filtros por categoría, contadores en tiempo real y diseño totalmente responsive.

---

## Arquitectura del proyecto

```
┌──────────────────────────────────────────────────────┐
│                     Navegador                        │
│                                                      │
│   index.html ──► css/styles.css                      │
│       │                                              │
│       └──► js/app.js                                 │
│               │  fetch() async/await                 │
│               │  Render con template literals        │
│               │  Delegación de eventos               │
└───────────────┼──────────────────────────────────────┘
                │  HTTP (GET / POST / PUT / PATCH / DELETE)
                ▼
┌──────────────────────────────────────────────────────┐
│               server.js  (puerto 3000)               │
│                                                      │
│   Express + CORS + express.static("public")          │
│                                                      │
│   GET    /api/tareas            → lista (+ filtro)   │
│   GET    /api/tareas/:id        → una tarea          │
│   POST   /api/tareas            → crear              │
│   PUT    /api/tareas/:id        → actualizar         │
│   PATCH  /api/tareas/:id/toggle → completar/reabrir  │
│   DELETE /api/tareas/:id        → eliminar           │
│                                                      │
│   Base de datos: arreglo en memoria (let tareas[])   │
└──────────────────────────────────────────────────────┘
```

El servidor también sirve los archivos estáticos de `public/` con `express.static`, por lo que el frontend y el backend conviven en el mismo origen (`localhost:3000`) sin problemas de CORS en desarrollo local.

---

## Estructura de archivos

```
taskflow/
├── server.js              # Servidor Express con API REST completa
├── package.json           # Dependencias y scripts npm
└── public/
    ├── index.html         # Estructura HTML5 semántica
    ├── css/
    │   └── styles.css     # Variables CSS, Flexbox, Grid, animaciones, media queries
    └── js/
        └── app.js         # Fetch API, renderizado DOM, eventos, filtros
```

---

## Cómo funciona

### Backend — Node.js + Express

El servidor (`server.js`) arranca con tres middlewares globales:

```js
app.use(cors());                    // Permite peticiones cross-origin
app.use(express.json());            // Parsea el body como JSON
app.use(express.static("public"));  // Sirve el frontend como archivos estáticos
```

La "base de datos" es un arreglo JavaScript en memoria (`let tareas = [...]`) con dos tareas de ejemplo precargadas. Un contador `nextId` garantiza que cada tarea nueva recibe un ID único incremental.

Cada ruta valida los datos antes de operar. Por ejemplo, `POST /api/tareas` verifica que el título no esté vacío y devuelve `400` si falla; `GET /api/tareas/:id` devuelve `404` si el ID no existe. Todas las respuestas siguen el mismo esquema:

```json
{ "exito": true, "datos": { ... } }
```

o en caso de error:

```json
{ "exito": false, "mensaje": "Descripción del error" }
```

El endpoint `PATCH /api/tareas/:id/toggle` invierte el campo `completada` con una sola línea:

```js
tarea.completada = !tarea.completada;
```

Y el endpoint `PUT /api/tareas/:id` usa spread operator para actualizar solo los campos enviados, protegiendo el ID original:

```js
tareas[indice] = { ...tareas[indice], ...req.body, id };
```

---

### Frontend — HTML5 semántico

El archivo `public/index.html` utiliza etiquetas semánticas en lugar de `<div>` genéricos:

| Etiqueta | Propósito |
|---|---|
| `<header>` / `<nav>` | Barra superior con logo y contadores |
| `<main>` | Contenedor principal del contenido |
| `<section>` | Agrupa el formulario, los filtros y la lista |
| `<article>` | Cada tarjeta de tarea individual (generada con JS) |
| `<footer>` | Pie de página con créditos |

El formulario usa atributos de validación HTML5 nativos (`required`, `minlength`, `maxlength`) y el atributo `novalidate` para desactivar el estilo nativo del navegador y manejar los errores con JS de forma personalizada.

Los botones de filtro usan `data-filtro="categoria"` para que JavaScript pueda leer la categoría deseada sin necesidad de IDs adicionales:

```html
<button class="btn-filtro" data-filtro="estudio">Estudio</button>
```

---

### Estilos — CSS3

`public/css/styles.css` está organizado en secciones y hace uso de varias características modernas de CSS3.

**Variables CSS (Custom Properties):** Todos los colores, sombras y transiciones están definidos en `:root` para facilitar el mantenimiento y la futura implementación de un modo oscuro.

```css
:root {
  --color-primario: #2563eb;
  --prioridad-alta: #ef4444;
  --transicion: 0.3s ease;
}
```

**Flexbox:** Se usa en el `<nav>` (logo + stats), en los filtros y en los metadatos de cada tarjeta.

**CSS Grid:** El formulario usa `grid-template-columns: 1fr 1fr` para el layout de dos columnas. La galería de tarjetas usa `repeat(auto-fill, minmax(320px, 1fr))` para ser responsive sin media queries adicionales.

**Animación de entrada:** Cada tarjeta nueva aparece con un `@keyframes fadeIn` que la desliza hacia arriba desde `opacity: 0`.

```css
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to   { opacity: 1; transform: translateY(0); }
}
```

**Radio buttons custom:** Los inputs de tipo radio están ocultos (`display: none`) y se reemplazan visualmente con `<span class="radio-custom">` que cambia de color según la prioridad al estar `:checked`, usando el selector de hermano adyacente (`+`).

**Pseudo-clase `:invalid`:** El campo de título muestra borde rojo automáticamente cuando el valor no cumple `minlength`, usando `:invalid:not(:placeholder-shown)` para no mostrar el error antes de que el usuario haya tocado el campo.

**Media queries:** En pantallas menores a `768px` el grid del formulario colapsa a una columna, el `<nav>` se apila verticalmente y las tarjetas pasan a una sola columna.

---

### Lógica del cliente — JavaScript

`public/js/app.js` está organizado en cuatro capas:

**1. Referencias al DOM:** Todas las referencias se capturan una sola vez al inicio con `querySelector`, evitando búsquedas repetidas en cada render.

**2. Funciones de API (Fetch + async/await):** Cada operación CRUD tiene su propia función asíncrona que encapsula el `fetch` y maneja errores con `try/catch`. Devuelven los datos procesados o `null`/`false` en caso de fallo.

```js
async function crearTarea(tarea) {
  const respuesta = await fetch(API_URL, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(tarea)
  });
  const datos = await respuesta.json();
  return datos.datos;
}
```

**3. Renderizado con template literals:** La función `crearCardHTML(tarea)` genera el HTML de cada tarjeta como un string interpolado, usando expresiones condicionales inline. `renderizarTareas()` llama a la API, mapea el arreglo con `crearCardHTML` y asigna el resultado a `innerHTML` de una sola vez, minimizando reflows del DOM.

**4. Eventos:**

- El formulario escucha `submit` y ejecuta validación JS antes de llamar a `crearTarea()`.
- Los filtros usan **delegación de eventos**: un solo listener en el contenedor padre detecta clics en cualquier `btn-filtro` hijo mediante `e.target.classList.contains(...)`, evitando N listeners individuales.
- Las acciones de cada tarjeta (toggle y eliminar) usan `onclick` inline con el ID como argumento, ya que las tarjetas se generan dinámicamente y no existen en el DOM al cargar la página.

---

## Instalación y uso

### Requisitos

- [Node.js](https://nodejs.org/) v18 o superior
- npm

### Pasos

```bash
# 1. Clonar o descomprimir el proyecto
cd taskflow

# 2. Instalar dependencias
npm install

# 3. Iniciar en modo desarrollo (con auto-reload)
npm run dev

# O en modo producción
npm start
```

Abre tu navegador en **http://localhost:3000**

> Para detener el servidor presiona `Ctrl + C` en la terminal.

---

## API REST

Base URL: `http://localhost:3000/api`

| Método | Endpoint | Descripción | Body requerido |
|---|---|---|---|
| `GET` | `/tareas` | Obtener todas las tareas | — |
| `GET` | `/tareas?categoria=estudio` | Filtrar por categoría | — |
| `GET` | `/tareas/:id` | Obtener una tarea por ID | — |
| `POST` | `/tareas` | Crear nueva tarea | `{ titulo, descripcion?, categoria?, prioridad? }` |
| `PUT` | `/tareas/:id` | Actualizar tarea completa | `{ titulo, descripcion, categoria, prioridad }` |
| `PATCH` | `/tareas/:id/toggle` | Alternar estado completada | — |
| `DELETE` | `/tareas/:id` | Eliminar tarea | — |

### Ejemplo de respuesta exitosa

```json
{
  "exito": true,
  "total": 2,
  "datos": [
    {
      "id": 1,
      "titulo": "Aprender HTML5 semántico",
      "descripcion": "Estudiar las etiquetas semánticas",
      "categoria": "estudio",
      "prioridad": "alta",
      "completada": false,
      "fechaCreacion": "2026-05-06T10:00:00.000Z"
    }
  ]
}
```

### Ejemplo de error

```json
{
  "exito": false,
  "mensaje": "El título es obligatorio"
}
```

---

## Tecnologías utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| **Node.js** | v18+ | Entorno de ejecución del servidor |
| **Express** | ^4.18 | Framework HTTP y enrutamiento |
| **cors** | ^2.8.5 | Middleware para cabeceras CORS |
| **nodemon** | ^3.0 | Auto-reload en desarrollo |
| **HTML5** | — | Estructura semántica y formularios con validación nativa |
| **CSS3** | — | Variables, Flexbox, Grid, animaciones, media queries |
| **JavaScript ES2020** | — | Fetch API, async/await, template literals, delegación de eventos |
