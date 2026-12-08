# Obsidia AR: versión con diagnóstico de piso

Versión experimental que conserva la ruleta y los premios originales, con mejoras en la detección real de superficies WebXR.

## Subir a GitHub

1. **No subas este ZIP sin descomprimir.**
2. En tu repositorio `tacodellama/obsidia-ruleta`, sustituye **`index.html`** por este archivo.
3. Conserva o sube la carpeta `assets` con `assets/ruleta.glb`.
4. Confirma la actualización (Commit changes). En Settings → Pages, comprueba que se publicó la nueva versión.
5. Abre https://tacodellama.github.io/obsidia-ruleta/?v=2 en Chrome Android para evitar mostrar una copia anterior en caché.

## Cómo probar y entender el diagnóstico

- **AR activo · Detecciones: 0**: el navegador inicia la cámara, pero ARCore no devuelve ninguna intersección con una superficie. Prueba con buena luz, superficies con texturas y movimientos lentos. Verifica actualizaciones de Servicios de Google Play para RA y Chrome.
- **Detecciones > 0 · Horizontales: 0**: se detecta algo, pero no corresponde a piso/mesa horizontal según la orientación medida.
- **Superficie horizontal reconocida**: aparecerá una marca y el botón «Colocar ruleta aquí» se habilitará.
- En celulares sin WebXR compatible no existe una forma fiable de simular el piso sin perder el anclaje real.

No se ha probado la detección física en tu modelo de celular; la cámara y los sensores requieren una prueba real. El sitio es estático de GitHub Pages: el nombre/premio se guardan localmente, no en un servidor.
