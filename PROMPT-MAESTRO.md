# Prompt maestro · Haiku al Fuego
## Instrucción inicial para Claude Code

Antes de empezar, leer obligatoriamente en este orden:
1. `CLAUDE.md`
2. `skills/brand.md`
3. `../../../skills/seo.md`
4. `../../../skills/design-system.md`

---

## El prompt

Quiero que construyas el sitio web completo de **Haiku al Fuego**, pizzería artesanal
de CABA y Zona Norte que vende pizzas congeladas precocidas y hace catering con horno propio.
Es su primer sitio. Diseño oscuro, energético, con identidad de fuego y artesanía.

---

## Estructura a crear

```
index.html
tailwind.config.js
README.md
assets/
  images/   ← vacía, las fotos se agregan después
```

---

## Construcción sección por sección

Avisarme cuando cada sección esté lista antes de continuar con la siguiente.

---

### HEAD — SEO completo

```html
<html lang="es-AR">
<title>Haiku al Fuego · Pizzas artesanales congeladas y catering en CABA y Zona Norte</title>
```
- Meta description (140-155 chars) que mencione pizzas artesanales, congeladas, CABA y Zona Norte
- Open Graph completo con og:locale es_AR
- Schema.org tipo `Restaurant` con:
  - name: "Haiku al Fuego"
  - telephone: "+541161560090"
  - address: CABA / Zona Norte / Bella Vista, Argentina
  - servesCuisine: "Pizza artesanal"
- Importar Playfair Display e Inter desde Google Fonts
- Tailwind CSS vía CDN con colores custom como plugin:
```js
primary: '#F5A623', secondary: '#E63311', neutral: '#1A1A1A',
surface: '#2A2A2A', cream: '#F5F0E8', muted: '#9B8B7A'
```

---

### 1. NAVBAR sticky

