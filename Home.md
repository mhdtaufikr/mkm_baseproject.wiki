# MKM Baseproject

## User Guide
Dokumen ini berisikan catatan yang mungkin menjadi pedoman atau urutan dalam menggunakan base project. tujuan dibuat base project adalah menyelaraskan pengembangan aplikasi web di lingkungan MKM. User Guide ini berikan langkah-langkah yang perlu disiapkan developer untuk inisiasi project.

### Login Page
- Membuat design background dengan dimensi yang sudah tertera
- Membuat design MMS
- Mengubah beberapa Wording

### Request Access

Request Access akan dikirimkan ke email yang ada pada config master Rules dengan Rule Name 'EMAIL_REQUEST_ACCESS' dan rule value email tujuan. Contoh
- Rule Name `EMAIL_REQUEST_ACCESS` Rule Value `mkm9999@ptmkm.co.id`
- Rule Name `EMAIL_REQUEST_ACCESS` Rule Value `mkm9998@ptmkm.co.id`
Email Request Access akan dikirimkan kepada kedua email tersebut.

## Release Note
### v.01
* Master Configuration (User, Rule, Dropdown)
* Database Seeder for User
* Authentication by email and password