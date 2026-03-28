# Práctica final módulo HTML y CSS3

Réplica de la interfaz de Netflix construida únicamente con HTML y CSS3, como práctica final del módulo de HTML y CSS.

## Páginas

- **Landing** (`index.html`) — Página de inicio.
- **Browse** (`browse.html`) — Catálogo de contenido.

## Uso

Abre `index.html` en un navegador web. Desde ahí puedes navegar a la página de catálogo (`browse.html`) mediante el botón "Iniciar sesión".

No se requieren dependencias ni proceso de build; todo el proyecto es HTML y CSS estático.

## Compatibilidad de navegador

La maquetación está optimizada para visualizarse en navegadores compatibles con las siguientes características CSS experimentales:

- **`::scroll-button()`** — Pseudo-elemento que genera botones de navegación nativos en los carruseles de contenido, sin necesidad de JavaScript. Permite desplazar horizontalmente las filas de títulos con flechas izquierda/derecha.
- **`animation-timeline: scroll()`** — Permite vincular animaciones CSS al progreso de scroll de la página. Se usa en el header de la página de catálogo para animar su fondo de transparente a opaco conforme el usuario hace scroll.

Ambas funciones están envueltas en bloques `@supports`, por lo que la página se visualiza correctamente en navegadores que no las soporten, pero sin los carruseles con flechas ni la animación del header.

### Navegadores recomendados

- **Chrome / Edge** ≥ 135 (soporte nativo para `::scroll-button` y `animation-timeline`)
- Firefox y Safari mostrarán la versión de fallback funcional

## Estructura de estilos

Los estilos están organizados mediante CSS `@layer` en el siguiente orden de cascada:

| Capa         | Archivo                                 | Descripción                                            |
| ------------ | --------------------------------------- | ------------------------------------------------------ |
| `reset`      | `reset.css`                             | Reset de estilos por defecto                           |
| `fonts`      | `fonts.css`                             | Declaraciones `@font-face`                             |
| `variables`  | `variables.css`                         | Custom properties globales                             |
| `base`       | `base.css`                              | Estilos base de elementos                              |
| `layout`     | `layout.css`                            | Layout general (header, grid, contenedores)            |
| `components` | `components.css`                        | Componentes reutilizables (botones, carruseles, cards) |
| `pages`      | `pages/landing.css`, `pages/browse.css` | Estilos específicos por página                         |
| `utils`      | `utils.css`                             | Utilidades (sr-only, etc.)                             |

Se usa CSS Nesting nativo en lugar de preprocesadores.
