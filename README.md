# marragar.github.io

Mi web personal: los proyectos que voy haciendo y notas sobre cómo están hechos.
**[marragar.github.io](https://marragar.github.io)**

Está hecha con [Jekyll](https://jekyllrb.com) sin tema: HTML, CSS y un poco de Liquid. GitHub Pages la compila
sola con cada push, así que no hace falta instalar nada para publicar.

## Añadir un proyecto

Copia un bloque en [`_data/proyectos.yml`](_data/proyectos.yml) y cambia los datos. El orden del archivo es el de
la portada. La imagen va en `assets/img/` (1200×630 en WebP queda bien):

```bash
ffmpeg -i compartir.png -vf "scale='min(1200,iw)':-2" -quality 82 assets/img/mi-proyecto.webp
```

## Escribir una nota

Copia [`_drafts/plantilla-nota.md`](_drafts/plantilla-nota.md) a `_posts/AAAA-MM-DD-titulo-corto.md`, escribe en
Markdown y haz push. Sale en `/notas/` y en la portada (las tres últimas). Lo que se deja en `_drafts/` no
se publica.

## Verla en local

```bash
sudo apt install ruby-dev   # una vez
bundle install              # una vez
bundle exec jekyll serve --drafts
```

Y abrir http://127.0.0.1:4000.

## Licencias

El código de la web es mío. La tipografía JetBrains Mono (recortada a los caracteres que usa la web) tiene licencia SIL Open Font License
(ver `assets/fonts/`). Las imágenes de cada proyecto pertenecen a su repositorio.
