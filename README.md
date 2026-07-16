# Twitter Sentiment Classification with LSTM & CNN

Klasifikasi sentimen tweet (positif, netral, negatif) menggunakan dan membandingkan dua arsitektur deep learning — **LSTM** dan **CNN** — sebagai langkah awal menuju sistem deteksi konten negatif otomatis di platform Twitter/X.

📄 **Full write-up:** [Case study di portofolio](https://mraflisampurna.vercel.app/projects/lstm-sentiment)
📄 **Laporan lengkap:** [Laporan_LSTM_Sentiment_Analysis.docx](docs/Laporan_LSTM_Sentiment_Analysis.docx)

<p align="center">
  <img src="assets/sentiment-hero.png" alt="Twitter sentiment analysis" width="70%" />
</p>

---

## Overview

Project tim (6 anggota, Batch MBKM 6) dalam program **Hacktiv8 IBM SkillsBuild for AI & Cybersecurity — Kampus Merdeka**. Twitter/X punya lebih dari 18,45 juta pengguna (2022), dan konten negatif/ujaran kebencian jadi concern serius di platform tersebut. Project ini membangun model klasifikasi sentimen sebagai fondasi untuk sistem filtering konten negatif otomatis.

Dataset: [Twitter Tweets Sentiment Dataset](https://www.kaggle.com/datasets/yasserh/twitter-tweets-sentiment-dataset) (Kaggle) — 27.481 tweet berlabel positif/netral/negatif.

---

## Key Results

| Model | Accuracy | Weighted Precision | Weighted Recall | Weighted F1 |
|---|---|---|---|---|
| **LSTM** | **93.34%** | 0.93 | 0.93 | 0.93 |
| CNN | 92.85% | 0.93 | 0.93 | 0.93 |

<p align="center">
  <img src="assets/lstm_classification_report.png" alt="LSTM classification report" width="48%" />
  <img src="assets/cnn_classification_report.png" alt="CNN classification report" width="48%" />
</p>

**LSTM** unggul secara keseluruhan, terutama di kelas netral & positif (F1-score 0.94), meski precision-nya di kelas negatif sedikit kalah dari CNN. Ini konsisten dengan karakteristik arsitektur masing-masing — LSTM kuat menangkap dependensi kata jarak jauh, sementara CNN lebih baik menangkap fitur lokal pada teks pendek.

---

## Dataset & EDA

27.481 tweet, rata-rata 7,24 kata per tweet, 27.770 kosakata unik setelah cleaning.

<p align="center">
  <img src="assets/sentiment_distribution.png" alt="Sentiment distribution" width="45%" />
  <img src="assets/wordcloud.png" alt="Word cloud" width="45%" />
</p>

Distribusi kelas cukup imbalanced: positif 44,5% (12.199 tweet), netral 36,2% (9.940 tweet), negatif 19,3% (5.282 tweet).

---

## Methodology

1. **Data Cleaning** — hapus missing values, lowercase, hapus karakter non-alfabet (regex), hapus stopwords
2. **EDA** — rata-rata jumlah kata, ukuran kosakata, word cloud, distribusi sentimen
3. **Feature Engineering** — one-hot encoding label sentimen, tokenisasi, padding sequences
4. **Split** — 80:20 train/validation
5. **Model Architecture** — dua arsitektur dibangun & dibandingkan:

<p align="center">
  <img src="assets/lstm_architecture.png" alt="LSTM architecture" width="45%" />
  <img src="assets/cnn_architecture.png" alt="CNN architecture" width="45%" />
</p>

6. **Training** — 20 epoch untuk kedua model

<p align="center">
  <img src="assets/lstm_accuracy.png" alt="LSTM accuracy curve" width="45%" />
  <img src="assets/lstm_loss.png" alt="LSTM loss curve" width="45%" />
</p>

7. **Evaluation** — precision, recall, F1-score, dan akurasi untuk tiap kelas

---

## Tools & Technologies

- **Python** — preprocessing & eksperimen
- **TensorFlow / Keras** — pengembangan & training model LSTM dan CNN
- **NLTK** — stopword removal & text preprocessing
- **NLP** — tokenization, sequence padding, one-hot encoding

---

## Project Structure

```
twitter-sentiment-lstm-cnn/
├── notebook/
│   └── Twitter_Sentiment_Classification_LSTM_CNN.ipynb
├── assets/
│   ├── sentiment-hero.png
│   ├── sentiment_distribution.png
│   ├── wordcloud.png
│   ├── lstm_architecture.png
│   ├── cnn_architecture.png
│   ├── lstm_accuracy.png
│   ├── lstm_loss.png
│   ├── lstm_classification_report.png
│   └── cnn_classification_report.png
├── docs/
│   └── Laporan_LSTM_Sentiment_Analysis.docx
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## Getting Started

```bash
git clone https://github.com/MRafli43/twitter-sentiment-lstm-cnn.git
cd twitter-sentiment-lstm-cnn
pip install -r requirements.txt
jupyter notebook notebook/Twitter_Sentiment_Classification_LSTM_CNN.ipynb
```

---

## License

MIT License — bebas dipakai untuk pembelajaran, silakan cantumkan atribusi jika digunakan.

## Acknowledgment

Project ini merupakan tugas tim (6 anggota lintas kampus) dalam program **Hacktiv8 IBM SkillsBuild for AI & Cybersecurity**, Studi Independen Bersertifikat MSIB — Kampus Merdeka, Kemendikbudristek.
