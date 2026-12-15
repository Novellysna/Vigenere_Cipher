# Vigenere_Cipher - Aplikasi Pengamanan Pesan Rahasia

Prototipe aplikasi web interaktif untuk enkripsi dan dekripsi pesan teks menggunakan algoritma **Vigenère Cipher**, dibuat sebagai bagian dari Tugas UTS Mata Kuliah Kriptografi.

## Identitas
- **Nama:** Novellysna Nurziska
- **NIM:** 312410131
- **Program Studi:** Teknik Informatika — Universitas Pelita Bangsa
- **Dosen Pengampu:** Ahmad Turmudi Zy, S.Kom., M.Kom.

## Fitur Utama
- **Enkripsi & Dekripsi:** Mengubah *plaintext* menjadi *ciphertext* dan mengembalikannya menggunakan kata kunci huruf `A–Z` (spasi, angka, dan tanda baca tetap dipertahankan).
- **Langkah Perhitungan:** Menampilkan proses konversi huruf ke angka (`0–25`) beserta rumus modulo 26 per karakter.
- **Tabel Vigenère (Tabula Recta):** Referensi visual matriks 26×26 untuk membantu penjelasan saat demonstrasi.
- **Utilitas Tambahan:** Tombol tukar hasil ke input, salin hasil otomatis, generator kata kunci acak, dan contoh pengujian cepat.

## Rumus Algoritma
- **Enkripsi:** $C = (P + K) \bmod 26$
- **Dekripsi:** $P = (C - K + 26) \bmod 26$

## Contoh Pengujian
| Mode | Pesan | Kata Kunci | Hasil |
| :--- | :--- | :--- | :--- |
| Enkripsi | `HELLO` | `KEY` | `RIJVS` |
| Dekripsi | `RIJVS` | `KEY` | `HELLO` |

## Cara Menjalankan
1. Buka langsung melalui link **GitHub Pages** pada repositori ini, atau
2. Unduh `index.html` lalu buka menggunakan browser (Chrome/Firefox/Edge).
