# Video Referensi: Railroad Stickman — @alexi.yt1

File referensi: `reference_videos/alexi_railroad.mp4`
- Durasi: 42,4 detik, 576x1024 vertikal (9:16), 30 fps, 11 MB
- Sumber: TikTok @alexi.yt1
- Gaya: stickman 3D, rel kereta di ngarai merah, kereta uap, narasi Inggris

## Gerakan yang bisa ditiru MotionClone

| Detik | Gerakan / adegan |
|---|---|
| 0-3 | Kamera maju di rel dalam terowongan ngarai merah, kereta datang dari depan, pekerja stickman jaket hijau + topi garis |
| 3-9 | Kamera terbang maju di atas jembatan rel yang belum jadi, ngarai dalam, stickman di papan perancah |
| 9-13 | Kamera maju cepat di gurun ke garis finish, spanduk "FIRST LINE IN GETS IT ALL!", bos topi tinggi dengan emas |
| 13-21 | Karakter bos jas kuning + topi bowler marah (wajah jadi ungu), berhadapan dengan pekerja di rel |
| 21-28 | Rel lain yang mulus, kereta meluncur, kamera maju di atas jembatan kayu |
| 28-36 | Interior gerbong mewah, koran "THE CLICKETY CLACK LINE!", stasiun ramai |
| 36-42 | Kalender Mei 1880, pekerja kembali ke rel, kotak hijau di rel — cliffhanger |

## Config siap pakai

`configs/t2v_railroad.jsonl` — 4 prompt baru dengan video referensi ini.
Jalankan di Colab / PC GPU (BUKAN di mesin ini — tidak ada GPU):

```
python t2v_video_sample.py --inference_config "configs/t2v_camera.yaml" --examples "configs/t2v_railroad.jsonl"
```

## Langkah Colab (ringkas)

1. Buka Colab, pilih Runtime > Change runtime type > GPU (T4).
2. Clone repo ini, upload `alexi_railroad.mp4` ke `reference_videos/` (sudah ada di repo ini).
3. `conda` / pip install sesuai `environment.yaml` (Python 3.11.3, PyTorch 2.0.1 + CUDA 11.8).
4. Download model ke `models/`: Stable Diffusion v1.5, AnimateDiff `v3_sd15_mm.ckpt`, `v3_sd15_adapter.ckpt`.
5. Jalankan perintah di atas. Hasil di `generated_videos/`.

## Penting untuk monetisasi

Jangan upload ulang video @alexi.yt1 apa adanya — itu karya orang lain.
Pakai video ini hanya sebagai referensi gerakan. Buat versi orisinal:
karakter, nama, dialog, dan akhir cerita beda, gaya visual dan gerakan
kamera yang sama. Itu yang disiapkan di `t2v_railroad.jsonl`.
