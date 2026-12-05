# Segundo repositorio: `agm2026.github.io`

## Para qué sirve
Google Play solo deja abrir la app **a pantalla completa** (sin la barra del navegador arriba) si comprueba que la web es tuya. Lo comprueba leyendo un archivo en una dirección fija:

`https://agm2026.github.io/.well-known/assetlinks.json`

Esa dirección es la **raíz** de tu GitHub Pages. El repositorio `PORTAL-AGM` vive en `agm2026.github.io/PORTAL-AGM/`, así que no puede ponerla. Para eso hace falta un segundo repositorio con un nombre especial. Se crea **una sola vez** y luego casi no se toca.

## Qué hay en esta carpeta
- `.well-known/assetlinks.json`: el archivo que lee Google. Hay que cambiar en él dos huellas (ver más abajo).
- `.nojekyll`: un archivo vacío. Sin él, GitHub **no publica** las carpetas que empiezan por punto (como `.well-known`). Es obligatorio.
- `index.html`: si alguien entra en `agm2026.github.io` a secas, le lleva a la app.

## Cómo crearlo (5 minutos)
1. Entra en GitHub con la cuenta **AGM2026** (la misma de PORTAL-AGM).
2. Arriba a la derecha pulsa **+**, y luego **New repository**.
3. En **Repository name** escribe exactamente `agm2026.github.io`, en minúsculas.
4. Marca **Public** y pulsa **Create repository**.
5. En la página que sale, pulsa **uploading an existing file**.
6. Arrastra los archivos de esta carpeta. Es importante:
   - Los archivos que empiezan por punto a veces no se ven en el explorador de Windows. Activa *Vista → Mostrar → Elementos ocultos*.
   - Si GitHub no deja arrastrar la carpeta `.well-known`, créala a mano:
     1. Pulsa **Add file**, y luego **Create new file**.
     2. En el nombre escribe `.well-known/assetlinks.json`. Al escribir la barra `/` crea la carpeta sola.
     3. Pega dentro el contenido del archivo.
   - Haz lo mismo con `.nojekyll`: un archivo nuevo con ese nombre y vacío.
7. Pulsa **Commit changes**.
8. Ve a **Settings**, luego a **Pages**, y comprueba que pone *Deploy from a branch → main / (root)*. En los repositorios `usuario.github.io` suele venir ya activado.
9. A los 1-2 minutos, abre en el navegador `https://agm2026.github.io/.well-known/assetlinks.json`. Tiene que verse el texto del archivo.

## Las dos huellas (cuando tengamos la app)
En `assetlinks.json` hay dos textos de ejemplo que hay que cambiar por las huellas reales (son largas, del estilo `AB:CD:12:...`):
- `AQUI_VA_LA_HUELLA_DE_PWABUILDER`: la da **PWABuilder** al generar la app. Viene en el archivo `assetlinks.json` del paquete que te descargas.
- `AQUI_VA_LA_HUELLA_DE_GOOGLE_PLAY`: la da **Google Play Console**, en *Prueba y lanzamiento → Configuración → Integridad de la aplicación → Firma de aplicaciones*, en el apartado «Huella digital del certificado SHA-256».

Hacen falta las dos, porque Google vuelve a firmar la app al publicarla. Si solo pones una, la app saldría con la barra del navegador arriba.

**Nota:** el nombre del paquete `es.agm.portal` tiene que ser el mismo que pongas en PWABuilder. Si eliges otro, cámbialo también aquí.
