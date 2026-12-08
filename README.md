# CERDAS CERMAT TAJWID – TPQ NUR FATIMAH
Paket awal antarmuka web responsif.

Supabase project ref: `ppryrioiyqbeanbqrqby`
Region: `ap-southeast-1` (Singapore)
URL: `https://ppryrioiyqbeanbqrqby.supabase.co`

**Status:** ini starter antarmuka, belum siap digunakan untuk perlombaan. Validasi kode, penyimpanan jawaban, penilaian server-side, leaderboard realtime, dan login admin harus disambungkan sebelum peserta menggunakannya.

## Hosting
Deploy folder ini ke hosting HTTPS (mis. GitHub Pages, Netlify, atau Vercel). Setelah URL final tersedia, buka Supabase > Authentication > URL Configuration:
- Site URL: URL HTTPS website
- Redirect URLs: URL website dan callback auth yang dipakai
Lalu kirim ulang undangan admin. Jangan gunakan `localhost:3000` untuk produksi.

Jangan pernah menaruh service_role/secret key di browser. Gunakan hanya publishable key.


Logo resmi TPQ Nur Fatimah ditampilkan pada header aplikasi. Pastikan file `tpq-nur-fatimah-logo.webp` tetap berada satu folder dengan `index.html`.
