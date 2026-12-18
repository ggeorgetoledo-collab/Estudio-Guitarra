# Estudio Guitarra · Mástil

Explorador de escalas para guitarra con:

- Escalas, posiciones (cajas, 3 notas por cuerda, diagonales) y digitación.
- Ejercicios con tablatura y PDF.
- Improvisación sobre progresiones (compatible con iReal Pro vía texto, MusicXML o imagen).
- Arpegios, voicings (tríadas, shells, drop 2, drop 3, drop 2 y 4, cuartales), conducción de voces y comparación de escalas.
- Banda de acompañamiento con 15 estilos (swing, swing rápido, two-feel, balada jazz, vals jazz, bossa nova, samba, latin, pop, balada pop, rock, funk, blues shuffle, reggae y gospel) e instrumentos grabados.

## Créditos de sonido

Los instrumentos de la banda (piano, piano eléctrico, guitarra jazz, guitarra nylon, vibráfono, órgano, cuerdas, contrabajo y bajo eléctrico) son muestras de **FluidR3_GM** (Frank Wen), licencia [Creative Commons Attribution 3.0](https://creativecommons.org/licenses/by/3.0/), tomadas de [midi-js-soundfonts](https://github.com/gleitz/midi-js-soundfonts) de Benjamin Gleitzman. Se recortaron, se pasaron a mono y se dejó una nota cada tercera menor (`web/sonidos/`). La batería usa muestras de **GeneralUser GS** v2.0.3 de S. Christian Collins ([repositorio](https://github.com/mrbumpy409/GeneralUser-GS), licencia GeneralUser GS v2.0, que permite su uso y redistribución): kits Jazz, Brush y Standard, extraídos golpe a golpe con FluidSynth y convertidos a MP3 (`web/sonidos/bateria/`).

## Cómo se actualiza

Cada vez que se sube un cambio a la rama `main`, GitHub Actions:

1. Publica la carpeta `web/` en GitHub Pages: https://ggeorgetoledo-collab.github.io/Estudio-Guitarra/
2. Compila el APK de Android y lo deja en **Releases** como `EstudioGuitarra.apk`.

La app de Android muestra la página publicada, así que el contenido nuevo llega solo, sin reinstalar.
Si cambia la app en sí, al abrirla avisa que hay un APK nuevo y ofrece descargarlo.
La página guarda una copia y funciona sin conexión después de la primera vez.

## Carpetas

- `web/` — la página (un solo `index.html`), el modo sin conexión (`sw.js`) y los íconos.
- `android/` — la app de Android (WebView), en Java, sin dependencias externas.
- `.github/workflows/publicar.yml` — publicación automática.

## Primera vez

En el repositorio: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Firma del APK

El APK se firma siempre con la misma llave, para que cada versión nueva se instale encima de la anterior.
La llave no está en el repositorio: se guarda en dos secretos (**Settings → Secrets and variables → Actions → New repository secret**):

- `KEYSTORE_BASE64`: el archivo `estudio-guitarra.keystore` convertido a base64 (está en `estudio-guitarra.keystore.base64.txt`, entregado aparte).
- `KEYSTORE_PASSWORD`: la contraseña de la llave.

Guarda una copia del archivo de la llave: si se pierde, el siguiente APK no se podrá instalar encima del anterior (habría que desinstalar y volver a instalar).
