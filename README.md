🌙 Takwim Sheikh Ahmad
Hijriah ↔ Masihi · Fasa Bulan & Hisab Hilal · nota harian — PWA open-source Bahasa Melayu, offline-first.

Penukar tarikh Hijriah ↔ Masihi dengan visual fasa bulan astronomi sebenar, kalendar dua-tahun
penuh, kiraan hilal MABIMS/Odeh, dan nota harian — semuanya dalam telefon anda, tanpa rangkaian,
tanpa backend, tanpa API key. Data dalam IndexedDB telefon (privasi penuh).

teknologiofflinelesen

🔗 Rujukan & kredibiliti projek
Kod sumber: Takwim-Sheikh-Ahmad — open-source, lesen MIT.
Fasa bulan: enjin astronomi Don Cross (cosinekitty/astronomy, MIT), di-vendor tanpa pengubahan.
Data takwim: buku Jadwal Tarikh, Bulan dan Tahun Hijri-Masihi oleh Raja Haron Bin Raja Mohammad Salleh.
Hisab hilal: konteks MABIMS/Odeh sebagai bantuan.

-Tiada GPS/lokasi peranti: lokasi dipilih manual atau preset; koordinat itu digunakan untuk kiraan fasa bulan/hilal, bukan bacaan lokasi peranti. Data disimpan dalam IndexedDB pada peranti, tanpa backend atau API key.

✨ Ciri-ciri
-Kalendar 7×5 (Isnin-mula): Hijriah di atas (emas), Masihi di bawah, ikon fasa setiap hari, ring hari semasa, ~ = anggaran tabular

-Kad "Bulan malam ini" → Fasa Bulan — Bacaan Umum: butiran bulan besar pada tengah hari, kecerahan %, umur sejak bulan baru, elongasi, jarak, terbit/tenggelam dan 4 fasa utama berikutnya (enjin astronomi Don Cross)

-Penukar dua-arah 3 kotak nombor dd/mm/tahun ↔ hari/bulan/tahun Hijriah
Hisab Falak Hilal — Maghrib — bacaan pada maghrib tarikh pilihan; umur sejak bulan baru dipisahkan daripada masa ke bulan baru berikutnya. Lencana MABIMS/Odeh hanya untuk konteks hilal yang relevan, (kiraan akhir bulan)
📝 Nota harian — klik mana-mana hari → notepad (400 aksara, auto-simpan), butang Padam nota dengan pengesahan; titik emas penanda; cip "NOTA HARI INI"; ikut dalam Export/Import JSON
-Import data — borang manual 12 bulan (validasi kod-hari langsung; dropdown ZHJ panjang 29/30 ikut buku) + Export/Import JSON
PWA pasang-ke-skrin-utama (ikon ukiran oldskool), precache penuh, autoUpdate

📖 Sumber data takwim
Data 1448 & 1449 penuh- perlu isi manual beberapa 'column' untuk menjna kalendar satu tahun (dengan rujukan) (24 bulan, divalidasi 100% vs kalendar Masihi) dari buku
"Jadwal Tarikh, Bulan dan Tahun Hijri-Masihi" oleh Raja Haron Bin Raja Mohammad Salleh.

🔭 Sains
src/lib/astronomy.ts — di-vendor daripada cosinekitty/astronomy (MIT · Don Cross), unmodified, pinned di src/lib/UPSTREAM.md (elak risiko supply-chain npm)
MoonDetail menggunakan tengah hari tempatan sebagai rujukan bacaan umum; panel hilal menggunakan maghrib. Label membezakan kedua-dua waktu rujukan; fasa bulan besar menggunakan lukisan arc Don Cross
Kiraan Hilal = bantuan astronomi sahaja; keputusan takwim rasmi sesebuah negeri/negara tetap ikut pihak berkuasa tempatan

-Lokasi: lat/lon manual atau preset bandar — sengaja tiada GPS (privasi); tiada data keluar dari peranti
🚀 Pasang / Jalankan
PWA di host (paling mudah): https://fr33d0m3.github.io/Takwim-Sheikh-Ahmad/takwim/ — lihat 
HOSING.md
 untuk hosting lain.

Android
1. Backup dahulu: dalam versi sedia ada(jika mahu upgrade dari versi lama), buka Import Manual → Export JSON dan simpan fail JSON.
2. Muat turun APK terbaru daripada https://github.com/fr33d0m3/Takwim-Sheikh-Ahmad/releases
3. Android mungkin meminta Install unknown apps.
4. Selesai Install,buka panel bawah dan semak tajuk HISAB FALAK HILAL — MAGHRIB atau FASA BULAN — MAGHRIB mengikut tarikh.
5. Buka Fasa Bulan — Bacaan Umum dan pastikan subtajuk menyatakan statistik fasa secara umum, bukan penentu awal bulan Hijri(waktu maghrib)-bacaan sedikit berbeza
6. Semak label Umur bulan sejak bulan baru dan Masa ke bulan baru berikutnya pada baris berasingan.
7 Tukar tarikh untuk sabit baru, suku, penuh dan bulan tua; bentuk dan arah terang mesti berubah dengan betul.
8.Ulang ujian Padam nota → Batal / Ya, padam, tutup/buka dan restart. Auto-save/back tidak boleh menghidupkan semula nota yang telah dipadam.
9.Untuk ujian offline: aktifkan Airplane mode, force-stop app, buka semula, dan semak fasa, nota serta Export/Import JSON.
Jika data lama tidak muncul, jangan padam app atau data. Gunakan Import Manual → Import JSON untuk memulihkan backup.

iOS / PWA
1.URL PWA yang sedia ada ialah: https://fr33d0m3.github.io/Takwim-Sheikh-Ahmad/takwim/

2.Buka link halaman ini di Safari

3.Butang Share (↑ kotak) → Add to Home Screen

Bina dari sumber :-

npm install
npm run build          # PWA → dist/
# fail tunggal:
npx vite build --config alat-bina/vite.config.single.js
node alat-bina/inline.cjs   # → takwim-hilal-app.html

🗂 Struktur

src/lib/     astronomy.ts (vendored) · hijri-convert.js · moon.js · moon-svg.js
             dataStore.js (IndexedDB VER5: months+notes) · ocr.js · logo.js
src/components/  CalendarGrid · MoonPhaseIcon · MoonDetail · DateConverter
                 SemakHilal · NotaHari · ImportManual
alat-bina/   pipeline fail-tunggal + eksperimen OCR buku
public/      ikon PWA (ukiran oldskool) + favicon
design/      ikon induk

📄 Lesen
MIT — lihat 
LICENSE
. Kredit: enjin astronomi © Don Cross (MIT);
data takwim © buku Raja Haron Bin Raja Mohammad Salleh (dipetik dengan izin untuk kegunaan dakwah/pendidikan).

