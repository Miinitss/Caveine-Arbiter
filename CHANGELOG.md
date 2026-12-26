# Changelog — Caveine Arbiter



















## Seri 2.7
> Pembaruan seri 2.7.

### 2.7.0 · 26 Des 2026
Perbaikan privasi riwayat peringatan, penanda penyangga internal, dan kesiapan sinkronisasi web.

**✨ Fitur Baru (1)**
- Menampilkan keterangan penyangga pada kartu peninjauan internal dan menyiapkan sinkronisasi perubahan dari portal web.

**🐞 Perbaikan & Peningkatan (3)**
- Menyempurnakan pemeriksaan riwayat `/warnlog` dan menyembunyikan catatan rahasia dari daftar saran kode.
- Memperbaiki perhitungan batas bobot sanksi saat putusan dan peninjauan banding diproses.
- Mengunci penyembunyian bukti gambar dan menyamarkan identitas pada putusan batas usia, tindakan manual, serta kategori sensitif di `#caveine-court`.
## Seri 2.6
> Pembaruan seri 2.6.




### 2.6.3 · 25 Des 2026
Pembaruan v2.6.3 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (2)**
- Pencarian nomor perkara serta pemeriksaan catatan banding kini memisahkan data simulasi dari data utama secara ketat dan akurat
- Proses penutupan sambungan internal saat bot dimatikan kini lebih tangguh meskipun salah satu jalur sambungan mengalami gangguan
### 2.6.2 · 23 Des 2026
Pembaruan v2.6.2 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Memisahkan data kasus dan ringkasan peringatan dari mode uji coba agar tidak bercampur dengan server utama
### 2.6.1 · 22 Des 2026
Pembaruan v2.6.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (2)**
- Memperbaiki tampilan waktu pada transkrip bukti agar menggunakan jam WIB serta memastikan pesan asal ikut tampil dan ditebalkan.
- Merapikan ringkasan bagian atas kartu pemeriksaan dan revisi sanggahan agar selalu utuh tanpa terpotong di tengah kalimat.
### 2.6.0 · 21 Des 2026
Pembaruan v2.6.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Menambahkan tombol `Ubah Tanggal Lahir` pada kartu peninjauan batas usia agar tanggal lahir asli yang terkonfirmasi dapat diperbaiki sebelum penindakan dijalankan.

**🐞 Perbaikan & Peningkatan (1)**
- Menampilkan bukti gambar pada kartu peninjauan batas usia sebagai lampiran kisi di atas kartu agar seragam dengan kartu perkara lainnya dan tidak memanjang ke bawah.
## Seri 2.5
> Pembaruan seri 2.5.

### 2.5.0 · 21 Des 2026
Pembaruan v2.5.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Menyembunyikan tombol `Kutipan Pasal & Analisis` ketika isi pertimbangan hukum sudah tampil utuh pada kartu pemeriksaan agar tampilan lebih ringkas.

**🐞 Perbaikan & Peningkatan (2)**
- Menjaga tombol pada kartu pemeriksaan tetap terlihat dalam keadaan nonaktif setelah perkara disetujui, ditolak, atau diputus per individu.
- Memperbaiki tombol `Transkrip & Bukti` agar otomatis mengambil riwayat percakapan terkait dari catatan Zephyr ketika cuplikan bukti awal kosong atau berasal dari tangkapan layar.
## Seri 2.4
> Pembaruan seri 2.4.


### 2.4.1 · 21 Des 2026
Pembaruan v2.4.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Menjadikan pengingat eskalasi pemeriksaan langsung membalas kartu perkara terkait serta menyertakan tautan langsung dan nama terlapor agar mudah ditemukan.
### 2.4.0 · 21 Des 2026
Pembaruan v2.4.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Menambahkan saran otomatis pada seluruh kolom kode kasus dan kode banding di perintah `/case` dan `/koreksi` dengan tampilan kode beserta username pengguna.
## Seri 2.3
> Pembaruan seri 2.3.


