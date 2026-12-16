# Jean — Personal AI Chat

Website chat karakter Jean dengan balasan AI dari Gemini. UI dan percakapan menggunakan bahasa Indonesia.

## Yang dibutuhkan
- Akun Google untuk membuat Gemini API key di Google AI Studio.
- Akun GitHub.
- Akun Vercel untuk hosting.
- Browser dan koneksi internet.

Free tier Gemini tersedia untuk model tertentu dan memiliki batas penggunaan. Kuota/model dapat berubah sewaktu-waktu. Hosting Vercel juga memiliki batas paket gratis. Jadi ini bisa dimulai tanpa biaya, tetapi bukan jaminan penggunaan tanpa batas.

## 1. Buat Gemini API key
1. Buka https://aistudio.google.com/apikey
2. Login dengan akun Google.
3. Buat API key.
4. Salin key dan simpan secara pribadi. Jangan tempelkan ke `index.html`, jangan kirim ke orang lain, dan jangan commit ke GitHub.

## 2. Upload project ke GitHub
1. Buat repository baru di GitHub.
2. Upload semua isi folder project ini: `index.html`, `api/chat.js`, `package.json`, dan `vercel.json`.
3. Opsional: upload gambar karakter dengan nama `jean-avatar.jpg` di folder yang sama. Kalau tidak ada, avatar otomatis disembunyikan.

## 3. Deploy ke Vercel
1. Buka https://vercel.com/ dan login.
2. Pilih **Add New → Project**, lalu import repository GitHub.
3. Di bagian Environment Variables, tambahkan:
   - Name: `GEMINI_API_KEY`
   - Value: API key dari Google AI Studio
4. Opsional tambahkan:
   - Name: `GEMINI_MODEL`
   - Value: `gemini-3.8-flash`
5. Klik Deploy.
6. Setelah selesai, buka alamat website yang diberikan Vercel.

Jika mengganti environment variable, lakukan redeploy agar perubahan berlaku.

## 4. Cara memakai
- Buka website dari iPhone atau komputer.
- Chat Jean dalam bahasa Indonesia.
- Tombol **Nama** mengganti nama yang tampil di header.
- Tombol **Reset** menghapus chat lokal dan mengulang pesan pembuka.
- Riwayat disimpan di localStorage browser perangkat itu. Riwayat tidak otomatis tersinkron antarperangkat atau browser.

## Catatan penting
- API key hanya disimpan di Vercel Environment Variables dan dipakai oleh backend `api/chat.js`.
- Jangan pernah menaruh API key di JavaScript frontend.
- Gemini free tier memiliki rate limit/kuota; jika kuota habis atau model tidak tersedia, chat dapat gagal sampai kuota pulih atau konfigurasi diperbarui.
- Jika `gemini-3.8-flash` belum tersedia untuk akun/region kamu, cek daftar model di Google AI Studio dan ubah `GEMINI_MODEL` ke model Flash yang tersedia pada akunmu.
- Jangan mengirim data pribadi, kata sandi, atau informasi sensitif ke chatbot.
