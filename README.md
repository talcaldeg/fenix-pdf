# fenix-pdf

Originales de los PDF de la biblioteca [Proyecto Fénix](https://talcaldeg.github.io/fenix/).

Desde el 25-dic-2026 los lectores los bajan de Cloudflare Pages
(`https://fenix-libros.pages.dev/libros/<archivo>.pdf`), porque GitHub Pages admite 1 GB por sitio y
aquí hay más de 4. El sitio de este repositorio (`.github/workflows/publicar.yml`) publica solo los PDF
de más de 25 MiB, que Cloudflare no admite, y redirige las direcciones antiguas de los demás.

No se edita a mano: lo actualiza `herramientas/sesion.py publicar` del repo `fenix`, que copia los PDF
nuevos o cambiados (`herramientas/pdfs.py`) y los sube a Cloudflare (`herramientas/nube.py`).
