# Panduan Integrasi Fitur Kustom "Quick Toast Widget" di MeshCentral

Dokumen ini menjelaskan fungsi, cara kerja, dan langkah integrasi fitur kustom **Quick Toast Widget** (Pesan Melayang Instan) pada berkas `default.handlebars` di folder kustom `meshcentral-web/views/`.

---

## Deskripsi Fitur

**Quick Toast Widget** adalah panel melayang kustom yang muncul secara otomatis di sudut kanan bawah peramban saat Anda membuka halaman detail perangkat (viewmode 10 hingga 19) di MeshCentral. 

Fitur ini dirancang untuk mempermudah pengiriman pesan notifikasi (*toast*) ke perangkat target (terutama Android dan Windows PC) secara instan tanpa perlu masuk ke tab "Console" dan mengetik perintah manual.

### Fitur Utama:
1. **Pencegah Bentrokan Keyboard**: Memblokir penanganan tombol pintas global bawaan MeshCentral saat Anda mengetik di kolom input widget, sehingga pengetikan tidak akan memicu aksi lain di sistem MeshCentral.
2. **Penyadapan Konsol Pintar (Console Interceptor)**: Menyadap fungsi `p15consoleReceive` untuk memantau respons balik dari MeshAgent guna memastikan notifikasi berhasil atau gagal ditampilkan.
3. **Pencatatan Event Otomatis (Event Logging)**: Setiap kali pesan dikirim, sistem akan otomatis mencatat riwayat pengiriman (sukses/gagal/proses mengirim) ke tab **Events** pada database server MeshCentral dengan awalan tag `[QuickToast]`.
4. **Mekanisme Jembatan Pengaman (Fallback)**: Jika agen memproses pesan secara senyap (seperti pada beberapa agen Android) tanpa mengirim respons balik ke konsol, sistem otomatis mengonfirmasi sukses setelah 2,5 detik selama koneksi aman.

---

## Langkah Integrasi

1. Pastikan Anda sudah membuat folder kustom berikut di direktori server:
   `D:\server\meshcentral-web\views\`
2. Salin isi berkas `default.handlebars` yang sudah Anda miliki (yang berisi kode widget di bagian bawah) ke dalam folder tersebut:
   `D:\server\meshcentral-web\views\default.handlebars`
3. Simpan berkas tersebut.
4. Restart MeshCentral melalui Command Prompt untuk menerapkan perubahan:
   ```cmd
   node node_modules/meshcentral
   ```

---

## Cara Penggunaan

1. Buka peramban, lalu akses dan masuk ke dasbor MeshCentral Anda.
2. Pilih salah satu perangkat yang sedang dalam kondisi online.
3. Masuk ke halaman detail perangkat (seperti tab **General**, **Desktop**, atau **Terminal**).
4. Perhatikan sudut kanan bawah layar Anda; panel melayang **Quick Toast** akan muncul.
5. Ketik pesan yang ingin dikirimkan pada kolom teks, lalu klik tombol **Kirim**.
6. Status pengiriman akan muncul secara real-time di atas tombol kirim:
   * `Mengirim...` (Proses pengiriman)
   * `Sukses Tampil di Layar!` (Konfirmasi respons dari agen)
   * `Terkirim & Tampil!` (Konfirmasi fallback otomatis)
7. Periksa tab **Events** di server MeshCentral atau pada detail perangkat untuk melihat log riwayat pengiriman pesan tersebut.

---

## Struktur Kode yang Ditambahkan (Informasi Teknis)

Fitur ini bekerja menggunakan kombinasi elemen HTML dan skrip JavaScript yang ditempatkan tepat sebelum tag penutup `</body>` pada berkas `default.handlebars`.

* **Widget HTML (`#altToastWidget`)**: Berisi elemen panel, kolom input teks (`textarea`), teks status umpan balik (`#altToastFeedback`), dan tombol kirim.
* **JavaScript Interceptor**: 
  * Fungsi `original_p15consoleReceive` digunakan untuk mempertahankan fungsi konsol bawaan MeshCentral agar tidak rusak.
  * Pemantau interval (`setInterval`) mendeteksi apakah pengguna sedang membuka *viewmode* perangkat (`xxcurrentView` bernilai `10` s.d `19`) untuk menampilkan atau menyembunyikan widget secara otomatis.
  * Event listener khusus menghentikan propagasi tombol (`stopPropagation`) agar proses pengetikan pesan tidak mengaktifkan pintasan tombol global peramban atau MeshCentral.