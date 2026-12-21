# Web Turnamen Tenis

Prototipe website klub tenis dengan alur turnamen dari awal sampai akhir: admin membuat turnamen, member mendaftar, admin menerima peserta, bagan pertandingan dibuat, skor diinput, lalu juara tampil di halaman publik. Dibuat untuk klien tertentu pada tahap prototype.

Spesifikasi lengkap ada di [`prd.md`](prd.md).

## Fitur

- **Empat peran:** pengunjung, member, admin komunitas, admin web.
- **Akun:** daftar sendiri (langsung menjadi member), login dengan sesi cookie bertanda tangan, edit profil.
- **Turnamen:** buat dan edit turnamen dengan format knockout atau round-robin, status Draft, Pendaftaran Dibuka, Berlangsung, Selesai.
- **Pendaftaran:** member mendaftar, admin menerima atau menolak, dibatasi kuota dan satu kali per turnamen.
- **Bagan dan skor:** generate bagan, input skor per pertandingan, pemenang maju otomatis.
- **Konten:** berita klub dan manajemen member serta akun admin.

Belum dikerjakan (lihat PRD, P1 dan P2): turnamen ganda, ranking, galeri, pembayaran online, booking lapangan, notifikasi.

## Teknologi

Next.js (App Router), React, TypeScript, Tailwind CSS 4, Prisma dengan PostgreSQL, bcryptjs untuk hash password.

## Menjalankan

Butuh Node.js dan PostgreSQL.

```bash
npm install
cp .env.example .env      # isi DATABASE_URL dan SESSION_SECRET
npx prisma migrate dev    # buat tabel dari prisma/schema.prisma
npm run dev
```

Buka http://localhost:3000.

Pendaftaran lewat halaman daftar selalu menghasilkan role member. Belum ada skrip seed, jadi akun admin pertama dibuat dengan mendaftar lalu mengubah kolom `role` di tabel `users` menjadi `ADMIN_WEB` (misalnya lewat `npx prisma studio`).

`SESSION_SECRET` wajib diisi di production. Tanpa itu, aplikasi menolak membuat sesi.

## Struktur

```
src/
├── app/            # halaman dan route API (auth, tournaments, matches, news, admin, profile)
├── components/     # komponen UI per area (admin, bracket, registration, profile)
├── services/       # logika bisnis (turnamen, bagan, pendaftaran, auth)
├── repositories/   # akses data Prisma
├── models/ views/ context/ lib/
prisma/schema.prisma
prd.md              # spesifikasi produk
```

Folder `Jakarta-Tennis-Championship-2026/` adalah prototipe tampilan terpisah (Vite) dan tidak dipakai oleh aplikasi utama. Folder `anti-slop/` berisi catatan audit desain.

## Status

Prototype. Belum ada tes otomatis dan belum ada skrip seed.
