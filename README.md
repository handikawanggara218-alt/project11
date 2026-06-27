# 🛒 Aplikasi Katalog Produk
Aplikasi konsumsi REST API untuk menampilkan daftar produk dengan fitur pencarian dan pembaruan data.

---

## 📌 Deskripsi
Aplikasi ini mengambil data produk dari **FakeStore API**, menampilkannya dalam bentuk daftar, serta menyediakan fitur pencarian dan pembaruan data secara langsung.

### 🌐 API yang Digunakan
- **Nama**: FakeStore API
- **Endpoint**: https://fakestoreapi.com/products
- **Keterangan**: Gratis, tanpa API key, mengembalikan daftar produk dalam format JSON.

---

## ✨ Daftar Fitur
### 🟢 Level 1 (Wajib)
✅ Mengambil data dengan `fetch` + `async/await`
✅ Menggunakan `useEffect` untuk memuat data saat aplikasi dibuka
✅ 3 Kondisi Tampilan: **Loading**, **Sukses**, **Error**
✅ Penanganan error lengkap dengan `try/catch/finally`
✅ `FlatList` dengan `keyExtractor` yang benar
✅ Kartu produk menampilkan: Gambar, Nama, Harga, Kategori
✅ Tombol "Coba Lagi" saat terjadi kesalahan

### 🟡 Level 2 (Pengembangan)
✅ **Pull-to-Refresh**: Tarik layar ke bawah untuk memuat ulang data
✅ **Pencarian / Filter**: Cari produk berdasarkan nama
✅ **Layar Detail**: Ketuk kartu untuk melihat informasi lengkap produk
✅ **Kondisi Kosong**: Tampilan teks jika hasil pencarian tidak ditemukan

---

## 📸 Screenshot
*(Silakan ambil tangkapan layar dari HP Anda lalu tempelkan di sini)*
- [✅ Tampilan Loading](https://cdn.corenexis.com/f/YsNEJzXikvj.jpeg)
- [✅ Tampilan Daftar Produk](https://cdn.corenexis.com/f/itUYv3douqo.jpeg)
- [✅ Tampilan Error](https://cdn.corenexis.com/f/P23kjRnBEHj.jpeg)

---

## 🛠️ Tech Stack
- React Native
- Expo
- JavaScript
- REST API

---

## 🚀 Cara Menjalankan
1. Pastikan sudah menginstal Node.js dan Expo Go di HP
2. Clone repositori ini:
   ```bash
   git clone <link-repo-kamu>
   cd AplikasiProduk
