# Skill: Buffer Integration

## Tujuan
Menyimpan draft konten lengkap dengan caption dan media pada kanal yang tepat.

## Prasyarat
- Organisasi Buffer dan kanal telah diidentifikasi dari respons akun/daftar kanal.
- Kanal target berstatus terhubung.
- Caption dan visual telah lolos pemeriksaan.
- Untuk media: tersedia direct HTTP(S) URL yang publik, dapat diunduh langsung, stabil, dan tidak kedaluwarsa.
- Metadata sesuai kebutuhan platform.

## Prosedur
1. Periksa akun/organisasi bila ID belum diketahui.
2. Periksa daftar kanal dan status koneksi; gunakan ID persis dari hasil tool.
3. Cocokkan service, tipe kanal, dan format konten.
4. Periksa syarat media platform. Instagram feed membutuhkan gambar/video dan metadata `instagram.type`; TikTok membutuhkan aset video atau image yang didukung. Cover gambar tidak boleh diklaim sebagai video. Threads dapat berupa teks saja atau dengan media.
5. Untuk media, pastikan URL direct-download yang stabil sudah tersedia sebelum memanggil Buffer. Jangan memakai local path, Dropbox preview page, atau URL sementara/single-use/expiring.
6. Buat post dengan `saveToDraft=true`. Untuk draft, jangan gunakan mode queue, schedule, atau publish.
7. Sertakan aset dan metadata yang tepat.
8. Verifikasi respons Buffer: post ID, status `draft`, teks, channel ID/service, jumlah dan jenis media, serta error.
9. Catat hasil dalam log konten.

## Catatan integrasi Dropbox
- Dropbox adalah tempat penyimpanan aset Tropisip.
- Dropbox `download_link` yang tersedia melalui konektor bersifat single-use, sementara (60–900 detik), dan dikonsumsi oleh request HTTP pertama. Buffer mensyaratkan URL yang stabil dan tidak kedaluwarsa, sehingga temporary Dropbox download link tidak kompatibel dan tidak boleh dipakai.
- Dropbox `create_shared_link` pada konektor saat ini hanya menghasilkan link privat view-only, bukan public/anyone-with-link. Preview link juga bukan direct media URL.
- Jika URL media stabil belum tersedia, jangan mengarang URL atau mengklaim media terpasang. Simpan aset di Dropbox, lanjutkan hanya draft teks pada kanal text-only yang sesuai, dan tandai draft media sebagai `Blocked: stable public media URL unavailable`.
- Gunakan hosting/CDN stabil yang disetujui pemilik bila dibutuhkan untuk menghubungkan Dropbox ke Buffer.

## Syarat minimum platform
- Threads: teks dapat berdiri sendiri; media opsional.
- Instagram: feed perlu gambar/video dan metadata tipe. Single video feed gunakan `reel` sesuai aturan Buffer; feed gambar gunakan `post`.
- TikTok: perlu aset video atau image yang didukung; ikuti tipe kanal dan persyaratan Buffer terkini.

## Larangan
- Jangan gunakan `shareNow`, `addToQueue`, `shareNext`, atau `customScheduled` jika tujuannya hanya menyimpan draft.
- Jangan mengklaim draft berhasil tanpa respons sukses Buffer.
- Jangan mengklaim media terpasang jika `assets` pada respons Buffer kosong.
- Jangan menjadwalkan atau menerbitkan tanpa approval eksplisit pemilik.
