## HU07
- Se muestra correctamente el formulario de creal album.
- No permite crear album sin titulo.
- No permite crear album sin descripcion.
- No permite crear album sin un artista seleccionado.
- No permite crear album sin año de publicacion.
- No permite crear album sin genero musical.
- No permite crear album sin caratula.
- No permite crear album cuando el texto en el campo de caratula no es una url valida.
- No permite crear album sin una disquera seleccionada.
- Muestra la pantalla de confirmación de creacion del album al crearse correctamente.
- Al seleccionar ver el album muestra el album correcto.

## HU08
- Se muestra correctamente la pantalla de detalle del álbum.
- Se visualiza el listado actual de tracks asociados al álbum.
- La lista de tracks permite scroll vertical cuando el contenido supera el tamaño visible de la pantalla.
- Se muestra el formulario para agregar nuevos tracks al álbum.
- Se visualizan correctamente los campos de nombre y duración del track.
- Se valida que el nombre del track sea obligatorio.
- Se valida que la duración del track siga el formato `m:ss`.
- Se muestra mensaje de error cuando el nombre del track está vacío.
- Se muestra mensaje de error cuando la duración tiene un formato inválido.
- Al crear un track válido se consume correctamente el endpoint backend correspondiente.
- Después de crear un track exitosamente, el nuevo track aparece automáticamente en el listado del álbum.
- Se evita el envío múltiple de tracks simultáneamente durante el proceso de creación.
- La interfaz soporta internacionalización mediante recursos externalizados.
- La interfaz incluye soporte básico de accesibilidad usando `contentDescription` y `semantics`.
- Se mantiene estabilidad visual durante recomposiciones y actualizaciones del estado.