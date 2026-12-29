# HarFi-Human-Activity-Recognition-Model
Human activity recognition from Wi-Fi CSI signals using machine learning | Wi-Fi CSI sinyallerinden makine öğrenmesiyle insan hareketi tanıma

🇬🇧 [English](#english) | 🇹🇷 [Türkçe](#türkçe)

---

## English

### Aim
In this project, human activities were recognized from changes in Wi-Fi signals
(Channel State Information, CSI), without using cameras or wearable devices. The
ability of the trained model to generalize to a different dataset was also examined.

### Datasets
| Dataset | Use | Link |
|---|---|---|
| UT-HAR (SenseFi version) | Training, validation, test | https://github.com/xyanchen/WiFi-CSI-Sensing-Benchmark |
| Alsaify et al. (2020) | Cross-dataset test | https://data.mendeley.com/datasets/v38wjmz6f6/1 |

From UT-HAR, 4,973 samples of size 250 × 90 were used, covering 7 activities
(lie down, fall, walk, pick up, run, sit down, stand up).


### Method
1. The data was loaded and checked.
2. Seven features were extracted from each of the 90 channels: mean, standard
   deviation, variance, RMS, minimum, maximum and range (630 features in total).
3. Classical, ensemble and boosting classifiers were trained.
4. The models were evaluated using accuracy, precision, recall, macro F1 and
   confusion matrices.

### Results
| Evaluation | Accuracy | Macro F1 |
|---|---|---|
| XGBoost, UT-HAR test | 96.20% | 94.56% |
| XGBoost, Alsaify (7-class) | 21.74% | 13.36% |

XGBoost was identified as the best ensemble model on validation (macro F1 98.19%).
A higher validation score (98.87%) was obtained with a tuned SVM, but it was not
evaluated on the test set.
Performance remained low in all three Alsaify environments (6 classes; the run
class was excluded):

| Environment | Accuracy |
|---|---|
| E1: Laboratory (line of sight) | 28.0% |
| E2: Hallway (line of sight) | 34.5% |
| E3: Behind a wall (no line of sight) | 27.0% |

Differences in frequency and wavelength (Alsaify: 2.4 GHz, about 12.5 cm; UT-HAR:
5 GHz, about 6 cm), environment, sampling rate and preprocessing were considered
possible causes of this drop. The effect of each factor was not tested separately.

In the Alsaify test, the signals were scaled using Alsaify's own statistics. A large
drop in performance was observed, showing that the model could not generalize
across datasets.

### Files
- `HarFi_Code.ipynb`: training and evaluation were carried out.
- `HarFi_xgb_model_test.ipynb`: the cross-dataset test was carried out.

### Requirements
The following libraries were used: numpy, pandas, scikit-learn, xgboost, lightgbm,
catboost, matplotlib, seaborn, joblib

---

## Türkçe

### Amaç
Bu projede, kamera veya giyilebilir cihaz kullanılmadan, Wi-Fi sinyallerindeki
değişimlerden (Kanal Durum Bilgisi, CSI) insan hareketleri tanındı. Ayrıca
eğitilen modelin farklı bir veri setine ne kadar genellenebildiği incelendi.

### Veri Setleri
| Veri Seti | Kullanım | Bağlantı |
|---|---|---|
| UT-HAR (SenseFi sürümü) | Eğitim, doğrulama, test | https://github.com/xyanchen/WiFi-CSI-Sensing-Benchmark |
| Alsaify ve ark. (2020) | Farklı veri setinde test | https://data.mendeley.com/datasets/v38wjmz6f6/1 |

UT-HAR veri setinden 250 × 90 boyutunda 4.973 örnek kullanıldı. Veri setinde
7 hareket yer almaktadır (uzanma, düşme, yürüme, yerden alma, koşma, oturma,
ayağa kalkma).

### Yöntem
1. Veriler yüklendi ve kontrol edildi.
2. 90 kanalın her birinden ortalama, standart sapma, varyans, RMS, minimum,
   maksimum ve değişim aralığı hesaplandı (toplam 630 özellik).
3. Temel, ensemble ve boosting sınıflandırıcıları eğitildi.
4. Modeller accuracy, precision, recall, macro F1 ve confusion matrix ile
   değerlendirildi.

### Sonuçlar
| Değerlendirme | Accuracy | Macro F1 |
|---|---|---|
| XGBoost, UT-HAR testi | %96,20 | %94,56 |
| XGBoost, Alsaify (7 sınıf) | %21,74 | %13,36 |

Doğrulamada en iyi ensemble model olarak XGBoost belirlendi (macro F1 %98,19).
Ayarlanmış SVM ile doğrulamada daha yüksek bir sonuç elde edildi (%98,87), ancak
bu model test edilmedi.
Alsaify veri setindeki üç ortamda da başarı düşük kaldı (6 sınıf; koşma sınıfı
çıkarıldı):

| Ortam | Accuracy |
|---|---|
| E1: Laboratuvar (görüş hattı var) | %28,0 |
| E2: Koridor (görüş hattı var) | %34,5 |
| E3: Duvar arkası (görüş hattı yok) | %27,0 |

Bu düşüşün olası nedenleri arasında frekans ve dalga boyu farkı (Alsaify: 2,4 GHz,
yaklaşık 12,5 cm; UT-HAR: 5 GHz, yaklaşık 6 cm), ortam farkı, örnekleme hızı farkı
ve ön işleme farklılıkları değerlendirildi. Her bir nedenin etkisi ayrı olarak test
edilmedi.

Alsaify testinde sinyaller, Alsaify'ın kendi istatistikleri kullanılarak
ölçeklendi. Başarıda büyük bir düşüş gözlendi ve modelin veri setleri arasında
genellenemediği görüldü.

### Dosyalar
- `HarFi_Code.ipynb`: eğitim ve değerlendirme yapıldı.
- `HarFi_xgb_model_test.ipynb`: farklı veri setinde test yapıldı.

### Gereksinimler
Projede şu kütüphaneler kullanıldı: numpy, pandas, scikit-learn, xgboost, lightgbm,
catboost, matplotlib, seaborn, joblib

---

**Author / Hazırlayan:** Ulya Büşra PACCİ
