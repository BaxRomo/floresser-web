# Floresser · Próximamente

Página temporal de Floresser – Centro de Bienestar Integral (Tijuana, B.C.), publicada mientras se desarrolla el sitio oficial.

Sitio estático en HTML y CSS, sin dependencias ni proceso de compilación.

## Estructura

```
/
├── index.html
├── robots.txt
├── site.webmanifest
├── favicon.ico
├── favicon.svg
├── apple-touch-icon.png
└── assets/
    ├── css/styles.css
    └── img/
        ├── brand/      Logotipos e íconos de la marca
        ├── icons/      Íconos de terceros
        └── social/     Imagen para redes sociales (1200 × 630)
```

Todas las rutas son relativas.

## Puntos de corte

| Dispositivo | Ancho        | Sedes      |
|-------------|--------------|------------|
| Móvil       | < 640 px     | 1 columna  |
| Tableta     | 640–1023 px  | 2 columnas |
| Escritorio  | ≥ 1024 px    | 4 columnas |

## Publicación

El contenido de esta carpeta se copia a la raíz pública del hosting (`public_html`, `www` o equivalente).

## Pendientes

- [ ] `index.html`: completar `canonical`, `og:url` y `og:image` con el dominio definitivo.
- [ ] `robots.txt`: agregar `Sitemap:` cuando exista el sitio completo.
- [ ] Reemplazar el ícono provisional de WhatsApp por el oficial.
- [ ] Simplificar el favicon para tamaños menores a 24 px.

## Derechos

© 2026 Floresser – Centro de Bienestar Integral. Todos los derechos reservados.

Este repositorio no otorga licencia de uso: el código, los textos, el logotipo y la identidad visual no pueden copiarse ni reutilizarse sin autorización.

Doctoralia, Instagram, Facebook y WhatsApp son marcas de sus respectivos dueños.
