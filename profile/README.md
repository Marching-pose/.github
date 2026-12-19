# Marching Pose — Sistem Manajemen Pesanan dan Laporan Penjualan Berbasis AI

Capstone Project **Asah 2026** (led by Dicoding, supported by GoTo) · Tim **A26-CS056**

Marching Pose adalah UMKM di Yogyakarta yang memproduksi seragam dan perlengkapan drumband/marching band untuk sekolah, instansi, dan komunitas dari berbagai daerah. Organisasi ini berisi seluruh kode dan dokumentasi solusi digital yang kami bangun untuk Marching Pose.

🌐 **Coba aplikasinya:** [marching-pose-id.vercel.app](https://marching-pose-id.vercel.app/)

---

## Masalah

Sebelum ada sistem ini:

- Pesanan, data pelanggan, dan pembayaran dicatat manual dengan nota dan WhatsApp.
- Owner menjawab pertanyaan yang sama berulang kali (harga, ukuran, DP, ongkir), dan keluhan bercampur dengan pertanyaan biasa.
- Belum ada katalog produk yang terpusat.
- Mencari riwayat pesanan, menangani repeat order, dan merekap penjualan memakan waktu.

## Solusi

Aplikasi web terintegrasi untuk **pelanggan** dan **owner**:

| Untuk | Fitur utama |
|---|---|
| Pelanggan | Landing page dan katalog produk, registrasi/login, formulir pesanan dengan pesan WhatsApp otomatis, pelacakan status pesanan, riwayat dan repeat order, pengaturan profil, chatbot AI |
| Owner | Dashboard admin: data pelanggan, katalog, pencatatan pesanan dan harga, status pesanan, pencatatan DP dan pelunasan, pencarian riwayat, rekap penjualan, chatbot AI owner, log percakapan chatbot |
| Analisis | Dashboard Streamlit berisi omzet, tren penjualan, produk terlaris, dan model prediksi dari data transaksi |

## Arsitektur

```mermaid
flowchart LR
    U[Pelanggan / Owner] --> FE[Frontend<br/>React + Vite<br/>Vercel]
    FE -->|REST /api/v1| BE[Backend<br/>Express<br/>Vercel]
    BE --> DB[(Supabase<br/>PostgreSQL + Storage)]
    BE -->|X-API-Key| AI[Layanan AI<br/>FastAPI<br/>Hugging Face Spaces]
    AI --> G[Gemini API]
    DS[Data Science<br/>notebook + dataset] -.->|dataset, FAQ, katalog| AI
    DS -.-> ST[Dashboard Streamlit]
```

Frontend tidak memanggil layanan AI secara langsung. Semua permintaan chatbot lewat backend.

## Repositori

| Repositori | Isi | Teknologi |
|---|---|---|
| [FE](https://github.com/Marching-pose/FE) | Website pelanggan dan dashboard admin | React 18, Vite, Tailwind CSS |
| [BE](https://github.com/Marching-pose/BE) | REST API, database, generator pesan WhatsApp, rekap penjualan | Node.js, Express, Joi, Supabase (PostgreSQL) |
| [AI](https://github.com/Marching-pose/AI) | Model klasifikasi intent, chatbot RAG pelanggan dan owner, REST API model | Python, scikit-learn, FastAPI, ChromaDB, Gemini API |
| [DS](https://github.com/Marching-pose/DS) | Pengolahan dan analisis data, dataset untuk tim lain, model prediksi, dashboard | Python, Pandas, NumPy, scikit-learn, Streamlit |

Penjelasan teknis, cara menjalankan, dan hasil evaluasi ada di README masing-masing repositori.

## Tautan layanan

| Layanan | Tautan |
|---|---|
| Website | [marching-pose-id.vercel.app](https://marching-pose-id.vercel.app/) |
| Dokumentasi API backend | [marching-pose-be.vercel.app/docs](https://marching-pose-be.vercel.app/docs) |
| Dokumentasi API layanan AI | [Swagger layanan AI](https://halimahemma01-marching-pose-ai.hf.space/docs) |
| Dashboard analisis data | [marching-pose.streamlit.app](https://marching-pose.streamlit.app/) |

Layanan AI dan dashboard Streamlit memakai paket gratis, jadi bisa "tertidur" kalau lama tidak dipakai. Akses pertama mungkin butuh sekitar satu menit.

## Hasil utama

- **Model klasifikasi intent:** 4 model dibandingkan dengan macro-F1. Model terpilih (Logistic Regression, TF-IDF kata + karakter) mendapat **0,85** pada data uji dan **0,82** pada holdout manual. Detail ada di [README AI bagian 4](https://github.com/Marching-pose/AI#4-model-klasifikasi-intent).
- **Chatbot:** 12 dari 12 pertanyaan di luar konteks ditolak dengan sopan, dan keluhan diteruskan ke WhatsApp owner.
- **Analisis data:** 149 transaksi asli UMKM ditambah 6.000 transaksi simulasi yang diberi label jelas. Temuan dan rekomendasi ada di [README DS](https://github.com/Marching-pose/DS).
- **Pengujian:** test otomatis di backend dan layanan AI, ditambah skenario uji normal dan input tidak valid untuk setiap fitur.

## Akses demo

Akun pelanggan bisa dibuat sendiri melalui halaman **Daftar** di website. Akun demo owner/admin hanya diberikan kepada asesor melalui kanal terbatas. Kami tidak menaruh kata sandi atau API key di repositori publik.

## Tim

| Nama | Peran | ID students
|---|---|---|
| Nisa Athifah As Sodri | AI Full-Stack Developer | FS183B6X1382
| Ashfan Dafa Hibrizi | AI Full-Stack Developer | FS183B6Y0271
| Auralia Zalsabillah | AI Full-Stack Developer | FS323B6X0287
| Arifin Ihsan Nugroho | Data Science Specialist | DS183B6Y0241
| Arundaya Xenia Naurachmawan | Data Science Specialist | DS183B6X0255
| Halimah Ahmad Nuraini | Next-Gen AI Engineer | AE183B6X0704

Terima kasih kepada **Marching Pose** sebagai mitra UMKM, serta **Asah**, **Dicoding**, dan **GoTo**.
