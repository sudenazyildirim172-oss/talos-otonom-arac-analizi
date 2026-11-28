## 1. Proje Amacı

Otonom bir aracın 30 saniyelik test sürüşü sırasında şehir içi ve otoyol koşullarında ürettiği hız, ön tampon LiDAR engel mesafesi ve şerit takip sapması verilerini simüle etmek; eksik sensör kayıtlarını temizlemek, fiziksel fren mesafelerini hesaplamak ve kritik çarpışma/şerit ihlali anlarını görsel olarak raporlamak.

## 2. Kullanılan Kütüphaneler ve Görevleri

- **NumPy:** 30 saniyelik hız, engel mesafesi ve şerit sapması dizilerini üretmek (`arange`, `random`), ardından aracın hızına bağlı olarak gereken fiziksel durma mesafesini ($d = \frac{v^2}{2a}$) vektörel işlemlerle hesaplamak için kullanıldı.
    
- **Pandas:** Üretilen ham sensör verilerini yapılandırılmış bir `DataFrame` tablosuna aktarmak, sensör kopmasından kaynaklanan eksik (`NaN`) hücreleri ortalama değerle onarmak (`fillna`), sürüş bölgelerine (`Sehir_Ici` / `Otoyol`) göre gruplayarak istatistik çıkarmak (`groupby`, `describe`), kritik fren anlarını filtrelemek ve temiz veriyi `otonom_telemetri.csv` dosyasına kaydetmek için kullanıldı.
    
- **Matplotlib:** Aracın zaman içindeki hız, engel mesafesi ve durma mesafesi değişimini çizgi grafiğiyle (`plot`), şerit merkezinden sapma miktarını ise eşik değerleriyle birlikte sütun grafiğiyle (`bar`) çift panelli bir yapıda (`subplots`) görselleştirmek için kullanıldı.
    

## 3. Kaynak Kod
```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# 1. NUMPY: 30 saniyelik otonom sürüş sensör verisi simülasyonu
np.random.seed(42)
zaman = np.arange(1, 31)  # 1'den 30'a saniyeler
bolge = ["Sehir_Ici"] * 15 + ["Otoyol"] * 15

# Şehir içinde 30-55 km/h, otoyolda 80-115 km/h arası hızlar
hiz_sehir = np.random.uniform(30, 55, 15)
hiz_otoyol = np.random.uniform(80, 115, 15)
hiz_kmh = np.round(np.concatenate([hiz_sehir, hiz_otoyol]), 1)

# Ön tampon LiDAR engel mesafesi (metre) ve şerit merkezinden sapma (cm)
engel_mesafesi = np.round(np.random.uniform(8, 65, 30), 1)
engel_mesafesi[11] = 6.2   # Şehir içi ani yaya/engel senaryosu
engel_mesafesi[24] = 14.5  # Otoyol yakın takip senaryosu
serit_sapmasi_cm = np.round(np.random.normal(0, 12, 30), 1)

# Fiziksel durma mesafesi hesabı (NumPy vektörel işlem: d = v^2 / (2 * a), a = 6 m/s^2)
hiz_ms = hiz_kmh / 3.6
durma_mesafesi = np.round((hiz_ms ** 2) / (2 * 6.0), 1)

# 2. PANDAS: Veriyi tabloya aktarma, bozuk sensör verisi temizleme ve analiz
df = pd.DataFrame({
    "Zaman_sn": zaman,
    "Bolge": bolge,
    "Hiz_kmh": hiz_kmh,
    "Engel_Mesafesi_m": engel_mesafesi,
    "Durma_Mesafesi_m": durma_mesafesi,
    "Serit_Sapmasi_cm": serit_sapmasi_cm
})

# Sensör kopması simülasyonu (2 hücreyi NaN yapıp ortalamayla doldurma)
df.loc[4, "Hiz_kmh"] = np.nan
df.loc[19, "Engel_Mesafesi_m"] = np.nan
df["Hiz_kmh"] = df["Hiz_kmh"].fillna(df["Hiz_kmh"].mean())
df["Engel_Mesafesi_m"] = df["Engel_Mesafesi_m"].fillna(df["Engel_Mesafesi_m"].mean())

# Kritik fren riski: Durma mesafesi, engele olan mesafeden büyükse veya fark 5m'den azsa
df["Fren_Uyarisi"] = np.where((df["Engel_Mesafesi_m"] - df["Durma_Mesafesi_m"]) < 5, "KRITIK", "NORMAL")

print("=== GENEL ISTATISTIKSEL OZET ===")
print(df.describe().round(2))

print("\n=== BOLGELERE GORE ORTALAMA DEGERLER ===")
print(df.groupby("Bolge")[["Hiz_kmh", "Engel_Mesafesi_m", "Durma_Mesafesi_m"]].mean().round(2))

print("\n=== KRITIK FREN UYARISI VERILEN ANLAR ===")
print(df[df["Fren_Uyarisi"] == "KRITIK"][["Zaman_sn", "Bolge", "Hiz_kmh", "Engel_Mesafesi_m", "Durma_Mesafesi_m"]])

# Temizlenmiş veriyi CSV olarak kaydet
df.to_csv("otonom_telemetri.csv", index=False)

# 3. MATPLOTLIB: Telemetri ve güvenlik analizi görselleştirme
fig, axes = plt.subplots(2, 1, figsize=(11, 7), sharex=True)

# Üst Grafik: Hız, Engel Mesafesi ve Durma Mesafesi
axes[0].plot(df["Zaman_sn"], df["Hiz_kmh"], color="royalblue", marker="o", label="Araç Hızı (km/h)")
axes[0].plot(df["Zaman_sn"], df["Engel_Mesafesi_m"], color="seagreen", linestyle="--", marker="s", label="Engel Mesafesi (m)")
axes[0].plot(df["Zaman_sn"], df["Durma_Mesafesi_m"], color="crimson", linestyle=":", linewidth=2, label="Gereken Durma Mesafesi (m)")
axes[0].axvline(x=15.5, color="gray", linestyle="-.", label="Bölge Geçişi (Şehir -> Otoyol)")
axes[0].set_title("Otonom Araç Telemetri ve Fren Güvenliği Analizi")
axes[0].set_ylabel("Hız (km/h) / Mesafe (m)")
axes[0].grid(True, alpha=0.4)
axes[0].legend(loc="upper left")

# Alt Grafik: Şerit Merkezinden Sapma
renkler = ["crimson" if abs(s) > 15 else "teal" for s in df["Serit_Sapmasi_cm"]]
axes[1].bar(df["Zaman_sn"], df["Serit_Sapmasi_cm"], color=renkler)
axes[1].axhline(0, color="black", linewidth=1)
axes[1].axhline(15, color="red", linestyle="--", alpha=0.6, label="Güvenli Şerit Sınırı (±15 cm)")
axes[1].axhline(-15, color="red", linestyle="--", alpha=0.6)
axes[1].set_title("Şerit Takip Performansı (Merkezden Sapma)")
axes[1].set_xlabel("Zaman (saniye)")
axes[1].set_ylabel("Sapma (cm)")
axes[1].grid(True, alpha=0.4)
axes[1].legend()

plt.tight_layout()
plt.show()
```
![[telemetri_grafigi.png]]