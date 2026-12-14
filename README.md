# NOIR — proyecto PWA inicial

NOIR es una aplicación web progresiva (PWA) en español para organizar películas y series.

## Incluye
- Interfaz oscura con detalles burdeos, adaptable a móvil.
- Navegación Inicio / Explorar / Mis listas / Estadísticas.
- Listas de pendientes, vistas y favoritas (favoritas = 5 estrellas).
- Valoraciones de 1 a 5 estrellas.
- Registro de fecha al marcar un título como visto.
- Estadísticas del mes: películas, series, media de valoraciones y minutos conocidos.
- Exportación de la colección a JSON.
- Búsqueda real de películas y series con TMDB si configuras un token.
- Service worker y manifiesto PWA para instalación desde Safari/Chrome.

## Para probar
Sirve esta carpeta desde un servidor HTTPS (por ejemplo, GitHub Pages, Netlify o Vercel). Un archivo abierto directamente como `file://` no activa la instalación PWA ni el service worker.

## Conectar el catálogo TMDB
1. Crea una cuenta en https://www.themoviedb.org/.
2. En la configuración de tu cuenta, solicita una API key y utiliza el **API Read Access Token**.
3. Abre NOIR, entra en Ajustes (⚙) y pega el token.
4. La búsqueda consultará `search/multi` de TMDB en español.

El token queda guardado en el almacenamiento local del navegador de ese dispositivo. Para una versión pública con usuarios y sincronización entre dispositivos, no conviene exponer un token privado en el cliente: debe trasladarse a un backend.

## Instalar en iPhone
1. Publica el proyecto en una URL HTTPS.
2. Abre esa URL en Safari.
3. Pulsa Compartir → Añadir a pantalla de inicio.
4. Abre NOIR desde el icono.

## Límites de esta primera versión
- La colección se guarda en el navegador de un dispositivo; no hay cuentas ni sincronización en la nube.
- El catálogo de muestra es pequeño. La búsqueda TMDB amplía los resultados cuando se configura el token.
- La disponibilidad de streaming por país y las recomendaciones avanzadas requieren integrar endpoints/datos adicionales y revisar licencias y atribuciones de TMDB.
- Los datos de estadísticas son tan completos como los registros que introduzcas.
- Noir primera publicación
- 