### 2.3.1 · 21 Des 2026
Pembaruan v2.3.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (2)**
- Memperjelas pemberitahuan dan deteksi masa tenggat 1x24 jam agar mencakup foto profil, banner, nickname, dan username secara merata (termasuk penyamaran font khusus).
- Memungkinkan petugas yang menjalankan `/case analyze` mandiri untuk langsung mengeksekusi hasil analisisnya sendiri, sementara larangan konflik kepentingan tetap berlaku bagi pelapor tiket laporan maupun penindakan terhadap diri sendiri.
### 2.3.0 · 21 Des 2026
Pembaruan v2.3.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Menambahkan penanda status kesesuaian dan rekomendasi pada sintesis akhir majelis, serta membedakan label pendapat untuk Hakim Utama, Asisten Hakim 1, dan Asisten Hakim 2.

**🐞 Perbaikan & Peningkatan (2)**
- Memperbarui tampilan sanksi dan bobot langsung pada kartu putusan yang sudah ada di ruang pengadilan ketika ada putusan banding atau koreksi.
- Memperketat pemeriksaan kelayakan banding sesuai ketentuan pasal yang tidak dapat dibanding reguler (tetap dapat ditinjau melalui jalur koreksi bila terdapat kekeliruan).
## Seri 2.2
> Pembaruan seri 2.2.


### 2.2.1 · 21 Des 2026
Pembaruan v2.2.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Memperbaiki putusan banding diterima bersyarat agar tidak otomatis mencabut seluruh bobot; hakim kini dapat mengisi bobot pengganti sehingga sanksi lama diganti dengan peringatan berbobot baru sesuai putusan.
### 2.2.0 · 21 Des 2026
Pembaruan v2.2.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (5)**
- Menambahkan eskalasi otomatis bertingkat sesuai akumulasi bobot (bawaan Pasal 5 KHK: bobot 3 Surat Peringatan, bobot 4 jeda bicara 1 hari, bobot 5 dikeluarkan, bobot 6 blokir permanen) untuk sanksi manual maupun putusan otomatis.
- Menambahkan perintah `/warn-punishment list` untuk melihat daftar tangga sanksi secara privat serta `/warn-punishment set`, `remove`, dan `reset` untuk mengatur ulang ambang dan batas maksimum bobot.
- Menyeragamkan tampilan kartu pemeriksaan dan kartu putusan pengadilan untuk seluruh sumber laporan otomatis (`ARB`, `UNA`, `IMU`, `ZPY`, dan `CAI`), dengan tombol yang menyesuaikan asal laporan (`Tanya PO` untuk konfirmasi usia dan `Lihat Pesan Asal` untuk temuan otomatis dari bot).
- Menyeragamkan kode perkara di ruang putusan pengadilan menjadi `ARB` untuk seluruh hasil otomatis sambil tetap membedakan kode analisis tiap sumber (`UNA`, `IMU`, `ZPY`, `CAI`, dan `ARB`), sementara penindakan manual tetap memakai kode `MNL`.
- Menyertakan percakapan konfirmasi di dalam ruang koordinasi usia sebagai bahan pertimbangan analisis selain tangkapan layar bukti, serta menampilkan pratinjau bukti di atas kartu pemeriksaan usia.

**🐞 Perbaikan & Peningkatan (1)**
- Memisahkan ringkasan singkat di bagian atas kartu pemeriksaan dengan penjelasan lengkap di bagian pertimbangan hukum agar isi keduanya tidak kembar setelah adanya sanggahan.
## Seri 2.1
> Pembaruan seri 2.1.



