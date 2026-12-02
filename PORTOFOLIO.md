# Portofolio Individu Proyek Akhir Sistem Operasi
Kelas PBI, S1 Sistem Informasi, Fakultas Ilmu Komputer, Universitas Pembangunan Nasional "Veteran" Jakarta

## 1. Identitas
* **Nama Lengkap:** Rico Sandika Aryaputra
* **NIM:** 2510512053
* **Kelas / Kelompok:** PBI - Kelompok 3
* **Judul Proyek:** Sistem Otomasi Backup dan Pemulihan Data Linux (5A)

## 2. Asal Proyek dan Pernyataan Kerja Kelompok
Proyek ini dikerjakan secara berkelompok oleh Kelompok 3 Kelas PBI pada Mata Kuliah Sistem Operasi dan Praktikum Sistem Operasi. Saya menyatakan bahwa solusi ini merupakan hasil kolaborasi tim dan tidak mengklaim keseluruhan proyek sebagai karya pribadi.
* **Repository Utama Kelompok:** https://github.com/Ricoaryap/Sistem-Operasi-Backup

* **Anggota Kelompok:**
  1. Najwa Aulia (2510512129)
  2. Rico Sandika Aryaputra (2510512053)
  3. Kenzia Zahwa Eddyputri (2510512121)
  4. Vrista Darin Nadira (2510512119)
  5. Bekti Nur Wicaksono (2510512043)

## 3. Kontribusi Pribadi
* **Fitur & Script yang Dikerjakan:** `scripts/02_backup.sh`, `config/paths.env`, dan integrasi modul utama pada `scripts/05_lock_log.sh`
* **Deskripsi Pekerjaan:** Merancang struktur repository utama serta konfigurasi path direktori dinamis (`config/paths.env`), membuat script pembuatan arsip backup terkompresi `.tar.gz` berbasis timestamp dan pencetakan otomatis file checksum `.sha256` (`scripts/02_backup.sh`), mengintegrasikan kelima modul script ke dalam `scripts/05_lock_log.sh`, menguji perbandingan beban CPU dan memori pada dua ukuran beban uji (1 MB dan 20 MB), serta menyusun analisis Bab 3 (Subbab 3.2), pembahasan uji Bab 5 (Subbab 5.2 dan 5.6), evaluasi dan keterbatasan Bab 6, dan Kesimpulan bab7 pada laporan akhir.

## 4. Bukti Kontribusi pada Repository
* **Kode Commit Acuan pada Repo Utama:** `990dc0a`, `9774ada`, `78b4931`, dan `c2943d5`
* **Berkas Terkait:** `config/paths.env`, `scripts/02_backup.sh`, `scripts/05_lock_log.sh`, `output/laporan.txt`, `evidence/evidence_02_backup.png`, `evidence/evidence_integrasi_h7.png`, `evidence/evidence_docker_checksum_h7.png`, dan `evidence/evidence_beban_cpu_memori_h7.png`

## 5. Skenario Individu (Kondisi Positif & Negatif)
* **ID & Tujuan Pengujian:** **KU-02 (Pembuatan Arsip Backup)**: Memastikan bahwa modul `02_backup.sh` dapat membuat arsip terkompresi berformat `.tar.gz` dari direktori sumber serta menghasilkan file checksum `.sha256` ketika direktori tujuan memiliki izin tulis (`exit 0`), dan menolak proses pembuatan arsip ketika direktori tujuan tidak memiliki izin tulis/read-only (`exit 3`).
* **Langkah & Hasil Kondisi Positif (+):**
  * Pengujian dilakukan ketika direktori sumber (`source/`) tersedia dan direktori tujuan (`archive/`) memiliki izin tulis.
  * Perintah dijalankan: `./scripts/02_backup.sh` diikuti pemeriksaan `echo $?` dan `ls -lh archive/`.
  * Hasil: File arsip `backup_20261119_091845.tar.gz` beserta file checksum `.sha256` berhasil dibuat di dalam `archive/` dengan nilai `exit status: 0`.
* **Langkah & Hasil Kondisi Negatif (-):**
  * Pengujian dilakukan dengan menghilangkan izin tulis pada direktori tujuan menggunakan perintah `chmod -w archive/`, lalu menjalankan `./scripts/02_backup.sh` dan memeriksa `echo $?`.
  * Hasil: Sistem menolak pembuatan arsip, menampilkan pesan `[ERROR] Direktori tujuan (/home/vboxuser/Sistem-Operasi-Backup/archive) tidak tersedia atau tidak dapat ditulis (Read-Only)!`, dan menghasilkan `Exit status: 3`.
* **Verifikasi & Pemulihan Kondisi:**
  * Verifikasi dilakukan dengan memeriksa nilai keluar `echo $?` (`0` pada kondisi positif dan `3` pada kondisi negatif) serta memastikan daftar berkas arsip dengan `ls -lh archive/`. Setelah pengujian negatif selesai, izin tulis direktori tujuan dipulihkan kembali menggunakan perintah `chmod +w archive/` agar proses berikutnya dapat berjalan normal.

