# J-Learn SMKN 1 Lahat — Static Edition 3.1

Ruang belajar Bahasa Jepang interaktif. Seluruh situs berjalan sebagai HTML, CSS, dan JavaScript statis — tanpa Flask, server Python, atau database. Siap dipublikasikan di **GitHub Pages**.

## Publikasi di GitHub Pages
1. Buat repository di GitHub (contoh: `jlearn-smkn1lahat`).
2. Unggah **isi folder** proyek ini ke root repository (`index.html` harus sejajar dengan folder `static`, dan file `.nojekyll` ikut terunggah).
3. Buka **Settings → Pages**.
4. Pada *Build and deployment*, pilih **Deploy from a branch** → branch `main` → folder `/ (root)` → **Save**.
5. Tunggu 1–2 menit, lalu buka `https://<username>.github.io/<nama-repo>/`.

Dengan Git:
```bash
git init
git add .
git commit -m "J-Learn Static Edition"
git branch -M main
git remote add origin https://github.com/<username>/<nama-repo>.git
git push -u origin main
```

## Menjalankan secara lokal
Cara paling mudah: klik dua kali `index.html`. Semua fitur utama tetap bekerja.
Untuk perilaku yang sama persis dengan GitHub Pages, gunakan server lokal:
```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

## Catatan teknis
- Semua path bersifat **relatif**, sehingga aman di subpath GitHub Pages (`/nama-repo/`).
- Pustaka eksternal dimuat dari CDN dengan versi dikunci: Alpine.js 3.14.8 (hanya halaman yang memakainya) dan Chart.js 4.4.7 (hanya halaman Progres). Font dari Google Fonts. Perlu koneksi internet.
- Progres/XP disimpan lokal di browser lewat `localStorage` (bukan database terpusat). Jika `localStorage` diblokir, aplikasi tetap jalan dengan penyimpanan sementara di memori.
- Audio memakai Web Speech API; ketersediaan suara Jepang bergantung pada perangkat/browser.
- Tantangan harian membaca `data/daily-challenge.json`, dengan salinan cadangan di `main.js`.

## Struktur
- `index.html` dan halaman `.html` lain: halaman pembelajaran
- `404.html`: halaman galat GitHub Pages
- `.nojekyll`: menonaktifkan pemrosesan Jekyll
- `static/css/style.css`: tampilan
- `static/js/main.js`: interaksi
- `static/images/`: maskot dan favicon
- `data/daily-challenge.json`: data tantangan harian
