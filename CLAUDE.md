# CLAUDE.md · Haiku al Fuego

## Sobre el cliente

**Marca:** Haiku / Haiku al Fuego
**Contacto:** Bernardo — WhatsApp +54 9 11 6156-0090
**Rubro:** Pizzería artesanal — congeladas + catering
**Instagram:** @haikualfuego
**Zona:** CABA, Zona Norte y Bella Vista
**Estado:** Sin página web previa — primer sitio

---

## Objetivo del sitio

Convertir visitantes en clientes que contacten a Bernardo por WhatsApp.
El visitante llega desde Instagram o recomendación y en 10 segundos tiene que entender:
qué es Haiku, qué venden, y cómo pedirlo.

**Acción principal:** abrir WhatsApp con Bernardo
**Acción secundaria:** consultar catering para evento

---

## Skills a aplicar

- `../../../skills/seo.md`
- `../../../skills/design-system.md`
- `skills/brand.md` ← paleta real, catálogo real, tono real

---

## Stack

- HTML + Tailwind CSS (vía CDN durante desarrollo)
- Sitio estático, sin backend
- Deploy en Vercel + GitHub

---

## Imágenes

Carpeta: `assets/images/` — se agregan después del primer build.
Durante el desarrollo usar fondos de color como placeholder con clases Tailwind.
Nunca usar imágenes de stock — solo fotos reales del cliente.

---

## Pendiente antes del deploy

- [ ] Fotos reales del cliente en `assets/images/`
- [ ] Testimonios reales de clientes para la sección de reseñas
- [ ] Confirmar horarios de atención si los hay

*Todo lo demás (número, zona, pizzas, colores) ya está confirmado.*

---

## Prohibido en este proyecto

- Fondo blanco puro
- Tipografías distintas a Playfair Display e Inter
- Texto corporativo (ver tono en `skills/brand.md`)
- Agregar secciones no listadas sin consultar
- Instalar librerías sin consultar

---
*Proyecto: marzo 2026 · Dev: [tu nombre]*
