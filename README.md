# HarFi-Human-Activity-Recognition-Model
Human activity recognition from Wi-Fi CSI signals using machine learning | Wi-Fi CSI sinyallerinden makine öğrenmesiyle insan hareketi tanıma

🇬🇧 [English](#english) | 🇹🇷 [Türkçe](#türkçe)

---

## English

### Aim
HarFi recognizes human activities from changes in Wi-Fi signals (Channel State
Information, CSI), without cameras or wearable devices. It also examines how well
the trained model generalizes to a different dataset.

### Datasets
| Dataset | Use | Link |
|---|---|---|
| UT-HAR (SenseFi version) | Training, validation, test | https://github.com/xyanchen/WiFi-CSI-Sensing-Benchmark |
| Alsaify et al. (2020) | Cross-dataset test | https://data.mendeley.com/datasets/v38wjmz6f6/1 |

UT-HAR: 4,973 samples of size 250 × 90, 7 activities (lie down, fall, walk,
pick up, run, sit down, stand up).

The datasets are not included in this repository.

### Method
1. Data loading and checks
2. Feature extraction: mean, standard deviation, variance, RMS, minimum,
   maximum, range (90 channels × 7 = 630 features)
3. Classical, ensemble and boosting classifiers
4. Evaluation: accuracy, precision, recall, macro F1, confusion matrix

### Results
| Evaluation | Accuracy | Macro F1 |
|---|---|---|
| XGBoost, UT-HAR test | 96.20% | 94.56% |
| XGBoost, Alsaify (7-class) | 21.74% | 13.36% |

XGBoost was the best ensemble model on validation (macro F1 98.19%). A tuned
SVM scored higher on validation (98.87%) but was not evaluated on the test set.

The Alsaify test used signal scaling based on Alsaify's own statistics. The
large drop shows that the model does not generalize across datasets.

### Files
- `HarFi_Code.ipynb`: training and evaluation
- `HarFİ_xgb_model_test.ipynb`: cross-dataset test

### Requirements
numpy, pandas, scikit-learn, xgboost, lightgbm, catboost, matplotlib, seaborn, joblib

---

## Türkçe

### Amaç
HarFi, kamera veya giyilebilir cihaz kullanmadan, Wi-Fi sinyallerindeki
değişimlerden (Kanal Durum Bilgisi, CSI) insan hareketlerini tanır. Ayrıca
eğitilen modelin farklı bir veri setine ne kadar genellenebildiğini inceler.

### Veri Setleri
| Veri Seti | Kullanım | Bağlantı |
|---|---|---|
| UT-HAR (SenseFi sürümü) | Eğitim, doğrulama, test | https://github.com/xyanchen/WiFi-CSI-Sensing-Benchmark |
| Alsaify ve ark. (2020) | Farklı veri setinde test | https://data.mendeley.com/datasets/v38wjmz6f6/1 |

UT-HAR: 250 × 90 boyutunda 4.973 örnek, 7 hareket (uzanma, düşme, yürüme,
yerden alma, koşma, oturma, ayağa kalkma).

Veri setleri bu depoya eklenmemiştir.

### Yöntem
1. Veri yükleme ve kontrol
2. Özellik çıkarımı: ortalama, standart sapma, varyans, RMS, minimum,
   maksimum, değişim aralığı (90 kanal × 7 = 630 özellik)
3. Temel, ensemble ve boosting sınıflandırıcıları
4. Değerlendirme: accuracy, precision, recall, macro F1, confusion matrix

### Sonuçlar
| Değerlendirme | Accuracy | Macro F1 |
|---|---|---|
| XGBoost, UT-HAR testi | %96,20 | %94,56 |
| XGBoost, Alsaify (7 sınıf) | %21,74 | %13,36 |

XGBoost, doğrulamada en iyi ensemble modeldir (macro F1 %98,19). Ayarlanmış
SVM doğrulamada daha yüksek sonuç vermiş (%98,87), ancak test edilmemiştir.

Alsaify testinde sinyal ölçeklemesi Alsaify'ın kendi istatistikleriyle
yapılmıştır. Büyük düşüş, modelin veri setleri arasında genellenemediğini gösterir.

### Dosyalar
- `HarFi_Code.ipynb`: eğitim ve değerlendirme
- `HarFi_xgb_test.ipynb`: farklı veri setinde test

### Gereksinimler
numpy, pandas, scikit-learn, xgboost, lightgbm, catboost, matplotlib, seaborn, joblib

---

**Author / Hazırlayan:** Ulya Büşra PACCİ
