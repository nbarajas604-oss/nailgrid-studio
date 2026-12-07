# NailGrid Studio (web / iPhone)

Versión web instalable (PWA) de NailGrid Studio. Funciona en iPhone, Android y computadora,
y sin internet después de abrirla la primera vez.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la app (diseño + lógica) |
| `manifest.webmanifest` | Nombre, ícono y modo "app" al instalarla |
| `sw.js` | Guarda la app en el teléfono para usarla sin internet |
| `icons/` | Íconos (el de iPhone es `apple-touch-icon.png`, 180×180) |

## Publicar en GitHub Pages (gratis)

1. En github.com crea un repositorio nuevo, por ejemplo `nailgrid-studio` (público).
2. Sube **todos** los archivos de esta carpeta (incluida la carpeta `icons`).
3. En el repositorio: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
4. En 1–2 minutos queda en `https://TU-USUARIO.github.io/nailgrid-studio/`.

GitHub Pages usa HTTPS, que es obligatorio para que funcione sin internet y se pueda instalar.

## Cómo la instalan en iPhone

1. Abrir el enlace en **Safari** (no en Chrome ni dentro de WhatsApp/Instagram).
2. Tocar **Compartir** (cuadro con flecha hacia arriba).
3. Elegir **"Agregar a pantalla de inicio"** → **Agregar**.

Queda con su ícono, se abre en pantalla completa y funciona sin internet.
Para guardar un diseño: botón de descarga → **"Guardar imagen"** (se va a Fotos).

En Android (Chrome): menú ⋮ → **"Instalar app"** o **"Agregar a pantalla principal"**.

## Publicar una actualización

1. Cambia lo que necesites y sube los archivos al repositorio.
2. En `sw.js` sube el número de versión: `nailgrid-v1` → `nailgrid-v2`.
   Así los teléfonos que ya la tienen instalada descargan la versión nueva.

## Probar en la computadora

```bash
python -m http.server 8765
```

Luego abre http://localhost:8765
