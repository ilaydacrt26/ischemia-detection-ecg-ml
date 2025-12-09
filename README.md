# 🩺 EKG Sinyalleri ile İskemik Kalp Hastalığı (IHD) Tespiti

Bu proje, 12 kanallı EKG sinyallerini kullanarak **İskemik Kalp Hastalığı (IHD)**'nın erken tespiti için makine öğrenimi ve derin öğrenme modellerinin karşılaştırılmalı analizini sunmaktadır.

## 🎯 Proje Hedefi

Elektrokardiyografi (EKG) sinyallerinden elde edilen veriler üzerinde ön işleme ve özellik çıkarma adımları uygulayarak, hastaların iskemik olup olmadığını (**İskemik: 1** / **Normal: 0**) yüksek doğrulukla sınıflandırabilen bir model geliştirmek ve farklı modelleme yaklaşımlarını (geleneksel ML vs. DL) kıyaslamaktır.

---

## 📊 Veri Seti

* **Kaynak:** Kaggle - [Ischemia Dataset](https://www.kaggle.com/datasets/bjoernjostein/ischemia-dataset/data).
* **İçerik:** Her kayıt, hastaya ait **12 kanallı EKG** sinyallerini (.mat dosyaları) ve tanı kodlarını (.hea dosyaları) içerir.
* **Örnekleme Frekansı ($f_s$):** 500 Hz.
* **Segmentasyon:** Sinyaller 5 saniyelik parçalara (2500 örnek) bölünmüştür.
* **Etiket Dağılımı (Segment Bazında):**
    * Toplam Segment: 5222
    * İskemik (1.0): 3272
    * Normal (0.0): 1950

---

## 🛠️ Yöntem

### 1. Ön İşleme

1.  **Sinyal Okuma:** .mat dosyalarından sinyal okunur ve çoklu kanal varsa ortalaması alınır.
2.  **Filtreleme:** Sinyale, EKG'nin klinik aralığı olan **0.5 Hz - 40 Hz** aralığında **bant geçiren (bandpass) filtre** uygulanır (Butterworth, order=3).
3.  **Segmentasyon:** Filtrelenmiş sinyal, 500 Hz örnekleme frekansında **5 saniyelik segmentlere** (2500 örnek) ayrılır.
4.  **Normalizasyon:** Her segment, ortalama ($\mu$) 0 ve standart sapma ($\sigma$) 1 olacak şekilde **standardize** edilir.

### 2. Özellik Çıkarma

Her 5 saniyelik EKG segmentinden, zaman ve frekans alanlarını kapsayan toplam **23 adet özellik** çıkarılmıştır.

* **Zaman Alanı & Şekil:** `mean`, `std`, `var`, `max`, `min`, `median`, `skew`, `kurtosis`, `num_peaks`, `mean_peak_distance`.
* **Frekans Alanı (PSD):** `freq_mean`, `freq_std`, `freq_max`, `freq_min`, `lf_power`, `hf_power`, `lf_hf_ratio`.
* **Morfolojik:** `energy`, `rms`, `mean_slope`, `max_slope`, `mad`, `integral`.

### 3. Modellerin Eğitimi

Özellikler çıkarıldıktan sonra veriler, eğitim ve test kümelerine (**%80 - %20**) ayrılmış ve tüm özellikler **StandardScaler** ile ölçeklendirilmiştir.

#### A. Klasik Makine Öğrenimi: XGBoost
* **Giriş:** 23 adet çıkarılan özellik.
* **Sonuç (Test Seti):**

| Metrik | Değer |
| :--- | :--- |
| **Accuracy** | **0.6766** |
| **ROC AUC** | **0.7013** |
| Recall (İskemik/1.0) | 0.82 |
| Recall (Normal/0.0) | 0.43 |

#### B. Derin Öğrenme (Özellik Bazlı): Çok Katmanlı Algılayıcı (MLP)
* **Giriş:** 23 adet çıkarılan özellik.
* **Yapı:** 3 katmanlı basit bir MLP kullanılmıştır.
* **Sonuç (Test Seti):**

| Metrik | Değer |
| :--- | :--- |
| **Accuracy** | **0.6718** |
| **ROC AUC** | **0.6895** |
| Recall (İskemik/1.0) | 0.83 |
| Recall (Normal/0.0) | 0.40 |

#### C. Derin Öğrenme (Ham Sinyal Bazlı): 1 Boyutlu Evrişimli Sinir Ağı (1D CNN)
* **Giriş:** Ham, normalize edilmiş sinyal segmentleri (boyut: 2500x1).
* **Yapı:** İki evrişim katmanı (`Conv1D`) ve ardından tam bağlı katmanlardan oluşur.
* **Sonuç (Test Seti):**

| Metrik | Değer |
| :--- | :--- |
| **Accuracy** | 0.5646 |
| **ROC AUC** | 0.5523 |
| Recall (İskemik/1.0) | 0.68 |
| Recall (Normal/0.0) | 0.37 |

---

## 📈 Modellerin Karşılaştırılması

| Model | Veri Girişi | Accuracy | ROC AUC |
| :--- | :--- | :---: | :---: |
| **XGBoost** | Çıkarılan Özellik | **0.6766** | **0.7013** |
| **MLP** | Çıkarılan Özellik | 0.6718 | 0.6895 |
| **1D CNN** | Ham Sinyal (2500x1) | 0.5646 | 0.5523 |

### Analiz

1.  **Özellik Mühendisliğinin Başarısı:** XGBoost ve MLP'nin, 1D CNN'e göre daha iyi performans göstermesi, projede el ile çıkarılan **zaman ve frekans alanı özelliklerinin** EKG sinyalindeki iskemiyi temsil etme konusunda yüksek bir ayrım gücüne sahip olduğunu göstermektedir.
2.  **Model Seçimi:** Klasik bir gradient boosting yöntemi olan **XGBoost**, sınıflandırma performansında en yüksek ROC AUC değerini elde etmiştir.
3.  **Ham Sinyal Zorluğu:** Ham sinyal üzerinde çalışan **1D CNN** modeli, beklenen performansı gösterememiş ve veri setinin sınıflandırma sınırlarını öğrenmekte zorlanmıştır. Bu, aşırı öğrenme (Overfitting) veya yetersiz model/veri hacmi kaynaklı olabilir.
