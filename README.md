# galvis-post1-u4

# Galería Interactiva — Unidad 4: JavaScript Básico

**Programación Web · Ingeniería de Sistemas · 2026**  
Universidad Francisco de Paula Santander

---

## Descripción del Proyecto

Aplicación web de una sola página (SPA) que implementa una **galería dinámica de tarjetas** usando JavaScript puro (ES6), sin librerías externas. Permite crear, filtrar y eliminar tarjetas organizadas por categoría, aplicando los conceptos de manipulación del DOM, modelo de eventos y características modernas de JavaScript.

---

## Conceptos Aplicados

- **Manipulación del DOM**: `createElement`, `appendChild`, `remove`, `classList`, `innerHTML`
- **Modelo de eventos**: `addEventListener`, `event.target`, delegación de eventos
- **ES6**: arrow functions, template literals, desestructuración de objetos, `const`/`let`
- **Estado de la aplicación**: array central `tarjetas[]` sincronizado con el DOM

---

## Instrucciones de Ejecución

### Requisitos previos
- Visual Studio Code con extensión **Live Server** instalada
- Google Chrome versión 90 o superior

### Pasos
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/tu-usuario/apellido-post1-u4.git
   ```
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Hacer clic derecho sobre `index.html` y seleccionar **"Open with Live Server"**.
4. La aplicación se abre automáticamente en el navegador en `http://127.0.0.1:5500`.

> No requiere instalación de dependencias ni servidor backend.

---

## Estructura del Proyecto

```
apellido-post1-u4/
├── index.html       → Estructura HTML de la galería
├── styles.css       → Estilos visuales y diseño responsive
├── app.js           → Lógica completa en JavaScript
└── README.md        → Este archivo
```

---

## Funcionalidades

| Funcionalidad | Descripción |
|---|---|
| Agregar tarjeta | Lee el formulario, valida campos y renderiza una nueva tarjeta en el DOM |
| Eliminar tarjeta | Usa delegación de eventos para eliminar del DOM y del estado |
| Filtrar por categoría | Muestra u oculta tarjetas según la categoría seleccionada |
| Contador | Muestra cuántas tarjetas son visibles en tiempo real |
| Galería vacía | Muestra un mensaje cuando no hay tarjetas |

---

## Tecnologías Utilizadas

- **HTML5** — estructura semántica (`<article>`, `<section>`, `<main>`, `<header>`)
- **CSS3** — Grid layout, variables CSS, animaciones con `@keyframes`, diseño responsive
- **JavaScript ES6** — arrow functions, template literals, desestructuración, `Array.filter`

---

## Historial de Commits

```
feat: estructura inicial del proyecto (HTML + CSS base)
feat: implementar agregar tarjetas con validación (Paso 2-4)
feat: eliminar tarjetas con delegación de eventos (Paso 5)
feat: filtrar tarjetas por categoría y  contador de tarjetas y mensaje de galería vacía
feat: Readme con toda la informacion
```
