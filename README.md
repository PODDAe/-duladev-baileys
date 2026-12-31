::: {align="center"}
`<img src="./assets/banner.png" alt="@duladev/baileys" width="100%" />`{=html}

`<br/>`{=html}

# [@duladev/baileys]{style="color:#55B8FF;"}

### A fast, lightweight WhatsApp Web API for Node.js.

```{=html}
<p>
```
`<a href="https://npmjs.com/package/@duladev/baileys">`{=html}`<img src="https://img.shields.io/npm/v/@duladev/baileys?style=for-the-badge&color=2563eb&label=npm" alt="npm version">`{=html}`</a>`{=html}
`<a href="https://npmjs.com/package/@duladev/baileys">`{=html}`<img src="https://img.shields.io/npm/dm/@duladev/baileys?style=for-the-badge&color=7c3aed&label=downloads" alt="npm downloads">`{=html}`</a>`{=html}
`<img src="https://img.shields.io/badge/Node.js-18%2B-16a34a?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js 18+">`{=html}
`<img src="https://img.shields.io/badge/license-MIT-64748b?style=for-the-badge" alt="MIT license">`{=html}
```{=html}
</p>
```
**Built for developers. Tuned for performance. Maintained by DulaDev.**

[Installation](#-installation) · [Quick Start](#-quick-start) ·
[Features](#-features) · [Command Engine](#-command-engine) ·
[Documentation](#-documentation) · [Credits](#-credits)
:::

------------------------------------------------------------------------

> Based on [@dnuzi/baileys](https://npmjs.com/package/@dnuzi/baileys) by
> DanuZz · Modified and maintained by **DulaDev**.

## ✨ Features

```{=html}
<table>
```
```{=html}
<tr>
```
```{=html}
<td width="50%" valign="top">
```
### 🆔 Identity

LID, phone number and username support.

### ⚡ Performance

Designed for multiple sessions with low CPU and memory usage.

### 📦 Lightweight

Zero runtime dependencies; no native or WebRTC builds.

### 📞 Calls

Audio and video calls, playlists and multi-call support.

```{=html}
</td>
```
```{=html}
<td width="50%" valign="top">
```
### 🧩 Rich Messages

Buttons, carousels, widgets, polls, events, payments and AI Rich
messages.

### 🔊 Sticker Audio

Send stickers that play audio when tapped.

### 🗄️ Session Storage

Multi-file, single-file, SQLite or MongoDB authentication storage.

### 🚀 Command Engine

O(1) micro-command engine, multi-session and plugin ready.

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
</table>
```
::: {align="center"}
**Made by [@DulaDev](https://npmjs.com/package/@duladev/baileys)**

`v1.0.0` · First DulaDev release
:::

------------------------------------------------------------------------

## 📥 Installation

### Requirements

-   Node.js **18 or newer**
-   FFmpeg
-   `ffprobe` available in `PATH` (required for calls)

### Install from npm

``` bash
npm install @duladev/baileys
```

### package.json

``` json
{
  "dependencies": {
    "@duladev/baileys": "v1.0.0"
  }
}
```

------------------------------------------------------------------------

## 🚀 Quick Start

A starter bot that connects using a QR code or pairing code and responds
to `!ping`.

``` javascript
import makeWASocket, {
  useMultiFileAuthState,
  DisconnectReason,
  extractMessageContent
} from '@duladev/baileys'

const PHONE_NUMBER = '' // e.g. '94771234567' to use a pairing code
const PAIR_CODE = ''    // optional custom 8-character code

const start = async () => {
  const { state, saveCreds } = await useMultiFileAuthState('./session')

  const sock = makeWASocket({
    auth: state,
    printQRInTerminal: !PHONE_NUMBER,
    syncFullHistory: false
  })

  sock.ev.on('creds.update', saveCreds)

  let pairingRequested = false
  sock.ev.on('connection.update', async ({ connection, lastDisconnect, qr }) => {
    if (qr && PHONE_NUMBER && !pairingRequested) {
      pairingRequested = true
      try {
        console.log('Pairing code:', await sock.requestPairingCode(PHONE_NUMBER, PAIR_CODE || undefined))
      } catch (err) {
        console.error('Could not request a pairing code:', err.message)
      }
    }

    if (connection === 'open') console.log('Connected as', sock.user?.id)

    if (connection === 'close') {
      const code = lastDisconnect?.error?.output?.statusCode
      if (code === DisconnectReason.loggedOut) {
        return console.log('Logged out. Delete ./session and run again to link a new device.')
      }
      if (code === DisconnectReason.connectionReplaced) {
        return console.log('This session was opened somewhere else. Not reconnecting.')
      }
      console.log(`Connection closed (${code}), reconnecting...`)
      setTimeout(start, 1000)
    }
  })

  sock.ev.on('messages.upsert', async ({ messages, type }) => {
    if (type !== 'notify') return
    for (const m of messages) {
      if (m.key.fromMe || !m.message) continue
      const content = extractMessageContent(m.message)
      const text = content?.conversation || content?.extendedTextMessage?.text
      if (text === '!ping') {
        await sock.sendMessage(m.key.remoteJid, { text: 'pong' }, { quoted: m }).catch(console.error)
      }
    }
  })
}

start()
```

### Choose a connection method

  -----------------------------------------------------------------------
  Method                              What to do
  ----------------------------------- -----------------------------------
  QR code                             Leave `PHONE_NUMBER` empty, then
                                      scan from **Linked devices → Link a
                                      device**.

  Pairing code                        Set `PHONE_NUMBER`, choose **Link
                                      with phone number instead**, then
                                      enter the code.

  Custom code                         Set `PAIR_CODE` to an 8-character
                                      code. Leave it empty to use a
                                      random code.
  -----------------------------------------------------------------------

> \[!IMPORTANT\] Your login credentials are stored in `./session`. Keep
> this folder private and never commit it to Git.

### ⚙️ Socket options

  ----------------------------------------------------------------------------
  Option                  Default                      Description
  ----------------------- ---------------------------- -----------------------
  `auth`                  --                           **Required.** The state
                                                       returned by an auth
                                                       helper.

  `performanceMode`       `'balanced'`                 `'balanced'`, `'high'`,
                                                       `'low-memory'` or
                                                       `'nano'`.

  `browser`               `Browsers.macOS('Chrome')`   Device name shown in
                                                       Linked devices.

  `printQRInTerminal`     `false`                      Print each QR code in
                                                       the terminal.

  `syncFullHistory`       `true`                       Set to `false` for
                                                       lighter bots.

  `markOnlineOnConnect`   `true`                       Set to `false` to keep
                                                       notifications on your
                                                       phone.

  `connectTimeoutMs`      `20000`                      Opening handshake
                                                       timeout.

  `keepAliveIntervalMs`   `30000`                      Ping interval.

  `logger`                built-in                     Any pino-style logger.
  ----------------------------------------------------------------------------

------------------------------------------------------------------------

## 🚀 Command Engine

Create a command engine with prefixes, owner checks, aliases and
cooldowns.

``` javascript
import makeWASocket, { createCommandEngine } from '@duladev/baileys'

const engine = createCommandEngine({
  prefixes: ['.', '!', '/'],
  owners: ['94771234567']
})

engine.commands({
  ping: (ctx) => ctx.reply(`🏓 Pong! (${ctx.pingMs}ms)`),
  menu: {
    aliases: ['help', 'm'],
    cooldown: '3s',
    run: (ctx) => ctx.reply(ctx.menu())
  }
})

await engine.loadPlugins('./plugins', { watch: true })
engine.attach(sock, { sessionId: 'user_1' })
```

------------------------------------------------------------------------

## 🗄️ Session Storage

Choose the authentication storage approach that fits your project.

``` javascript
import {
  useMultiFileAuthState,
  useSingleFileAuthState,
  useSqliteAuthState,
  useMongoDBAuthState
} from '@duladev/baileys'

const multi  = await useMultiFileAuthState('./session')
const single = await useSingleFileAuthState('./session.json')
const sqlite = await useSqliteAuthState({ dbPath: './session.db' })
const mongo  = await useMongoDBAuthState({ url: 'mongodb://localhost:27017' })
```

### 🔌 Disconnect reasons

  -----------------------------------------------------------------------
  Code                    Reason                  Recommended action
  ----------------------- ----------------------- -----------------------
  `401`                   `loggedOut`             Delete the session and
                                                  link again.

  `440`                   `connectionReplaced`    Do **not** reconnect.

  `515`                   `restartRequired`       Normal after pairing;
                                                  reconnect.

  `428` / `408`           `connectionClosed` /    Check the network;
                          `connectionLost`        reconnect.

  `500`                   `badSession`            Reconnect.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 💬 Messages

### Send text

``` javascript
await sock.sendMessage(jid, { text: 'Hello there!' })
```

### Mentions and quoted messages

``` javascript
await sock.sendMessage(jid, {
  text: 'Hi @94771234567',
  mentions: ['94771234567@s.whatsapp.net']
}, { quoted: m })
```

### Reactions and media

``` javascript
await sock.sendMessage(jid, { react: { text: '👍', key: m.key } })

await sock.sendMessage(jid, { image: { url: './photo.jpg' }, caption: 'Nice view' })
await sock.sendMessage(jid, { video: { url: './clip.mp4' }, caption: 'Clip' })
await sock.sendMessage(jid, { audio: { url: './voice.ogg' }, ptt: true })
await sock.sendMessage(jid, {
  document: { url: './file.pdf' },
  mimetype: 'application/pdf',
  fileName: 'file.pdf'
})
await sock.sendMessage(jid, { sticker: { url: './sticker.webp' } })
```

### Polls

``` javascript
await sock.poll()
  .name('Favorite language?')
  .options(['JavaScript', 'Python', 'Rust'])
  .multiSelect(1)
  .send(jid)
```

------------------------------------------------------------------------

## 🎛️ Interactive Messages

Send native-flow actions such as replies, calls, copy actions and links.

``` javascript
await sock.sendMessage(jid, {
  text: 'Choose one:',
  footer: 'DulaDev',
  nativeFlow: [
    { text: '👋🏻 Yes', id: 'yes_1' },
    { text: '📞 Call', call: '94771234567' },
    { text: '📋 Copy', copy: 'PROMO123' },
    { text: '🌐 Source', url: 'https://example.com' }
  ]
})
```

### Carousel

``` javascript
await sock.sendMessage(jid, {
  text: 'Check out our new arrivals:',
  footer: 'DulaDev',
  cards: [
    {
      image: { url: './item-a.jpg' },
      title: 'Item A',
      caption: 'New in stock',
      nativeFlow: [{ text: 'View', id: 'view_a' }]
    },
    {
      video: { url: './item-b.mp4' },
      title: 'Item B',
      caption: 'Limited edition',
      nativeFlow: [{ text: 'View', id: 'view_b' }]
    }
  ]
})
```

------------------------------------------------------------------------

## 🤖 AI Rich Messages

Build rich messages with text, images, code, tables, sources, tips and
suggestions.

``` javascript
await sock.aiRich()
  .setTitle('Ai Rich Message')
  .addText('[HyperLink](https://example.com)\nCitation [](https://example.com)')
  .addImage('https://example.com/image.png')
  .addCode('javascript', `console.log('Hello World')`)
  .addTable([
    ['Name', 'DulaDev'],
    ['Bio', 'Im developer'],
    ['Age', '67']
  ])
  .addSource([['https://example.com/favicon.ico', 'https://example.com', 'Source']])
  .addTip('Tip Text')
  .addSuggest(['Continue', 'Cancel'])
  .send(jid, { quoted: m })
```

------------------------------------------------------------------------

## 🔊 Sticker Audio

Send video or image stickers with audio.

``` javascript
await sock.sendStickerAudio(jid, {
  video: { url: './clip.mp4' },
  packname: 'My Pack',
  author: 'DulaDev'
})

await sock.sendStickerAudio(jid, {
  image: { url: './photo.jpg' },
  audio: { url: './sound.mp3' },
  packname: 'Sound Stickers',
  author: 'DulaDev',
  emojis: ['🔊']
})
```

------------------------------------------------------------------------

## 📞 Calls

Calls require **FFmpeg** and **ffprobe** to be available in `PATH`.

``` javascript
import Voip from '@duladev/baileys/voip'

const voip = new Voip(sock, {
  ffprobePath: 'ffprobe',
  voipLogLevel: 'warn',
  tmpDir: './tmp',
  maxConcurrentCalls: 1
})

const call = await voip.call('94771234567', './song.mp3')
await call.hangup()

await voip.call('94771234567', './clip.mp4', '720p') // video call
```

------------------------------------------------------------------------

## 🙏 Credits

This library is built on the original
**[Baileys](https://github.com/WhiskeySockets/Baileys)** by
**[@WhiskeySockets](https://github.com/WhiskeySockets)**.

### 💙 Special Thanks

> Special thanks to **[@DanuZz](https://danuzz.movanest.xyz)**.
>
> This project is a modified version based on his work on
> **[@dnuzi/baileys](https://npmjs.com/package/@dnuzi/baileys)**.
>
> Thank you for the hard work, features and inspiration that made this
> possible. 🙏🔥

Thanks to the Baileys maintainers and contributors:

[purpshell](https://github.com/purpshell) ·
[jlucaso1](https://github.com/jlucaso1) ·
[adiwajshing](https://github.com/adiwajshing)

Protocol Buffer definitions come from
[`wa-proto`](https://github.com/wppconnect-team/wa-proto) by WPP
Connect.

**Modified and maintained by DulaDev.**

------------------------------------------------------------------------

## 📄 License

MIT © DulaDev. See the [MIT
License](https://opensource.org/licenses/MIT).

## 📞 Contact

**[@DulaDev](https://npmjs.com/package/@duladev/baileys)**

------------------------------------------------------------------------

::: {align="center"}
`<img src="./assets/banner.png" alt="@duladev/baileys" width="60%" />`{=html}

### 🚀 DulaDev Baileys is Ready

**Let's Build Something Amazing!** 🔥

`<sub>`{=html}Code. Create. Conquer. · Powered by DulaDev`</sub>`{=html}
:::
