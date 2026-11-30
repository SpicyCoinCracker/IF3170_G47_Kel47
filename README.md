# EigenTsar (backend)

Pengenalan wajah dengan eigenface. Backend ditulis dengan Go. Seluruh kode matriks, eigen Jacobi, SVD, PCA, proyeksi, dan nearest-neighbour dibuat sendiri (hanya pustaka standar, tanpa dependensi eksternal). Frontend tidak dibahas di bagian ini.

## Kebutuhan / menjalankan / pengujian
- Go >= 1.22
- Node >= 18 (untuk frontend)
- Dataset di `data/train/<subjek>/*.jpg` dan `data/validation/...` (lihat `data/*/dataset-layout.md`).

## Alur perintah (bash)
Jalankan berurutan dari root repositori.

```bash

cd src/backend
go run ./cmd/server -addr :8080 -data ../../data -models ../../models -k 50

cd src/frontend
npm run dev

cd test
go test ./...

cd src/frontend
npm run build
```



## Pipeline / asumsi
- Praproses (sama untuk train/validation/query): grayscale (0,299/0,587/0,114) → resize rata-rata area ke **64x80** (LxT, rasio aspek tidak dipertahankan) → skala ke [0,1] → vektorisasi kolom bertumpuk (d = 5120).
- Model: μ = rata-rata kolom train; A = X − μ; SVD lewat matriks Gram AᵀA + Jacobi siklik (konvergen saat norma off-diagonal ≤ 1e-13·‖G‖F, maksimum 100 sweep); komponen dengan γ ≤ 1e-10·γmax dibuang (rank). Syarat `1 ≤ k ≤ rank ≤ N−1`, jika tidak maka error dikembalikan.
- Pengenalan: jarak Euclidean ke setiap proyeksi data latih (1-NN). **Tie-break:** citra latih diurutkan menurut `split/subjek/berkas`; yang pertama menang jika jaraknya persis sama.
- Bonus wajah tak dikenal: field form `threshold` bersifat opsional; `0` (default) menonaktifkannya; jarak > threshold ⇒ `known:false`.
- Query tidak pernah ditambahkan ke dataset. Penambahan dataset hanya lewat `POST /api/dataset/images`, yang membangun ulang seluruh model (mean, basis, proyeksi) dan menukarnya secara atomik; jika gagal, berkas dihapus dan model lama tetap dipakai. Penambahan citra mensyaratkan dataset yang sudah memenuhi k (≥ k+1 citra dan variansi).
- Saat start: memuat `models/model.gob` bila versi/k/fingerprint dataset cocok, jika tidak maka membangun ulang. Jika gagal, server tetap berjalan dan melaporkan `ready:false`.
- Waktu build ≈ 12 detik untuk 550 citra di laptop (Jacobi pada matriks Gram 550x550).

## API (error selalu berbentuk `{"error": "..."}`)
| Endpoint | Keterangan |
|---|---|
| `GET /api/subjects` | `[{subjectId, subjectName, images:[{id,url}]}]` (split train) |
| `GET /api/images/{split}/{subject}/{file}` | menyajikan citra (`train`/`validation`) |
| `GET /api/model/status` | ready, k, rank, subjects, varianceRetained, lastError, … |
| `POST /api/recognize` | multipart `image` (PNG/JPEG ≤ 8 MB), `threshold` opsional → `{subjectId, subjectName, distance, matchedImage, matchedImageUrl, known, threshold, k, millis}`; 503 jika model belum siap |
| `POST /api/dataset/images` | multipart `image` + `subject` (yang sudah ada atau baru) → 201 dengan status baru; 400 tidak valid, 409 duplikat, 422 rebuild gagal |
| `POST /api/model/rebuild` | JSON opsional `{"k": 80}` |
| `GET /api/model/eigenfaces` | URL wajah rata-rata + `[{index, singular, url}]`; PNG di `/api/model/eigenfaces/{n}.png` (0 = mean), salinan yang dinormalisasi untuk tampilan |
| `GET /api/evaluate` | akurasi + rata-rata ms/query pada split validation untuk k saat ini (gunakan bersama rebuild untuk membandingkan k) |

## Keterbatasan
Tidak ada endpoint galeri eigenface, tidak ada deteksi wajah, hanya PNG/JPEG; SVD berbasis matriks Gram kehilangan presisi untuk nilai singular yang sangat kecil; rebuild memblokir permintaan penambahan hingga selesai.

## Frontend (`src/frontend`, React + TypeScript + Vite)
- Membutuhkan Node >= 18. `cd src/frontend && npm install && npm run dev` (buka http://localhost:5173; `/api` diproksikan ke backend di :8080, jalankan backend lebih dulu).
- Build produksi: `npm run build` (keluaran di `dist/`); atur `VITE_API_BASE` ke URL backend jika tidak disajikan dari origin yang sama (backend mengizinkan CORS).
- Halaman: Eigenfaces (wajah rata-rata + komponen beserta nilai singular, diperbarui setelah tiap rebuild), Gallery (subjek berhalaman, klik untuk melihat semua citra), Recognition (pratinjau, threshold opsional, hasil dengan citra yang cocok + jarak), Dataset & Model (tambah citra ke subjek yang ada/baru, ubah k lalu rebuild, akurasi validasi).

## Docker (bonus)
Letakkan dataset di `data/train/` dan `data/validation/` (lihat `data/*/dataset-layout.md`), lalu dari root repositori:

```bash
docker compose up --build
```

Buka http://localhost:8081. Frontend (nginx) menyajikan hasil build dan memproksikan `/api` ke backend. `data/` dan `models/` di-mount sebagai volume, sehingga citra yang ditambahkan dan `model.gob` tetap ada setelah container dihentikan. Ubah `k` dengan menambahkan `command: ["-k", "80"]` pada service `backend`.
