# fenix-pdf

PDF de la biblioteca [Proyecto Fénix](https://talcaldeg.github.io/fenix/), servidos en
`https://talcaldeg.github.io/fenix-pdf/libros/<archivo>.pdf`.

Por qué un repositorio aparte: GitHub Pages publica como máximo 1 GB por sitio y el de Fénix
llegó a 912 MB el 4-dic-2026, con los PDF como la mitad. Aquí, como segundo sitio del mismo
dominio, el PDF se sigue abriendo en el visor del navegador (las Releases de GitHub lo fuerzan a
descargarse).

No se edita a mano: lo actualiza `herramientas/sesion.py publicar` del repo `fenix`, que copia
los PDF nuevos o cambiados antes de subir el sitio. Cuando este sitio se acerque a 1 GB, se abre
otro igual (`fenix-pdf-2`) y se reparte por archivo en `herramientas/pdfs.py`.
