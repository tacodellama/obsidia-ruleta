# OBSIDIA — archivos para GitHub Pages

Este paquete permite publicar la página sin servidor de aplicaciones. **Sube los archivos y la carpeta, no el ZIP**.

## Archivos que deben aparecer en GitHub

```
index.html
assets/
  ruleta.glb
.nojekyll
README.md
```

`index.html` y `assets` son indispensables. `.nojekyll` y `README.md` son opcionales. No muevas `ruleta.glb` fuera de `assets` porque la página lo busca en `./assets/ruleta.glb`.

## Publicar

1. Descarga el ZIP y extráelo en tu PC.
2. Abre tu repositorio en github.com y elige **Add file → Upload files**.
3. Arrastra el archivo `index.html` y la carpeta `assets` con el modelo dentro. Puedes añadir el README y `.nojekyll`; algunos gestores ocultan archivos que comienzan por punto.
4. Pulsa **Commit changes**.
5. En **Settings → Pages**, configura **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Pulsa Save.
6. Obtén tu URL exacta en Settings → Pages → **Visit site**. Si el repositorio se llama `obsidia-ruleta` y tu usuario es `tacodellama`, será `https://tacodellama.github.io/obsidia-ruleta/`.

## Funciones y limitaciones

- Incluye una ruleta 3D y su modelo GLB como archivo separado.
- Detecta superficies mediante **WebXR Hit Test**, cuando el dispositivo es compatible: generalmente Chrome para Android con soporte ARCore. No está garantizado en cualquier celular y Safari iOS no ofrece esta API de forma nativa.
- Guarda nombre y premio en el **navegador del mismo dispositivo** (`localStorage`). No impide de forma segura que una persona juegue desde otro dispositivo o borre los datos.
- Muestra validez de premios hasta el **20 de diciembre de 2026**, solo como aviso informativo.
- Si necesitas prevenir participaciones múltiples o validar premios en un servidor, debes conectar un backend adicional; GitHub Pages no ejecuta funciones Cloudflare KV.
