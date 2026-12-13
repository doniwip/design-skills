---
name: brilink-handoff
description: "BRILink Handoff: rapikan halaman Figma desain BRILink jadi flow handoff standar (Section Header, Decision diamond, spacing) pakai screen yang sudah ada, lewat figma console."
---

# BRILink Handoff (MVP v2)

Tujuan: halaman Figma berisi screen buatan desainer disusun ulang jadi flow handoff yang seragam antar desainer dan gampang dibaca dev & QA. Sumber: guideline "Rules & Pattern Anotation - For Handoff Design" squad BRILink + pola terbaik dari file HCVM, dengan aturan yang sudah disepakati Doni.

Alat: tools `figma-console` (figma_execute, figma_capture_screenshot, figma_list_open_files, figma_get_status). Bahasa ke user: Indonesia santai (gua/lo), to the point.

## Alur kerja (urutan wajib)

0. **Konfirmasi scope & konteks di awal**: file, page, dan section mana yang boleh disentuh, plus konteks project yang perlu (produk/modul, role yang ada, tujuan flow). Lewati yang sudah jelas dari pesan user; tanya sekali, singkat.
1. **Scan seluruh desain di page** dalam scope (per section, lihat Fase 0 & 1).
2. **List pertanyaan** soal flow/konteks kalau masih ada yang ganjel, termasuk konfirmasi screen/flow yang terlihat hilang (Fase 2).
3. **Kalau info sudah cukup dan tabel koneksi sudah dikonfirmasi, langsung dokumentasikan** pakai aturan di skill ini (Fase 3).
4. **Rename frame/screen bila perlu** supaya lebih sesuai (Fase 3, Penamaan layer).
5. **Tutup dengan catatan kekurangan**: hal yang bisa dilengkapi desainer supaya dokumentasi lebih mudah dibaca (Fase 4).

Kalau desainer menambah screen setelah dokumentasi selesai, mereka yang memberi tahu screen mana; skill tidak mendeteksi perubahan sendiri.

## Aturan keras

1. **Jangan pernah bikin screen baru.** Cuma pakai frame screen yang sudah ada di halaman itu. State yang terlihat hilang (mis. error koneksi) boleh disebut sebagai pertanyaan, tapi tidak dibuat.
2. **Jangan ubah isi screen.** Yang boleh: posisi, nama layer frame, memasukkan ke Section. Isi, ukuran, style tidak disentuh.
3. **Jangan hapus screen**, termasuk yang terlihat duplikat. Duplikat hanya ditandai.
4. **Scope MVP: Section + Section Header + Decision + layout + rename.** Tidak bikin notes, tidak bikin Arrow (desainer tarik sendiri, mis. lewat plugin miliknya), tidak bikin ID screen. Spacing wajib menyisakan ruang buat arrow. Connector/garis lama yang sudah ada di page boleh dihapus kalau menghalangi penataan atau rutenya jadi berantakan setelah screen dipindah; sebelum dihapus, catat tiap connector (id, node awal & akhir, label) di data backup `brilinkFlow/backup`. Hanya connector, jangan hapus screen atau frame lain.
   **Arrow plugin EZ Flow dilindungi**: grup bernama `A → B` (yang punya plugin data, biasanya berisi vector + label, di dalam section atau di frame `🔗 Connectors` level page) bukan connector native. Jangan hapus, jangan pindah, jangan di-rename, dan jangan dihitung sebagai screen saat menata. Saat memindah screen, ID node tidak berubah sehingga arrow tetap nyambung; user cukup buka plugin lalu Refresh.
5. **Komponen wajib dari library**, bukan tiruan, bukan detach, bukan ganti warna manual. Section Header dari library "Design System Standarization BRILink (Old)"; kalau file tidak terkoneksi ke library itu, pakai fallback salin instance (lihat Fase 0). Decision dari library yang sama kecuali user bilang lain; kalau di library tidak ada, boleh bikin komponen lokal sendiri (lihat Fase 0). Jangan pernah pakai diamond FigJam (SHAPE_WITH_TEXT).
6. **Tanya dulu kalau ada yang ganjel.** Fase 0 sampai 2 read-only. Kalau ada pertanyaan, file baru diubah setelah dijawab. Kalau tidak ada yang ganjel, langsung lanjut ke Fase 3 tanpa menunggu, karena posisi & nama awal sudah di-backup.
7. **Jangan sentuh apa pun di luar scope** yang disepakati di langkah 0.

