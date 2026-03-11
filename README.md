# MesinCoding — Company Profile (statis)

Situs ini adalah _company profile_ statis untuk usaha jual/beli mesin coding (workstation, server, rig). Tema: dark mode + liquid glass. Dibangun dengan Tailwind CSS via CDN sehingga tidak memerlukan build step.

Cara menjalankan secara lokal:

1. Buka folder proyek.
2. Klik dua kali `index.html` atau buka dengan browser.

Contoh membuka dari PowerShell (Windows):

```powershell
# Dari folder proyek
Start-Process index.html
```

Catatan dan opsi tambahan:


Jika ingin perubahan (mis. menambah halaman produk terpisah, sistem listing dinamis, atau integrasi backend), beri tahu saya fitur mana yang diutamakan.

## Integrasi Chatbot

Saya menambahkan widget chatbot ringan ke `index.html` (pojok kanan-bawah). Fitur bawaan:

- UI chat yang menyimpan riwayat di `localStorage`.
- Fallback jawaban lokal berbasis keyword jika belum ada backend.
- Opsi integrasi ke endpoint backend Anda (set `CHATBOT_API_URL` di bagian skrip chat di `index.html`).

Cara menghubungkan ke backend sederhana:

1. Buka `index.html` dan cari bagian skrip chatbot (di bawah halaman). Isi variabel `CHATBOT_API_URL` dengan URL endpoint Anda.

2. Endpoint backend diharapkan menerima POST JSON dengan shape:

```json
{
	"message": "pesan pengguna",
	"history": [ {"role":"user","content":"..."}, {"role":"bot","content":"..."} ]
}
```

Dan harus merespons JSON:

```json
{ "reply": "Teks balasan dari bot" }
```

Contoh server Node (Express) sederhana yang meneruskan ke OpenAI (isi API key sendiri):

```js
// contoh minimal — jangan commit API key ke repo
const express = require('express');
const fetch = require('node-fetch');
const app = express();
app.use(express.json());

app.post('/chat', async (req, res) => {
	const { message, history } = req.body;
	// buat panggilan ke penyedia LLM Anda di sini, lalu kirim balik {reply: '...'}
	// contoh pseudocode untuk OpenAI:
	// const r = await fetch('https://api.openai.com/v1/chat/completions', { ... })
	// const data = await r.json();
	// res.json({ reply: data.choices[0].message.content });

	// untuk demo, balas sederhana:
	res.json({ reply: 'Terima kasih, kami akan menindaklanjuti pertanyaan Anda.' });
});

app.listen(3000);
```

Jika ingin, saya dapat:
- Menambahkan integrasi contoh lengkap ke OpenAI (dengan instruksi menaruh key di env).
- Menghubungkan form kontak untuk mengirim transkrip chat ke email.
- Menambahkan UI setting untuk memasukkan endpoint di runtime.

Beritahu opsi mana yang Anda pilih dan saya akan teruskan perubahan.