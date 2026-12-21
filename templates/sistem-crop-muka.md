# Sistem crop muka — wajib, jangan seenaknya

Pemakai skill (Muse/AI siapa pun) DILARANG crop asal. Ikuti urutan ini:

1. Baca skill.md + preferences.json + file ini sebelum render.
2. Ukur muka di frame sumber: lebar muka (pipi ke pipi) dan tinggi
   kepala (dagu ke atas kepala) tiap pembicara.
3. Patokan hasil: muka sebesar contoh v9 — lebar muka ±22-28% lebar
   frame 1080, tinggi kepala ±28-34% tinggi panel. Bukan patokan
   ukuran video: klip jauh dizoom, klip dekat di-zoom-out, sampai
   ukuran muka sama.
4. Posisi: muka agak tengah tiap panel, jangan terlalu samping.
   Badan di dalam frame, jangan melebar keluar.
5. Simetris: skala badan panel atas = panel bawah. Panel yang sudah
   pas jangan dizoom lagi; sesuaikan panel satunya.
6. Satu pembicara full layar: patokan muka sama, muka di tengah.
7. QA wajib sebelum kirim: ambil frame detik 0,5/3/7/tengah/akhir,
   cek ukuran muka, posisi tengah, simetris atas-bawah. Kalau beda
   dari patokan, crop ulang, jangan kirim.
8. Dilarang: crop tengah kosong, band hitam, muka kepotong tepi,
   badan keluar frame, zoom beda atas-bawah.

## Bedakan jumlah orang di frame
- 2 orang masih ngomong dan ada di frame yang sama: tetap split/stack
  atas-bawah, tiap muka di tengah panelnya, simetris.
- Video berjalan hanya ada 1 orang doang: full satu layar, tidak split,
  muka di tengah, ukuran muka patokan skill.
- Bagian 1 orang sendiri: jangan terlalu zoom in. Crop secukupnya,
  muka di tengah, badan dan konteks meja/latar tetap kelihatan.
- Crop selalu jaga rasio asli, dilarang gepeng/stretch.
- Output tetap 9:16 crop full. DILARANG blur-fill, band hitam,
  gepeng/stretch. Bagian sendiri jangan terlalu zoom in.

## Aturan final Liam 2026-12-21
- Cari momen dari video sumbernya. Contoh/screenshot Liam jangan ikut
  dipakai sebagai footage.
- Frame 2 orang ngomong: split atas-bawah seamless.
- Frame 1 orang doang: full satu layar 9:16 crop, tidak split,
  muka di tengah, jangan terlalu zoom in.
- Dilarang blur-fill, band hitam, gepeng. Aturan ini diterapkan,
  bukan cuma dicatat. Perintah Liam langsung dikerjakan sesuai aturan.
- Patokannya tetap MUKA. Tapi semisal videonya mentok dan hasilnya
  terlalu zoom, ya sudah tidak apa-apa: terima apa adanya, jangan
  dipaksa blur/gepeng/band hitam demi mengejar patokan.