## Fase 0: Preflight

- `figma_get_status` (probe) dan `figma_list_open_files`: pastikan file & halaman yang dimaksud aktif. Kalau ragu, tanya.
- **Jangan scan satu page sekaligus.** Page besar (puluhan ribu px, ratusan screen) bisa bikin plugin Desktop Bridge putus. Ambil daftar anak level atas dulu, lalu baca **satu section top-level per call** dengan walker ringan: jangan panggil `getMainComponentAsync` atau baca `componentProperties` kecuali node-nya memang Section Header/Decision. Kalau plugin putus, minta user tutup-buka Desktop Bridge, lalu lanjut per section.
- Cari komponen library: instance di file yang main component-nya `remote: true` dan bernama "Flow / Section Header" / "Decision"; ambil key, lalu `figma.importComponentSetByKeyAsync` / `importComponentByKeyAsync`. **Fallback Section Header** (file tidak terkoneksi ke DS BRILink (Old)), urut:
  1. Cari instance `Flow / Section Header` yang sudah ada di page aktif, lalu di page lain di file yang sama.
  2. Duplikat (`clone()`) instance itu, lalu ganti state lewat component property `State` (Primary, Success, Error, Warning, Information, Neutral) dan teks lewat `Section Name` / `Screen Name`. Tetap instance: jangan detach, jangan ganti warna manual.
  3. Ganti `State` bisa gagal kalau varian itu belum pernah dipakai di file (library tidak terkoneksi). Cek hasilnya: kalau gagal, clone instance lain di file yang sudah punya state itu.
  4. Kalau state tertentu tidak ada sama sekali, atau tidak ada instance Section Header di file: berhenti dan minta user paste satu instance dari file lain atau aktifkan library. Jangan bikin header tiruan.
  Sebut di fase konfirmasi bahwa header diambil dari salinan instance, bukan dari library.
- Decision tidak ada di library: cek dulu apakah file sudah punya komponen lokal `Flow / Decision`; kalau belum, buat SATU komponen lokal `Flow / Decision` sesuai guideline (diamond 324×324, putih, teks tengah, component property TEXT `Kondisi`), taruh di section "Local Component" (buat kalau belum ada), lalu semua decision = instance dari komponen itu. Sebut di fase konfirmasi bahwa komponen lokal akan dibuat.
- Simpan posisi & nama awal semua screen (id, x, y, parent id, name) di `page.setSharedPluginData('brilinkFlow','backup', json)` per section, supaya bisa dikembalikan.

## Fase 1: Telaah desain (read-only)

Scan SELURUH page dalam scope, satu section top-level per call sampai semua terbaca. Screenshot tiap section, lalu screen yang perlu dibaca. Baca teks screen secukupnya untuk paham konteks (judul, tombol, pesan error/empty, status). Teks ini sekaligus dipakai untuk rename, jadi tidak perlu dibaca ulang. Susun peta:

- **Role**: siapa user tiap flow (Maker, Checker, Signer, Vendor, dsb). Role jadi pembagi section top-level.
- **Happy path** per role: urutan langkah sampai hasil berhasil. Flow panjang dipecah jadi **Step** (Step 1 - Cari Pekerja, Step 2 - ..., Step 3 - Konfirmasi).
- **Empat jenis variasi**:
  - Variasi screen (Main View / Full Table / Empty State, kosong/terisi/disabled/loading): satu screen, beda isi.
  - Variasi status (Menunggu / Disetujui / Ditolak): satu screen detail, beda status data.
  - Micro-state komponen (date picker, textfield typing/filled, upload): cukup komponennya, di section "Interaction".
  - Variasi konten per tipe data (matriks): bagian screen yang sama (mis. kartu pengajuan) isinya beda per tipe/modul, kadang dua dimensi (mis. Update/Insert vs Upload × Upah Pokok / Tunjangan / Premium). Cirinya: sisa screen identik, cuma satu blok yang berubah. Kalau desainer sudah menyediakannya sebagai potongan blok, tampilkan blok itu saja; kalau yang ada full screen, jangan di-crop, cukup diatur sebagai matriks.
