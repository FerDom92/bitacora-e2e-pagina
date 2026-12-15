# Plan: Página bitacora-e2e-pagina en GitHub Pages
**Objetivo:** Una página web sencilla (index.html con un título y un párrafo) publicada en GitHub Pages, en un repositorio público nuevo llamado bitacora-e2e-pagina en la cuenta FerDom92.
**Estado:** en curso desde 2026-12-14
## Pasos
- [x] Repo local con commit inicial (760e19f "init", rama main, README.md)
- [x] Carpeta .bitacora creada
- [x] Crear repo público FerDom92/bitacora-e2e-pagina en GitHub y conectarlo como origin (quién: Claude; espera: 1)
- [x] Crear index.html con título y un párrafo (quién: Claude; espera: 1)
- [x] Subir main a origin (quién: Claude; espera: 3, 4)
- [x] Decidir: método de publicación en GitHub Pages (quién: tú; espera: 5)
  - Camino A: publicar desde la rama main y la carpeta raíz (elegido)
    - Pro: no requiere archivos extra; se configura en Settings > Pages
    - Contra: publica todo lo que haya en la raíz del repo
    - [x] Activar Pages con fuente "Deploy from a branch", rama main, carpeta / (root) (quién: Claude; espera: 6)
  - Camino B: publicar con un workflow de GitHub Actions (descartado: se eligió el camino A, más simple, sin workflow extra)
    - Pro: control explícito de qué se publica; el despliegue queda en un workflow versionado
    - Contra: un archivo más (.github/workflows/) y una configuración de Pages distinta (fuente GitHub Actions)
    - [ ] Crear workflow de Pages en .github/workflows/ (quién: Claude; espera: 6)
    - [ ] Activar Pages con fuente "GitHub Actions" (quién: Claude; espera: 6)
- [~] Comprobar que la URL de GitHub Pages responde con el título y el párrafo (quién: Claude; espera: 7)
- [-] Repo con otro nombre o cuenta distinta — descartado: el objetivo fija el nombre bitacora-e2e-pagina en la cuenta FerDom92
## Mantenimiento
- [ ] Repo público: cualquiera puede ver el contenido publicado; no subir datos sensibles (plazo: ninguno; quién: tú)
## Cambios
- 2026-12-14: Repo público creado y push de main (commit 860b6cb). Pages activado desde main y raíz vía API; el build del commit 860b6cb estaba en curso al activarse. La URL https://ferdom92.github.io/bitacora-e2e-pagina/ respondió 200 pero con otro contenido («Bitácora E2E», no el index.html de este commit): queda pendiente comprobar cuando termine el build.
- 2026-12-14: Decidido el paso 6: camino A (publicar desde main y carpeta raíz) elegido; camino B descartado por ser más complejo de lo necesario para una página estática.
- 2026-12-14: Plan creado con el objetivo aprobado. Se marcan como hechos el repo local con commit inicial y la carpeta .bitacora, verificados con git y ls.
