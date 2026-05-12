# 👨‍🏫 Panduan untuk Dosen — Setup GitHub Classroom

Dokumen ini hanya untuk dosen/asisten. **Hapus file ini sebelum men-share repo ke mahasiswa**, atau pindahkan ke repo terpisah.

## 1. Persiapan template repo

1. Buat organization GitHub (mis. `ubm-dsb07-2026`) jika belum ada.
2. Push repo ini ke organization tersebut sebagai **template repository**:
   - Settings → Template repository → centang.
3. Ganti placeholder `REPLACE-WITH-YOUR-ORG/REPLACE-WITH-YOUR-REPO` di:
   - `README.md`
   - Semua file `notebooks/*.ipynb` (pada baris `git clone` di cell setup).

   Cara cepat dengan sed (jalankan di repo template setelah dipush):
   ```bash
   find . -type f \( -name '*.md' -o -name '*.ipynb' \) -exec \
     sed -i 's|REPLACE-WITH-YOUR-ORG|ubm-dsb07-2026|g; s|REPLACE-WITH-YOUR-REPO|ann-bakeoff|g' {} +
   ```

## 2. Setup GitHub Classroom

1. Login ke <https://classroom.github.com>.
2. Buat classroom baru, link ke organization yang sama.
3. **New Assignment → Group assignment**:
   - Repository prefix: `ann-bakeoff`
   - Maximum team size: **4**
   - Template repository: pilih repo template ini.
   - Visibility: Private.
   - Deadline: sesuaikan.
4. (Opsional) Tambahkan autograding tests — workflow `validate.yml` sudah disediakan.

## 3. Cara membagikan ke kelas

Bagikan **invitation link** dari Classroom. Mahasiswa akan:
- Klik link
- Membuat atau bergabung ke tim (mis. "Kelompok-A")
- Repo otomatis dibuat di `ubm-dsb07-2026/ann-bakeoff-Kelompok-A`
- Setiap anggota dapat push ke repo tersebut.

## 4. Tips alur kelas (90–120 menit)

- **0–15 menit:** Recap teori (slide 1.5–1.8 dan 2.5–2.8). Tekankan bahwa hari ini kelompok akan **menguji** klaim slide secara empiris.
- **15–25 menit:** Pembagian kelompok (4 orang) dan peran. Mahasiswa accept assignment.
- **25–75 menit:** Tiap anggota mengerjakan varian-nya di Colab. Asisten/dosen berkeliling membantu.
- **75–95 menit:** Salah satu anggota tiap kelompok menjalankan `05_comparison.ipynb`. Kelompok berdiskusi dan mulai menulis `REPORT.md`.
- **95–120 menit:** 2–3 kelompok mempresentasikan temuan singkat (3 menit per kelompok). Tutup dengan diskusi: apakah hasil empiris sesuai teori?

## 5. Catatan tentang dataset

Iris dipilih karena cepat (latihan < 30 detik di Colab CPU) dan punya hasil yang cukup bervariasi antar varian. Kalau ingin tantangan lebih, ganti dataset di `src/data_loader.py` ke `load_breast_cancer` atau `make_moons` (untuk demo non-linear separability yang dramatis — single layer akan gagal total, multi-layer berhasil).
