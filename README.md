# StudioAI

Antarmuka web berbahasa Indonesia untuk menyusun lirik, tag gaya, dan skor simbolik ABC dengan alur kerja **YuE2**, dihosting di **GitHub Pages**.

Halaman ini statis. Tanpa server, StudioAI menyimpan draf, memutar pratinjau skor ABC, dan mengekspor permintaan YuE2. Untuk menghasilkan **suara**, hubungkan ke server YuE2 yang berjalan di GPU (lihat [Menyambungkan server YuE2](#menyambungkan-server-yue2)).

> Hasil YuE2 hanya boleh dipakai untuk keperluan **nonkomersial** (CC BY-NC 4.0). Baca [Atribusi dan lisensi](#atribusi-dan-lisensi) sebelum membagikan atau menjual apa pun.

## Fitur

| Mode | Yang bisa dilakukan |
|---|---|
| Tanpa server | Menyusun judul, tag gaya, dan lirik. Menyunting skor ABC dengan notasi dan putaran di browser. Menyimpan draf ke pustaka lagu (localStorage). Mengunduh `.json` (permintaan YuE2) dan `.abc`. |
| Dengan server YuE2 | Semua di atas, ditambah **Buat Lagu** (audio dirender server), **Rencanakan saja** (YuE2 menyusun skor ABC untuk Anda sunting), dan pemutaran audio di pustaka. |

Pilihan `cot`:

- `full`: YuE2 merencanakan melodi dan akor, lalu merender lagu.
- `melody`: mengikuti melodi dari skor ABC Anda (untuk cover). Simbol akor dihapus otomatis.
- `off`: generasi langsung tanpa skor.

Skor ABC bersifat **opsional**. Kolom ABC baru dikirim bila kotak "Pakai skor ABC ini" dicentang. Dibiarkan kosong, YuE2 merencanakan skornya sendiri.

## Struktur repo

```
index.html                          halaman utama
vendor/
  abcjs-basic-min.js                abcjs 6.4.4 (MIT)
  abcjs-LICENSE.md
  soundfonts/FluidR3_GM/
    LICENSE.txt
    acoustic_grand_piano-mp3/       88 nada piano (A0 sampai C8)
server/
  server.py                         server FastAPI yang membungkus YuE2
  yue2_server.ipynb                 notebook Colab (membawa salinan server.py)
README.md
```

Folder `vendor` **harus ikut diunggah**. Tanpanya notasi tidak tampil dan skor tidak berbunyi. Tidak ada CDN yang dipakai.

## Cara pasang (GitHub Pages)

1. Taruh `index.html`, folder `vendor`, dan `README.md` di akar repo. Taruh `server.py` dan `yue2_server.ipynb` di folder `server/`.
2. Commit dan push ke branch `main`.
3. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu simpan.
4. Tunggu beberapa menit. Alamat situs untuk repo ini: `https://catalogid.github.io/Olshop-CatalogId`.

Coba di komputer sendiri (jangan membuka `index.html` dengan klik ganda, karena sampel piano tidak bisa dimuat dari `file://`):

```bash
python -m http.server 8000
# buka http://localhost:8000
```

## Menyambungkan server YuE2

GitHub Pages tidak bisa menjalankan YuE2. Model harus berjalan di server dengan GPU, lalu StudioAI memanggilnya lewat HTTPS dari browser.

### Syarat YuE2

Menurut dokumentasi resminya:

- GPU NVIDIA yang mendukung BF16 dengan VRAM 24 GB dan RAM host 24 GB. Puncak pemakaian VRAM yang dilaporkan sekitar 11 GiB (lagu 3,6 menit) dan 14 GiB pada konteks maksimum. GPU generasi lebih lama dari Ampere (misalnya T4) kemungkinan tidak cukup.
- Satu lagu dikerjakan pada satu waktu. Sebagai gambaran, lagu 3,6 menit selesai dalam 71 detik di RTX 4090.
- Rilis yang dipakai di sini: `yue2-v0.1.6` ([halaman rilis](https://github.com/multimodal-art-projection/YuE/releases)). Cek apakah sudah ada versi lebih baru.
- Bahasa tag resmi di kartu model: Tionghoa dan Inggris. Lirik berbahasa Indonesia belum terbukti. Uji satu lagu dulu.

### Opsi A: notebook Colab (sementara)

1. Buka `server/yue2_server.ipynb` di Colab. Bila repo ini publik: `https://colab.research.google.com/github/CatalogId/Olshop-CatalogId/blob/main/server/yue2_server.ipynb`.
2. *Runtime → Change runtime type → GPU*, pilih GPU 24 GB bila tersedia.
3. Jalankan sel 1 sampai 5 berurutan. Pemuatan model pertama kali butuh beberapa menit. Tunggu tulisan **SIAP** dan alamat `https://....trycloudflare.com`.
4. Di StudioAI, klik lencana status di kanan atas (**Mode browser**), tempel alamat itu (tanpa `/generate`), lalu **Simpan**. Lencana berubah menjadi **Endpoint aktif** dan tombol berganti menjadi **Buat Lagu**.

Alamat terowongan berganti setiap sesi dan berfungsi seperti kunci rahasia. Jangan dibagikan.

### Opsi B: GPU sewaan atau milik sendiri

```bash
git clone --depth 1 --branch yue2-v0.1.6 https://github.com/multimodal-art-projection/YuE.git
pip install ./YuE fastapi "uvicorn[standard]"
export ALLOW_ORIGINS="https://catalogid.github.io"
uvicorn server:app --host 0.0.0.0 --port 8000   # jalankan dari folder server/
```

Browser hanya mau memanggil alamat **HTTPS** dari halaman HTTPS (kecuali `localhost`). Pasang di belakang reverse proxy atau terowongan yang menyediakan TLS.

### Kontrak API

StudioAI memanggil alamat dasar server, lalu menambahkan path berikut.

| Endpoint | Fungsi |
|---|---|
| `GET /health` | `{ok, model, model_ready, load_error, queue}` |
| `POST /generate` | Membuat lagu. Membalas `{"job_id": "..."}` |
| `POST /plan` | Hanya membuat skor ABC. Membalas `{"job_id": "..."}` |
| `GET /jobs/{id}` | `{"status": "queued\|running\|done\|error", "audio_url"?, "abc"?, "error"?}` |
| `GET /files/...` | Berkas audio hasil (`audio_url` boleh berupa path relatif) |

Badan permintaan `POST`:

```json
{
  "title": "Langkah di Kota Hujan",
  "style": "Indonesian indie pop, warm male vocal, 98 BPM",
  "lyrics": "[verse]\n...",
  "cot": "full",
  "abc": null,
  "seed": 42,
  "cfg_scale": 1.2
}
```

`abc` hanya ada bila dicentang dan `cot` bukan `off`. `cfg_scale` hanya ada bila diisi. `title` hanya untuk pustaka. Halaman memeriksa status `/jobs/{id}` tiap 3 detik, hingga 15 menit.

### Keamanan

- Server tidak memakai kata sandi. Pelindungnya adalah alamat yang sulit ditebak dan batas CORS (`ALLOW_ORIGINS`, bawaan: `https://catalogid.github.io` dan localhost). CORS hanya membatasi browser, bukan akses langsung dengan `curl`.
- Lirik, gaya, dan skor yang Anda kirim diproses oleh server yang Anda jalankan sendiri. Tidak ada pihak lain di jalur itu selain penyedia terowongan.
- Antrean dibatasi (`MAX_QUEUE`, bawaan 5), dan berkas hasil dihapus setelah 6 jam (`TTL_SECONDS`).

## Penyimpanan data

Pustaka lagu (maksimal 50) dan alamat endpoint disimpan di `localStorage` browser, per perangkat. Menghapus data situs di browser menghapusnya juga. Unduh `.json` atau `.abc` untuk menyimpan cadangan.

## Batasan saat ini

- Unggahan referensi hanya `.abc`. Audio referensi dan transkripsi audio ke skor (SheetSage2) belum didukung.
- Skor bawaan dan preset hanya 4 birama sebagai contoh sunting. Untuk lagu utuh, biarkan kotak "Pakai skor ABC" kosong atau pakai **Rencanakan saja**.
- Format ABC mengikuti dialek YuE2 (dua suara `Vocal` dan `Ins`). Dialek lain mungkin perlu dikonversi.

## Pemecahan masalah

| Gejala | Penyebab dan perbaikan |
|---|---|
| Notasi tidak tampil, ada pesan tentang `vendor/abcjs-basic-min.js` | Folder `vendor` belum ikut diunggah. |
| Skor tidak berbunyi | Buka lewat GitHub Pages atau `python -m http.server`, bukan `file://`. Cek tab Network untuk 404 di `vendor/soundfonts/`. |
| "Tidak bisa terhubung ke server" | Server mati, alamat salah, atau CORS belum mengizinkan alamat situs Anda (`ALLOW_ORIGINS`). |
| "Server menolak permintaan (HTTP 429)" | Antrean penuh. Coba lagi nanti. |
| "Respons tidak berisi audio_url" | Server tidak memenuhi kontrak API di atas. |
| Galat saat memuat model | Lihat sel 6 di notebook (log server). Penyebab umum: GPU tanpa BF16 atau VRAM kurang. |
| Halaman HTTPS menolak endpoint `http://` | Gunakan alamat `https://` (kecuali `localhost`). |

## Atribusi dan lisensi

| Komponen | Lisensi | Keterangan |
|---|---|---|
| **YuE2** (kode, skill, dan bobot model) oleh HKUST dan M·A·P | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) | Wajib mencantumkan sumber. **Hanya penggunaan nonkomersial**, termasuk untuk lagu yang dihasilkan. Komponen pihak ketiga di dalamnya punya lisensi sendiri. Repo: [multimodal-art-projection/YuE](https://github.com/multimodal-art-projection/YuE). Model: [m-a-p/YuE2-3B](https://huggingface.co/m-a-p/YuE2-3B). |
| **abcjs** 6.4.4 oleh Paul Rosen | MIT | [paulrosen/abcjs](https://github.com/paulrosen/abcjs). Berkas lisensi: `vendor/abcjs-LICENSE.md`. |
| **Sampel piano FluidR3_GM** (versi MIDI.js dari [midi-js-soundfonts](https://github.com/paulrosen/midi-js-soundfonts)) | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/us/) | Wajib atribusi. Berkas tidak diubah. Lihat `vendor/soundfonts/FluidR3_GM/LICENSE.txt`. |
| **Kode StudioAI** (`index.html`, `server/`) | Belum ditentukan | Tambahkan berkas `LICENSE` pilihan Anda sebelum mempublikasikannya lebih luas. |

Bila Anda memakai StudioAI untuk layanan berbayar, penjualan lagu, atau akses berbayar, periksa dulu berkas lisensi YuE2 di repo resminya. Syarat nonkomersialnya berlaku untuk hasil model.

### Kutipan

Bila Anda memakai YuE2, MERT2, SheetSage2, atau WildSongBench, kutip makalahnya: [arXiv:2609.33757](https://arxiv.org/abs/2609.33757).

```bibtex
@article{yuan2026yue2,
  title = {{YuE2}: Unifying Symbolic and Audio Music Generation at Frontier Quality},
  author = {Yuan, Ruibin and Pan, Jiahao and Jiang, Junyan and Wu, Zhiyue and Zhou, Ziya and Sun, Jiankai and Li, Yizhi and Zhang, Ge and Gu, Yicheng and Tian, Zeyue and Dai, Junyu and Lin, Hanfeng and Li, Kai and Wu, Shangda and Liu, Xuanjie and Wang, Jiaming and Liu, Zihan and Wang, Yue and Ma, Yinghao and Yin, Hanzhi and Chen, Kangrui and Zhang, Xinyue and Ma, Ziyang and Liao, Mengqi and Zhao, Hejia and Huang, Guowei and Yan, Chao and Ke, Lei and Yu, Jianwei and Liu, Bei and Guo, Joe and Xue, Liumeng and Xia, Gus and Xue, Wei and Guo, Yike},
  journal = {arXiv preprint arXiv:2609.33757},
  year = {2026},
  eprint = {2609.33757},
  archivePrefix = {arXiv},
  primaryClass = {eess.AS},
  url = {https://arxiv.org/abs/2609.33757}
}
```
