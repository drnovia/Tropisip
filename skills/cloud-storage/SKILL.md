# Skill: Cloud Storage / Media Hosting

## Tujuan
Menyimpan aset Tropisip secara rapi di Dropbox dan menyiapkan media yang benar-benar dapat diambil Buffer. Dropbox adalah arsip/master storage; jangan menganggap setiap tautan Dropbox otomatis cocok untuk Buffer.

## Penyimpanan utama
Dropbox.

## Struktur
TROPISIP JUICE/
- 00 BRAND MASTER/Official Logo
- 00 BRAND MASTER/Brand Guidelines
- 01 PROMOTIONAL IMAGES/Humor
- 01 PROMOTIONAL IMAGES/Product Promotion
- 01 PROMOTIONAL IMAGES/Menu Carousel
- 02 VIDEO CONTENT/ASMR
- 02 VIDEO CONTENT/Reels TikTok
- 03 CAPTIONS
- 04 BUFFER DRAFTS

## Prosedur penyimpanan
1. Gunakan nama file yang konsisten dan hindari duplikasi.
2. Unggah hanya file final atau sumber yang memang diminta.
3. Untuk unggahan melalui konektor Dropbox, gunakan file attachment yang benar-benar tersedia pada percakapan. `upload_file` menerima file melalui file parameter, bukan path lokal `/mnt/data` atau URL bebas. Jangan membuat sendiri objek `source_file`.
4. Verifikasi status upload, path final, nama, ukuran, dan metadata Dropbox.
5. Jangan mengklaim file tersimpan sebelum Dropbox mengonfirmasi `completed`.

## Aturan URL untuk Buffer
1. Buffer membutuhkan URL HTTP(S) file media yang dapat diunduh langsung tanpa login. URL harus stabil dan tidak kedaluwarsa selama draft diproses atau diedit.
2. Dropbox shared preview URL bukan direct media URL. Jangan mengirim URL preview ke Buffer.
3. Konektor Dropbox yang tersedia dapat membuat temporary `download_link` yang single-use dan hanya berlaku 60–900 detik. Link tersebut dikonsumsi oleh request HTTP pertama, termasuk HEAD/Range. Karena Buffer mensyaratkan URL stabil, jangan gunakan temporary Dropbox `download_link` untuk aset Buffer.
4. Konektor `create_shared_link` saat ini hanya dapat membuat/reuse link privat view-only, bukan public/anyone-with-link. Jangan mengklaim link tersebut dapat diakses Buffer.
5. Jika perlu URL Buffer-compatible, gunakan hosting/CDN stabil yang disetujui pemilik. Dropbox tetap menjadi arsip master.
6. Jika belum ada hosting tersebut, hentikan pembuatan draft media di Buffer, simpan aset di Dropbox bila memungkinkan, dan laporkan dengan jelas bahwa media URL belum tersedia. Draft teks tanpa media hanya boleh dibuat pada kanal yang memang mendukung teks saja.

## Output log
Catat path Dropbox, nama file, ukuran, status upload, jenis akses, hosting URL, masa berlaku URL, hasil verifikasi, dan kanal Buffer yang memakai aset. Jangan simpan atau tampilkan temporary bearer URL sebagai tautan permanen.