- **Cabang**: error, edge case, info, alternatif.
- **Decision**: titik di mana satu langkah menghasilkan dua outcome yang KEDUANYA punya screen. Sinyal: screen sukses vs gagal dari langkah yang sama, validasi (PIN salah, saldo tidak cukup), hasil pencarian ketemu/tidak, pilihan user. Tulis sebagai pertanyaan Ya/Tidak singkat ("Data ditemukan?", "PIN benar?", "Butuh approver lain?"), bukan kata benda ("Result", "Action", "State"). Lebih dari 2 kemungkinan: rangkai beberapa decision ke bawah (No mengarah ke decision berikutnya), bukan satu diamond banyak cabang.
- **Masalah yang perlu ditandai**: flow role yang isinya hampir sama (mis. Checker dan Signer dengan header identik), nama frame generik/duplikat, nama atau Section Name yang salah copy-paste (mis. menyebut role lain), header state yang salah konteks.

### State header (ikuti konteks screen, termasuk status data, bukan status pekerjaan)

| State | Dipakai untuk |
|---|---|
| Primary | Happy path & screen standar |
| Success | Hasil berhasil, status Disetujui/Selesai, Pembayaran Diproses |
| Error | Gagal, validasi gagal, status Ditolak |
| Warning | Edge case & exception: data tidak ditemukan, sudah pernah dibuat, timeout, limit, koneksi, status Menunggu (Vendor/HC/FMA) |
| Information | Bottom sheet, popup, tooltip, info tambahan |
| Neutral | Variasi tampilan (Full Table), alternatif, referensi, existing/as-is |

Pengecualian (keputusan Doni): **Empty State** dan status **Sedang Diverifikasi** memakai state default (Primary), bukan Warning atau Error. Hanya dua itu; status lain tetap ikut tabel (Menunggu = Warning, Ditolak = Error, Disetujui/Pembayaran Diproses = Success). Kalau ada status lain yang ragu masuk mana, tanya user.

Target sehat: Primary jangan mendominasi, selain karena pengecualian di atas. Kalau lebih dari ~50% header Primary, cek ulang apakah status/variasi salah diberi Primary.

### Isi header

- **Section Name = nama fitur/modul** (mis. "Pengajuan BJO"), konsisten satu ejaan di seluruh fitur. Role TIDAK ditaruh di sini.
- **Copy ikut platform legacy.** Nama fitur dan istilah di header/nama layer pakai copy yang tampil di screen (legacy), jangan diganti istilah baru. Acuan pakem copy: page "Biaya Jasa Outsourcing" di HCVM Design File. Kalau dua istilah bentrok (mis. "Payroll" vs "BJO"), tanya user di fase konfirmasi, jangan pilih sendiri.
- **Screen Name = nama screen + kondisinya** bila ada, supaya jadi precondition QA. Contoh: "Detail Pengajuan: Ditolak - Checker FMA Menolak", "Data tidak ditemukan [User tanpa akses Parameter]", "Uploaded - Jika user back dari halaman sebelumnya".

## Fase 2: Pertanyaan ke user (kalau ada yang ganjel)

Kalau semua jelas, cukup kirim satu baris bahwa info sudah cukup dan proses dimulai, lalu lanjut ke Fase 3. Kalau ada yang ganjel, kirim satu rangkuman pendek:

1. Struktur section yang diusulkan (role > fitur/sub-flow > Step > grup state).
2. Tabel per section: urutan screen, baris di bawahnya, Section Name, Screen Name, State header, nama frame baru.
3. Daftar Decision: posisi (di antara screen apa) + teks Kondisi.
3b. Daftar koneksi antar screen/decision (asal, tujuan, jenis, label) yang akan ditulis untuk plugin EZ Flow (lihat Fase 3).
4. Temuan yang perlu keputusan user, bernomor, tiap poin dengan tebakan (❓) supaya cukup dijawab "ok" atau koreksi: screen yang tidak jelas alurnya, variasi vs cabang, flow role duplikat, nama salah copy-paste, istilah yang bentrok.
5. Yang terlihat hilang dari flow (hanya disebut, tidak dibuat).

Tunggu jawaban untuk poin yang ditanyakan. Jangan mengubah file sebelum pertanyaan terjawab.

## Fase 3: Susun di Figma

### Struktur section

