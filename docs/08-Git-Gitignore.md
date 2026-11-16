# Git Ignore

Dokumentasi ini membahas file `.gitignore`, yaitu file yang digunakan untuk menentukan file atau folder yang tidak perlu dilacak oleh Git.

## 1. Pengertian .gitignore

`.gitignore` merupakan file konfigurasi yang berisi pola nama file atau folder yang ingin diabaikan oleh Git.

File ini membantu menjaga repository agar tidak dipenuhi file sementara, cache, log, atau file sensitif.

## 2. Membuat File .gitignore

Buat file bernama:

```text
.gitignore
```

Contoh isi:

```gitignore
# Python cache
__pycache__/
*.pyc

# Environment variables
.env
*.env

# Temporary files
*.tmp

# Log files
*.log
!important.log
```

## 3. Memahami Pola .gitignore

| Pola | Fungsi |
|---|---|
| `*.env` | Mengabaikan semua file yang berakhiran `.env` |
| `*.log` | Mengabaikan semua file yang berakhiran `.log` |
| `*.tmp` | Mengabaikan semua file yang berakhiran `.tmp` |
| `__pycache__/` | Mengabaikan folder `__pycache__` |
| `.env` | Mengabaikan file bernama `.env` |
| `!important.log` | Mengecualikan `important.log` dari pola pengabaian sebelumnya |

Tanda `*` disebut wildcard, yaitu karakter yang mewakili berbagai nama file.

Tanda `!` disebut negation pattern, yaitu pola untuk mengecualikan file dari aturan pengabaian sebelumnya.

## 4. Memeriksa File yang Diabaikan

Gunakan perintah:

```bash
git check-ignore -v error.log
```

Perintah tersebut digunakan untuk mengetahui aturan `.gitignore` yang menyebabkan sebuah file diabaikan.

Contoh hasil:

```text
.gitignore:12:*.log error.log
```

Artinya, file `error.log` diabaikan karena aturan `*.log` pada baris ke-12 file `.gitignore`.

## 5. Contoh Praktik yang Sudah Dilakukan

Pada latihan sebelumnya, kita membuat beberapa file dan folder untuk menguji aturan `.gitignore`, yaitu:

- `test.tmp`
- `secret.env`
- `test.pyc`
- `__pycache__/`
- `error.log`
- `important.log`

Hasilnya:

- `test.tmp` diabaikan oleh pola `*.tmp`.
- `secret.env` diabaikan oleh pola `*.env`.
- `test.pyc` diabaikan oleh pola `*.pyc`.
- `__pycache__/` diabaikan oleh aturan folder.
- `error.log` diabaikan oleh pola `*.log`.
- `important.log` tetap muncul sebagai file yang belum dilacak karena dikecualikan menggunakan `!important.log`.

## 6. Memeriksa File yang Belum Dilacak dan Tidak Diabaikan

Gunakan perintah:

```bash
git ls-files --others --exclude-standard
```

Perintah ini menampilkan file yang belum dilacak Git (*untracked files*) dan tidak termasuk file yang diabaikan berdasarkan aturan `.gitignore`.

Perintah ini berguna untuk mengetahui file apa saja yang berpotensi masuk ke repository jika menjalankan `git add .`.

Contoh hasil:

```text
important.log
```

Artinya, `important.log` belum dilacak Git dan tidak diabaikan karena dikecualikan dari pola `*.log`.

Perbedaan beberapa kondisi file:

| Kondisi | Keterangan |
|---|---|
| Tracked | File sudah dilacak Git |
| Untracked | File belum dilacak Git |
| Ignored | File diabaikan berdasarkan aturan Git |

## 7. Memeriksa Aturan Pengabaian pada Proyek

Pada proyek yang memiliki banyak folder, aturan `.gitignore` bisa berasal dari beberapa file `.gitignore`.

Contohnya, proyek Laravel dapat memiliki `.gitignore` di direktori utama dan di dalam folder `backend/`.

Gunakan:

```bash
git check-ignore -v backend/.env
git check-ignore -v backend/vendor
git check-ignore -v backend/node_modules
```

Contoh hasil:

```text
backend/.gitignore:3:.env backend/.env
backend/.gitignore:21:/vendor backend/vendor
backend/.gitignore:15:/node_modules backend/node_modules
```

Keterangan:
- `backend/.gitignore` menunjukkan file aturan yang digunakan.
- Angka menunjukkan nomor baris aturan.
- `.env`, `/vendor`, dan `/node_modules` merupakan pola pengabaian.
- Bagian terakhir menunjukkan file atau folder yang diperiksa.

Dengan cara ini, kita dapat memastikan bahwa file konfigurasi sensitif dan folder dependensi tidak ikut masuk ke repository.

## 8. Hal yang Perlu Diperhatikan

`.gitignore` tidak otomatis menghentikan pelacakan file yang sebelumnya sudah masuk ke repository.

Jika file sudah terlanjur dilacak Git, aturan `.gitignore` saja tidak cukup untuk menghapusnya dari pelacakan.

Salah satu cara untuk menghentikan pelacakan tanpa menghapus file lokal adalah:

```bash
git rm --cached nama-file
```

Kemudian commit perubahan tersebut.

## 9. Catatan Penting

- `.gitignore` membantu menjaga repository tetap rapi.
- File sensitif seperti `.env` sebaiknya tidak diunggah ke GitHub.
- Gunakan wildcard untuk mengabaikan kelompok file dengan pola tertentu.
- Gunakan `!` untuk mengecualikan file dari aturan pengabaian.
- Periksa aturan yang berlaku menggunakan `git check-ignore -v`.
- Gunakan `git ls-files --others --exclude-standard` untuk melihat file yang belum dilacak dan tidak diabaikan Git.
- Periksa kembali aturan `.gitignore` sebelum menjalankan `git add .`.