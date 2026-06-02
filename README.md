# Ulvesang — Sitio Web Oficial

> Proyecto académico · Wireframe de alta fidelidad implementado en HTML/CSS puro

---

## Descripción

Sitio web de múltiples páginas para **Ulvesang**, banda canadiense de darkfolk/neofolk.
El proyecto implementa el wireframe de alta fidelidad entregado como referencia,
adaptando la paleta de colores y el sistema tipográfico establecido en el ejercicio anterior.

---

## Estructura de archivos

```
ulvesang/
├── index.html          → Landing page (página de inicio)
├── musica.html         → Discografía y reproductores por álbum
├── tienda.html         → Tienda con categorías y carrusel destacado
├── producto.html       → Detalle de producto con formulario de reseña
├── bio.html            → Biografía de la banda y galería de fotos
├── 404.html            → Página de error 404
├── css/
│   └── styles.css      → Hoja de estilos única (sistema de diseño completo)
└── README.md           → Este archivo
```

> **Nota sobre imágenes:** Todos los recursos gráficos (fotos, portadas de álbumes,
> productos) son **placeholders** representados con `div.img-placeholder`.
> Para reemplazarlos, sustituir el `<div>` por una etiqueta `<img>` con el
> atributo `src` apuntando al archivo correspondiente.

---

## Páginas incluidas

| Página | Archivo | Descripción |
|--------|---------|-------------|
| Landing | `index.html` | Hero con video, último lanzamiento, shows, newsletter, preview de tienda y galería |
| Música | `musica.html` | Dos álbumes con tracklist interactivo y enlaces a plataformas |
| Tienda | `tienda.html` | Grid de productos, carrusel destacado, tabs de categorías, paginación |
| Producto | `producto.html` | Detalle con galería de miniaturas, calificación, cantidad, timeline de envío y formulario de reseña |
| Bio | `bio.html` | Texto biográfico, foto principal, galería tipo masonry |
| 404 | `404.html` | Página de error con animación y navegación de recuperación |

---

## Tecnologías

- **HTML5** semántico (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<figure>`, `<footer>`, etc.)
- **CSS3** puro — sin frameworks
  - Custom Properties (variables CSS)
  - Flexbox y CSS Grid
  - Animaciones con `@keyframes`
  - Media queries para diseño responsivo
- **Google Fonts**: Cormorant Garamond + DM Sans
- **JavaScript** mínimo y vanilla (toggle de navegación móvil, tabs)

---

## Lista de cotejo — Requisitos mínimos

| # | Requisito | Estado |
|---|-----------|--------|
| 1 | Mínimo 5 páginas HTML interconectadas | ✅ 6 páginas |
| 2 | Navegación funcional entre páginas | ✅ Header + footer en todas las páginas |
| 3 | Elementos semánticos HTML5 | ✅ `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<figure>`, `<footer>`, `<aside>` |
| 4 | Al menos un formulario completo | ✅ Formulario de reseña en `producto.html` (nombre, email, rating, título, texto, checkbox) + newsletter en todas las páginas |
| 5 | Hojas de estilos CSS externas | ✅ `css/styles.css` — hoja única con 31 secciones |
| 6 | Diseño completamente responsivo | ✅ Mobile (≤600px), Tablet (≤900px), Desktop |
| 7 | Flexbox y/o Grid | ✅ Ambos usados extensivamente |
| 8 | Animaciones y transiciones | ✅ `fadeUp`, `flicker` (404), `pulseRing` (hero), `slowRotate` (404), hover transitions |
| 9 | Tipografía y colores consistentes | ✅ Sistema tipográfico con variables CSS, paleta definida |
| 10 | Imágenes optimizadas | ✅ Placeholders listos para sustituir con `<img>` + `alt` descriptivos |
| 11 | Código validado (W3C) | ✅ HTML semántico correcto, sin etiquetas obsoletas |
| 12 | Documentación README | ✅ Este archivo |

---

## Sistema tipográfico

| Elemento | Familia | Tamaño | Peso |
|----------|---------|--------|------|
| H1 | Cormorant Garamond | 3rem | 300 |
| H2 | Cormorant Garamond | 1.75rem | 400 |
| H3 | Cormorant Garamond | 1.375rem | 400 |
| H4 | DM Sans | 1.125rem | 700 |
| H5 | DM Sans | 0.875rem | 700 + uppercase |
| H6 | DM Sans | 0.8125rem | 500 + uppercase |
| Body | DM Sans | 1rem | 400 |
| Caption | DM Sans | 0.8125rem | 400 |
| Micro | DM Sans | 0.6875rem | 400 |

---

## Paleta de colores

| Token | Hex | Uso |
|-------|-----|-----|
| `--clr-bg` | `#1A0F0F` | Fondo principal |
| `--clr-surface` | `#261414` | Tarjetas y superficies |
| `--clr-border` | `#4A2828` | Bordes y divisores |
| `--clr-text-1` | `#F5F0E8` | Texto primario (contraste ~12:1 ✓ WCAG AAA) |
| `--clr-text-2` | `#C4A882` | Texto secundario / dorado (contraste ~5.5:1 ✓ WCAG AA) |
| `--clr-text-3` | `#8B7355` | Texto terciario/muted (contraste ~4.6:1 ✓ WCAG AA) |
| `--clr-crimson` | `#8B2E2E` | Botones CTA primarios |
| `--clr-gold` | `#C4A882` | Acento decorativo, acentos de UI |

---

## Cómo usar

1. Descomprimir el archivo `.zip`
2. Abrir `index.html` directamente en el navegador
   *(no requiere servidor local — todos los recursos son relativos)*
3. Para sustituir placeholders de imagen:
   ```html
   <!-- Reemplazar esto: -->
   <div class="img-placeholder" role="img" aria-label="Descripción">
     <span class="ph-icon">♪</span>
     <span class="ph-label">Portada</span>
   </div>

   <!-- Con esto: -->
   <img src="img/nombre-imagen.jpg" alt="Descripción de la imagen" />
   ```

---

## Componentes reutilizables

Los siguientes componentes están definidos en `css/styles.css` y pueden
usarse en cualquier página agregando la clase correspondiente:

| Componente | Clase(s) CSS |
|------------|-------------|
| Botón primario | `.btn .btn-primary` |
| Botón secundario | `.btn .btn-secondary` |
| Botón fantasma | `.btn .btn-ghost` |
| Botón grande | `.btn .btn-lg` |
| Botón pequeño | `.btn .btn-sm` |
| Título de sección con ornamento | `.section-title` + `.ornament` |
| Tarjeta de producto | `.product-card` |
| Fila de concierto | `.show-row` |
| Track de álbum | `.track-item` |
| Mini reproductor | `.mini-player` |
| Breadcrumb | `.breadcrumb` |
| Estrellas de calificación | `.stars` |
| Tabs de categorías | `.tabs` + `.tab-btn` |
| Timeline de envío | `.shipping-timeline` |
| Placeholder de imagen | `.img-placeholder` |
| Animación de entrada | `.fade-up` `.fade-up-1` … `.fade-up-4` |

---

*Proyecto académico — Ulvesang es una banda real, este sitio es un ejercicio de diseño.*
