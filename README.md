# Railroad MotionClone Project (Open Source)

Buat video baru dengan meniru *gerakan* dari video referensi, pakai MotionClone.
Proyek ini open source (MIT).

## Apa isinya

- `MotionClone_Colab.ipynb` — notebook Google Colab, 24 cell: cek GPU, clone MotionClone, upload video referensi, install, download model, tes 1 video, lalu 4 video.
- `configs/t2v_railroad.jsonl` — 4 prompt orisinal untuk adegan railroad.
- `ALEXI_RAILROAD.md` — analisis video referensi dan gerakan per detik.
- `COLAB_RAILROAD.md` — panduan Colab langkah demi langkah.
- `sample/RAILROAD_20DETIK.mp4` — contoh 20 detik yang sudah jadi (dibuat di server ini dengan gambar + ffmpeg, bukan dengan MotionClone — lihat di bawah).
- `sample/scene1-worker.webp`, `sample/scene2-bridge.webp` — 2 gambar adegan contoh.

## Video referensi

Video TikTok @alexi.yt1 (42 detik, stickman rel kereta di ngarai merah).
Video itu **tidak disertakan** di repo ini — hanya dipakai sebagai referensi
gerakan. Cerita, karakter, dan voiceover di proyek ini orisinal, supaya aman
monetisasi. Jangan upload ulang video asli apa adanya.

## Cara menjalankan MotionClone

Butuh GPU NVIDIA. Di Colab: Runtime > Change runtime type > T4 GPU.

1. Upload notebook ini ke https://colab.research.google.com
2. Jalankan cell berurutan, tes 1 video dulu
3. Download model: Stable Diffusion v1.5, AnimateDiff `v3_sd15_mm.ckpt`, RealisticVision V5.1 (8-10 GB)
4. Hasil di `generated_videos/`

Detail lengkap: `COLAB_RAILROAD.md`.

## Kenapa contoh 20 detik dibuat dengan gambar + ffmpeg?

MotionClone butuh GPU. Server tempat proyek ini dibuat tidak punya GPU
(4 CPU, 7,7 GB RAM, tidak ada `nvidia-smi`), jadi MotionClone tidak bisa
dijalankan di server itu. Contoh 20 detik dibuat dengan cara yang bisa jalan
di server mana saja: 2 gambar adegan + zoom pelan + voiceover Inggris,
dirakit dengan ffmpeg. Hasilnya terverifikasi: 20,000 detik, 1920x1080.

GitHub juga bukan server untuk menjalankan MotionClone — GitHub tempat
menyimpan kode dan proyek open source. Untuk menjalankan, tetap butuh
Colab GPU atau PC dengan GPU NVIDIA.

## Kredit

- MotionClone: LPengYang/MotionClone — "MotionClone: Training-Free Motion Cloning for Controllable Video Generation" (ICLR 2025), https://arxiv.org/abs/2406.05338
- AnimateDiff, Stable Diffusion v1.5

## Lisensi

MIT — lihat `LICENSE`.
