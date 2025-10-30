# 🕵️‍♂️ Homicide Project – Global Homicide Data Analysis

Bu proje, dünya genelindeki ülkelerin cinayet (homicide) verilerini bölge, alt bölge, ülke ve yıl bazında analiz etmeyi amaçlamaktadır.  
Veri görselleştirme teknikleri kullanılarak cinayet vakalarının coğrafi dağılımı ve zaman içindeki değişim trendleri incelenmiştir.

---

## 📂 Veri Seti

**Dosya:** `homicide_by_countries.csv`

| Kolon Adı     | Açıklama                                            |
| ------------- | --------------------------------------------------- |
| **Location**  | Ülke adı                                            |
| **Region**    | Ülkenin bağlı olduğu geniş bölge (Asia, Europe vb.) |
| **Subregion** | Daha küçük coğrafi alt bölge (örn. Western Europe)  |
| **Rate**      | Cinayet oranı                                       |
| **Count**     | Cinayet sayısı                                      |
| **Year**      | Verinin ait olduğu yıl                              |

> Veri setinde eksik değer bulunmamaktadır.

---

## 🛠️ Kullanılan Kütüphaneler

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px
```

---

## 🔍 Veri Ön İşleme Süreci

- Veri okundu ve ilk inceleme (`head()`, `shape`, `dtypes`) yapıldı.
- `Rate` sütunu **float → int** tipine dönüştürüldü.
- `Region` sütunundaki "Americas" → **"N/S America"** olarak değiştirildi.
- Gruplama, sıralama, filtreleme işlemleri gerçekleştirildi.

---

## 📊 Analiz ve Görselleştirmeler

### 1) **Cinayet Sayısı En Yüksek 5 Ülke**

| Ülke          | Sayı  | Yüzde (%) |
| ------------- | ----- | --------- |
| Brazil        | 47722 | 25.02%    |
| Nigeria       | 44200 | 23.18%    |
| India         | 40651 | 21.31%    |
| Mexico        | 36579 | 19.18%    |
| United States | 21570 | 11.31%    |

---

### 2) **Bölgelere Göre Toplam Cinayet Sayıları**

| Bölge       | Toplam Cinayet |
| ----------- | -------------- |
| N/S America | 153597         |
| Asia        | 105552         |
| Africa      | 99481          |
| Europe      | 19869          |
| Oceania     | 347            |

---

### 3) **Alt Bölgelere Göre Toplam Cinayet Sayıları**

Seaborn ile düşey çubuk grafik oluşturulmuştur.

---

### 4) **Asya ve Avrupa - Yıllara Göre Cinayet Sayıları (2017–2021)**

| Yıl  | Asia  | Europe |
| ---- | ----- | ------ |
| 2017 | 1787  | 3670   |
| 2018 | 16923 | 883    |
| 2019 | 6458  | 249    |
| 2020 | 53516 | 15066  |
| 2021 | 15299 | NaN    |

---

### 5) **Yıllara Göre Toplam Cinayet Oranları**

2020 yılı, tüm yıllar arasında **en yüksek cinayet oranına** sahiptir.

---

### 6) **Alt Bölgelere Göre Ortalama Cinayet Sayıları**

| Alt Bölge        | Ortalama Cinayet |
| ---------------- | ---------------- |
| Southern Asia    | 6514.56          |
| South America    | 6067.08          |
| Central America  | 5921.38          |
| Northern America | 4463.40          |

---

## 🎯 Genel Sonuçlar

- **Cinayet yoğunluğu küresel olarak eşit dağılmamaktadır.**
- En yüksek cinayet seviyeleri **N/S America, Asia ve Africa** bölgelerinde görülmektedir.
- 2020 yılı belirgin şekilde **küresel cinayet artış yılıdır.**
- Alt bölge bazında **Southern Asia ve South America** öne çıkmaktadır.

---

## 🚀 Görseller

- ![](/görseller/1.png)
- ![](/görseller/2.png)
- ![](/görseller/3.png)
- ![](/görseller/4.png)
- ![](/görseller/5.png)
- ![](/görseller/6.png)
- ![](/görseller/7.png)
- ![](/görseller/8.png)
- ![](/görseller/9.png)
- ![](/görseller/10.png)
- ![](/görseller/11.png)
- ![](/görseller/12.png)
- ![](/görseller/13.png)
- ![](/görseller/14.png)
- ![](/görseller/15.png)
- ![](/görseller/16.png)
- ![](/görseller/17.png)
- ![](/görseller/18.png)
- ![](/görseller/19.png)
- ![](/görseller/20.png)
- ![](/görseller/21.png)
- ![](/görseller/22.png)
- ![](/görseller/23.png)

---

## 👤 Yazar

**Hüseyin Can Akkaya**  
GitHub: https://github.com/HCAKKAYA

---

## 📄 Lisans

Bu proje **MIT Lisansı** ile sunulmuştur.
