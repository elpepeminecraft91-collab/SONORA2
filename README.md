# Sonora para Android

Tienes dos caminos. El A es el más fácil.

## A) Instalarla como app (PWA) — 5 minutos, sin programar
1. Crea una cuenta gratis en github.com y un repositorio nuevo llamado `sonora`.
2. Sube **el contenido de la carpeta `www`** (index.html, sw.js, manifest.webmanifest y la carpeta icons) a la raíz del repositorio.
3. En el repositorio: **Settings → Pages → Branch: main / root → Save**. En un minuto tendrás una dirección tipo `https://TU-USUARIO.github.io/sonora/`.
4. Abre esa dirección en **Chrome del móvil Android** → menú ⋮ → **Instalar aplicación**.
   Aparece en tu pantalla de inicio con el logo de Sonora, abre a pantalla completa, funciona sin internet y muestra los controles en la pantalla de bloqueo.

## B) Crear un APK instalable
1. Sube **todo este proyecto** (incluida la carpeta oculta `.github`) a un repositorio de GitHub.
2. Pestaña **Actions → "Crear APK de Sonora" → Run workflow**. Tarda unos minutos.
3. Cuando termine, entra a la ejecución y descarga el archivo **sonora-apk** (un .zip con `app-debug.apk`).
4. Pásalo al móvil, ábrelo y permite "instalar apps de orígenes desconocidos" cuando Android lo pida.

Notas
- Es un APK de pruebas (firma "debug"), perfecto para uso personal. Para publicarlo en Play Store hay que firmarlo con tu propia clave.
- Dentro del APK el botón de Google no funciona (Google bloquea ese inicio de sesión en apps web). Usa correo y contraseña, o usa la versión PWA.
- Si la reproducción se pausa al bloquear la pantalla, usa la versión PWA en Chrome.

## Reproducción en segundo plano (APK)
El archivo `.github/workflows/android.yml` ya agrega, al compilar, un servicio de Android con notificación (Anterior / Pausa / Siguiente) para que la música siga sonando al minimizar la app o bloquear la pantalla.
- Cuando Android pida permiso de notificaciones, acepta.
- Para mejor resultado: Ajustes del móvil → Apps → Sonora → Batería → **Sin restricciones**.
