# mariaortunor.github.io

Portfolio personal de María Ortuño Roig, publicado en <https://mariaortunor.github.io> con GitHub Pages desde la rama `main`.

HTML, CSS y JavaScript estáticos: sin frameworks, sin dependencias y sin paso de build. La medición de audiencia se hace con Cloudflare Web Analytics, sin cookies ni almacenamiento local.

## Estructura

```
index.html        Portada en español
en.html           Versión en inglés
privacidad.html   Política de privacidad
assets/css/       Hoja de estilos única
assets/js/        Menú plegable de la cabecera
assets/fonts/     Inter y Source Serif 4, autoalojadas (licencia OFL)
assets/img/       Capturas, imagen de Open Graph y favicons
docs/adr/         Decisiones de diseño
GLOSSARY.md       Vocabulario editorial del sitio
```

## Publicación

Cada push a `main` publica el sitio. No hay `CNAME`: el dominio es el de GitHub Pages, y las URLs canónicas de las tres páginas apuntan a él.
