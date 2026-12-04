# MotionClone di Google Colab — Railroad @alexi.yt1

## File yang disiapkan

- `MotionClone_Colab.ipynb` — notebook Colab, 24 cell, langkah 0-9
- `motion-clone-railroad-upload.zip` (11 MB) — berisi notebook + `alexi_railroad.mp4` + `t2v_railroad.jsonl` + `ALEXI_RAILROAD.md`
- `configs/t2v_railroad.jsonl` — 4 prompt orisinal dengan gerakan dari video referensi

## Cara pakai (5 menit setup awal)

1. Download zip di atas, extract di HP/komputer.
2. Buka https://colab.research.google.com — Upload `MotionClone_Colab.ipynb`.
3. **Runtime > Change runtime type > T4 GPU** — wajib, tanpa GPU tidak jalan.
4. Jalankan cell berurutan dari atas ke bawah:
   - Cell 1: cek GPU
   - Cell clone repo
   - Cell upload: pilih `alexi_railroad.mp4`
   - Cell config: otomatis tulis `t2v_railroad.jsonl`
   - Cell install: PyTorch 2.0.1 + CUDA 11.8, diffusers 0.16.0, transformers 4.28.1
   - Cell download model: Stable Diffusion v1.5, AnimateDiff `v3_sd15_mm.ckpt`, RealisticVision V5.1 — sekali saja, 8-10 GB, 20-40 menit
   - Cell cek file
   - **Tes 1 video dulu** (`t2v_railroad_test.jsonl`, 16 frame, 512x512)
   - Kalau berhasil, jalankan 4 prompt sekaligus
   - Download hasil dari `generated_videos/`

## Yang dicek dari kode aslinya

- `t2v_video_sample.py` memakai `--pretrained-model-path models/StableDiffusion`, `--inference_config configs/t2v_camera.yaml`, `--examples configs/t2v_railroad.jsonl`, default `--L 16 --W 512 --H 512`, output 8 fps.
- `load_weights` di `motionclone/utils/util.py` otomatis download motion module dari `guoyww/animatediff` dan DreamBooth model dari `guoyww/animatediff_t2i_backups` kalau file belum ada — notebook tetap download manual dulu supaya jelas.
- Notebook belum pernah dijalankan sampai selesai di Colab (tidak ada GPU di mesin ini untuk mengetesnya) — langkah 7 tes 1 video dulu sengaja dibuat supaya kalau ada error ketahuan cepat, sebelum menjalankan 4 video.

## Kalau error

- CUDA out of memory: `--L 12 --W 384 --H 384`
- Model tidak ditemukan: ulangi langkah download, cek nama file persis
- Versi bentrok: restart runtime setelah install, lalu lanjut dari langkah download model
