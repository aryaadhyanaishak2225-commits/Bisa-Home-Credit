# Data Bisa

Aplikasi laporan sales dan database konsumen untuk Android (offline-first).

## Fitur
- Dashboard angka konsumen, akumulasi limit, jumlah VAS, kontrak aktif.
- Input dan edit nama, telepon, nomor kontrak, tanggal pengajuan, limit, promo, tenor manual, VAS, dan HP.
- Pencarian nama / nomor kontrak, filter VAS dan status.
- Estimasi sisa tenor otomatis: tenor dikurangi jumlah bulan kalender sejak tanggal pengajuan. Ini estimasi, bukan sinkronisasi jadwal tagihan resmi.
- Laporan PDF harian, mingguan (Senin–Minggu), bulanan.
- Backup / restore JSON.
- Penyimpanan lokal di perangkat (localStorage), tanpa akun.

## Build APK lewat GitHub
1. Upload seluruh isi folder ini ke root repositori GitHub, branch `main`.
2. Buka tab **Actions**, pilih **Build Data Bisa Android APK**.
3. Tekan **Run workflow** (atau workflow berjalan otomatis setelah push).
4. Tunggu job hijau / sukses.
5. Buka hasil run, bagian **Artifacts**, unduh `Data-Bisa-Android-APK`.
6. Ekstrak ZIP di Android, lalu instal `app-debug.apk`. Izinkan instalasi dari sumber ini bila Android memintanya.

## Build lokal
```bash
npm install
npm run build
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```

## Catatan data & privasi
Data konsumen disimpan lokal di browser / aplikasi pada perangkat yang digunakan. Data tidak otomatis tersinkron ke Gmail atau cloud. Backup JSON dapat berisi nomor telepon dan nomor kontrak; simpan secara aman dan jangan commit file backup ke repositori publik. Ekspor PDF juga berisi data konsumen. Perhitungan sisa cicilan menggunakan tanggal pengajuan sebagai perkiraan awal tenor; sesuaikan bila jadwal cicilan pertama berbeda.
