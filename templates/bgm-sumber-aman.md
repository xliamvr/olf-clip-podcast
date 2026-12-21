# BGM sumber aman — draft SOP olf-clip-podcast

Gap di klip v3: BGM belum dipasang karena belum ada sumber bebas klaim terverifikasi.
Draft ini menutup gap itu tanpa mengarang lisensi. Belum di-push ke repo.

## Sumber yang boleh dipakai

1. **Pixabay Music** — pilihan utama untuk TikTok/Reels/Shorts sekaligus.
   - Pixabay Content License: gratis untuk komersial/non-komersial, tanpa atribusi wajib,
     boleh dimodifikasi dan dimasukkan ke karya yang lebih besar (klip).
   - Dilarang: menjual/mendistribusikan file musiknya secara standalone, mengklaim sebagai
     komposisi sendiri, mendaftarkannya ke Content ID/distributor atas nama sendiri.
   - Risiko jujur: sebagian kontributor mendaftarkan track yang sama ke YouTube Content ID,
     jadi klaim otomatis tetap bisa muncul walau pemakaian legal. Hindari track berikon
     perisai (terdaftar Content ID). Simpan bukti: judul track, URL Pixabay, tanggal unduh,
     dan sertifikat lisensi bila tersedia (unduh saat login).
   - Sengketa klaim: judul track + URL Pixabay + halaman ringkasan lisensi Pixabay.

2. **YouTube Audio Library** — hanya aman penuh untuk YouTube.
   - Musik/SFX dari Audio Library copyright-safe di YouTube, tidak diklaim Content ID,
     boleh dimonetisasi bila Partner Program.
   - Track Creative Commons wajib kredit di deskripsi; filter "Attribution not required"
     untuk lisensi standar tanpa kredit.
   - Perlindungan Content ID-nya hanya berlaku di YouTube; untuk TikTok/Reels statusnya
     tidak dijamin YouTube. Jangan jadikan sumber utama klip multi-platform.

3. **Dilarang**: MyInstants untuk BGM (banyak berhak cipta/meme), lagu komersial,
   "royalty free" dari channel/unggahan ulang tanpa lisensi tertulis, file tanpa asal jelas.
   File BGM tidak dibundel ke repo publik; repo hanya memuat katalog nama/URL/lisensi.

## Aturan pakai di klip (standar Liam)

- Genre mengikuti mood: komedi = light funky/quirky instrumental tanpa vokal;
  serius/insight = piano/ambient tipis; sedih = ambient piano pelan atau tanpa BGM.
- Volume jauh di bawah vokal: mulai sekitar -28 sampai -24 LUFS untuk BGM saja,
  lalu ducking otomatis saat ada ucapan; vokal tetap target -14 LUFS, peak -1 dB.
- Naikkan BGM hanya di jeda/reaksi tawa dan 0,5 detik ending; turunkan/mute saat
  punchline atau kalimat emosional diucapkan.
- Fade in/out tipis 0,3-0,5 detik, loop harus mulus, potong di ketukan.
- Catat di ledger klip: judul track, sumber, URL, tanggal unduh, status Content ID,
  volume/ducking yang dipakai. Tanpa catatan itu klip belum siap upload.

## Langkah berikutnya bila Liam setuju

1. Masukkan draft ini ke repo `olf-clip-podcast` sebagai `templates/bgm-sumber-aman.md`,
   rujuk dari `skill.md`, commit + sync + verify remote.
2. Pilih 1 track komedi Pixabay tanpa ikon perisai untuk klip nego polusi/rokok,
   unduh + simpan bukti lisensinya, render ulang v3 dengan BGM + ducking,
   QA loudness dan kejelasan vokal, kirim ke Liam.
