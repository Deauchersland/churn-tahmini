# Müşteri Kaybı (Churn) Tahmini: Veriden Tahmine

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Deauchersland/churn-tahmini/blob/main/Basitlestirilmis_Python_Churn.ipynb)

Software Persona Yapay Zeka 32. Dönem · *Yapay Zeka İçin Basitleştirilmiş Python* proje envanteri. Hazırlayan: İbrahim Efe Boz.

Telekom müşterisinin sözleşme tipi, abonelik süresi, aylık ücreti, internet ve ödeme bilgilerinden aboneliğini iptal edip etmeyeceğini tahmin eden uçtan uca bir proje.

| Aşama | İçerik |
|---|---|
| 1. Problem | Sınıflandırma, hedef: `Churn` |
| 2. Veri | IBM Telco Customer Churn, 7.043 müşteri; eksik değer temizliği |
| 3. Keşif | describe, groupby, 2 grafik, 5 bulgu |
| 4. Model | DecisionTreeClassifier (max_depth=4), %80/%20 bölme |
| 5. Değerlendirme | Test doğruluğu %79,3 (taban çizgisi %73,5), 3 yeni örnek tahmini |
| 6. Mini uygulama | `input()` ile bilgi alıp risk cümlesi üreten `tahmin_et()` aracı |

![Sözleşme tipine göre ayrılma](grafik_sozlesme.png)

**Araçlar:** Python, Google Colab, Pandas, NumPy, Matplotlib, scikit-learn
