## 1. Matplotlib Nedir ve Neden Kullanırız?

- **Tanımı:** Matplotlib, Python'da sayısal verileri iki boyutlu (ve temel düzeyde üç boyutlu) grafiklere, çizimlere ve görsel raporlara dönüştürmek için kullanılan temel veri görselleştirme kütüphanesidir. En yaygın kullanılan alt modülü `matplotlib.pyplot` (`import matplotlib.pyplot as plt) arayüzüdür.
    
- **Hangi Problemleri Çözer?:** Binlerce satırdan oluşan ham sayı tablolarına bakarak verideki artış/azalış trendlerini, sensör sapmalarını veya iki değişken arasındaki ilişkiyi insan gözüyle fark etmek neredeyse imkânsızdır. Matplotlib bu karmaşık sayı yığınlarını anlaşılır çizgi, sütun ve dağılım grafiklerine çevirir.
    
- **Neden Öğrenmeliyiz?:** Veri analizinde bulguları ekibe sunmak, makine öğrenmesi modellerinin eğitim başarısını (kayıp/doğruluk eğrilerini) takip etmek ve otonom sistemlerde sensör tepkilerini doğrulamak için görselleştirme vazgeçilmezdir.
    

## 2. Temel Grafik Türleri ve Özelleştirme

### 2.1. Çizgi Grafiği (`plt.plot`) – Zaman İçindeki Değişim

- **`plt.plot(x, y)`:** Verilerin zaman içindeki sürekli değişimini ve trendini göstermek için kullanılır (örneğin saniyelere göre aracın hız veya mesafe değişimi).
    
- **Grafik Etiketleme ve Görünüm:**
    
    - `plt.title("Başlık")`: Grafiğe ana başlık ekler.
        
    - `plt.xlabel("X Ekseni")` ve `plt.ylabel("Y Ekseni")`: Yatay ve dikey eksenlerin birimlerini/isimlerini yazar.
        
    - `plt.grid(True)`: Okumayı kolaylaştırmak için arka plana ızgara çizgileri ekler.
        
    - `plt.legend()`: Grafikte birden fazla çizgi varsa hangisinin neyi temsil ettiğini gösteren bilgi kutusunu açar.
        
    - `plt.show()`: Hazırlanan grafiği ekranda görüntüler.
        

```
import matplotlib.pyplot as plt

zaman = [1, 2, 3, 4, 5, 6]
hiz = [20, 35, 50, 50, 30, 10]
engel_mesafesi = [45, 38, 28, 18, 12, 10]

plt.plot(zaman, hiz, color="blue", marker="o", linestyle="-", label="Araç Hızı (km/h)")
plt.plot(zaman, engel_mesafesi, color="red", marker="s", linestyle="--", label="Engel Mesafesi (m)")

plt.title("Otonom Araç Frenleme Testi")
plt.xlabel("Zaman (saniye)")
plt.ylabel("Değer")
plt.grid(True)
plt.legend()
plt.show()
```

### 2.2. Sütun Grafiği (`plt.bar`) – Kategorik Karşılaştırma

- **`plt.bar(kategoriler, degerler)`:** Farklı kategoriler veya gruplar arasındaki miktarları yan yana kıyaslamak için kullanılır (örneğin farklı sürüş modlarındaki ortalama hızlar veya sensör hata sayıları).
    

```
import matplotlib.pyplot as plt

surus_modlari = ["Şehir İçi", "Otoyol", "Yağmurlu Hava", "Gece Sürüşü"]
ortalama_hiz = [38, 95, 55, 65]

plt.bar(surus_modlari, ortalama_hiz, color=["green", "orange", "blue", "purple"])
plt.title("Sürüş Modlarına Göre Ortalama Hızlar")
plt.xlabel("Sürüş Modu")
plt.ylabel("Ortalama Hız (km/h)")
plt.show()
```

### 2.3. Dağılım Grafiği (`plt.scatter`) – İki Değişken Arasındaki İlişki ve Konum

- **`plt.scatter(x, y)`:** İki sayısal değişken arasındaki ilişkiyi (korelasyonu) görmek veya noktaların düzlemdeki $(x, y)$ konumlarını işaretlemek için kullanılır. Çizgi çizmek yerine her veri çiftini ayrı bir nokta olarak yerleştirir.
    

```
import matplotlib.pyplot as plt

# Aracın x ve y düzlemindeki koordinatları (rota izi)
konum_x = [0, 2, 5, 9, 14, 20]
konum_y = [0, 1, 3, 6, 6, 5]

plt.scatter(konum_x, konum_y, color="darkred", s=80, label="Araç Konumu")
plt.title("Aracın 2D Harita Üzerindeki Konum Noktaları")
plt.xlabel("X Koordinatı (m)")
plt.ylabel("Y Koordinatı (m)")
plt.grid(True)
plt.legend()
plt.show()
```

### 2.4. Histogram (`plt.hist`) ve Çoklu Grafik (`plt.subplots`)

- **`plt.hist(veri, bins=aralik_sayisi)`:** Tek bir sayısal değişkenin hangi değer aralıklarında yoğunlaştığını (frekans dağılımını) gösterir.
    
- **`fig, axes = plt.subplots(satir, sutun)`:** Tek bir pencere içinde birden fazla grafiği alt alta veya yan yana düzenli paneller halinde çizdirmek için kullanılır.
    

```
import matplotlib.pyplot as plt

hiz_olcumleri = [30, 32, 35, 40, 42, 45, 45, 48, 50, 52, 55, 60, 85, 90, 92]

fig, axes = plt.subplots(1, 2, figsize=(10, 4))

# Sol grafik: Histogram
axes[0].hist(hiz_olcumleri, bins=5, color="teal", edgecolor="black")
axes[0].set_title("Hız Dağılımı (Histogram)")
axes[0].set_xlabel("Hız Aralığı (km/h)")
axes[0].set_ylabel("Frekans")

# Sağ grafik: Çizgi grafiği
axes[1].plot(hiz_olcumleri, color="navy")
axes[1].set_title("Ölçüm Sırasına Göre Hız")
axes[1].set_xlabel("Ölçüm No")
axes[1].set_ylabel("Hız (km/h)")

plt.tight_layout()
plt.show()
```

## 3. Otonom Araçlarda Matplotlib Kullanımı

- **LiDAR ve Radar Nokta Bulutlarının Kuşbakışı (2D) Görselleştirilmesi:** Sensörlerden gelen $(x, y)$ engel koordinatları `plt.scatter()` ile çizdirilerek aracın etrafındaki engellerin ve yol sınırlarının haritası görsel olarak doğrulanır.
    
- **Kontrol ve Fren Algoritmalarının Tepki Analizi:** Aracın hedeflediği hız ile gerçekte ulaştığı hız veya engele yaklaşma mesafesi `plt.plot()` ile aynı grafik üzerinde çizdirilerek frenleme gecikmeleri ve salınımlar tespit edilir.
    
- **Rota Planlama (Path Planning) Doğrulaması:** Algoritmanın ürettiği ideal sürüş rotası ile aracın gerçekte izlediği GPS koordinatları üst üste çizdirilerek şerit takip sapmaları analiz edilir.