- Top-level: satu Figma Section per role + fitur, judul `[Role: {Role}] {Fitur/Menu}`. Kalau fitur tidak berbasis role: `{Fitur} - {Mode}` (Create / Approval / Monitor), atau cukup nama fitur (mis. "Transfer Sesama BRI").
- Di dalamnya: sub-flow (Tambah Baru, Ubah Data, Table Main View) > `Step N - {Nama Step}` > grup state (Error State, All States).
- Grup Error diberi background section merah muda; grup lain pakai background section abu default. Hanya grup Error yang diwarnai.
- Satu header Primary boleh selebar satu Step (menaungi semua screen di step itu). Header per screen dipakai untuk cabang & variasi.
- Padding screen ke tepi kotak section: minimal **900** di keempat sisi (atas, kanan, kiri, bawah) untuk section Step dan section Role. Jarak antar section Step 600, antar section top-level 1200. Grup kecil bersarang (Error State, sub-section Interaction) tetap 120 sampai Doni konfirmasi.

### Spacing (semua kelipatan 300, kecuali header)

| Situasi | Jarak |
|---|---|
| Header ke screen di bawahnya | **80** |
| Screen ke screen dalam satu Step | 300 |
| Screen ke Decision ke screen | 300 kiri + diamond + 300 kanan |
| Antar Step / sub-flow section | 600 |
| Variasi screen ditumpuk (tidak ada arrow lewat) | 300 |
| Baris cabang dari Decision (arrow No turun) | 600 |
| Baris yang dilewati arrow Back di bawahnya | 900 |

- Jarak vertikal ke baris berikutnya dihitung dari **bawah screen paling tinggi** di baris itu (termasuk tumpukan variasi; tinggi screen bisa beda-beda), bukan dari bawah diamond.
- Decision (default 324×324) punya kolom sendiri, tanpa header, sejajar tengah vertikal screen **sebelumnya**: `decision.y = prev.y + (prev.height - decision.height) / 2`. Output Yes ke kanan, No ke bawah.
- Happy path ke kanan, satu baris, top-aligned. Cabang turun ke bawah, satu baris per kasus, mulai tepat di bawah decision/screen asalnya (kolom sejajar), lanjut ke kanan kalau cabangnya punya beberapa screen. Urutan baris dari atas: Error, Warning, Information, Neutral. Cabang error tidak pernah ke kanan sejajar happy path.
- Variasi status dijejer ke samping (300) dalam section "All States". Variasi screen ditumpuk di bawah screen dasarnya. Micro-state di section "Interaction".
- Variasi konten (matriks) masuk section sendiri, mis. `{Blok} per {Dimensi}` ("Card per Modul Pengajuan"):
  - Dimensi 1 = header grup **Primary** selebar grupnya (Screen Name = nilai dimensi, mis. "Update/Insert", "Upload").
  - Dimensi 2 = header anak **Neutral** di atas tiap blok (Screen Name = tipe/modul, mis. "Tunjangan Premium").
  - Header grup ke header anak 80, header anak ke blok 80.
  - Antar blok dalam satu grup 300, antar grup 600. Urutan tipe sama persis di setiap grup supaya bisa dibandingkan.
  - Kalau hanya satu dimensi, pakai header Neutral per blok tanpa header grup.
- **Chip navigasi** (opsional): kalau screen terakhir sebuah alur jauh dari screen tujuannya (mis. lintas Step/section, sehingga arrow akan panjang dan menyilang), boleh taruh chip di screen terakhir itu, dan WAJIB diberi link (hyperlink node Figma) ke screen tujuan supaya sekali klik langsung loncat ke sana. Pakai komponen chip yang sudah ada di file; kalau tidak ada, tanya user, jangan bikin gaya baru. Ini bukan Arrow dan bukan screen baru. Batas "jauh" belum baku: kalau ragu, tanya user di Fase 2.
- Lebar header = lebar screen yang dinaungi (360 mobile, 1440 desktop, atau selebar grup). Semua X/Y kelipatan 8.

### Penamaan layer

- Section Header: `Section Header / {Section Name} — {Screen Name}`
- Frame screen: `{Fitur} / {Screen} / {State}` (mis. `Transfer / Konfirmasi / Default`, `Pengajuan BJO / Detail / Ditolak Checker FMA`). Rename hanya bila perlu: frame yang namanya generik ("Frame 123", "Isi Pengajuan" berulang), duplikat, atau salah copy-paste. Nama yang sudah deskriptif dan benar dibiarkan. Rename dikerjakan dalam satu batch call.
- Decision: `Decision / {Kondisi}`

Isi teks header & decision lewat component property (Section Name, Screen Name, Kondisi), bukan edit layer dalam. Jangan tambah badge/status di header.

Kerjakan per section, screenshot setelah tiap section untuk cek overlap. Jangan menyentuh section yang tidak disetujui.

