# Git Commit

Dokumentasi ini membahas proses menyimpan perubahan menggunakan Git, mulai dari menyiapkan file hingga mengirim commit ke GitHub.

## 1. Git Add

Perintah `git add` digunakan untuk memasukkan perubahan file ke dalam staging area sebelum dilakukan commit.

### Menambahkan satu file

```bash
git add about-me.md
```

Menyiapkan perubahan pada file `about-me.md` agar dapat dimasukkan ke commit berikutnya.

### Menambahkan beberapa file

```bash
git add file1.md file2.md
```

Menyiapkan beberapa file sekaligus.

### Menambahkan seluruh perubahan

```bash
git add .
```

Menyiapkan seluruh perubahan yang berada di direktori saat ini dan subdirektorinya, termasuk file baru yang tidak diabaikan oleh Git.

### Melihat daftar file yang akan ditambahkan

```bash
git add --dry-run .
```

Menampilkan file yang akan diproses oleh `git add` tanpa benar-benar memasukkannya ke staging area.

Perintah ini berguna untuk memeriksa file sebelum melakukan staging, terutama pada proyek yang memiliki banyak file.

## 2. Git Commit

Perintah `git commit` digunakan untuk menyimpan perubahan yang sudah berada di staging area ke dalam riwayat repository lokal.

### Membuat commit

```bash
git commit -m "Add personal introduction"
```

Keterangan:
- `git commit` menjalankan proses pembuatan commit.
- `-m` digunakan untuk menambahkan pesan commit.
- `"Add personal introduction"` merupakan pesan yang menjelaskan perubahan.

Pesan commit dapat disesuaikan dengan perubahan yang dilakukan.

### Melihat ringkasan perubahan yang sudah di-stage

```bash
git diff --cached --stat
```

Menampilkan ringkasan perubahan yang berada di staging area, seperti jumlah file yang berubah serta jumlah baris yang ditambahkan dan dihapus.

### Memeriksa kesalahan whitespace

```bash
git diff --cached --check
```

Memeriksa masalah whitespace pada perubahan yang sudah di-stage, seperti trailing whitespace dan baris kosong tambahan di akhir file.

Jika tidak ditemukan masalah, perintah ini tidak menghasilkan output.

### Melihat status staging secara singkat

```bash
git status --short
```

Menampilkan status file dengan format singkat.

Beberapa kode yang sering ditemukan:

| Kode | Arti |
|---|---|
| `A ` | File baru sudah di-stage |
| ` M` | File dimodifikasi, belum di-stage |
| `M ` | File dimodifikasi dan sudah di-stage |
| `??` | File belum di-track Git |

Contoh:

```text
A  about-me.md
M  README.md
?? notes.txt
```

## 3. Git Push

Perintah `git push` digunakan untuk mengirim commit dari repository lokal ke remote repository seperti GitHub.

### Mengirim commit ke branch main

```bash
git push origin main
```

Keterangan:
- `origin` merupakan nama remote repository.
- `main` merupakan branch tujuan di GitHub.

### Mengirim branch baru sekaligus mengatur upstream

```bash
git push -u origin feature/add-contact
```

Opsi `-u` atau `--set-upstream` menghubungkan branch lokal dengan branch remote sehingga perintah push dan pull berikutnya dapat menggunakan upstream tersebut.

GitHub dapat menampilkan tautan untuk membuat Pull Request setelah proses push. Namun, tautan tersebut hanya merupakan saran; Pull Request tetap harus dibuat secara terpisah melalui GitHub.

## 4. Alur Dasar Menyimpan Perubahan

Secara umum, proses menyimpan perubahan menggunakan Git dilakukan dengan urutan berikut:

```bash
git status
git add about-me.md
git status
git commit -m "Add personal introduction"
git push origin main
```

Penjelasan:
1. `git status` memeriksa kondisi repository.
2. `git add` menyiapkan perubahan.
3. `git status` memeriksa staging area.
4. `git commit` menyimpan perubahan ke riwayat lokal.
5. `git push` mengirim commit ke GitHub.

## 5. Memverifikasi Commit

Setelah membuat commit, lakukan pemeriksaan untuk memastikan perubahan sudah tersimpan dengan benar.

### Melihat commit terakhir

```bash
git log -1 --oneline
```

Menampilkan satu commit terakhir dalam format ringkas, termasuk hash dan pesan commit.

### Memeriksa status repository

```bash
git status
```

Contoh ketika commit lokal belum dikirim ke GitHub:

```text
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
nothing to commit, working tree clean
```

Artinya:
- Repository sedang berada di branch `main`.
- Terdapat satu commit lokal yang belum dikirim ke remote.
- Tidak ada perubahan yang tertinggal di working tree.

Setelah menjalankan `git push`, periksa kembali dengan:

```bash
git status
```

Jika berhasil tersinkron, akan muncul:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Artinya repository lokal sudah sama dengan remote repository.

## 6. Catatan Penting

- `git add` tidak langsung mengirim perubahan ke GitHub.
- `git commit` menyimpan perubahan di repository lokal.
- `git push` mengirim commit ke remote repository.
- Commit hanya menyertakan perubahan yang sudah dimasukkan ke staging area.
- Gunakan pesan commit yang singkat, jelas, dan menggambarkan perubahan yang dilakukan.
- Gunakan `git add --dry-run .` untuk memeriksa file sebelum staging.
- Gunakan `git diff --cached --stat` untuk melihat ringkasan perubahan yang sudah di-stage.
- Gunakan `git diff --cached --check` sebelum commit untuk memeriksa masalah whitespace.
- Gunakan `git log -1 --oneline` untuk memeriksa commit terakhir.
- Pastikan `git status` menunjukkan working tree bersih dan branch sudah tersinkron setelah push.