### 2.1.2 · 21 Des 2026
Pembaruan v2.1.2 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (3)**
- Membatasi total bobot aktif maksimal pada `6/6` sehingga penindakan berulang tidak lagi menampilkan angka di atas 6.
- Menjalankan pemblokiran permanen otomatis saat total bobot aktif mencapai `6/6`, baik pada sanksi manual maupun putusan otomatis.
- Mewajibkan pengisian golongan dan dasar pasal pada seluruh perintah `/sanction` agar laporan putusan selalu lengkap.
### 2.1.1 · 20 Des 2026
Pembaruan v2.1.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Memperbaiki pengiriman panduan otomatis pada ruang koordinasi konfirmasi usia sehingga pesan panduan dan tombol aksi langsung terkirim ke thread yang sedang berjalan.
### 2.1.0 · 20 Des 2026
Pembaruan v2.1.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Menyeragamkan kode sanksi manual menjadi `MNL-TAHUN-NNNN` dan penamaan ruang pemeriksaan usia menjadi `IMU-TAHUN-NNNN` atau `UNA-TAHUN-NNNN` serta tetap mengenali tiket laporan (`RPT`) dan banding (`APL`).
## Seri 2.0
> Pembaruan seri 2.0.



### 2.0.2 · 19 Des 2026
Pembaruan v2.0.2 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Memperbaiki kendala saat menjalankan sanksi manual dan merapikan alur penanganan ruang bukti usia agar tidak terjadi kartu ganda serta otomatis ditutup setelah putusan
### 2.0.1 · 18 Des 2026
Pembaruan v2.0.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Memperbaiki pembacaan pangkat pimpinan tertinggi dan staf agar pertimbangan hukum serta batas kewenangan penindakan selalu sesuai dengan hierarki jabatan yang berlaku
### 2.0.0 · 18 Des 2026
Peningkatan sintesis majelis banding agar membaca seluruh isi percakapan serta bukti gambar di tiket banding beserta berkas perkara asal.

**✨ Fitur Baru (1)**
- Menyertakan seluruh percakapan hakim, asisten hakim, pemohon, eksekutor, dan bukti tangkapan layar dari tiket banding ke dalam Sintesis Majelis
## Seri 1.10
> Pembaruan seri 1.10.


### 1.10.1 · 18 Des 2026
Pembaruan otomatis pesan putusan pengadilan saat banding dikabulkan atau sanksi dikoreksi, tanpa mempublikasikan banding yang ditolak.

**🐞 Perbaikan & Peningkatan (1)**
- Menyaring publikasi hasil banding di pengadilan hanya untuk banding yang dikabulkan dan langsung memperbarui pesan putusan asal saat banding diterima maupun saat dikoreksi
### 1.10.0 · 18 Des 2026
Pembaruan v1.10.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Menambahkan perintah `/case tutup-banding` untuk menutup paksa tiket banding yang disalahgunakan beserta penutupan otomatis lewat Caveine Support
## Seri 1.9
> Pembaruan seri 1.9.

### 1.9.0 · 18 Des 2026
Penjadwalan otomatis pembisuan sementara saat pengguna bergabung kembali dan pembaruan pesan pengadilan yang sudah ada saat peninjauan ulang.

**✨ Fitur Baru (1)**
- Menjadwalkan pembisuan sementara otomatis melalui Caveine Genesis apabila terlapor belum berada di server hingga saat bergabung kembali

**🐞 Perbaikan & Peningkatan (1)**
- Memperbarui pesan putusan pengadilan yang sudah ada saat perkara ditinjau ulang, dan hanya mengirim pesan baru bila sebelumnya belum dipublikasikan
## Seri 1.8
> Pembaruan seri 1.8.





### 1.8.4 · 18 Des 2026
Perbaikan status sukses tinjau ulang untuk SOP profil 24 jam serta pembukaan blokir otomatis saat putusan ulang lebih ringan.

**🐞 Perbaikan & Peningkatan (2)**
- Mengakui status masa tenggat profil 24 jam sebagai hasil sukses pada `/case tinjau-ulang` beserta pengingat bila terlapor masih diblokir
- Membuka blokir terlapor secara otomatis apabila putusan peninjauan ulang mengganti sanksi blokir menjadi sanksi yang lebih ringan
### 1.8.3 · 18 Des 2026
Perbaikan peninjauan ulang perkara atribut profil agar langsung tampil di ruang tinjauan penegak hukum.