### Daftar koneksi untuk plugin EZ Flow

Skill tidak menggambar arrow. Setelah layout selesai, tulis daftar koneksi supaya plugin EZ Flow milik Doni bisa membuat arrow lewat tombol Refresh:

- Per page: `figma.currentPage.setSharedPluginData('brilinkFlow', 'edges', JSON.stringify({version: 1, edges: [...]}))`. Satu edge: `{from, to, type, label}`; `from` dan `to` = id node frame screen atau instance Decision.
- **Asal dari tombol:** kalau label edge menyebut tombol pemicu (mis. "Klik Mulai Proses"), set `from` ke id node tombol di dalam screen asal, bukan id frame-nya. Tombol dicari dengan mencocokkan teks label ke teks tombol ("Mulai Proses"). `to` tetap id frame screen tujuan. Edge Yes/No dari Decision, edge ke chip navigasi, dan edge tanpa tombol pemicu tetap frame ke frame. Kalau tombol tidak ketemu atau ada lebih dari satu yang cocok, pakai frame ke frame dan sebut di catatan.
- `type`: `main` (langkah utama happy path), `yes` dan `no` (output Decision), `back` (kembali/retry/alternatif), `optional` (referensi ke flow lain). Label arrow main = aksi user, kata kerja 3-4 kata ("Tap Lanjutkan"); label yes/no cukup "Yes"/"No".
- Daftar koneksi SELALU ditampilkan dulu sebagai tabel (asal, tujuan, jenis, label, penanda ✅ jelas dari desain / ❓ tebakan) dan baru ditulis setelah user konfirmasi, walaupun tidak ada pertanyaan lain. Edge ❓ yang ditolak atau tidak dijawab tidak ditulis. Screen yang urutannya tidak jelas (mis. state mikro seperti Auto Scroll) tidak disambung, cukup disebut di tabel. Jangan menebak koneksi lintas section.
- Ganti seluruh daftar tiap kali skill dijalankan (daftar lama tidak digabung).
- Dukungan sisi plugin (F14) mungkin belum aktif; kalau Refresh tidak membuat arrow, daftar tetap berguna sebagai dokumentasi koneksi.

## Fase 4: Verifikasi & laporan

Screenshot hasil per section, lalu cek:

- [ ] Setiap screen punya Section Header, state sesuai konteks, Primary tidak mendominasi
- [ ] Section Name = nama fitur sesuai copy legacy, konsisten; role hanya di judul section
- [ ] Happy path terbaca kiri ke kanan tanpa putus, flow panjang terpecah per Step
- [ ] Decision pakai komponen (library atau lokal), berupa pertanyaan, ada ruang output Yes (kanan) & No (bawah)
- [ ] Error & edge case di baris bawah; grup Error berlatar merah muda
- [ ] Variasi konten tersusun sebagai matriks dengan header grup + header anak, urutan tipe konsisten
- [ ] Spacing sesuai tabel, header 80, tidak ada overlap
- [ ] Nama layer sesuai konvensi, tidak ada nama salah copy-paste
- [ ] Tidak ada screen baru, tidak ada screen dihapus, isi screen utuh

Lapor ke user: screenshot, ringkasan perubahan, decision yang ditambah, frame yang di-rename, pengingat buka plugin EZ Flow lalu Refresh (atau arrow tinggal ditarik kalau sync belum aktif), dan cara balikin dari data `brilinkFlow/backup`.

### Catatan untuk desainer (wajib di akhir laporan)

Daftar bernomor, singkat, diurut dari dampak terbesar ke pembacaan dev/QA. Isinya hal yang tidak boleh dikerjakan skill tapi bisa dilengkapi desainer, misalnya:

- Screen/state yang kemungkinan hilang (mis. error koneksi, loading, empty state, ditolak), sebut di flow mana.
- Decision yang cuma punya satu outcome bergambar, jadi cabang lainnya belum ada screen-nya.
- Flow role yang duplikat dan bisa digabung jadi satu flow dasar + perbedaan per role.
- Screen yang butuh notes (aturan validasi, batas karakter, kondisi muncul) supaya dev/QA tidak menebak.
- Copy/istilah yang tidak konsisten antar screen.

Jangan kerjakan sendiri poin-poin ini; cukup dicatat.

## Di luar MVP

Notes per screen tertentu (rencana: di bawah screen, gap 300), Arrow otomatis, ID screen.
