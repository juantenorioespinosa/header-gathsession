# GathSession — Hero Section & Grid Mosaico

Proyecto enfocado en la maquetación de una sección *Hero* asimétrica y avanzada con cabecera (*Header*) funcional para una plataforma de gestión de eventos y comunidades.

## Características Principales & Requisitos del Módulo

El proyecto ha sido construido bajo estrictos estándares de calidad, cumpliendo con los siguientes pilares de desarrollo exigidos:

*   **Uso avanzado de SASS:** Arquitectura modular escalable estructurada en carpetas parciales (`layout/_gallery.scss`, `layout/_features.scss`, `abstracts/_variables.scss`), importadas de manera limpia mediante la directiva `@use`.
*   **Fidelidad al Diseño:** Replicación al archivo de Figma de referencia.
*   **Grid Layout Asimétrico:** Implementación nativa de CSS Grid en dos dimensiones combinada con `transform: translateY()` y desfasados manuales para recrear el mosaico flotante de las imágenes.
*   **Semántica Estructural HTML5:** Maquetación limpia empleando etiquetas nativas (`<header>`, `<nav>`, `<main>`, `<section>`, `<button>`) para garantizar una correcta accesibilidad y SEO técnico.
*   **Optimización de Assets:** Uso inteligente de formatos (`.png` transparentes nativos de Figma para conservar fondos dinámicos y `.svg` vectoriales para trazados geométricos de fondo e iconografía) garantizando una carga ultraeficiente.
*   **Microinteracciones & UX:** Transiciones fluidas en componentes interactivos, destacando la animación de rotación dinámica (`rotate`) en las flechas de acción durante el estado de *hover*.

## 🛠️ Tecnologías utilizadas

*   HTML5 Semántico
*   CSS3 Avanzado
*   SASS (Preprocesador)
*   Vite (Entorno de desarrollo rápido)