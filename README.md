# Deteksi APD Secara Realtime

> Status: **placeholder — repo ini belum berisi kode.** README ini dibuat agar tujuan repo jelas sebelum kode pertama masuk.

Rencana proyek: deteksi Alat Pelindung Diri (APD) secara realtime dari kamera/video — helm, wearpack reflektor, kacamata, dan sepatu keselamatan — dengan keluaran status **PATUH / MELANGGAR**.

## Rencana stack

- Python, YOLOv8 (deteksi objek), ByteTrack (tracking antar-frame)
- Grad-CAM untuk visualisasi area yang memengaruhi keputusan model
- Notifikasi pelanggaran (mis. WhatsApp) sebagai tahap lanjutan

## Yang perlu dilengkapi sebelum kode masuk

- [ ] Struktur folder (`src/`, `dataset/`, `models/`, `docs/`)
- [ ] `requirements.txt` dan petunjuk instalasi
- [ ] Keterangan sumber dataset dan cara anotasi
- [ ] Contoh menjalankan deteksi + contoh keluaran

Dataset dan bobot model berukuran besar sebaiknya tidak di-commit langsung; gunakan Git LFS atau tautan unduhan.
