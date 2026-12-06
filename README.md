# Planificador de materias — Ingeniería Multimedia UMNG

Paquete estático preparado para publicarse en GitHub Pages mediante un workflow propio de GitHub Actions.

## Contenido

- `index.html`: aplicación completa del planificador (catálogo inicial integrado, sin dependencias externas ni servidor). Incluye ahora preferencias de franja horaria para ordenar combinaciones, aplicación inmediata al recorrerlas con flechas e historial local de catálogos importados.
- `Catalogo_horarios_UMNG_Multimedia_2026.json`: catálogo exportado que también puedes importar desde la aplicación.
- `.github/workflows/deploy-pages.yml`: publicación automática mediante acciones compatibles con Node.js 24.
- `.nojekyll`: evita el procesamiento Jekyll de GitHub Pages.

## Publicar en `Tesitophobia/HorariosUniversidadUMNG`

1. Descarga y descomprime el ZIP completo.
2. Haz una copia de seguridad del repositorio actual antes de reemplazar archivos.
3. Copia **el contenido** de esta carpeta a la raíz del repositorio clonado `HorariosUniversidadUMNG` (no subas la carpeta contenedora como una subcarpeta). Reemplaza el `index.html` anterior y añade la carpeta oculta `.github` completa.
4. Haz commit y push a la rama `main`.
5. En GitHub abre **Settings → Pages → Build and deployment → Source** y selecciona **GitHub Actions**. Hazlo una sola vez si todavía aparece `Deploy from a branch`.
6. Abre **Actions** y verifica que termine correctamente el workflow **Publicar Planificador UMNG en GitHub Pages**.

La publicación se ejecuta automáticamente en cada push a `main`; también puedes iniciarla manualmente desde la pestaña Actions con `Run workflow`.

## Forma recomendada de copiar la carpeta

Con GitHub Desktop:

1. Clona `https://github.com/Tesitophobia/HorariosUniversidadUMNG` en tu computador.
2. Copia dentro del repositorio clonado todos los archivos y carpetas de esta distribución, incluida `.github`.
3. En GitHub Desktop revisa los cambios, escribe un mensaje de commit y pulsa **Commit to main**.
4. Pulsa **Push origin**.

También puedes hacerlo con Git desde una terminal después de clonar el repositorio:

```bash
git add .
git commit -m "Configura planificador y publicación con GitHub Pages"
git push origin main
```

## Dirección esperada

`https://tesitophobia.github.io/HorariosUniversidadUMNG/`

## Notas

- El workflow publica solamente `index.html`, el catálogo JSON y `.nojekyll`; no publica el archivo README ni los archivos internos de `.github`.
- La app es HTML/CSS/JavaScript autocontenido; no necesita npm, Node local, backend ni servidor.
- El JSON del catálogo se incluye como respaldo/importación. La app ya trae una copia inicial de los datos integrada en `index.html`.
- El generador permite priorizar una franja horaria y días preferidos. Primero maximiza las materias cuyos bloques completos caben dentro de esa preferencia y después intenta añadir otras materias sin cruces.
- El historial conserva las últimas 12 importaciones en el almacenamiento local del navegador; desde allí puedes restaurar o exportar cada catálogo. El respaldo completo JSON también incluye ese historial y las preferencias del generador.
- Las flechas de combinaciones compatibles aplican directamente el horario seleccionado, sin un botón adicional de carga.
- Los horarios históricos se deben tratar como referencia, no como oferta oficial futura ni confirmación de cupos.
- GitHub Pages publica el contenido del repositorio en Internet. No incluyas respaldos personales, perfiles privados ni información sensible en este repositorio.
- Los perfiles, preferencias e historiales de importación se guardan localmente por navegador. Para moverlos a otro computador, utiliza el respaldo JSON completo.
