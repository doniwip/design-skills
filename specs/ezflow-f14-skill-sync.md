# F14 — Sinkronisasi koneksi dari skill (spec untuk EZ Flow)

Status: usulan, menunggu persetujuan Doni. Menambah PRD baru tanpa mengubah keputusan final di `docs/DECISIONS.md` (usulan Q16 di bagian 9).

## 1. Latar belakang
Skill Claude `brilink-handoff` menyusun halaman Figma (section, header, decision) lewat plugin Desktop Bridge milik `figma-console`. Skill itu tahu alur antar screen, tapi **tidak bisa membuat arrow EZ Flow**:
- Arrow EZ Flow disimpan di `setPluginData('fc')`, yang privat per plugin id. Plugin lain tidak bisa membaca atau menulisnya.
- Refresh sekarang hanya menggambar ulang arrow yang sudah ada.

Solusi: skill menulis **daftar koneksi** ke data bersama, EZ Flow membacanya saat Refresh dan membuat atau memperbarui arrow.

## 2. Tujuan
- Satu klik Refresh membuat semua arrow dari daftar koneksi, dengan style standar BRILink.
- Revisi desain: skill diminta menyusun ulang, daftar diperbarui, Refresh menyesuaikan arrow tanpa menyentuh arrow buatan manual.

## 3. Non-goals
- Skill tidak menggambar vector apa pun.
- Tidak mengubah arrow buatan manual (tanpa `source: 'skill'`).
- Tidak ada deteksi otomatis di background (tetap lewat Refresh).
- Tidak mengubah routing (tetap `computePath`).

## 4. Kontrak data (ditulis skill, dibaca plugin)
Lokasi: `figma.currentPage.getSharedPluginData('brilinkFlow', 'edges')`, string JSON, satu per page.

```ts
interface EdgeList {
  version: 1;
  edges: Edge[];
}
interface Edge {
  from: string;   // node id screen/decision asal
  to: string;     // node id tujuan
  type: 'main' | 'yes' | 'no' | 'back' | 'optional';
  label?: string; // opsional, mis. "Tap Lanjutkan"
}
```

Aturan:
- `from` dan `to` adalah node id Figma (stabil saat skill memindah atau me-rename frame).
- Kunci identitas edge = `from + to + type`. Dua edge dengan kunci sama dianggap duplikat, ambil yang pertama.
- `from === to` diabaikan.
- Versi tidak dikenal: abaikan seluruh daftar dan tampilkan notice.

## 5. Pemetaan type ke style
Nilai diambil dari komponen `Flow / Arrow` di DS BRILink (stroke 3px).

| type | color | dashed | heads | weight |
|---|---|---|---|---|
| main | `#2F6FD6` | tidak | end | 3 |
| yes | `#27AE60` | tidak | end | 3 |
| no | `#E84040` | tidak | end | 3 |
| back | `#2F6FD6` | ya | end | 3 |
| optional | `#A8B2BE` | ya | end | 3 |

Selain itu pakai `DEFAULT_STYLE`: `startSide: 'auto'`, `endSide: 'auto'`, `shape: 'elbow'`, label dari `edge.label`.

## 6. Perilaku
Perluas `refreshAll()` jadi dua tahap:

1. **Sync** (baru): baca daftar. Untuk tiap edge:
   - Cari arrow di page dengan `startId == from`, `endId == to`, dan `source === 'skill'`.
   - Tidak ada: panggil `createArrow(from, to, style)` lalu set `source: 'skill'` dan `edgeType` di `ConnectorData`.
   - Ada: perbarui `type`, `label`, dan style hasil pemetaan (kecuali sisi dan bentuk yang sudah diubah user; lihat bagian 7).
   - Node `from` atau `to` tidak ditemukan: lewati edge itu dan hitung sebagai "dilewati".
2. **Bersih-bersih**: arrow ber-`source: 'skill'` yang edge-nya sudah tidak ada di daftar dihapus.
3. **Redraw** semua arrow seperti sekarang.

Arrow tanpa `source` tidak pernah dibuat, diubah gayanya, atau dihapus oleh tahap sync.

## 7. Edit manual oleh user
Jika user mengedit arrow ber-`source: 'skill'` lewat F8, set `userEdited: true`. Sync berikutnya tetap menjaga keberadaannya, tetapi tidak menimpa `startSide`, `endSide`, `shape`, dan `color`. `type` dan `label` tetap mengikuti daftar.

## 8. Perubahan kode (perkiraan)
- `src/shared/types.ts`: tambah di `ConnectorData` field opsional `source?: 'skill'`, `edgeType?: Edge['type']`, `userEdited?: boolean`; tambah tipe `Edge`, `EdgeList`.
- `src/geometry`: tidak berubah.
- `src/main/code.ts`: fungsi `readEdges(page)`, `syncFromSkill(page)`, pemetaan `STYLE_BY_TYPE`; panggil di awal `refreshAll()`. Perluas notice `refreshed` dengan jumlah dibuat, dihapus, dilewati.
- `src/shared/messages.ts` dan `src/ui/i18n.ts`: kunci notice baru (EN dan ID), mis. "12 arrow dibuat, 1 dihapus, 2 dilewati".
- `test/`: unit test untuk parsing dan validasi `EdgeList`, pemetaan style, duplikat, dan self-edge (logika murni dipisah dari `figma.*`).

## 9. Dokumen yang ikut diperbarui
- `PRD.md`: tambah F14.
- `docs/DECISIONS.md`: tambah Q16, "Sumber koneksi dari skill lewat `sharedPluginData('brilinkFlow','edges')`; arrow ber-`source: 'skill'` dikelola sync, arrow manual tidak disentuh."
- `docs/TECH-NOTES.md`: model data dan alasan memakai shared plugin data.
- `docs/ROADMAP.md`: milestone M6.

## 10. Kriteria selesai
- Daftar 12 edge menghasilkan 12 arrow benar setelah satu Refresh, dengan warna dan garis sesuai bagian 5.
- Mengubah daftar (hapus 2, tambah 1) lalu Refresh: arrow skill menyesuaikan, arrow manual tetap utuh.
- Refresh kedua tanpa perubahan tidak membuat duplikat.
- Edge ke node yang sudah dihapus tidak menimbulkan error, hanya hitungan "dilewati".
- Refresh 200 arrow tetap di bawah 1 detik.

## 11. Catatan untuk sisi skill
- Skill menulis `edges` setelah menyusun layout dan mengonfirmasi daftar koneksi ke user.
- Skill tidak menghapus grup arrow EZ Flow maupun frame `🔗 Connectors`, dan tidak menghitungnya sebagai screen saat menata.
