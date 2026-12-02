AI STOCK ANALYZER v0.3 — MODE GRATIS + PENGAMBILAN DATA OTOMATIS

FITUR
- Mengambil data harga dan riwayat harian otomatis untuk watchlist: BBCA, BBRI, BMRI, TLKM, ASII, AAPL, MSFT, NVDA.
- Analisis EMA20, EMA50, RSI14, skor teknikal, dan sinyal BUY/HOLD/SELL.
- Tombol Perbarui harga otomatis dan percobaan refresh otomatis tiap 15 menit saat halaman terbuka.
- Data IDX menggunakan simbol Yahoo Finance dengan akhiran .JK; saham US menggunakan ticker biasa.
- Impor CSV tetap tersedia sebagai alternatif.
- Pemrosesan indikator dilakukan di browser.

SUMBER DATA DAN BATASAN
- Mode gratis memakai endpoint chart Yahoo Finance yang tidak resmi melalui proxy publik cors.dev agar dapat diakses dari browser.
- Ini BUKAN API resmi/berlisensi BEI dan bukan jaminan harga real-time. Data dapat tertunda, berupa penutupan terakhir, tidak tersedia untuk simbol tertentu, terkena batas akses, atau berubah tanpa pemberitahuan.
- Proxy pihak ketiga dan sumber Yahoo dapat berubah, membatasi permintaan, atau berhenti berfungsi. Tidak ada SLA atau jaminan ketersediaan.
- Aplikasi tidak mengirim API key atau kredensial pribadi. Hindari memperlakukan data ini sebagai feed perdagangan.
- Jam pembaruan 15 menit hanya berjalan ketika halaman aplikasi aktif; browser/Android dapat menangguhkan proses di latar belakang.
- Periksa timestamp, mata uang, dan harga di platform broker/bursa sebelum transaksi.

CARA MENJALANKAN / PWA ANDROID
1. Ekstrak ZIP.
2. Hosting seluruh isi folder di layanan HTTPS statis.
3. Buka URL hosting melalui Chrome Android.
4. Pilih menu Chrome > Install app / Tambahkan ke layar utama.

CATATAN APK
Paket ini adalah PWA, bukan APK. Untuk APK native, build terpisah diperlukan melalui Android Studio atau layanan pembungkus PWA yang kompatibel.

FORMAT CSV
date,symbol,market,open,high,low,close,volume
2026-01-02,BBCA,IDX,9000,9100,8950,9050,100000
Minimal kolom wajib: date,symbol,close. Idealnya 50+ harga penutupan per saham.

RISIKO
Sinyal adalah hasil aturan teknikal sederhana, bukan AI prediktif dan bukan jaminan profit atau nasihat investasi. Belum ada fundamental, berita, backtest yang tervalidasi, maupun paper trading. Data harian tidak cocok untuk keputusan day trading.