**🐞 Perbaikan & Peningkatan (1)**
- Memastikan perkara atribut profil yang dibuka kembali lewat `/case tinjau-ulang` tetap dikirim ke kartu peninjauan dan menampilkan status yang jelas
### 1.8.2 · 18 Des 2026
Pemisahan redaksi ringkasan putusan publik di Caveine Court dari catatan diskusi sanggahan internal.

**🐞 Perbaikan & Peningkatan (1)**
- Memisahkan alasan putusan resmi untuk saluran pengadilan publik dan pesan pribadi dari catatan diskusi sanggahan internal serta merapikan pemotongan teks
### 1.8.1 · 18 Des 2026
Perbaikan error eksekusi sanksi dan penambahan pemulihan otomatis tombol peninjauan agar tidak kedaluwarsa lintas restart.

**🐞 Perbaikan & Peningkatan (1)**
- Memperbaiki kegagalan eksekusi putusan saat mengonfirmasi sanksi dan menjaga tombol kartu peninjauan tetap aktif tanpa kedaluwarsa
### 1.8.0 · 17 Des 2026
Pembaruan v1.8.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Menambahkan memori riwayat sanggahan sebelumnya agar AI konsisten saat sanggahan berulang, serta dukungan multi-terlapor pada sanggahan dan `/case tinjau-ulang`

**🐞 Perbaikan & Peningkatan (1)**
- Menghitung durasi TempBan kasus di bawah umur tepat hingga ulang tahun ke-16 (serta bobot nol) berdasarkan data usia atau tanggal lahir terlapor
## Seri 1.7
> Pembaruan seri 1.7.

### 1.7.0 · 17 Des 2026
Pembaruan v1.7.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Memisahkan tombol detail peninjauan menjadi Kutipan Pasal & Analisis serta Transkrip & Bukti dengan tombol geser halaman otomatis saat isi melebihi satu halaman

**🐞 Perbaikan & Peningkatan (1)**
- Memperbarui catatan yurisprudensi analog dan catatan diskresi secara otomatis ketika sanggahan diterima penuh atau sebagian
## Seri 1.6
> Pembaruan seri 1.6.

### 1.6.0 · 17 Des 2026
Pembaruan v1.6.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Mendukung penyebutan perkara lain, user ID, atau username terkait pada kronologi laporan maupun tinjau ulang agar arsip bukti dan putusan sebelumnya otomatis dibaca

**🐞 Perbaikan & Peningkatan (1)**
- Memperbaiki pencarian kode perkara pada `/case tinjau-ulang` agar tetap mengenali format label autocomplete maupun ketikan manual
## Seri 1.5
> Pembaruan seri 1.5.


### 1.5.1 · 17 Des 2026
Pembaruan v1.5.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (2)**
- Menjaga konsistensi putusan individu perkara majemuk, mencegah pencampuran bobot sandbox, dan memastikan peninjauan profil serta koreksi rollback mengikuti hierarki wewenang
- Menyamarkan identitas pelapor anonim pada kartu peninjauan dan merapikan alur penyelesaian audit preseden serta kebersihan label perintah
### 1.5.0 · 17 Des 2026
Penambahan perintah tinjau ulang perkara final, perbaikan bobot tempban, perapihan potongan teks kartu peninjauan, serta penangkalan salah deteksi akun terkompromi.

**✨ Fitur Baru (1)**
- Menambahkan perintah `/case tinjau-ulang` untuk meninjau kembali perkara yang sudah diputus beserta argumen dan bukti tambahan

**🐞 Perbaikan & Peningkatan (2)**
- Memastikan putusan tanpa sanksi tidak mengirim pesan pribadi ke anggota dan memastikan sanksi blokir sementara tetap berbobot nol
- Merapikan pemotongan ringkasan maupun pertimbangan hukum pada kartu peninjauan agar mengarahkan ke tombol baca selengkapnya serta memperketat verifikasi laporan akun terkompromi
## Seri 1.4
> Pembaruan seri 1.4.


### 1.4.1 · 17 Des 2026
Perbaikan panjang label formulir pendapat majelis hakim agar modal dapat dibuka dengan lancar.

