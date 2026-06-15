# Vinoteca El Sarmiento

Trabajo de enfoque de la asignatura **Diseño de Aplicaciones Web** — Grado Superior DAW (Medac Madrid).

Sitio web estático de 3 páginas para una vinoteca ficticia, construido únicamente con HTML5 y CSS3.

---

## Páginas

| Página | Descripción                                                                                              |
|--------|----------------------------------------------------------------------------------------------------------|
| `index.html` | Landing principal con hero, sección "Sobre nosotros" con vídeo de fondo y grid de características  |
| `vinos.html` | Catálogo de productos organizado en dos categorías: vinos tintos y vinos blancos                   |
| `contacto.html` | Formulario de contacto con campos validados y sección de información adicional                  |

---

## Características técnicas

- **Diseño responsive** con media queries para 3 breakpoints: escritorio, tablet (≤768px) y móvil (≤480px)
- **Variables CSS** (`--primary-color`, `--secondary-color`, `--accent`…) para mantener consistencia en la paleta de color a lo largo de las 3 hojas de estilo
- **Marcado semántico y accesible**: uso de `role`, `aria-label`, `aria-current` y `aria-required` en navegación y formularios
- **Header sticky** con navegación que resalta la página activa mediante `aria-current="page"`
- **Hero con imagen de fondo** y overlay de color mediante `::before` en pseudo-elemento
- **Vídeo de fondo** en sección "Sobre nosotros" con `autoplay`, `muted` y `loop`
- **Grid de productos** con `repeat(auto-fit, minmax(...))` para adaptarse automáticamente al espacio disponible
- **Tipografías de Google Fonts**: Cormorant Garamond (serif, para títulos) y Raleway (sans-serif, para cuerpo de texto)
- **Transiciones CSS** en hover de tarjetas, botones y enlaces de navegación

---

## Estructura del proyecto

```
vinoteca-el-sarmiento/
├── index.html          # Página de inicio
├── index.css           # Estilos de la página de inicio
├── vinos.html          # Catálogo de vinos
├── vinos.css           # Estilos del catálogo
├── contacto.html       # Página de contacto
├── contacto.css        # Estilos del formulario de contacto
├── img/                # Imágenes de vinos y viñedos
│   ├── vinedo.jpg
│   ├── vino-tinto1.jpg ... vino-tinto5.jpg
│   └── blanco1.jpg ... blanco4.jpg
└── video/
    └── vinedo.mp4      # Vídeo de fondo sección "Sobre nosotros"
```

---

## Paleta de colores

| Variable | Valor | Uso |
|----------|-------|-----|
| `--primary-color` | `#722f37` | Header, footer, títulos y botones |
| `--secondary-color` | `#d4af37` | Logo, precios y acentos dorados |
| `--accent` | `#8b3a41` | Hover de botones |
| `--light-bg` | `#f5f1e8` | Fondo general de página |
| `--dark-bg` | `#4a1a22` | Degradado del hero |

---

## Tecnologías

- HTML5
- CSS3 (Flexbox, Grid, Custom Properties, Media Queries)
- Google Fonts

---

## Cómo ejecutarlo

Al ser un proyecto estático no requiere instalación ni dependencias.

```bash
# Clona el repositorio
git clone https://github.com/PabloRg24/vinoteca-el-sarmiento.git

# Abre directamente en el navegador
open index.html
```

O simplemente abre `index.html` desde tu explorador de archivos.

---

## Contexto académico

Trabajo de enfoque de la asignatura **Diseño de Aplicaciones Web** del Grado Superior en Desarrollo de Aplicaciones Web (DAW) — Medac Madrid, curso 2025-2026.

El objetivo del proyecto era aplicar los contenidos de la asignatura en un caso práctico real: planificación visual, maquetación semántica, estilos con CSS moderno y adaptación a distintos dispositivos.

---

*Pablo Rodríguez Gil — DAW 2º curso — Medac*
