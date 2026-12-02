# Bot plantilla para Chaty

Bot mini con el mismo esquema de un bot de WhatsApp (Baileys): conexión, vinculación por código, comandos en `/commands`.

## Descargar
En GitHub toca **Code → Download ZIP**, o en Termux: `git clone https://github.com/LyonOFC/chaty-bot-template.git`. La librería `chaty-bails` se instala sola con `npm install` (viene de `github.com/LyonOFC/chaty-bails`).

## Probar
1. Edita `config.js` (nombre, prefijo, tu número de Chaty en `owner` y `phoneNumber`).
2. `npm install` y `npm start`.
3. Aparece **CHAT-BOTS** y te llega un aviso del chat oficial de Chaty: escribe ese código ahí mismo. Cuando conecte, escribe `.menu`. (Para desvincular: escribe `desvincular` en ese chat.)

## Crear un comando
Copia `commands/eco.js`, cambia `name`, `desc` y `run`. Se carga solo. `owner: true` lo limita al dueño.

## Subirlo
- A GitHub: sube todo menos `session/` y `node_modules/` (ya están en `.gitignore`), y luego impórtalo en el hosting.
- La carpeta `libs/chaty-bails` es una copia de la librería; si un día la subes a npm, cambia en `package.json` la dependencia por `"@whiskeysockets/baileys": "npm:chaty-bails@^1.0.0"` y borra `libs/`.

## Servidor
El bot necesita la API: `CHATY_BAILS_SERVER=https://TU-PROYECTO.vercel.app npm start` (ver `api-server/README.md`).
