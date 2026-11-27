# TROPISIP

**GOOD JUICE. GOOD VIBES.**

Repositori utama untuk dokumentasi merek, referensi produk, modul pemasaran, dan aset publik TROPISIP Juice.

## Ruang lingkup
- `brand-assets/`: aset master merek.
- `references/`: panduan merek, pilar konten, dan catatan katalog.
- `skills/`: modul pemasaran, strategi konten, copywriting, desain, sosial media, penyimpanan, Buffer, dan quality control.
- `campaigns/`: materi yang memang disetujui untuk dibagikan secara publik.
- `media/`: aset final yang hak penggunaannya sudah dipastikan.
- `buffer/`: template pencatatan operasional. Jangan menambahkan token, URL privat, atau data sensitif.

## Prinsip merek dan akurasi
1. Gunakan `brand-assets/tropisip-logo-master.webp` sebagai logo master. Jangan menggambar ulang, meniru, mengubah proporsi/warna/ejaan, memotong, atau menutup logo.
2. Verifikasi harga, ukuran, komposisi, ketersediaan, dan promo dengan katalog resmi terbaru. `references/product-catalog.md` adalah catatan historis, bukan daftar harga aktif.
3. Jangan mengarang bahan, resep, gramasi, manfaat kesehatan, atau klaim nutrisi.
4. Pisahkan omzet dari laba. Pertimbangkan HPP dan margin sebelum mengusulkan promo.
5. Simpan pekerjaan promosi sebagai draft sampai ada persetujuan eksplisit pemilik.

## Arsitektur alat
- **GitHub**: dokumentasi dan versi aset yang aman untuk repository publik.
- **Dropbox**: arsip/master penyimpanan aset kerja.
- **Buffer**: pengelolaan draft sosial; publikasi dan penjadwalan menunggu approval.

Jangan gunakan Dropbox preview atau temporary single-use download link sebagai URL media Buffer. Gunakan hosting/CDN direct-download yang stabil dan disetujui pemilik. Lihat modul cloud-storage dan buffer-integration.

## Keamanan repository publik
Jangan commit password, API key, access token, data pelanggan, nomor telepon/alamat pribadi, dokumen internal, draft kampanye yang belum boleh diketahui publik, atau file pihak ketiga yang hak penggunaannya belum jelas.

Lihat `PROJECT_INSTRUCTIONS.md` untuk instruksi utama dan folder `skills/` untuk prosedur rinci.