- Fondo: `bg-neutral/90 backdrop-blur-sm` — se vuelve más opaco al hacer scroll (JS)
- Logo: "Ha🔥ku" o texto "Haiku al Fuego" en Playfair Display color `primary`
- Links desktop: Cómo funciona · Pizzas · Eventos · Contacto
- Botón CTA: "Pedir ahora 🛒" — fondo `primary` (#F5A623), texto negro, borde redondeado
  Link: `https://wa.me/5491161560090?text=Hola%20Bernardo!%20Quisiera%20pedir%20pizzas%20Haiku`
- Hamburguesa funcional en móvil

---

### 2. HERO — impacto total

- Fondo: `assets/images/hero.jpg` con overlay `bg-neutral/70`
  Si la imagen no existe: fondo degradado de `#1A1A1A` a `#2A1A0A`
- Altura: `min-h-screen`
- Contenido centrado:
  - Eyebrow (texto pequeño): "Pizzas artesanales · Precocidas a 450°C"
  - H1 en Playfair Display, grande: **"Del fuego a tu freezer."**
  - Subtítulo Inter light: "Hechas a mano, una por una. Listas en 10 minutos. Enviamos a CABA, Zona Norte y Bella Vista."
  - Dos botones:
    1. "Pedir por WhatsApp" — fondo `primary` amarillo, texto negro, bold
    2. "Ver el menú" — outline `cream`, texto `cream`
- Flecha animada abajo invitando a scrollear

---

### 3. CÓMO FUNCIONA — 3 pasos

- Fondo: `surface` (#2A2A2A)
- Título sección: "Así de fácil"
- Tres columnas desktop, una columna móvil:
  1. **Elegís** — tu gusto favorito entre 6 opciones
  2. **Freezás** — las guardás hasta cuando las necesitás
  3. **Disfrutás** — 10-15 minutos al horno y listas
- Cada paso: número grande en `primary`, título bold crema, descripción muted
- Debajo: badge destacado en `secondary` → "Precocidas a 450°C en horno de piedra"

---

### 4. NUESTRAS PIZZAS — catálogo real

- Fondo: `neutral` (#1A1A1A)
- Título: "Nuestras pizzas"
- Subtítulo: "6 gustos para elegir. Todas hechas a mano, una por una."
- Grilla: 3 cols desktop · 2 tablet · 1 móvil · gap-6
- Cada tarjeta:
  - Imagen: `assets/images/pizza-[nombre].jpg` (placeholder: fondo `surface` con texto del nombre)
  - Nombre en Playfair Display itálica, color `primary`
  - Lista de ingredientes en Inter, color `muted`
  - Hover: borde `primary`, leve escala
- Las 6 pizzas (datos reales):
  1. **Mozzarella** — Salsa de tomate · Mozzarella · Orégano
  2. **Jamón y Queso** — Salsa de tomate · Mozzarella · Jamón
  3. **Cebolla Caramelizada** — Mozzarella · Cebolla blanca caramelizada
  4. **Margherita** — Salsa de tomate · Mozzarella · Tomates confitados · Albahaca
  5. **Upcountry** — Salsa de tomate · Mozzarella · Champignones · Espinaca · Tomates confitados · Cebolla
  6. **Jamón y Morrón** — Salsa de tomate · Mozzarella · Jamón · Morrón
- CTA al final de la sección: "Pedí tu pack por WhatsApp" → link WA

---

### 5. CATERING Y EVENTOS

- Fondo: `surface` (#2A2A2A)
- Layout: imagen izquierda + texto derecha (desktop) · apilado (móvil)
- Imagen: `assets/images/catering.jpg` (placeholder: fondo oscuro)
- Título: "Tu evento, con fuego propio."
- Subtítulo en `secondary`: "Festejas vos, cocinamos nosotros."
- Descripción: llevamos el horno y todo el equipo, cocinamos en vivo para vos y tus invitados
- Lista de incluidos (íconos simples SVG o emoji):
  - 🍕 Pizza libre ilimitada por 2hs
  - 🔥 Horno y equipo a cargo nuestro
  - 🎉 Variedad de sabores a elección
  - 🍽️ Vajilla descartable incluida
- Badge: "Ideal para +40 personas"
- CTA: "Consultar disponibilidad" → WA con texto pre-cargado de consulta de evento

---

### 6. ZONA DE ENVÍOS

- Fondo: `neutral`
- Título: "¿Llegamos a tu zona?"
- Tres pills/badges grandes en `primary` con texto negro: **CABA · Zona Norte · Bella Vista**
- Texto debajo: "Para pedidos fuera de estas zonas, consultanos por WhatsApp."
- CTA: "Consultar envío a mi zona" → WA

---

### 7. RESEÑAS

- Fondo: `surface`
- Título: "Lo que dicen los que ya probaron"
- Tres tarjetas con: nombre, estrellas (5 ⭐), texto testimonio
- Usar testimonios placeholder realistas, con comentario HTML indicando que deben reemplazarse:
  `<!-- REEMPLAZAR con testimonios reales del cliente -->`
- Tarjeta: borde sutil `primary/30`, fondo `neutral`, texto `cream`

---

### 8. CONTACTO

- Fondo: `surface`
- Título: "Hablemos"
- Subtítulo: "Pedidos, consultas de catering o lo que necesitás — Bernardo te responde."
- Botón grande WhatsApp: fondo `#25D366`, ícono SVG inline, "Escribirle a Bernardo"
  Link: `https://wa.me/5491161560090?text=Hola%20Bernardo!`
- Link Instagram: @haikualfuego
- Sin formulario

---

### 9. FOOTER

- Fondo: `#111111`
- "Haiku al Fuego" en Playfair Display
- Links rápidos a secciones
- Instagram @haikualfuego
- "© 2026 Haiku al Fuego · Pizzas artesanales · CABA y Zona Norte"

---

## Reglas técnicas

- Tailwind vía CDN con plugin de colores custom en el script
- Smooth scroll: `html { scroll-behavior: smooth }`
- Navbar opacidad al scroll: JS simple sin librerías
- `loading="lazy"` en todas las imágenes menos la del hero
- `target="_blank" rel="noopener"` en todos los links externos
- Comentar cada sección en español: `<!-- Hero -->`, `<!-- Menú -->`, etc.
- Responsive desktop first como indica `../../../skills/design-system.md`

---

## Entregable

Un `index.html` funcional que se abra en el navegador sin instalación,
más `README.md` con instrucciones. Avisarme sección por sección.

---
*Prompt maestro · Haiku al Fuego · usar al inicio del proyecto en Claude Code*
