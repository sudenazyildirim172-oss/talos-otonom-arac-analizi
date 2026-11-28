## 1. Pandan Nedir ve Nasıl Kullanılır?
Pandas, Python'da tablo şeklindeki verileri okumak, temizlemek, filtrelemek ve analiz etmek için geliştirilmiş bir veri analizi kütüphanesidir.
Gerçek dünyadan gelen veriler genellikle dağınıktır; içinde boş/eksik hücreler, farklı veri tipleri ve milyonlarca satır bulunur. NumPy tek tip sayı dizilerinde çok iyiyken, Pandas farklı veri tiplerini aynı tabloda sütun başlıklarıyla düzenli tutmamızı ve eksik/bozuk verileri saniyeler içinde temizlememizi sağlar.
Makine öğrenmesi ve yapay zeka modellerini eğitmeden önce elimizdeki ham veriyi temizlemek işin en kritik aşamasıdır; bu aşamanın temel aracı Pandan'tır.
## 2. Temel Fonksiyonlar ve Yapılar
### 2.1. Series -DataFrame Farkı ve CSV/Excel Okuma 
#### Series : 
Tek boyutlu, etiketli bir veri dizisidir. Excel tablosundaki tek bir sütun gibi düşünebilirsin.
#### DataFrame:
Satır ve sütunlardan oluşan iki boyutlu, etiketli bir veri tablosudur. Birden fazla Series'in yan yana gelmesiyle oluşan Excel sayfası gibidir.
#### pd.read_csv:
Virgülle ayrılmış metin tabanlı veri dosyalarını (CSV) okuyup doğrudan bir DataFrame tablosuna dönüştürülür.
#### pd.read_excel:
Excel tablolarını okuyup DataFrame tablosuna aktarır.
```python
import pandas as pd

import pandas as pd

  

veri = {

    "Zaman_sn": [1, 2, 3, 4],

    "Hiz_kmh": [40, 55, 60, 45],

    "Mesafe_m": [25.0, 18.5, 12.0, 20.0]

}

df = pd.DataFrame(veri)

print(df)

print("\nTek sütun (Series):\n", df["Hiz_kmh"])

df.to_csv("surus.csv", index=False)

okunan = pd.read_csv("surus.csv")
```
### 2.2. Veri Filtreleme : loc ve iloc farkı:
* **loc (Etiket/İsim Bazlı Seçim): Satır etiketlerini ve sutün isimlerini kullanarak seçim yapar. (örneğin 'df.loc[0:2, "Hiz_kmh"]) İsim bazlı olduğu için bitiş indeksi de seçime dahildir.** 
* **iloc (Sıra/Konum Bazlı seçim): Sutün isimlerine bakmadan Python listeleri gibi '0, 1, 2...' sırasına göre seçim yapar (örneğin 'df.iloc[0:2, 1]). Bitiş indeksi seçime dahil değildir.**
### 2.3. Kayıp Veri Yönetimi (dropna ve fillna)
- **`NaN` (Not a Number):** Sensör kopması veya okuma hatası nedeniyle tabloda boş kalmış eksik değerleri ifade eder.
    
- **`df.dropna()`:** İçinde eksik (`NaN`) değer bulunan satırları (veya `axis=1` parametresi verilirse sütunları) tablodan tamamen siler.
    
- **`df.fillna(deger)`:** Eksik hücreleri silmek yerine, belirlediğimiz sabit bir değerle (örneğin `0`) veya ilgili sütunun ortalamasıyla doldurarak veri kaybını önler.

```
import pandas as pd
import numpy as np

veri = {
    "Zaman_sn": [1, 2, 3, 4],
    "Hiz_kmh": [40, np.nan, 60, 45],
    "Mesafe_m": [25.0, 18.5, np.nan, 20.0]
}
df = pd.DataFrame(veri)

print("loc çıktısı:\n", df.loc[0:1, ["Zaman_sn", "Hiz_kmh"]])
print("\niloc çıktısı:\n", df.iloc[0:2, 0:2])

print("\nEksik satırları sil:\n", df.dropna())
print("\nEksikleri ortalamayla doldur:\n", df.fillna(df.mean()))
```

### 2.4. İstatistiksel Özet, Gruplama ve Sıralama (`describe`, `groupby`, `sort_values`)

- **`df.describe()`:** Tablodaki sayısal sütunların toplam veri adedini (`count`), ortalamasını (`mean`), standart sapmasını (`std`), en küçük (`min`), en büyük (`max`) ve çeyreklik değerlerini tek komutla özetler.
    
- **`df.groupby("sutun")`:** Verileri belirli bir kategorik sütuna göre gruplar ve her grup için ortalama, toplam veya maksimum gibi toplulaştırma hesapları yapar (örneğin otonom aracın _Otoyol_ ve _Şehir İçi_ modlarındaki ortalama hızlarını ayrı ayrı görmek).
    
- **`df.sort_values(by="sutun")`:** Tabloyu seçilen bir sütundaki değerlere göre küçükten büyüğe (`ascending=True`) veya büyükten küçüğe (`ascending=False`) doğru sıralar.

```
import pandas as pd

surus_verisi = {
    "Bolge": ["Sehir_Ici", "Otoyol", "Sehir_Ici", "Otoyol"],
    "Hiz_kmh": [35, 95, 45, 110],
    "Engel_Mesafesi_m": [12.0, 45.0, 8.5, 60.0]
}
df = pd.DataFrame(surus_verisi)
print("İstatistiksel Özet:\n", df.describe())

print("\nBölgelere göre ortalama hız:\n", df.groupby("Bolge")["Hiz_kmh"].mean())

print("\nMesafeye göre sıralı tablo:\n", df.sort_values(by="Engel_Mesafesi_m", ascending=True))
```

## 3. Otonom Araçlarda Pandas Kullanımı

- **Telemetri ve Sensör Loglarının Analizi:** Test sürüşleri sırasında GPS, IMU, hız ve mesafe sensörlerinden saniyede onlarca kez kaydedilen binlerce satırlık CSV log dosyaları Pandas ile okunarak sürüş performansı incelenir.
    
- **Hatalı ve Eksik Sensör Verilerinin Temizlenmesi:** Sensör anlık veri gönderemediğinde oluşan boş (`NaN`) kayıtlar veya fiziksel olarak imkânsız aykırı değerler (örneğin hızın anlık 500 km/h okunması) algoritmaya girmeden önce `fillna()`, `dropna()` ve koşullu filtreleme (`loc`) ile temizlenir.
    
- **Sürüş Senaryolarının Karşılaştırılması (`groupby`):** Aracın gece/gündüz, yağmurlu/açık hava veya şehir içi/otoyol gibi farklı koşullardaki fren tepki süreleri ve ortalama hızları gruplanarak güvenli sürüş raporları oluşturulur.
