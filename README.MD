# 🌸 **@yuuka/baileys v1** — Modern WhatsApp Web API ala Yuuka

> _"Hai~! Yuuka di sini! ✨ Aku mau kenalin kamu ke dunia rahasia di balik WhatsApp.  
Dengan alat ini, kamu bisa ngobrol sama WhatsApp lewat kode, bikin bot, atau bikin fitur kreatif sendiri!"_ 💬

---

<div align="center">

![WhatsApp API](https://files.cloudkuimages.guru/images/I0EMd63T.jpg)
</div>

---

## 💎 **Kenapa Pilih @yuuka/baileys?**

Yuuka ngerti banget kalau kamu pengen sesuatu yang:
- 🚀 **Cepat & Modern** — Dibangun pakai TypeScript + teknologi kekinian.
- 🔧 **Fix Masalah Grup** — Perbaikan total `@lid` & `@jid` biar grup aman terkendali.
- 📱 **Multi-Device** — Satu akun, banyak perangkat? Bisa banget!
- 🔐 **Aman Total** — Enkripsi ujung-ke-ujung, rahasia terjaga.
- 📨 **Kirim Apa Saja** — Teks, gambar, video, polling, lokasi, dan lainnya.
- 🎯 **User Friendly** — API gampang dimengerti, bahkan pemula pun bisa.

---

## ⚠️ **Catatan Penting dari Yuuka**
Proyek ini **tidak ada hubungan resmi** dengan WhatsApp.  
Gunakan dengan bijak, jangan untuk spam atau pelanggaran aturan.  
Yuuka nggak mau kamu di-*ban*, jadi hati-hati ya~ 💖

---

## 📦 **Cara Instalasi**

### Versi Stabil (Rekomendasi)
```bash
npm install @yuuka/baileys
```

### Versi Edge (Fitur Terbaru)
```bash
npm install @yuuka/baileys@latest
# atau
yarn add @yuuka/baileys@latest
```

---

## 🚀 **Mulai Cepat (Quick Start)**

Yuuka punya contoh simpel supaya kamu langsung nyoba:

```javascript
const { default: makeWASocket, DisconnectReason, useMultiFileAuthState } = require('@yuuka/baileys')
const { Boom } = require('@hapi/boom')

async function startYuukaBot() {
    const { state, saveCreds } = await useMultiFileAuthState('auth_info_yuuka')

    const sock = makeWASocket({
        auth: state,
        printQRInTerminal: true,
        browser: ['@yuuka/baileys', 'Desktop', '1.0']
    })

    sock.ev.on('connection.update', ({ connection, lastDisconnect }) => {
        if(connection === 'close') {
            const shouldReconnect = (lastDisconnect?.error as Boom)?.output?.statusCode !== DisconnectReason.loggedOut
            console.log('⚠️ Koneksi putus:', lastDisconnect.error)
            if(shouldReconnect) startYuukaBot()
        } else if(connection === 'open') {
            console.log('✅ Terhubung ke WhatsApp!')
        }
    })

    sock.ev.on('messages.upsert', async ({ messages }) => {
        for (const m of messages) {
            if (!m.message) continue
            console.log('📩 Pesan baru:', m.message)
            await sock.sendMessage(m.key.remoteJid, { text: 'Hai, aku Yuuka Bot~ 🌸' })
        }
    })

    sock.ev.on('creds.update', saveCreds)
}

startYuukaBot()
```

💡 **Tips Yuuka**: Simpan `auth_info_yuuka` supaya nggak perlu scan QR tiap kali.

---

## 📚 **Fitur Lengkap**

| Fitur | Keterangan |
|-------|------------|
| 🔄 Multi-Device | Login di beberapa perangkat sekaligus |
| 📥 Download Media | Simpan gambar, video, audio dari chat |
| 🗳 Polling & Voting | Bikin polling interaktif |
| 📍 Kirim Lokasi | Kirim titik koordinat |
| 🖼 Kirim Media | Gambar, video, audio, dokumen |
| 🤖 Auto Reply | Balas pesan otomatis |
| 📋 Cek Status | Lihat status teman/grup |
| 🛡 Privasi | Atur last seen, read receipts, dll |
| 👥 Grup | Buat, edit, tambah/keluar anggota |

---

## 🎨 **Contoh Kirim Pesan**

### Teks Biasa
```javascript
await sock.sendMessage(jid, { text: 'Halo dari Yuuka Bot! 🌸' })
```

### Gambar dengan Caption
```javascript
await sock.sendMessage(jid, {
    image: { url: './foto.png' },
    caption: 'Foto cantik dari Yuuka 📸'
})
```

### Polling
```javascript
await sock.sendMessage(jid, {
    poll: {
        name: 'Makan apa hari ini?',
        values: ['🍜 Ramen', '🍣 Sushi', '🍛 Kare'],
        selectableCount: 1
    }
})
```

---

## 🛠 **Tips & Trik Yuuka**

1. **Jangan Spam** — WhatsApp bisa blokir akunmu.
2. **Gunakan Delay** — Beri jeda 2-3 detik antar pesan saat broadcast.
3. **Simpan Sesi** — Supaya login lebih cepat.
4. **Pantau Error** — Gunakan try-catch dan log.

---

## 📜 **Lisensi**
Proyek ini dirilis di bawah lisensi GPL-3.0.  
Kamu bebas mengembangkan, tapi tetap sertakan lisensi aslinya.

---

**Made with 💖 by Yuuka**  
_"Let's code with a smile~"_ 🌸

