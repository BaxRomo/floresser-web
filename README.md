# Floresser · Página «Próximamente»

Página temporal mientras se construye el sitio oficial. Es HTML y CSS puros, sin dependencias ni proceso de compilación: se sube tal cual a cualquier hosting.

## Estructura

```
/
├── index.html                  Página única
├── robots.txt                  Permite que Google la indexe
├── site.webmanifest            Nombre, colores e íconos para el celular
├── favicon.ico                 Ícono de la pestaña (navegadores antiguos)
├── favicon.svg                 Ícono de la pestaña (navegadores modernos)
├── apple-touch-icon.png        Ícono al guardar en la pantalla de inicio (iPhone)
└── assets/
    ├── css/styles.css          Todos los estilos (móvil, tableta y escritorio)
    └── img/
        ├── brand/              Logotipos oficiales e íconos de la app
        ├── icons/              Íconos de terceros (estrella de Doctoralia)
        └── social/             Imagen para compartir en redes (1200 × 630)
```

Los íconos de la raíz (`favicon.*`, `apple-touch-icon.png`, `robots.txt`) van ahí porque navegadores y buscadores los buscan primero en esa ubicación.

Todas las rutas son relativas: la página funciona igual en la raíz del dominio, en una subcarpeta o abierta desde la computadora.

## Responsive

| Dispositivo | Ancho | Logo | Hero | Sedes |
|---|---|---|---|---|
| Móvil | < 640 px | Horizontal sin descriptor, 168 px | Una columna | 1 columna |
| Tableta | 640–1023 px | Horizontal completo, 240 px | Dos columnas | 2 columnas |
| Escritorio | ≥ 1024 px | Horizontal completo, 280 px | Dos columnas | 4 columnas |

## Logotipos

- Son los SVG oficiales, servidos como imagen (`<img>`) y no dibujados dentro del HTML: el navegador los guarda en caché, el HTML pesa menos y cambiarlos es reemplazar un archivo.
- **Corrección de recorte:** el archivo horizontal original deja la punta de la hoja izquierda fuera de su lienzo. Las copias web tienen el lienzo ajustado al dibujo real con un margen de 3 unidades. Las formas no cambiaron.
- El logo no lleva enlace: es la única página del sitio.

## SEO incluido

- Título y descripción con «psicología», «nutrición» y «Tijuana».
- Un solo `h1`; `h2` y `h3` sin saltos.
- Datos estructurados de Google (`MedicalClinic`) con las 4 sedes, el teléfono y los perfiles de Facebook, Instagram y Doctoralia.
- Open Graph para que se vea bien al compartir.
- Imágenes con ancho y alto declarados, para que la página no salte al cargar.

## Pendiente al tener el dominio

En `index.html`, descomentar y completar con el dominio real:
1. `<link rel="canonical">`
2. `og:url` y `og:image` (Facebook y WhatsApp exigen la dirección completa)

En `robots.txt`, la línea `Sitemap:` (cuando exista el sitio completo).

## Otros pendientes

- Ícono oficial de WhatsApp (por ahora, globo de diálogo provisional).
- Favicon simplificado: por debajo de 24 px las nervaduras del símbolo se pierden.
- Confirmar que los números de emergencia siguen vigentes.
- Al terminar el año, actualizar «© 2026» en el pie.

## Publicar

Sube **todo el contenido** de esta carpeta (no la carpeta en sí) a la raíz pública del hosting (`public_html`, `www` o equivalente). Verifica después que cargan `/favicon.ico` y `/robots.txt`.

## Derechos y marcas

© 2026 Floresser – Centro de Bienestar Integral. Todos los derechos reservados.

Este repositorio es público para poder consultarlo y publicarlo, pero **no tiene licencia de uso**: el código, los textos, el logotipo y la identidad visual de Floresser no pueden copiarse ni reutilizarse sin autorización.

Los nombres y logotipos de Doctoralia, Instagram, Facebook y WhatsApp pertenecen a sus respectivos dueños y se usan solo para enlazar a los perfiles oficiales de Floresser.

