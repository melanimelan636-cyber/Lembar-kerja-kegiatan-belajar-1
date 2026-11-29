# Lembar Kerja: Kegiatan Belajar 1 [Dasar-dasar Celana]

Web lembar kerja online untuk peserta didik dan tenaga pendidik. Peserta didik mengisi jawaban dan mengunggah foto celana, lalu guru melihat semua hasilnya dalam satu tabel. Web ini pengganti Google Form.

Seluruh aplikasi ada dalam **satu file**, yaitu `index.html`. Data disimpan di **Firebase Firestore**.

## Fitur

**Peserta didik**
- Masuk dengan nama lengkap, No. Absen / NIM, email, kelas / semester, instansi, dan kode unik dari guru
- Menjawab 5 pertanyaan, termasuk unggah foto celana
- Foto dikecilkan otomatis sebelum dikirim
- Satu perangkat hanya bisa mengirim sekali per kode dan email

**Tenaga pendidik**
- Membuat kode unik (bisa diacak) untuk dibagikan ke murid
- Mendapat link halaman hasil yang hanya bisa dibuka oleh pemilik link
- Melihat jawaban masuk secara langsung, bisa dicari berdasarkan nama dan diurutkan dari yang terbaru atau terlama
- Mengunduh hasil sebagai CSV (bisa dibuka di Excel)
- Mengirim spreadsheet ke email guru lewat Google Apps Script (opsional)

## Pertanyaan

1. Unggah foto celana yang Anda pilih untuk diamati. *(unggah foto)*
2. Apa nama atau jenis celana yang Anda pilih? Jelaskan ciri-ciri yang mendukung identifikasi tersebut. *(paragraf)*
3. Identifikasi dan sebutkan bagian-bagian celana yang terdapat pada celana tersebut. *(paragraf)*
4. Berdasarkan bentuknya, termasuk siluet apakah celana tersebut? Jelaskan karakteristik siluetnya. *(paragraf)*
5. Menurut pengamatan Anda, bahan apa yang digunakan pada celana tersebut? Jelaskan karakteristik bahan yang terlihat atau terasa dari celana tersebut. *(paragraf)*

Soal diubah di bagian `QUESTIONS` pada `index.html`. Tipe yang tersedia: `pg` (pilihan ganda), `cb` (kotak centang), `isian` (singkat), `paragraf`, dan `upload` (foto).

## Cara memakai

**Guru**
1. Buka web, pilih **Tenaga Pendidik**.
2. Isi nama, email, instansi, lalu buat atau acak kode unik.
3. Simpan **link hasil** yang muncul. Siapa pun yang punya link ini bisa melihat jawaban murid.
4. Bagikan **kode unik** ke murid.

**Peserta didik**
1. Buka web, pilih **Peserta Didik**.
2. Isi data diri dan kode unik dari guru, lalu klik **Lanjut**.
3. Jawab semua pertanyaan, lalu klik **Kirim Jawaban**.

## Pemasangan

### 1. Firebase

1. Buat project di [Firebase Console](https://console.firebase.google.com).
2. Tambahkan aplikasi web, lalu salin config-nya ke `firebaseConfig` di `index.html`.
3. Buka **Firestore Database** dan klik **Create database**.
4. Buka tab **Rules**, tempel aturan berikut, lalu klik **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    match /lkpd/{kode} {
      allow get: if true;
      allow create: if true;
      allow list, update, delete: if false;
    }

    match /hasil/{token}/jawaban/{id} {
      allow create: if true;
      allow read: if true;
      allow update, delete: if false;
    }
  }
}
```

Firebase Storage dan Authentication tidak dipakai.

### 2. Hosting

File yang diunggah hanya `index.html`. Namanya harus persis `index.html`. Pilihan hosting gratis:

- **Netlify Drop**: seret folder berisi `index.html` ke `app.netlify.com/drop`
- **GitHub Pages**: Settings, Pages, Deploy from a branch, branch `main`, folder `/ (root)`. Repo harus public.
- **Cloudflare Pages** atau **Vercel**: hubungkan ke repo GitHub

Library Firebase dimuat otomatis dari internet, jadi tidak ada file lain yang perlu diunggah.

### 3. Spreadsheet ke email guru (opsional)

1. Buat Google Apps Script (`Code.gs`) dan deploy sebagai **Web App**.
2. Salin URL-nya ke `SCRIPT_URL` di `index.html`.

Kolom foto di spreadsheet hanya berisi keterangan "foto tersimpan, lihat di halaman hasil". Foto asli bisa dilihat di halaman hasil guru.

## Pemecahan masalah

| Masalah | Penyebab yang mungkin |
|---|---|
| Halaman 404 | Nama file bukan `index.html` |
| "Library Firebase gagal dimuat" | Internet atau ad blocker memblokir `gstatic.com` |
| "Gagal terhubung" atau "Gagal mengirim" | Firestore Rules belum dipasang atau belum dipublish |
| "Kode unik tidak ditemukan" | Kode salah, atau guru belum membuat kode |
| Halaman putih | Buka F12, lalu cek pesan merah di tab Console |

## Catatan

- Jangan ubah nama koleksi `lkpd` dan `hasil` di kode, atau data lama tidak akan terbaca.
- Murid yang paham teknis berpotensi melihat jawaban teman lewat console browser. Untuk tugas biasa ini umumnya tidak masalah. Untuk data sensitif, perlu pengamanan tambahan.
