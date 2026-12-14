# UnCent Bruxelles — primera versión

## Qué incluye
- Colección de los números 1–100.
- Importación múltiple de imágenes desde el selector de fotos del dispositivo.
- Almacenamiento local persistente con IndexedDB.
- Lectura básica de fecha y GPS EXIF de JPEG cuando los metadatos se conservan.
- Selección de foto favorita, dirección y notas por número.
- Vista previa del rombo.
- Exportación/restauración de copia JSON con fotografías incluidas.

## Importante
Esta es una primera versión de prueba. No está publicada ni instalada todavía.
Para añadirla a la pantalla de inicio del iPhone, los archivos deben estar alojados en una dirección HTTPS (por ejemplo, GitHub Pages). Después abre esa dirección en Safari > Compartir > Añadir a pantalla de inicio.

Los datos se guardan en el almacenamiento del navegador de ese iPhone. Exporta copias con frecuencia y guárdalas en iCloud Drive. Borrar los datos del sitio o del navegador puede eliminar la colección local.

La importación de fotos en iOS puede transformar algunas imágenes o no exponer todos los metadatos. La lectura GPS de esta versión es básica y está orientada a JPEG con EXIF; si una foto no trae GPS, el campo quedará vacío. La dirección no se geocodifica automáticamente todavía: se puede escribir manualmente.

## Publicación gratuita (GitHub Pages)
1. Crea una cuenta gratuita en GitHub si no tienes una.
2. Crea un repositorio público llamado `uncient-bruxelles`.
3. Sube `index.html`, `manifest.webmanifest` y `sw.js` a la raíz.
4. En Settings > Pages, activa la publicación desde la rama principal y carpeta raíz.
5. Abre la dirección HTTPS que GitHub Pages te proporcione en Safari del iPhone.
6. Compartir > Añadir a pantalla de inicio.

Antes de cargar toda tu colección, prueba con 2–3 fotos y comprueba si el GPS aparece.
