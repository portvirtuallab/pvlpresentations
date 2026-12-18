# PVL Presentations

Panel de presentaciones de Port Virtual Lab (Escola Europea – Intermodal Transport).
Diseño según la **PVL Style Guide v1.1** (noviembre 2026): Sora + Inter, paleta y degradados de pvl.one, radios 12/20/28, lockup "PVL · By Escola Europea".

## Estructura

```
index.html                  ← panel con todas las presentaciones
assets/                     ← logos (pvl-one.svg, pvl-one-white.svg, Escola Europea) y miniaturas
commercial/index.html       ← Commercial presentation 2027 (publicada)
```

Todas las demás presentaciones aparecen en el panel en opaco con la etiqueta "Coming soon".

Importante: los archivos tienen que estar **dentro** de `assets/` y `commercial/`. Si se suben a la raíz del repositorio, los logos salen rotos y el botón "Open" da error 404.

## Publicar una presentación nueva

1. Crea su carpeta (p. ej. `training-of-trainers/`) y pon dentro su `index.html`.
2. En `index.html` del panel, busca la lista `PRESENTATIONS` y cambia su `status` de `"soon"` a `"live"`.
3. Opcional: añade una miniatura de 800×450 en `assets/` y ponla en `thumb`.

## Enlaces de cada presentación

- Abrir: `/commercial/`
- Abrir y lanzar directamente la descarga en PDF: `/commercial/?pdf`
