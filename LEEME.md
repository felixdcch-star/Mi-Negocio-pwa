# Mi Negocio · PWA para GitHub Pages

Esta es una aplicación web instalable (PWA), no una APK. El HTML maestro offline permanece separado.

## Publicación desde un teléfono
1. Crea un repositorio **público** llamado `mi-negocio-pwa` (el código será visible mientras el repositorio exista).
2. Sube todos los archivos de esta carpeta a la raíz del repositorio, sin cambiar nombres. No subas archivos Excel del negocio.
3. En Settings → Pages, elige `Deploy from a branch`, branch `main` y carpeta `/ (root)`, y guarda.
4. Espera la URL de Pages; ábrela en Chrome Android, carga hasta que aparezca la app, luego menú ⋮ → Instalar aplicación / Añadir a pantalla de inicio.
5. Abre la app instalada mientras aún hay conexión y prueba luego en modo avión. Antes de borrar el repositorio, verifica que puede abrirse offline desde el icono.

## Datos y privacidad
El historial se guarda localmente en el navegador/teléfono y no se sube a GitHub. La PWA y el HTML `content://` usan almacenes separados: exporta el Excel completo desde el HTML e impórtalo en la PWA antes de retirar la página.

## Si se borra el repositorio
El service worker intenta servir la copia en caché si Pages responde con un error o está fuera de línea. Aun así, borrar el sitio no es una garantía permanente: si se borran los datos del navegador o se desinstala la PWA, no podrá descargarse de nuevo. Mantén el HTML maestro y una copia Excel. El código habrá sido público mientras el repositorio estuvo publicado; borrar la página no retira copias que otros hayan hecho.
