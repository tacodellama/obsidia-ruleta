# Obsidia — Diseño original + visor AR nativo opcional

Se conservaron el diseño cromado negro y dorado, el logotipo, tipografía Cormorant Garamond, bienvenida, nombre del participante, ruleta y nueve premios, mensajes y fecha de validez, lógica de giros y controles WebXR que ya existían.

## Único añadido visible

El botón secundario `Ver la ruleta en mi espacio` muestra un visor con el mismo estilo que el sitio original. Desde él, `Ver sobre el piso` abre Scene Viewer en Android o Quick Look en iPhone compatibles. Este modo sirve SOLO para colocar y observar el modelo: la animación interactiva y los premios no están disponibles dentro del visor nativo. La experiencia anterior del botón `Entrar a Obsidia` se conserva sin cambios.

## Publicación en GitHub Pages

Sube `index.html`, `assets/ruleta.glb` y `.nojekyll` a la RAÍZ del mismo repositorio, reemplazando el HTML anterior. No subas solamente el ZIP.

Página: https://tacodellama.github.io/obsidia-ruleta/

Prueba con parámetro `?v=estilo-original` después de publicar, para reducir caché de la página. No sustituye la publicación.

## Compatibilidad

- Android: Chrome compatible y Servicios de Google Play para RA (ARCore) / Google Scene Viewer.
- iPhone: Safari con AR Quick Look; el USDZ se genera desde el GLB bajo demanda.
- El escaneo sigue dependiendo del hardware y servicios de realidad aumentada de cada teléfono.
- GitHub Pages conserva únicamente el bloqueo local de premios, NO un control antifraude por servidor.
