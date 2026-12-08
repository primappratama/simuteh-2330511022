# Progress Report Pra-UTS SIMUTEH | Prima Pratama Putra (2330511022)

1. Masalah dan pengguna: penilaian mutu daun teh oleh petugas sortir kelompok tani; keluaran kelas mutu, persen bercak, dan jumlah bercak.
2. Data citra dan izinnya: 60 citra sintetis (SEED 1022), 3 kelas x 5 kondisi cahaya; rencana akuisisi foto nyata dan izin: foto daun di atas nampan dengan telepon genggam pada jarak sekitar 20 cm di tempat sortir mitra, sesudah izin tertulis kelompok tani; foto hanya berisi daun dan nampan, tanpa wajah dan tanpa data lokasi.
3. Rangkaian praproses: {"lebar": 640, "gamma": "auto", "clahe_clip": 1.0, "clahe_tile": 4, "clahe_otomatis": true, "batas_tidak_rata": 0.65, "penapis": "median", "kernel": 3, "sigma": 1.0, "tajam_k": 0.0}
4. Hasil segmentasi: metode mask daun terbaik = Otsu S + dirapikan (rerata IoU 0.995,
   kondisi terburuk kontras_rendah = 0.988);
   rangkaian P7: akurasi kelas 0.983, galat persen bercak 0.222,
   galat jumlah bercak 0.13, IoU bercak 0.808.
5. Umpan balik mitra atas overlay (hasil/p7_overlay_panel.png): belum ada, karena data masih sintetis dan belum ada sesi validasi dengan petugas sortir. Pertanyaan yang disiapkan: apakah cincin cokelat dianggap bagian bercak, dan berapa batas persen yang dipakai petugas di lapangan.
6. Risiko dan rencana sesudah UTS: ambang global gagal pada foto teduh dan berkabut, dan semua parameter baru diuji pada data sintetis. Sesudah UTS: fitur (P9), normalisasi geometri (P10), lalu klasifikasi dengan pembagian latih, validasi, dan uji yang terpisah (P11).