**🐞 Perbaikan & Peningkatan (1)**
- Memperbaiki formulir Beri Pendapat Majelis pada sidang banding agar tidak gagal terbuka karena batas panjang label Discord
### 1.4.0 · 17 Des 2026
Penyempurnaan alur sidang banding, tombol majelis hakim, serta penelusuran otomatis riwayat percakapan untuk laporan tangkapan layar.

**✨ Fitur Baru (1)**
- Menambahkan penelusuran otomatis riwayat percakapan dari bukti tangkapan layar agar rekaman konteks dan arsip perkara tersimpan lebih lengkap saat proses banding

**🐞 Perbaikan & Peningkatan (2)**
- Menonaktifkan tombol klaim Hakim Utama setelah terisi, menonaktifkan tombol tambah Asisten Hakim setelah terisi dua orang, serta mengundang majelis langsung ke thread tiket banding
- Menyelaraskan penutupan tiket banding agar selalu melewati panel resmi Caveine Support setelah putusan dijatuhkan atau sidang pasif berakhir
## Seri 1.3
> Pembaruan seri 1.3.





### 1.3.4 · 17 Des 2026
Pembaruan v1.3.4 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Memperbarui ringkasan, pertimbangan hukum, dan catatan diskresi pada kartu peninjauan secara otomatis ketika sanggahan diterima atau sebagian diterima
### 1.3.3 · 17 Des 2026
Pembaruan v1.3.3 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Mencegah laporan ringkasan keadilan bulanan dan kartu kandidat pemutihan bobot terkirim ulang setiap kali bot menyala ulang, serta melewati akun yang sudah keluar server
### 1.3.2 · 17 Des 2026
Pembaruan v1.3.2 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Menghapus kartu peninjauan lama dan mengirim kartu analisis baru beserta lampiran buktinya saat menjalankan `/case reanalyze`
### 1.3.1 · 17 Des 2026
Pembaruan v1.3.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Menampilkan langsung lampiran screenshot, video, dan audio bukti (hingga 4 berkas) di atas kartu peninjauan perkara beserta tautan langsung ke arsip dan thread laporan agar pemeriksa tidak mengira bukti kosong
### 1.3.0 · 17 Des 2026
Pembaruan v1.3.0 untuk menghadirkan 10 fitur keadilan, tata kelola eksekutif PM+, simulator dry-run, pemisahan putusan banyak terlapor, rollback sanksi, dan audit preseden.

**✨ Fitur Baru (3)**
- Menambahkan indikator skor kalibrasi niat dan candaan, deteksi pola laporan berulang 30 hari, serta perlindungan mode pelapor anonim pada pemeriksaan perkara
- Menambahkan simulator dry-run `/simulate-case`, panel putusan terpisah per individu untuk perkara banyak terlapor, serta wizard `/koreksi rollback` untuk membatalkan putusan keliru
- Menambahkan antrean audit preseden `/legal review-precedents`, penjadwal kandidat pemutihan bobot KHK Pasal 17, dan ringkasan keadilan bulanan `/legal fairness-digest` ke saluran tinjauan eksekutif

**🐞 Perbaikan & Peningkatan (1)**
- Menjaga kelancaran pengiriman Teguran Lisan otomatis pada prosedur tenggat 1x24 jam profil serta meneruskan laporan eskalasi tingkat lanjut dan digest ke saluran eksekutif PM+
## Seri 1.2
> Pembaruan seri 1.2.








