# if5152-13523056-ddpm-ddim-cifar10
Tugas akhir IF5152 Track G1 yang mereproduksi tren FID dan waktu sampling DDPM dan DDIM pada CIFAR-10, dilengkapi notebook hasil run dan laporan

**Salman Hanif · 13523056**

Track **G1 — Diffusion & Fast Sampling**

Proyek ini mereproduksi perbandingan FID dan waktu sampling pada Tabel 1 dan Gambar 4 paper DDIM. Saya memakai satu checkpoint DDPM pralatih untuk membandingkan DDIM (η = 0) dan DDPM (η = 1) pada 1.000, 100, 50, dan 20 langkah.

## Artefak

| Berkas | Isi |
|---|---|
| [Laporan](report.pdf) | Metode, hasil, analisis selisih terhadap paper, dan audit penggunaan AI |
| [Notebook hasil Kaggle](notebook/notebook.ipynb) | Kode dan output tersimpan dari 15 sel yang selesai dieksekusi |
| [Tabel hasil](results/results.csv) | Delapan kondisi dengan presisi sebagaimana tampil di notebook |
| [Grafik benchmark](results/benchmark.png) dan [grid sampel](results/paired_samples.png) | Visualisasi asli dari output notebook |
| [Versi paket](requirements.txt) | Versi dependensi yang tercatat pada run Kaggle |

## Reproduksi di Kaggle

1. Impor `notebook/notebook.ipynb` ke Kaggle. Pilih GPU dan aktifkan Internet untuk memuat checkpoint resmi, bobot Inception, dan paket FID.
2. Gunakan `PROFILE = "scaled"`, `SEED = 1234`, `BATCH_SIZE = 32`, dan `FID_BATCH_SIZE = 32`. Notebook memprioritaskan CIFAR-10 yang sudah terpasang. Jika perlu, KaggleHub memasang [CIFAR-10 Python versi 1](https://www.kaggle.com/datasets/pankrzysiu/cifar10-python/versions/1).
3. Pilih **Save Version → Save & Run All**. Hasil baru tersimpan di `/kaggle/working/ddim_cifar10_results/`.

Run yang tersimpan menggunakan satu Tesla T4 aktif, PyTorch 2.11.0+cu130, CUDA 13.0, 1.024 gambar generated per kondisi, dan 50.000 gambar train sebagai referensi FID. Durasi dari awal sampai akhir sekitar 1 jam 59 menit. Kaggle menyediakan PyTorch dan torchvision di image GPU. Sel setup memasang versi `pytorch-fid` yang dipakai dalam eksperimen.

## Hasil utama

DDIM 50 langkah memperoleh FID **33,47** dalam **142,8 detik**. Dibandingkan DDPM 1.000 langkah, waktu sampling berkurang sekitar **20×** dengan kenaikan FID **0,86**. Pada 20 langkah, kedua sampler memerlukan sekitar **57 detik** dan DDIM memperoleh FID **9,96 poin lebih rendah**. Evaluasi ini mereproduksi tren paper. Laporan membahas selisih FID absolut dan batas ukuran sampel.

[Paper DDPM (PDF)](papers/ho-2020-ddpm.pdf) · [Paper DDIM (PDF)](papers/song-2021-ddim.pdf) · [Kode acuan DDIM](https://github.com/ermongroup/ddim)
