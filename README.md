<h1 align="center">📹 Video Summarization with DPP</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white"/>
  <img src="https://img.shields.io/badge/h5py-3FC1D3?style=for-the-badge&logo=hdf5&logoColor=white"/>
</p>

<p align="center">
  <b>Unsupervised video summarization using Determinantal Point Processes — extract keyframes automatically.</b>
</p>

---

## 🎯 What It Does

| Feature | Description |
|---------|-------------|
| 🎥 **Auto Summarization** | Extract keyframes from long videos |
| 🧠 **DPP Algorithm** | Determinantal Point Process for diversity |
| 📊 **Multi-Camera** | Process 2+ camera feeds |
| 🎬 **Video Output** | Generate summarized MP4 video |
| 📈 **Feature Extraction** | Deep neural network features |

---

## 📁 Project Structure

```
video-summarization-dpp/
├── README.md
├── requirements.txt
├── create_data.py           # Dataset generation
├── Extraction.py            # Frame extraction
├── summary_test.py          # DPP summarization
├── updated.py               # Updated summarization
├── utils/                   # Utility functions
├── dataset/                 # H5 datasets
└── log/                     # Output videos
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/iamharry-dev/video-summarization-dpp.git
cd video-summarization-dpp
pip install -r requirements.txt
python create_data.py
python summary_test.py
```

---

## 📊 Sample Output

```
Processing Camera 1...
Extracting features from 1200 frames...
Selecting 600 keyframes using DPP...
Generating summary video...
✅ Summary saved: output/C1_summary.mp4
Duration: 45:00 → 12:30 (72% reduction)
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Algorithm | DPP (Determinantal Point Process) |
| Deep Learning | PyTorch |
| Video I/O | OpenCV |
| Data Storage | h5py |
| Processing | multiprocessing |

---

## 👤 Author

**Hariprasath L.** — Data Scientist | ML Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/harry-freelancer)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iamharry-dev)

---

<p align="center">⭐ </p>