### 1.2.7 · 17 Des 2026
Pembaruan v1.2.7 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (3)**
- Memperbaiki pemetaan golongan pasal hukum KHK agar sesuai Amandemen VI, memisahkan pelanggaran Pasal 12A agar tidak melonjak ke sanksi berat, serta mereset durasi saat Teguran Lisan
- Menambahkan prosedur Teguran Lisan 1x24 jam untuk pelanggaran foto profil/bio sebelum penjatuhan bobot, mengecualikan Teguran Lisan dari tampilan publik #caveine-court, serta menyesuaikan catatan hak banding untuk Golongan IV-VI
- Memperketat keamanan akses lintas bot ke daftar kasus banding, mencegah penyalahgunaan frasa Katup Koreksi oleh pemohon yang tidak berhak, serta mencegah pemrosesan ganda pada pengumpulan bukti dan verifikasi usia
### 1.2.6 · 17 Des 2026
Pembaruan v1.2.6 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Memvalidasi dan memperbaiki rujukan pasal, ayat, serta huruf PAK/KHK secara otomatis berdasarkan dokumen hukum aktif agar tidak terjadi rujukan ayat atau huruf yang keliru
### 1.2.5 · 17 Des 2026
Pembaruan v1.2.5 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Mencegah mention di dalam pesan terusan (forward) ikut terbaca sebagai terlapor secara otomatis sementara seluruh bukti terusan tetap diteruskan ke pemeriksaan
### 1.2.4 · 17 Des 2026
Pembaruan v1.2.4 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Memastikan thread draft pengumpulan bukti yang sudah dikunci tetap tertutup rapat tanpa terbuka kembali akibat penutupan ganda
### 1.2.3 · 17 Des 2026
Pembaruan v1.2.3 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Memperbaiki lampiran gambar bukti agar selalu tampil sebagai gambar (bukan berkas .bin) serta menampilkan penjelasan diskresi tambahan di thread laporan saat perkara selesai
### 1.2.2 · 16 Des 2026
Pembaruan v1.2.2 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Menjaga keselarasan bobot, golongan, dan jenis sanksi agar tidak terjadi ketidaksesuaian, menampilkan lama pembatasan atau blokir sementara secara jelas (misalnya 1 jam atau 1 hari), serta menambahkan kolom khusus diskresi tambahan pada kartu pemeriksaan dan putusan
### 1.2.1 · 16 Des 2026
Pembaruan v1.2.1 untuk mendukung penindakan banyak terlapor sekaligus dan memastikan pemeriksaan perkara tidak mengirim kartu error ke ruang review saat layanan AI sibuk.

**🐞 Perbaikan & Peningkatan (2)**
- Mendukung penindakan banyak terlapor sekaligus dalam satu perkara baik melalui tiket laporan maupun perintah `/case analyze`
- Memperluas rotasi percobaan seluruh kunci dan model berkapasitas besar serta mencegah kartu error AI terkirim sebagai hasil pemeriksaan ke ruang review
### 1.2.0 · 16 Des 2026
Pembaruan v1.2.0 untuk memantau kesehatan engine dan pemakaian kuota harian melalui perintah /legal engine serta menyamakan sistem cadangan kuota dengan CaveineAI.

**✨ Fitur Baru (5)**
- Menambahkan perintah `/legal engine` untuk melihat kondisi masing-masing kunci layanan, sisa kuota harian jalur cadangan berkapasitas besar, pemakaian per jalur, serta status aturan hukum
- Menyimpan catatan pemakaian dan status jeda kuota harian agar tetap terjaga meskipun bot menyala ulang
- Mendukung pengiriman pesan terusan (forward) berisi teks, gambar, video, maupun tautan asal secara langsung ke dalam ruang pengumpulan bukti
- Menetapkan batas lampiran pemeriksaan menjadi maksimal 1 video dan 2 gambar (atau 6 gambar tanpa video) serta maksimal 15 tautan pesan Discord
- Menambahkan tombol `Force Putusan` pada panel pemeriksaan perkara untuk mengusulkan bobot sanksi, alasan, serta catatan diskresi secara manual dengan persetujuan berjenjang di ruang review

**🐞 Perbaikan & Peningkatan (1)**
- Menyeimbangkan penilaian laporan agar candaan internal antarwarga, satir ringan, maupun pelanggaran awal tidak langsung dijatuhi sanksi berat secara kaku
## Seri 1.1
> Pembaruan seri 1.1.





### 1.1.3 · 16 Des 2026
Pembaruan v1.1.3 untuk mengurangi pemakaian memori agar bot tidak mati mendadak saat menganalisis banyak gambar, serta menambahkan pilihan otomatis pada perintah analisis ulang.

