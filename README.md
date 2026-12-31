<div align="center">

<img src="./assets/banner.png" alt="@duladev/baileys" width="100%" />

<br/>

# @duladev/baileys

**A fast, lightweight WhatsApp Web API for Node.js.**

[![npm](https://img.shields.io/npm/v/@duladev/baileys?style=flat-square&color=black&label=npm)](https://npmjs.com/package/@duladev/baileys)
[![version](https://img.shields.io/badge/version-v1.0.0-black?style=flat-square)](https://npmjs.com/package/@duladev/baileys)
[![downloads](https://img.shields.io/npm/dm/@duladev/baileys?style=flat-square&color=black)](https://npmjs.com/package/@duladev/baileys)
[![node](https://img.shields.io/badge/node-%E2%89%A518-black?style=flat-square&logo=node.js)](https://nodejs.org)
[![license](https://img.shields.io/badge/license-MIT-black?style=flat-square)](https://opensource.org/licenses/MIT)

[Install](#-install) · [Quick Start](#-quick-start) · [Features](#-features) · [Messages](#-messages) · [AI Rich](#-ai-rich-messages) · [Calls](#-calls) · [Credits](#-credits)

</div>

---

## ✨ Features

| | |
|---|---|
| 🆔 **Identity** | LID, phone number and username support |
| ⚡ **Performance** | Built for many sessions at once, low CPU and memory use |
| 📦 **Dependencies** | Zero runtime dependencies, no native or WebRTC builds |
| 📞 **Calls** | Audio and video calls, playlists, multi-call |
| 🧩 **Messages** | Buttons, carousels, widgets, polls, events, payments, AI rich |
| 🔊 **Sticker Audio** | Send stickers that play audio when tapped |
| 🗄️ **Sessions** | Multi-file, single-file, SQLite or MongoDB auth storage |
| 🚀 **Command Engine** | O(1) micro-command engine, multi-session & plugin ready |

Made by **@DulaDev** · Package: [npmjs.com/package/@duladev/baileys](https://npmjs.com/package/@duladev/baileys)

> v1.0.0 Update: **First DulaDev release. Fast, stable and ready to build something amazing!** 🚀

---

## 📥 Install

Requires **Node.js 18+** and **FFmpeg**. Calls also need `ffprobe` available in `PATH`.

```bash
npm install @duladev/baileys
```

```json
{
  "dependencies": {
    "@duladev/baileys": "v1.0.0"
  }
}
```

---

## 🚀 Quick Start

A complete bot that links by QR or pairing code and answers `!ping`.

```javascript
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

**How to link**

| Method | Steps |
|---|---|
| QR code | Leave `PHONE_NUMBER` empty, then scan from *Linked devices → Link a device* |
| Pairing code | Set `PHONE_NUMBER`, choose *Link with phone number instead*, enter the code |
| Custom code | Set `PAIR_CODE` to any 8 characters (empty = random) |

> Your login is stored in `./session`. Keep it private and out of git.

### ⚙️ Socket options

| Option | Default | What it does |
|---|---|---|
| `auth` | – | **Required.** The `state` from an auth helper |
| `performanceMode` | `'balanced'` | `'balanced'`, `'high'`, `'low-memory'`, or `'nano'` |
| `browser` | `Browsers.macOS('Chrome')` | Device name in *Linked devices* |
| `printQRInTerminal` | `false` | Print each QR in the terminal |
| `syncFullHistory` | `true` | Set `false` for lighter bots |
| `markOnlineOnConnect` | `true` | Set `false` to keep notifications on your phone |
| `connectTimeoutMs` | `20000` | Opening handshake timeout |
| `keepAliveIntervalMs` | `30000` | Ping interval |
| `logger` | built-in | Any pino-style logger |

---

## 🚀 Command Engine

```javascript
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

---

## 🗄️ Session storage

```javascript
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

| Code | Reason | Do this |
|---|---|---|
| `401` | `loggedOut` | Delete the session and link again |
| `440` | `connectionReplaced` | Do **not** reconnect |
| `515` | `restartRequired` | Normal after pairing, reconnect |
| `428` / `408` | `connectionClosed` / `connectionLost` | Network drop, reconnect |
| `500` | `badSession` | Reconnect |

---

## 💬 Messages

```javascript
await sock.sendMessage(jid, { text: 'Hello there!' })

await sock.sendMessage(jid, {
  text: 'Hi @94771234567',
  mentions: ['94771234567@s.whatsapp.net']
}, { quoted: m })

await sock.sendMessage(jid, { react: { text: '👍', key: m.key } })

await sock.sendMessage(jid, { image: { url: './photo.jpg' }, caption: 'Nice view' })
await sock.sendMessage(jid, { video: { url: './clip.mp4' }, caption: 'Clip' })
await sock.sendMessage(jid, { audio: { url: './voice.ogg' }, ptt: true })
await sock.sendMessage(jid, { document: { url: './file.pdf' }, mimetype: 'application/pdf', fileName: 'file.pdf' })
await sock.sendMessage(jid, { sticker: { url: './sticker.webp' } })
```

### Polls

```javascript
await sock.poll()
  .name('Favorite language?')
  .options(['JavaScript', 'Python', 'Rust'])
  .multiSelect(1)
  .send(jid)
```

---

## 🎛️ Interactive Messages

```javascript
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

```javascript
await sock.sendMessage(jid, {
  text: 'Check out our new arrivals:',
  footer: 'DulaDev',
  cards: [
    { image: { url: './item-a.jpg' }, title: 'Item A', caption: 'New in stock', nativeFlow: [{ text: 'View', id: 'view_a' }] },
    { video: { url: './item-b.mp4' }, title: 'Item B', caption: 'Limited edition', nativeFlow: [{ text: 'View', id: 'view_b' }] }
  ]
})
```

---

## 🤖 AI Rich Messages

```javascript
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

---

## 🔊 Sticker Audio

```javascript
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

---

## 📞 Calls

Calls need `ffmpeg` and `ffprobe` in `PATH`.

```javascript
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

---

## 🙏 Credits

This library is built on the original **[Baileys](https://github.com/WhiskeySockets/Baileys)** by **[@WhiskeySockets](https://github.com/WhiskeySockets)**.

Thanks to the Baileys maintainers and contributors:
[purpshell](https://github.com/purpshell) · [jlucaso1](https://github.com/jlucaso1) · [adiwajshing](https://github.com/adiwajshing)

Protocol Buffer definitions come from [`wa-proto`](https://github.com/wppconnect-team/wa-proto) by [WPP Connect](https://github.com/wppconnect-team).

Modified and maintained by **DulaDev**.

---

## 📄 License

MIT © DulaDev. See [LICENSE](https://opensource.org/licenses/MIT).

## 📞 Contact

**@DulaDev**

<div align="center">

<img src="./assets/banner.png" alt="" width="60%" />

<sub>🚀 DulaDev Baileys is Ready · Let's Build Something Amazing! 🔥</sub>

</div>