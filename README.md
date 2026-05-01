\# Campaign Abuse Detection with Game Theory \& Adversarial ML



Bu proje, \*\*Yıldız Teknik Üniversitesi Matematik Mühendisliği\*\* bitirme tezi kapsamında geliştirilmiştir. Kampanya suistimallerini (abuse) tespit etmek için Çizge Teorisi, Oyun Teorisi ve Çekişmeli Makine Öğrenmesi (Adversarial ML) yöntemlerini birleştiren hibrit bir yaklaşım sunar.



\## 📝 Proje Özeti

Bu çalışma, e-ticaret veya bankacılık sistemlerindeki kampanya suistimallerini sadece işlem bazlı değil, kullanıcılar arasındaki ağ ilişkilerini (Graph) ve saldırganların stratejik davranışlarını (Game Theory) dikkate alarak tespit etmeyi amaçlar. Model, FGSM saldırılarına karşı eğitilerek daha dayanıklı hale getirilmiştir.



\## 📊 Veri Seti (Data)

Veri seti boyutu GitHub limitlerini (100MB) aştığı için buraya eklenmemiştir. 

\- https://www.kaggle.com/competitions/ieee-fraud-detection/data

\- \*\*Kurulum:\*\* İndirdiğiniz `.csv` dosyalarını projenin ana dizinindeki `/data` klasörüne yerleştirin.



\## 🛠 Kullanılan Yöntemler (Methodology)

Proje dört temel aşamadan oluşmaktadır:

1\. \*\*Graph Modelling:\*\* `NetworkX` kullanılarak kullanıcılar ve cihazlar arasındaki ilişkiler çizge yapısına dönüştürülmüştür.

2\. \*\*Feature Engineering:\*\* Düğüm dereceleri ve komşuluk ilişkilerinden yeni özellikler (Graph Features) üretilmiştir.

3\. \*\*Adversarial Training:\*\* Modele FGSM (Fast Gradient Sign Method) ile saldırı örnekleri eklenerek savunma mekanizması güçlendirilmiştir.

4\. \*\*Game Theory:\*\* Banka ve saldırgan arasındaki etkileşim Stackelberg Dengesi (Equilibrium) ile optimize edilmiştir.



\## 📈 Model Yorumlanabilirlik (XAI)

Modelin kararlarını SHAP (SHapley Additive exPlanations) değerleri ile analiz ettik. Aşağıdaki görsel, modelin hangi özelliklere (Feature) daha fazla önem verdiğini göstermektedir:



!\[SHAP Summary](./images/figure\_6\_1\_shap\_summary.png)



\*Görsel: SHAP özet grafiği - Hibrit modelin karar mekanizması.\*



\## 🚀 Kurulum ve Çalıştırma

```bash

\# Gereksinimleri yükleyin

pip install -r requirements.txt



\# Notebook'u başlatın

jupyter notebook notebooks/son.ipynb


Bu çalışmadaki kıymetli yönlendirmeleri için danışman hocam Prof. Dr. Ülkü YEŞİL'e teşekkürlerimi sunarım.
