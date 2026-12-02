# SmartHomework AI — Android source v1

Project Android Kotlin, min SDK 26, target SDK 35 (Android 14 compatible).

## Fitur yang tersedia
- Screen Capture satu kali melalui dialog izin sistem Android.
- OCR teks pada hasil tangkapan layar menggunakan Google ML Kit.
- Pilih foto dari galeri dan OCR.
- Workflow GitHub Actions untuk membangun APK di cloud.

## Membuat APK hanya dengan HP
1. Ekstrak ZIP.
2. Buat repository baru di GitHub melalui browser HP.
3. Unggah seluruh isi folder proyek ke root repository, termasuk folder `.github/workflows`.
4. Buka tab Actions di repository.
5. Pilih workflow "Build SmartHomework AI APK", lalu tekan Run workflow.
6. Setelah selesai, buka hasil workflow dan unduh artifact `SmartHomeworkAI-debug-apk`.
7. Ekstrak artifact, lalu instal `app-debug.apk`.

## Batasan
OCR sudah aktif, tetapi AI untuk membuat jawaban/pembahasan online belum terhubung. Fitur AI memerlukan backend HTTPS. API key harus disimpan di server, bukan ditanam di APK.
OCR bawaan mengenali huruf Latin; tulisan tangan atau foto buram mungkin kurang akurat.

## Privasi
Aplikasi meminta persetujuan lewat dialog Screen Capture Android dan mengambil satu frame saja. Tidak merekam layar secara terus-menerus. Jangan gunakan untuk melanggar aturan ujian atau mengambil konten tanpa izin.
