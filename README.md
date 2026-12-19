# StudioAI

Antarmuka web statis (GitHub Pages) untuk menyusun lirik, tag gaya, dan skor ABC dengan alur kerja YuE2.

> Hasil YuE2 bersifat **nonkomersial** (CC BY-NC 4.0). Wajib sertakan atribusi.

## Yang bisa dilakukan sekarang (tanpa server)
- Edit judul, tag gaya, lirik, dan skor ABC.
- Putar pratinjau piano lokal (`vendor/soundfonts/FluidR3_GM`).
- Simpan draf ke `localStorage` dan ekspor `.json` / `.abc`.

## Menjalankan di lokal
Jangan buka lewat `file://`. Jalankan server statis:

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```
