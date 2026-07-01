# Mi rinconcito lector 🌸

Tu calendario de lectura cozy, PWA instalable en el celu.

## Archivos
- `index.html` — toda la app (HTML + CSS + JS embebido)
- `manifest.json` — config de la PWA
- `service-worker.js` — funcionamiento offline
- `icon-192.png` / `icon-512.png` / `icon-maskable.png` — iconos
- `favicon.png` — favicon del navegador

## Cómo subirlo a GitHub Pages (igual que el planner)

1. Entra a tu cuenta de GitHub (pame-creator)
2. Crea un repositorio nuevo, por ejemplo: `rinconcito` (o como quieras)
3. Sube TODOS los archivos de esta carpeta al repo
4. Ve a `Settings → Pages`
5. En "Source" elige `main` branch y carpeta `/ (root)`
6. Guarda. En unos minutos estará disponible en:
   `https://pame-creator.github.io/rinconcito/`

## Cómo instalarlo en el celu

**Android (Chrome)**:
- Abre la URL en Chrome
- Te debería aparecer el banner rosa "instalar como app"
- O del menú ⋮ → "Instalar app" / "Añadir a pantalla de inicio"

**iPhone (Safari)**:
- Abre la URL en Safari
- Toca el botón compartir (cuadrado con flecha hacia arriba)
- "Añadir a pantalla de inicio"

Una vez instalada se abre como app de verdad, sin barra del navegador, y funciona offline 💕

## Cómo probarla en el computador antes de subir

Abre `index.html` con doble click. Funciona igual pero sin la parte de PWA instalable (eso necesita HTTPS, que GitHub Pages te da gratis).

## Tus datos

Se guardan en `localStorage` del navegador. Esto significa:
- ✅ Persisten entre sesiones
- ✅ Funciona sin internet
- ⚠️ Son por dispositivo y por navegador (no se sincronizan entre celu y compu automáticamente)
- ⚠️ Si borras datos del sitio, se borran

Si más adelante quieres sincronización entre dispositivos, le agregamos exportar/importar JSON o algo más fancy.

Hecho con cariño 💙
