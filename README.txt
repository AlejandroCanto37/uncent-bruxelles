UnCent Bruxelles - version 5.3 (estabilidad de Composición)

Actualización: sustituye los cuatro archivos del repositorio GitHub por los incluidos en este ZIP. No borres los datos del navegador ni desinstales la PWA.

Correcciones: se evita renderizar la composición durante el arranque y al refrescar la colección; las miniaturas de la colección se cargan de forma diferida; la composición dibuja las fotografías una a una y libera cada imagen decodificada en lugar de mantener hasta 100 fotografías originales en memoria; la exportación usa un lienzo independiente para no ampliar el lienzo visible de la página.

Se mantiene la base de datos IndexedDB uncient-bruxelles-db versión 1 y los almacenes existentes. No se eliminan ni migran datos.
