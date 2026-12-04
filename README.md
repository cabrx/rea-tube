# REA TUBE

Página para descargar vídeos de YouTube (y de otras webs que soporte yt-dlp) desde cualquier ordenador, sin instalar nada. Es gratis.

**Página:** https://raulcabrejasvillarreal-web.github.io/rea-tube/

- **Descargar WAV**: solo el audio, en WAV.
- **Descargar MP4**: el vídeo en la máxima calidad disponible.

## Cómo funciona

1. Pegas el enlace en la página y pulsas un botón.
2. La página lanza el workflow `.github/workflows/descargar.yml` en GitHub Actions, que descarga el vídeo con yt-dlp y ffmpeg.
3. El archivo se sube a la release **descargas** del repositorio y aparece en la página con el botón «Descargar».

## Usarlo en otro ordenador

Abre la página, pulsa el engranaje y pega un token de GitHub. Para crearlo:
*Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token*, con acceso solo a `rea-tube` y los permisos **Actions: Read and write** y **Contents: Read and write**.

## Avisos

- El token se guarda solo en el navegador donde lo pegas. En un ordenador compartido, usa «Olvidar token» al terminar.
- El repositorio es público: cualquiera que tenga el enlace de un archivo puede bajarlo. Bórralos desde la página cuando ya los tengas.
- Cada descarga tarda 1-2 minutos. El límite por archivo es de 2 GB.
- Si YouTube bloquea las descargas («Sign in to confirm you're not a bot»), añade tus cookies de YouTube (`cookies.txt`, formato Netscape) como secreto `YT_COOKIES` en *Settings → Secrets and variables → Actions*. Mejor con una cuenta secundaria.
