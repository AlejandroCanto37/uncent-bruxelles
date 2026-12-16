UnCent Bruxelles - version 5.1 (correcciones GPS y encuadre)

Instalacion: sustituye los cuatro archivos del repositorio GitHub por los incluidos en este ZIP. No borres los datos del navegador ni desinstales la PWA.

Correcciones:
- Lectura de EXIF GPS y fecha para JPEG y HEIC mediante exifr (biblioteca cargada desde jsDelivr; no sube las fotos a ningun servidor).
- Consulta inversa de calle con Nominatim usando el nivel numerico de zoom correcto.
- Boton para volver a leer metadatos y consultar calles de fotografias ya guardadas, sin borrarlas ni volverlas a subir.
- El encuadre guardado se muestra en las miniaturas de la coleccion, en el editor y en la composicion.
- La previsualizacion del editor y el resultado del rombo/cuadricula utilizan el mismo calculo de recorte.

Importante:
- La consulta de calles requiere conexion y disponibilidad del servicio publico Nominatim/OpenStreetMap. Las consultas se espacian para respetar sus limites de uso.
- Si el archivo original no contiene GPS, no es posible deducir la calle automaticamente; puede introducirse manualmente en la ficha.
- La libreria EXIF se carga desde jsDelivr. Si el dispositivo esta sin conexion, el lector avanzado puede no estar disponible.
- Se conserva el mismo nombre, version y estructura de IndexedDB. No se eliminan fotografias ni fichas al actualizar.