```text
vboxuser@ubuntu-rico:~/Sistem-Operasi-Backup$ ./scripts/02_backup.sh
[INFO] Memulai pembuatan arsip backup...
[SUCCESS] Arsip berhasil dibuat: /home/vboxuser/Sistem-Operasi-Backup/archive/backup_20261119_091845.tar.gz
vboxuser@ubuntu-rico:~/Sistem-Operasi-Backup$ echo "exit status: $?"
exit status: 0
vboxuser@ubuntu-rico:~/Sistem-Operasi-Backup$ ls -lh archive/
total 4.0K
-rw-rw-r-- 1 vboxuser vboxuser 177 Nov 19 09:18 backup_20261119_091845.tar.gz
vboxuser@ubuntu-rico:~/Sistem-Operasi-Backup$ chmod -w archive/
vboxuser@ubuntu-rico:~/Sistem-Operasi-Backup$ ./scripts/02_backup.sh
[INFO] Memulai pembuatan arsip backup...
[ERROR] Direktori tujuan (/home/vboxuser/Sistem-Operasi-Backup/archive) tidak tersedia atau tidak dapat ditulis (Read-Only)!
vboxuser@ubuntu-rico:~/Sistem-Operasi-Backup$ echo "Exit status: $?"
Exit status: 3
vboxuser@ubuntu-rico:~/Sistem-Operasi-Backup$ chmod +w archive/
```

## 6. Analisis Konsep Sistem Operasi
Script `02_backup.sh` membuat arsip dengan `tar -czf`, menamai berkasnya memakai timestamp, lalu menyimpannya di direktori `archive/`. Pengarsipan dan kompresi tersebut menggabungkan operasi I/O sistem berkas dengan pemrosesan buffer di memori:
1. **Baca/tulis blok disk dan page cache:** `tar -czf` membuka dan membaca setiap berkas di `source/` lewat system call open() dan read(). Kernel mentransfer data per blok disk (block I/O) melalui page cache dan I/O scheduler. Algoritma `gzip` lalu mengkompres aliran data itu di memori, lalu write() menulis hasilnya berurutan ke blok baru di `archive/`. Penulisan berurutan meningkatkan throughput I/O dibandingkan menyalin berkas kecil yang tersebar di disk (Kerrisk, 2026; Love, 2013).
2. **Proteksi permission (DAC):** Linux menerapkan Discretionary Access Control lewat tiga kelompok bit akses (owner, group, others) untuk izin baca (r), tulis (w), dan eksekusi atau lintas direktori (x). Direktori proyek dimiliki grup `backup_group` dengan izin 2770 (SGID). Anggota grup yang berwenang dapat mengakses dan menulis arsip, sedangkan pengguna di luar grup (user_biasa) ditolak.
3. **Uji negatif izin tulis:** Perintah chmod -w mengosongkan bit write pada inode direktori `archive/`. Ketika `02_backup.sh` memeriksa izin tulis atau memanggil open() dengan flag O_CREAT | O_WRONLY, kernel menolak dengan error EACCES (*Permission denied*). Script menangkap kegagalan itu, mencetak pesan error, dan keluar dengan exit status 3. Hasil ini menunjukkan proteksi sistem operasi bekerja dengan benar.

## 7. Kendala dan Penyelesaian
* **Kendala yang Dialami:**
  1. Saat awal instalasi VM Ubuntu Server 24.04.5.1 LTS di VirtualBox, penggunaan 2 vCPU menyebabkan VM tidak bisa diload pada device, serta sulit melakukan copy/paste secara langsung di layar VirtualBox.
  2. Perbedaan username Linux antar VM anggota menyebabkan hardcoded path pada `config/paths.env` tidak terbaca di VM anggota lain, serta modul verifikasi (`03_verify.sh`) dan pemulihan (`04_restore.sh`) membutuhkan file `.sha256` yang terbuat otomatis saat pengarsipan.
* **Tindakan Penyelesaian:**
  1. Menyesuaikan alokasi prosesor VM menjadi 1 vCPU dengan 2 GB RAM sehingga sistem dapat berjalan, serta mengaktifkan `openssh-server` dengan *Port Forwarding* (`127.0.0.1:2222`) agar VM dapat diakses melalui SSH dari terminal CMD Windows.
  2. Memperbarui `config/paths.env` menggunakan deteksi direktori dinamis `BASE_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"` serta menambahkan perintah pembuatan otomatis file `.sha256` (`sha256sum "$FILE_TUJUAN" > "$FILE_CHECKSUM"`) di dalam `scripts/02_backup.sh` (Commit `78b4931`).

## 8. Refleksi dan Pencantuman Sumber
* **Hal yang Sudah Dikuasai:** Pembuatan shell script  dengan validasi parameter dan pengelolaan kode keluar, mekanisme pengarsipan terkompresi dan checksum (sha256sum), pengelolaan izin akses direktori Linux, pengukuran utilisasi CPU dan memori, pengujian container Docker dengan bind mount read-only, dan kolaborasi tim menggunakan Git dan GitHub.
* **Hal yang Masih Perlu Dipelajari:** Otomasi penjadwalan pencadangan dan sinkronisasi arsip cadangan ke penyimpanan server terpisah (remote backup).
* **Referensi / Sumber Teknis:** Dokumentasi GNU bash, Linux man-pages (man7.org), dokumentasi Ubuntu 24.04 LTS, Linux System Programming (Love, 2013), dan Operating System Concepts (Silberschatz et al., 2018).