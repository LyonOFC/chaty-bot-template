# Bot plantilla (estilo WhatsApp) para Chaty

Es un bot normal de Baileys, como cualquiera que ya hayas visto para WhatsApp: conexión con código de vinculación, manejador de comandos y comandos en `/commands`. Para que funcione en **Chaty** solo cambia la dependencia (el código del bot no se toca).

## Usarlo
1. Edita `config.js` (nombre, prefijo, tu número de Chaty en `owner` y `phoneNumber`).
2. Conviértelo a Chaty (una sola vez):
   ```
   npm run chaty
   ```
   Eso cambia `@whiskeysockets/baileys` por `chaty-bails` en el `package.json` e instala todo.
3. `npm start`. Aparece **CHAT-BOTS** y te llega un aviso del chat oficial de Chaty: en Chaty abre **Dispositivos vinculados** (o escribe el código en ese chat) y listo.
4. Escribe `.menu` en Chaty.

Funciona en cualquier servidor que tenga Node 18+: tu PC, Termux, Railway, Render, un VPS… Para volver al bot original de WhatsApp: `node swap.js --undo` y `npm install`.

## Crear un comando
Copia `commands/eco.js`, cambia `name`, `desc` y `run`. Se carga solo. `owner: true` lo limita al dueño.

## Qué admite Chaty
Texto, fotos y stickers, citar, editar, borrar y leer grupos. Video, audio, documentos y reacciones todavía no existen en Chaty: `chaty-bails` los convierte en un texto o los ignora, sin romper tu bot.
