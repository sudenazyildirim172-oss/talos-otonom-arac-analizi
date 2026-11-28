## 1. NumPy nedir ve Neden Kullanırız?
Python'da bilimsel hesaplamalar, çok boyutlu diziler ve matris işlemleri yapmamızı sağlayan bir kütüphanedir.
Standart Python listeleri çok yavaş çalışır ve bellekte çok yer kaplarlar. NumPy arka planda C diliyle çalıştığı için milyonlarca veriyi çok hızlı ve az bellekte işler.
Görüntü işleme, makine öğrenmesi ve otonom araçlardaki sensör/matris hesaplamalarının tamamı arka planda NumPy dizileri üzerinde döner.
## 2. Temel Fonksiyonlar ve Yapılar
### 2.1 ndarray Oluşturma ve Dizi Özellikleri
````python
import numpy as np

dizi = np.array([10, 20, 30, 40, 50 , 60])

print(dizi.ndim)

print(dizi.size)

print(dizi.dtype)

matris = dizi.reshape(2, 3)

print("Matris hali:\n", matris)
````
##### ndarry : 
İçinde tek tip veri tutan çok boyutlu dizidir.
#### ndim:
Dizinin kaç boyutlu olduğunu (örneğin 1 boyutlu vektör mü, 2 boyutlu matris mi) söyler.
#### size:
Dizinin içerisindeki toplam eleman sayısını verir.
#### dtype:
Dizi elemanlarının veri tipini (int64, float64 gibi) gösterir.
#### reshape:
Eleman sayısını değiştirmeden dizinin satır ve sütun düzenini (şeklini) ayarlar.
### 2.2 arange ve linspace Fonksiyonları

#### np.arange (başlangıç, bitiş, adım):
Belirtilen başlangıç değerinden bitiş değerine kadar (bitiş dahil değil) verilen adım miktarıyla artan sayı dizisini oluşturur.
#### np.linspace (başlangıç , bitiş, adet):
Başlangıç ve bitiş değerleri arasını (ikisi de dahil) istenen adet kadar eşit parçaya böler.
```python
import numpy as np

aralik=np.arange(0, 20, 4)

print("arange:", aralik)

esit = np.linspace(0, 10, 5)

print("linspace:", esit)

```
### 2.3 Matematiksel ve Matris İşlemleri
#### Vektörel Matematiksel İşlemler (+, - , * ,/ ):
NumPy dizileri üzerinde döngü kurmaya gerek kalmadan doğrudan dört işlem yapılabilir. İki dizi toplandığında veya çarpıldığında, aynı sıradaki (indeksteki) elemanlar karşılıklı olarak işleme girer (eleman bazlı işlem). Ayrıca bir diziyi tek bir sayıyla çarptığımızda (örneğin dizi * 2') tüm elemanlar o sayıyla çarpılır.
#### Matris İşlemleri (@ veya np.dot()):
Standart * operatörü matrislerde karşılıklı elemanları çarparken, gerçek lineer cebir matris çarpımı (satır ile sütunun çarpılıp toplanması) için @ operatörü veya np.dot(A , B) fonksiyonu kullanılır. Ek olarak .T özelliği ile bir matrisin transpozesi (satır ve sütunların yer değiştirmesi) alınır.
```python
import numpy as np

a= np.array([10, 20, 30])

b= np.array([2 , 4, 5])

print("Toplam", a + b)

print("Bölüm", a / b)

m1= np.array([[1, 2], [3, 4]])

m2= np.array([[5, 6], [7, 8]])

print("Matris Çarpımı:/n", m1 @ m2)

print("Transpozesi:/n", m1.T)
```
## Otonom Araçlarda NumPy Kullanımı
#### 1. Kamera Görüntülerinin İşlenmesi
Otonom araçlardan gelen her bir görüntü karesi bilgisayar için aslında milyonlarca pikselden oluşan (yükseklik, genişlik, RGB, renk kanalları) dev bir NumPy matrisidir.
Şerit çizgilerini belirginleştirmek, görüntüyü gri tonlamaya çevirmek veya trafik levhalarını kırpmak için bu piksel matrisleri üzerinde onlarca kez hızlı matris dilimleme ve filtreleme işlemi yapılır.
#### LİDAR Nokta Bulutu ve Koordinat Dönüşümleri:
LİDAR sensörü aracın etrafına lazer ışınları göndererek çevredeki nesnelerin (x, y, z) koordinatlarından oluşan yüz binlerce noktalık bir veri bulutu üretir.
Araç hareket ettikçe sensöre göre ölçülen bu koordinatları dünya/harita koordinatlarına çevirmek (döndürme ve öteleme) için rotasyon matrisleri ile @ kullanılır. (rotasyon matrisi bir noktanın belli bir açı ile döndürülmesi için kullanılır.)


