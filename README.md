# Marink Tattoo Studio

Sitio web oficial de **Marink Tattoo Studio** — Estudio de tatuajes y piercing en Ronda, Málaga (Calle San José, 3).

## Estructura de producción

- `index.html`, `styles.css`, `main.js`: sitio estático generado y optimizado.
- `assets/images/*.webp`: imágenes y pósteres optimizados en WebP.
- `assets/videos/*.mp4`: vídeos optimizados en H.264 (`+faststart`, sin audio).
- `vercel.json`: cabeceras de seguridad HTTP y caché inmutable para `/assets/*`.
- `studio.json`: configuración estructurada del estudio.
