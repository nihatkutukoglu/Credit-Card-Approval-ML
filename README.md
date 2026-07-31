# 💳 Akıllı Kredi Kartı Onay Motoru ve Müşteri Segmentasyonu (End-to-End ML)

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![LightGBM](https://img.shields.io/badge/LightGBM-Enabled-orange)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-0.24+-yellow)
![Gradio](https://img.shields.io/badge/Gradio-Web%20App-ff69b4)
![SHAP](https://img.shields.io/badge/SHAP-Explainable%20AI-success)

## 📌 Proje Özeti
Bu proje, bir bankanın kredi kartı müşterilerinin temerrüde (batağa) düşme riskini tahmin eden ve müşterileri harcama profillerine göre gruplayan **Uçtan Uca (End-to-End) bir Makine Öğrenmesi** portföy projesidir. 

Proje, **Gözetimli Öğrenme (Supervised Learning)**, **Gözetimsiz Öğrenme (Unsupervised Learning)**, **Açıklanabilir Yapay Zeka (XAI)** ve **Canlıya Alma (Deployment)** aşamalarının tamamını içermektedir.

## 🚀 Öne Çıkan Özellikler

### 1. Gözetimli Öğrenme: Temerrüt (Batak) Tahmini
- **Algoritma Savaşı:** `LazyPredict` kütüphanesi kullanılarak 30'dan fazla sınıflandırma modeli aynı anda test edildi.
- **Şampiyon Model:** Hızı ve dengesiz verilerdeki (Imbalanced Data) yüksek başarısı sebebiyle **LightGBM** seçildi.
- **Açıklanabilir Yapay Zeka (XAI):** Yapay Zekanın bir müşteriyi neden reddettiğini veya onayladığını banka müdürlerine kanıtlamak için `SHAP` (Şelale Grafikleri) entegre edildi.
- **Business Intelligence (İş Zekası):** Modelin Test Seti üzerinde bankaya kurtardığı milyonlarca liralık zararı hesaplayan bir finansal kâr/zarar simülasyonu yazıldı.

### 2. Gözetimsiz Öğrenme: Müşteri Segmentasyonu
- **Algoritma:** `K-Means Clustering` (Kümeleme).
- **Optimum Küme Sayısı:** Dirsek (Elbow) yöntemi yerine çok daha bilimsel olan **Silhouette Skoru** kullanılarak en ideal küme sayısı (K=2) matematiksel olarak kanıtlandı.
- **Görselleştirme:** 4 boyutlu harcama verileri `PCA` (Temel Bileşen Analizi) ile 2 boyuta sıkıştırılarak, bankanın **"Standart"** ve **"VIP (Balina)"** müşterileri harita üzerinde ayrıştırıldı.

### 3. Canlıya Alma (Deployment): Web Arayüzü
- Eğitilen model, `Gradio` kütüphanesi ile interaktif bir Web Uygulamasına dönüştürüldü.
- Kullanıcıdan alınan anlık veriler (İstenen Limit, Yaş, Gecikme Skoru vb.) arka planda modele sokularak "ONAYLANDI" veya "REDDEDİLDİ" şeklinde gerçek zamanlı kararlar üreten bir Kredi Onay Motoru inşa edildi.

## 🛠️ Kullanılan Teknolojiler
* **Veri İşleme:** `pandas`, `numpy`
* **Makine Öğrenmesi:** `scikit-learn`, `lightgbm`, `lazypredict`
* **Veri Görselleştirme:** `matplotlib`, `seaborn`
* **Explainable AI:** `shap`
* **Web Arayüzü:** `gradio`

## 💻 Nasıl Çalıştırılır?
1. Repoyu bilgisayarınıza klonlayın.
2. `notebook.ipynb` dosyasını çalıştırarak Veri Temizliği, LightGBM model eğitimi, SHAP analizi ve Gradio Web Arayüzünü inceleyebilirsiniz.
3. `denetimsiz.ipynb` dosyasını çalıştırarak K-Means ile yapılan VIP müşteri segmentasyonunu görebilirsiniz.
