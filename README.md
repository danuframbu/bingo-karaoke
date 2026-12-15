# Bingo musical con karaoke

- `index.html`: página de jugadores (cartón en el celular). Este es el link que se comparte.
- `anfitrion-k7q2.html`: pantalla del anfitrión (armar partida, sorteo, cartones, verificación y karaoke). No compartir.

La pantalla del anfitrión se conecta con Spotify Premium (Web Playback SDK, login PKCE sin servidor) y trae letras sincronizadas desde LRCLIB.

## Frambu's Karaoke (aparte del bingo)

- `karaoke/`: pantalla de la anfitriona (fila de cantantes, tus listas de Spotify como "fiestas", controles y editor de letras).
- `karaoke/pantalla.html`: pantalla para la tele; se abre desde el botón «Abrir pantalla de la tele».
- Spotify: agregar `https://danuframbu.github.io/bingo-karaoke/karaoke/` en «Redirect URIs» de la app de Spotify.
- Las letras salen de LRCLIB; las corregidas se guardan en la compu (y se pueden bajar como copia).