**🐞 Perbaikan & Peningkatan (5)**
- Meringankan pemrosesan lampiran gambar agar bot tetap stabil dan tidak kehabisan memori saat menangani laporan dengan banyak screenshot
- Menambah batas waktu tunggu pemeriksaan gambar dan menghapus jalur lama yang sudah tidak aktif agar perintah analisis ulang tidak terjebak lama
- Menambahkan daftar saran otomatis pada perintah `/case reanalyze` supaya thread laporan privat lebih mudah ditemukan dan dipilih
- Memperbaiki rotasi 3 kunci layanan AI agar pergantian kunci dan model berkapasitas besar berjalan merata dan tidak terus menumpuk pada kunci pertama
- Memastikan hasil akhir pemeriksaan selalu dikeluarkan dalam format keputusan terstruktur meskipun seluruh alat bantu sudah dipanggil berulang kali
### 1.1.2 · 16 Des 2026
Pembaruan v1.1.2 untuk memastikan penerimaan laporan dan pengumpulan banyak bukti berjalan lancar di server utama serta menyelaraskan penutupan tiket dengan `Caveine Support`.

**🐞 Perbaikan & Peningkatan (9)**
- Memperbaiki pembukaan ruang kumpul banyak bukti saat menjalankan perintah analisis laporan agar berjalan lancar dan langsung mengundang petugas
- Memastikan pengaturan mode aktif di server utama langsung dikenali setelah bot menyala ulang sehingga laporan warga segera ditangani
- Menyelaraskan penerimaan tiket banding dengan pengaturan mode aktif server utama serta menghindari jalur pemrosesan yang sudah tidak aktif
- Mencegah thread terkunci terbuka kembali dan mengisi alasan penutupan perkara secara otomatis agar `Caveine Support` dapat menutup tiket beserta pemberitahuan pesan pribadi ke pelapor
- Menghilangkan tombol ganda pada ruang kumpul banyak bukti serta mencegah analisis ganda dan kemacetan pemeriksaan laporan
- Menambahkan perintah `/case reanalyze` untuk mengulang pemeriksaan laporan yang tertunda serta membatasi antrean pemrosesan agar tetap stabil saat banyak laporan masuk bersamaan
- Menyertakan rujukan perkara terdahulu yang terkait secara otomatis saat meninjau sanggahan dan langsung memperbarui alasan pada kartu peninjauan utama
- Memastikan ruang kumpul banyak bukti tidak otomatis menutup sebelum bukti dikirim dan langsung mengunci serta menutupnya setelah analisis selesai diteruskan
- Mencegah lampiran gambar yang sama tercatat dan terkirim ganda ke catatan persidangan saat bukti sudah diarsipkan
### 1.1.1 · 16 Des 2026
Pembaruan v1.1.1 untuk merapikan panduan format laporan di awal tiket pengaduan.

**🐞 Perbaikan & Peningkatan (6)**
- Menampilkan panduan format laporan terstruktur (Terlapor, Kronologi, Bukti, Tautan) saat tiket pengaduan baru dibuka
- Menyempurnakan pembacaan konteks balasan antaranggota dan membedakan kata kasar dalam batas wajar dengan kata kasar berlebihan sesuai ketentuan yang berlaku
- Memperluas jangkauan pembacaan konteks hingga 100-150 pesan secara ringkas agar bot lebih memahami alur percakapan ramai
- Merapikan konfirmasi eksekusi sanksi dengan tampilan kartu yang langsung mengunci tombol setelah ditekan, serta menjaga penutupan dan penguncian tiket otomatis setelah 15 detik
- Menyimpan tautan lampiran bukti dari arsip migrasi Nadeko ke catatan internal perkara bila tersedia
- Menggabungkan laporan ganda untuk insiden yang sama secara otomatis baik dari deteksi radar maupun beberapa tiket warga agar tidak terjadi penindakan ganda
### 1.1.0 · 16 Des 2026
Pembaruan ini meningkatkan ketelitian penilaian laporan, menambahkan perlindungan terhadap akun yang diduga diretas, menyelaraskan wewenang Pelaksana Tugas, serta merapikan alur penutupan tiket laporan.

