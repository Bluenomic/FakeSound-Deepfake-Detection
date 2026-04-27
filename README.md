# Peningkatan Generalisasi Deteksi FakeSound

Proyek ini mengimplementasikan model deteksi deepfake audio berdasarkan paper **"FakeSound: Deepfake General Audio Detection"**. Model ini dirancang untuk mengidentifikasi apakah sebuah konten audio telah dimanipulasi dan melokalisasi wilayah deepfake.

## Cara Menjalankan

Notebook ini dioptimalkan untuk dijalankan di **Google Colab** dengan dukungan GPU.

1. **Buka Notebook**: Unggah `FakeSound_Deepfake_Detection.ipynb` ke Google Colab.
2. **Mount Google Drive**: Jalankan sel pertama untuk menghubungkan Drive. (Pastikan dataset [AudioCaps](https://github.com/cdjkim/audiocaps) & [FakeSound](https://github.com/FakeSoundData/FakeSound) sudah tersimpan di Drive)
3. **Instal Dependensi**: Jalankan sel instalasi untuk memasang pustaka yang diperlukan:
   ```bash
   pip install torch torchaudio transformers soundfile matplotlib librosa timm
   ```
4. **Siapkan Dataset**:
   - Pastikan path dataset di notebook sudah sesuai dengan struktur folder di Drive Anda.
   - Gunakan sel "Copy Dataset to Local Storage" untuk performa training yang lebih cepat.
5. **Jalankan Training**: Eksekusi sel pada bagian "Training Routine" untuk memulai proses pelatihan atau evaluasi.

## Struktur Folder yang Diharapkan
```text
/content/drive/MyDrive/Deep_Learning/
├── FakeSound/
│   ├── meta_data/ (train.json, easy.json, hard.json, zeroshot.json)
│   └── audio_data/
└── audiocaps-master/
    └── dataset/ (audio asli)
```

## Hasil
Setelah training selesai, bobot model akan disimpan sebagai `fake_sound_model_final.pth` dan visualisasi performa akan ditampilkan secara otomatis.
