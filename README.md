# Takwim-Sheikh-Ahmad
Sebuah aplikasi yang menggabungkan Takwim Khazanah Fathaniyah + Fasa Bulan + Rukyah Hilal (MABIMS/ODEH) + Nota Pada Tarikh yang dipilih

## Android

1. **Backup dahulu:** dalam versi sedia ada, buka **Import Manual → Export JSON** dan simpan fail JSON.
2. Muat turun `Takwim-Sheikh-Ahmad-offline.apk` daripada folder `takwim-release-v1.1.11'.
3. RC4 menggunakan `versionCode 122`, lebih baharu daripada RC3 `121`, dengan kunci release yang sama. Android mungkin meminta **Install unknown apps**.
4. Buka panel bawah dan semak tajuk **HISAB FALAK HILAL — MAGHRIB** atau **FASA BULAN — MAGHRIB** mengikut tarikh.
5. Buka **Fasa Bulan — Bacaan Umum** dan pastikan subtajuk menyatakan statistik fasa pada **tengah hari**, bukan penentu awal bulan Hijri.
6. Semak label **Umur bulan sejak bulan baru** dan **Masa ke bulan baru berikutnya** pada baris berasingan.
7. Tukar tarikh untuk sabit baru, suku, penuh dan bulan tua; bentuk dan arah terang mesti berubah dengan betul.
8. Ulang ujian **Padam nota → Batal / Ya, padam**, tutup/buka dan restart. Auto-save/back tidak boleh menghidupkan semula nota yang telah dipadam.
9. Untuk ujian offline: aktifkan **Airplane mode**, force-stop app, buka semula, dan semak fasa, nota serta Export/Import JSON.
10. Ulang semua langkah pada **GrapheneOS dan Samsung** sebelum RC4 dianggap siap.

Jika data lama tidak muncul, jangan padam app atau data. Gunakan **Import Manual → Import JSON** untuk memulihkan backup.

## iOS / PWA

APK Android tidak boleh dipasang pada iOS dan tiada IPA disertakan. Deploy semula kandungan `takwim-hilal-dist.zip` ke hosting PWA yang sama, kemudian buka PWA dalam Safari dan pilih **Share → Add to Home Screen**.

URL PWA yang sedia ada ialah:
`https://fr33d0m3.github.io/Takwim-Sheikh-Ahmad/takwim/`

Kemas kini PWA dan ujian fizikal RC4 adalah semakan berasingan.
