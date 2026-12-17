# debeando.com

Sitio de consultoría MySQL construido con [Hugo](https://gohugo.io/).

```bash
hugo server        # desarrollo en http://localhost:1313
hugo --minify      # build en ./public
```

- Textos de la página: `content/_index.md` (es) y `content/_index.en.md` (en).
- Plantillas: `layouts/`, estilos: `assets/css/main.css`.
- Se publica automáticamente con GitHub Actions al hacer push a `gh-pages`.
