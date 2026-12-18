# PVL Presentations

Panel de presentaciones de Port Virtual Lab (Escola Europea – Intermodal Transport).

## Estructura

```
index.html                  ← panel con todas las presentaciones
assets/                     ← logos PVL y Escola Europea, miniaturas
commercial/index.html       ← Commercial presentation 2026
training-of-trainers/       ← (próximamente)
...
```

Cada presentación vive en su propia carpeta con su `index.html`, así cada una tiene su enlace fijo:
`https://<dominio>/commercial/`

## Añadir o publicar una presentación

1. Crea la carpeta (p. ej. `training-of-trainers/`) y pon dentro su `index.html`.
2. En `index.html` del panel, busca la lista `PRESENTATIONS` y cambia su `status` de `"soon"` a `"live"`.
3. Opcional: añade una miniatura de 800×450 en `assets/` y ponla en `thumb`.

## Enlaces útiles de cada presentación

- Abrir: `/commercial/`
- Abrir y lanzar directamente la descarga en PDF: `/commercial/?pdf`

## Publicar en GitHub Pages

1. Sube el contenido de esta carpeta a un repositorio (p. ej. `pvl-presentations`).
2. Settings → Pages → Source: rama `main`, carpeta `/ (root)`.
3. Para usar dominio propio (p. ej. `presentations.pvl.one`), indícalo en Settings → Pages → Custom domain y crea el registro CNAME en el DNS.
