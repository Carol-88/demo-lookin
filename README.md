# LookIN · Peluquería

Landing page de una sola página para **LookIN**, peluquería ficticia. Proyecto demostrativo de portfolio orientado a negocios locales (peluquerías, barberías, estética).

Diseño moderno, responsive y optimizado para conversión: reserva por teléfono y WhatsApp.

---

## Características

- **One-page** con navegación por anclas (servicios, nosotros, galería, contacto, reserva)
- **Hero** con imagen del salón, CTAs y datos de confianza
- **Servicios** con precios orientativos
- **Galería** de trabajos
- **Testimonios** de clientas
- **Contacto** con dirección, horario, mapa y enlaces de reserva
- **Botón flotante «Reservar»** en móvil (se oculta al llegar al footer)
- **Accesibilidad**: contraste WCAG AA en textos, skip link, foco visible, `prefers-reduced-motion`
- Sin dependencias de build: HTML, CSS y JavaScript vanilla

---

## Estructura del proyecto

```
peluqueria-LookIN/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos y variables de diseño
├── js/
│   └── main.js         # Menú móvil, animaciones, FAB y fallbacks
├── images/             # Imágenes locales (hero, nosotros, galería)
└── README.md
```

---

## Requisitos

- Navegador moderno (Chrome, Firefox, Safari, Edge)
- Para desarrollo local: cualquier servidor estático o abrir `index.html` directamente

---

## Cómo verlo en local

### Opción 1 — Abrir el archivo

Haz doble clic en `index.html` o arrástralo al navegador.

> Algunas funciones (p. ej. fuentes) funcionan mejor con un servidor local.

### Opción 2 — Servidor con Node

```bash
npx serve .
```

Abre la URL que indique la terminal (por ejemplo `http://localhost:3000`).

### Opción 3 — Extensión Live Server (VS Code / Cursor)

Clic derecho en `index.html` → **Open with Live Server**.

---

## Personalizar para un cliente real

Edita `index.html` con los datos del negocio:

| Elemento | Dónde cambiarlo |
|----------|-----------------|
| Nombre y textos | Secciones `hero`, `nosotros`, `servicios` |
| Teléfono / WhatsApp | Enlaces `tel:` y `wa.me` (contacto, reservar, FAB) |
| Dirección y horario | Sección `#contacto` |
| Precios | Tarjetas en `#servicios` |
| Redes sociales | Enlaces del `<footer>` |
| Mapa | `iframe` y enlace de Google Maps en contacto |

Sustituye las imágenes en `images/` manteniendo los nombres o actualiza las rutas en el HTML:

- `hero.jpg` — Imagen principal (salón / fachada)
- `nosotros.jpg` — Interior o equipo
- `galeria-1.jpg` … `galeria-4.jpg` — Trabajos o resultados

**Recomendación:** fotos propias del local, formato JPG/WebP, ancho máximo ~1200 px para buen equilibrio calidad/peso.

---

## Despliegue

El sitio es estático. Puedes publicarlo gratis en:

### Netlify

1. Arrastra la carpeta del proyecto a [app.netlify.com/drop](https://app.netlify.com/drop), o
2. Conecta el repositorio Git y usa **Publish directory**: `.` (raíz)

### Vercel

```bash
npx vercel
```

Directorio de salida: raíz del proyecto.

### GitHub Pages

1. Sube el repo a GitHub
2. **Settings → Pages → Source**: rama `main`, carpeta `/ (root)`
3. La URL será `https://<usuario>.github.io/<repo>/`

### Dominio propio

Configura el DNS en Netlify/Vercel/GitHub Pages según la plataforma elegida.

---

## Referencia de precio (portfolio)

Proyecto pensado para ofrecer a negocios locales en el rango **400–600 €**, incluyendo:

- Diseño y maquetación one-page
- Adaptación de contenidos e imágenes del cliente
- Publicación en hosting gratuito
- Dominio opcional (~10–15 €/año, aparte)

---

## Tecnologías

- HTML5 semántico
- CSS3 (variables, Grid, Flexbox, media queries)
- JavaScript (ES6+, sin frameworks)
- Tipografías: [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) + [Outfit](https://fonts.google.com/specimen/Outfit) (Google Fonts)

---

## Notas

- Los datos de contacto (teléfono, dirección, mapa) son **ficticios** para la demo.
- Las imágenes iniciales provienen de [Unsplash](https://unsplash.com) y están guardadas en `images/` para evitar enlaces rotos.
- Proyecto demostrativo — © LookIN Peluquería (ficticio).

---

## Licencia

Uso libre para portfolio y proyectos de clientes. Las fotos de terceros pueden requerir licencia propia si se reutilizan fuera de la demo; sustitúyelas por material del cliente en producción.
