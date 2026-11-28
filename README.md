# Laporan Keuangan — Website

Website statis pencatatan pemasukan dan pengeluaran usaha, dibuat dari fitur inti proyek Android sebelumnya.

## Fitur
- Dashboard saldo, pemasukan, dan pengeluaran per bulan
- Grafik pemasukan/pengeluaran enam bulan terakhir
- Tambah, edit, dan hapus transaksi
- Kategori transaksi
- Laporan bulanan, ekspor CSV, dan cetak/simpan sebagai PDF melalui browser
- Ringkasan untuk dibagikan melalui WhatsApp
- Setelan nama usaha dan nomor WhatsApp
- Ekspor dan pulihkan cadangan JSON
- Penyimpanan lokal browser (`localStorage`)

## Jalankan lokal
Buka `index.html` di browser modern.

## Deploy ke GitHub Pages
1. Unggah seluruh isi folder ini ke root repository GitHub.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
5. Tunggu proses deployment. URL website akan muncul di halaman Pages.

## Catatan data
Data disimpan di browser/perangkat yang digunakan. Data tidak otomatis tersinkron antarperangkat dan menghapus data browser dapat menghapus catatan. Gunakan fitur ekspor cadangan JSON secara berkala.
