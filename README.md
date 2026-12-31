<div align="center">

<img src="https://raw.githubusercontent.com/PODDAe/-duladev-baileys/refs/heads/main/asset/banner.png" alt="DulaDev Baileys banner" width="100%" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24,30&height=120&section=header&text=DulaDev%20Baileys&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Connect%20%C2%B7%20Build%20%C2%B7%20Automate&descAlignY=58&descSize=16" width="100%" />

<a href="https://npmjs.com/package/@duladev/baileys">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2600&pause=900&color=25D366&center=true&vCenter=true&width=720&lines=A+fast%2C+lightweight+WhatsApp+Web+API;Zero+Dependencies+%C2%B7+Multi-Session+Ready;Buttons+%C2%B7+Carousel+%C2%B7+AI+Rich+Messages;Audio+%26+Video+Calls+%C2%B7+Sticker+Audio;Built+by+DulaDev+%F0%9F%94%A5" alt="Typing animation" />
</a>

<br/>

[![npm version](https://img.shields.io/npm/v/%40duladev%2Fbaileys?style=for-the-badge&color=25D366&label=npm)](https://www.npmjs.com/package/@duladev/baileys)
[![npm downloads](https://img.shields.io/npm/dm/%40duladev%2Fbaileys?style=for-the-badge&color=purple)](https://www.npmjs.com/package/@duladev/baileys)
[![GitHub](https://img.shields.io/badge/GitHub-DulaDev-181717?style=for-the-badge&logo=github)](https://github.com/PODDAe)
[![Node](https://img.shields.io/badge/Node-%3E%3D18-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<br/>

[Installation](#-installation) · [Quick Start](#-quick-start) · [Features](#-features) · [Messages](#-messages) · [AI Rich](#-ai-rich-messages) · [Calls](#-calls) · [Credits](#-credits--acknowledgements)

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12,20,24&height=4" width="100%" />

</div>

> [!IMPORTANT]
> **Unofficial community project.** This package is a modified distribution built on the work of the Baileys project and its contributors. It is not affiliated with, endorsed by, or an official product of WhatsApp or Meta. Keep the original notices and attribution when redistributing.

> Based on [@dnuzi/baileys](https://npmjs.com/package/@dnuzi/baileys) by **DanuZz** · Modified by **DulaDev**

---

## ✨ About

**`@duladev/baileys`** is a DulaDev-customized package in the Baileys ecosystem for interacting with WhatsApp Web through a Node.js application.

This project carries forward upstream work and incorporates DulaDev's own modifications. It is intended for developers who want to build personal automation, learning projects, and messaging integrations while keeping the codebase understandable and maintainable.

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=3000&pause=1000&color=A855F7&center=true&vCenter=true&width=600&lines=npm+install+%40duladev%2Fbaileys;npm+install+%40duladev%2Fbaileys;npm+install+%40duladev%2Fbaileys" alt="Install animation" />

</div>

---

## 🚀 Features

| | |
|---|---|
| 🆔 **Identity** | LID, phone number and username support |
| ⚡ **Performance** | Built for many sessions at once, low CPU and memory use |
| 📦 **Dependencies** | Zero runtime dependencies, no native or WebRTC builds |
| 📞 **Calls** | Audio and video calls, playlists, multi-call |
| 🧩 **Messages** | Buttons, carousels, widgets, polls, events, payments, AI rich |
| 🔊 **Sticker Audio** | Send stickers that play audio when tapped |
| 🗄️ **Sessions** | Multi-file, single-file, SQLite or MongoDB auth storage |
| 🚀 **Command Engine** | O(1) micro-command engine, multi-session and plugin ready |
| 📊 **Console Stats** | Live uptime, CPU and RAM usage on startup |

> v1.0.0 Update: **First DulaDev release. Fast, stable and ready to build something amazing!** 🔥

---

## 📦 Installation

Requires **Node.js 18+** and **FFmpeg**. Calls also need `ffprobe` in `PATH`.

```bash
npm install @duladev/baileys
```

```bash
yarn add @duladev/baileys
```

```bash
pnpm add @duladev/baileys
```

```json
{
  "dependencies": {
    "@duladev/baileys": "v1.0.0"
  }
}
```

---

## ⚡ Quick Start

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
        return console.log('Logged out. Delete ./session and run again.')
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
| QR code | Leave `PHONE_NUMBER` empty, then scan from *Linked devices, Link a device* |
| Pairing code | Set `PHONE_NUMBER`, choose *Link with phone number instead*, enter the code |
| Custom code | Set `PAIR_CODE` to any 8 characters, empty means random |

> [!TIP]
> Treat the session directory as private application data. Never upload session credentials, pairing codes, or authentication files to a public repository.

### ⚙️ Socket options

| Option | Default | What it does |
|---|---|---|
| `auth` | - | **Required.** The `state` from an auth helper |
| `performanceMode` | `'balanced'` | `'balanced'`, `'high'`, `'low-memory'`, or `'nano'` |
| `browser` | `Browsers.macOS('Chrome')` | Device name in *Linked devices* |
| `printQRInTerminal` | `false` | Print each QR in the terminal |
| `syncFullHistory` | `true` | Set `false` for lighter bots |
| `markOnlineOnConnect` | `true` | Set `false` to keep notifications on your phone |
| `connectTimeoutMs` | `20000` | Opening handshake timeout |
| `keepAliveIntervalMs` | `30000` | Ping interval |
| `logger` | Built-in | Any pino-style logger |

---

## 🚀 Command Engine

```javascript
import { createCommandEngine } from '@duladev/baileys'

const engine = createCommandEngine({
  prefixes: ['.', '!', '/'],
  owners: ['94771234567']
})

engine.commands({
  ping: (ctx) => ctx.reply(`Pong! (${ctx.pingMs}ms)`),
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

## 🗄️ Session Storage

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

## 🧭 Documentation

- [npm package page](https://www.npmjs.com/package/@duladev/baileys)
- [DulaDev GitHub profile](https://github.com/PODDAe)
- [Upstream Baileys repository](https://github.com/WhiskeySockets/Baileys)

> Baileys APIs can change between versions, so check compatibility before copying code written for a different major release.

## 🛠️ Development

```bash
git clone https://github.com/PODDAe/-duladev-baileys.git
cd -duladev-baileys
npm install
npm run
```

## 🔐 Responsible Use

- Use this library only with accounts and devices you are authorized to connect.
- Follow WhatsApp's terms, applicable laws, and the rules of any service you integrate.
- Do not use the project for spam, harassment, impersonation, or unauthorized access.
- Protect authentication data and never share private session files.
- Build rate limits, error handling, and user consent into applications that send messages.

## 🤝 Contributing

1. Fork the repository.
2. Create a focused feature branch.
3. Test your changes against the package's supported Node.js version.
4. Submit a pull request with a clear explanation of the change.

Please preserve upstream notices and all existing contributor credits.

---

## 💙 Credits & Acknowledgements

DulaDev Baileys would not exist without the work of the original project and the wider open-source community.

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2800&pause=900&color=FF69B4&center=true&vCenter=true&width=650&lines=Special+Thanks+to+DanuZz+%F0%9F%99%8F;Thank+you+WhiskeySockets+%2F+Baileys;Thank+you+WPPConnect+%2F+wa-proto" alt="Credits animation" />

</div>

| Project / Contributor | Acknowledgement |
|---|---|
| **DanuZz** | 💙 **Special thanks** for the DanuZz Baileys-based work used as a foundation for this modification. Thank you for the hard work, features and inspiration that made this possible. |
| **WhiskeySockets / Baileys** | Upstream Baileys project and its maintainers and contributors. |
| **WPPConnect / wa-proto** | Protocol-related ecosystem work and contributions. |
| **adiwajshing and other contributors** | Earlier Baileys ecosystem contributions and related open-source work. |
| **DulaDev** | Modifications, packaging, maintenance, and project presentation in this distribution. |

### Original references

- DanuZz GitHub: https://github.com/dnuzi
- DanuZz website: https://danuz.top
- DanuZz npm package: https://www.npmjs.com/package/@dnuzi/baileys
- Upstream Baileys: https://github.com/WhiskeySockets/Baileys
- WPPConnect: https://github.com/wppconnect-team/wa-proto

> Attribution note: this project is a modification and redistribution, not a claim of original ownership over the upstream Baileys code. Please retain the applicable license files, copyright notices, and third-party credits from the source distribution.

---

## 📄 License

This repository's license is provided in the [`LICENSE`](LICENSE) file. Review the licenses and notices of all upstream components and dependencies before redistributing a modified build.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24,30&height=110&section=footer&text=DulaDev&fontSize=32&fontColor=ffffff&animation=fadeIn&fontAlignY=65&desc=Code.%20Create.%20Conquer.&descAlignY=85&descSize=14" width="100%" />

**Code. Create. Conquer.**

Made with care by **DulaDev** and the open-source community.

<sub>Not affiliated with WhatsApp or Meta.</sub>

</div>
