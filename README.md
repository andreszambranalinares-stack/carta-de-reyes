# Carta de Reyes

Aplicación web familiar en la que cada persona escribe su carta de Reyes y el resto reserva en secreto qué va a regalar.

## Funciones

- Acceso con código de familia, nombre y PIN de 4 cifras. El código se guarda cifrado en la base de datos y nunca en el repositorio. Las personas nuevas quedan pendientes hasta que el administrador las acepta.
- Cada deseo tiene foto, nombre, precio, prioridad de 1 a 3 estrellas, lista (Tecnología, Libros y otras) y notas.
- Al pegar el enlace de un producto se intentan obtener la foto, el nombre y el precio mediante `r.jina.ai` y, si falla, `api.microlink.io`. Las tiendas con protección antibots (Amazon, Decathlon, PcComponentes, MediaMarkt, Carrefour) lo impiden. En ese caso se pega la foto copiada o se elige de la galería.
- La opción de regalar reserva un deseo. Lo ve el resto de la familia y nunca el dueño de la carta, algo que garantiza la base de datos y no solo la interfaz.

## Archivos

| Archivo | Contenido |
| --- | --- |
| `index.html`, `styles.css`, `app.js` | La aplicación, sin dependencias ni compilación. |
| `config.js` | URL y clave pública de Supabase. Vacío activa el modo demo, con datos de ejemplo en el navegador. |
| `supabase/` | Esquema de tablas y funciones, con migraciones numeradas. |
| `sw.js`, `manifest.webmanifest`, `version.json` | PWA: service worker, metadatos y control de versión. |

## Puesta en marcha

1. Crear un proyecto en [supabase.com](https://supabase.com) con el plan gratuito y región de Europa.
2. En SQL Editor, ejecutar `supabase/schema.sql` y después, en orden, `002_fotos.sql`, `003_regalos.sql`, `004_seguridad.sql`, `005_ideas.sql`, `006_detalles.sql`, `007_chat.sql`, `008_album.sql`, `009_avisos.sql` y `010_precios.sql`. El código de familia se define con la sentencia `insert into rdc_config` que explica `004_seguridad.sql`.
3. En Project Settings, API, copiar Project URL y la clave `anon public` en `config.js`.
4. Subir la carpeta a un repositorio de GitHub y activar Pages desde la rama `main` y la carpeta `/`.

Si alguien olvida su PIN, hay dos opciones en Supabase. Se puede borrar su fila de la tabla `rdc_members`, lo que borra también sus deseos, o restablecer el PIN con SQL:

```sql
update rdc_members set pin_hash = extensions.crypt('1234', extensions.gen_salt('bf')) where name_key = 'ana';
```

Al cambiar archivos hay que subir el número `?v=` en `index.html` para que los móviles no usen la versión antigua en caché.