**✨ Fitur Baru (1)**
- Menambahkan pemeriksaan otomatis dugaan akun diretas yang menyebarkan tautan penipuan atau promosi perjudian agar langsung dibersihkan dan menunggu persetujuan GubDa

**🐞 Perbaikan & Peningkatan (3)**
- Menjaga agar analisis pelanggaran tidak langsung menjatuhkan sanksi berat tanpa konteks percakapan yang cukup serta menyesuaikan aturan teguran lisan dan bobot sanksi
- Mengunci tombol pengaduan selama proses berjalan, menyapa pelapor saat laporan selesai diproses, dan menutup tiket otomatis setelah jeda 15 detik
- Menyelaraskan wewenang Pelaksana Tugas dari `Caveine Support` agar jabatan rangkapan seperti Plt GubDa, Plt Menteri, atau Plt Public Officer otomatis mengikuti tingkatan tugasnya termasuk hingga masa pengingat hari ke-25
## Seri 1.0
> Rilis perdana Caveine Arbiter untuk membantu penegakan hukum komunitas berbasis Piagam Agung Kekaisaran dan Kitab Hukum Kekaisaran secara adil, transparan, dan terukur.

### 1.0.0 · 16 Des 2026
Rilis awal Caveine Arbiter v1.0.0 sebagai pendamping moderasi dan persidangan komunitas Empire of Caveine.

**✨ Fitur Baru (10)**
- Menambahkan dukungan pemantauan bukti pelanggaran teks, gambar, suara, video hingga 25 MB, dan dokumen secara teratur untuk menjaga keadilan pemeriksaan
- Menambahkan alur penerimaan laporan `report-*` lengkap dengan daftar periksa bukti, penggabungan laporan ganda, tanya-jawab pelapor bersama pengurus, serta ruang kumpul banyak bukti saat analisis manual
- Menambahkan layar pemeriksaan laporan satu halaman lengkap dengan fitur `Sanggahan`, pengingat berjenjang agar laporan tidak terbengkalai, penghapusan pesan berbahaya setelah bukti diamankan, serta pencatatan bobot sanksi dan teguran lisan otomatis
- Menambahkan alur verifikasi usia di bawah umur oleh Public Officer, pengiriman tautan undangan aktif saat masa tunggu selesai, serta pencabutan tanda surat peringatan otomatis jika bobot pelanggaran sudah turun
- Menambahkan ruang persidangan banding `appeal-*` dengan susunan majelis hakim berjenjang, pemeriksaan bukti tersimpan, izin masuk sementara banding, dan penerimaan eskalasi otomatis dari bot penjaga lain
- Menambahkan perintah `/warnlog` untuk memeriksa riwayat peringatan dan teguran lisan lengkap dengan ID kasus, waktu, petugas, alasan, serta tampilan coretan untuk catatan yang sudah dicabut
- Menambahkan grup perintah `/koreksi` untuk mengurangi bobot peringatan, mencabut sanksi, membuka pembatasan chat atau suara, serta menyesuaikan atau mencabut masa blokir sementara sesuai aturan yang berlaku
- Menambahkan perintah `/legal migrate-nadeko` untuk memindai dan memindahkan arsip peringatan lama ke catatan `/warnlog` dengan format kode `LEG-YYYY-NNNN` yang dapat diperiksa maupun dibanding
- Menambahkan grup perintah `/case`, `/sanction`, `/legal`, `/sandbox`, dan `/changelog` yang rapi serta siap dijalankan
- Menambahkan perintah `/changelog` untuk membaca riwayat pembaruan resmi bot secara privat

**🐞 Perbaikan & Peningkatan (2)**
- Memperbaiki pemilihan daftar kasus aktif agar laporan yang sudah siap dikonfirmasi tetap ikut terpantau oleh pengingat batas waktu otomatis
- Menyinkronkan pencabutan pembatasan serta pembelajaran otomatis pada setiap putusan banding baik yang diterima maupun ditolak, dan membuka blokir sementara umum secara otomatis saat masanya berakhir
