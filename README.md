# 📊 E-Commerce Data Analysis | Veri Bilimi

Bu proje, Python kullanılarak e-ticaret verileri üzerinde gerçekleştirilen kapsamlı bir **Veri Analizi ve Keşifsel Veri Analizi (EDA)** çalışmasıdır.

Projenin temel amacı; ham verilerin analiz için uygun hale getirilmesi, veri içerisindeki örüntülerin keşfedilmesi, değişkenler arasındaki ilişkilerin incelenmesi ve elde edilen sonuçların grafiklerle görselleştirilerek anlamlı iş içgörülerine dönüştürülmesidir.

Çalışma Google Colab ortamında Jupyter Notebook kullanılarak gerçekleştirilmiştir.

## 🚀 Proje Hakkında

Analiz sürecinde e-ticaret siparişlerine ait müşteri, ürün, kategori, ödeme, teslimat ve satış bilgileri incelenmiştir.

Başlangıç veri seti:
- **1.428** kayıt
- **18** değişken
- Sipariş tarihleri, müşteri bilgileri, ürün kategorileri, fiyatlandırma, indirim, teslimat ve iade bilgileri

Veri analizi süreci boyunca veri kalitesi iyileştirilmiş, istatistiksel analizler gerçekleştirilmiş ve farklı grafik türleri kullanılarak veriler yorumlanmıştır.

## 🛠️ Kullanılan Teknolojiler

| Teknoloji | Kullanım Amacı |
|---|---|
| Python | Veri analizi ve işleme |
| Pandas | Veri manipülasyonu ve analizi |
| NumPy | Sayısal işlemler |
| Matplotlib | Veri görselleştirme |
| Seaborn | İstatistiksel grafikler |
| Google Colab | Geliştirme ortamı |
| Jupyter Notebook | Analiz ve dokümantasyon |

## 📌 Proje Aşamaları

### 1. Kayıp Veri Analizi (Missing Values)

- Veri setindeki eksik değerlerin tespit edilmesi
- Sayısal değişkenlerde ortalama ve medyan yöntemlerinin incelenmesi
- Kategorik değişkenlerde mod yöntemiyle eksik değerlerin giderilmesi
- Eksik verilerin temizlenme durumunun kontrol edilmesi

### 2. Veri Tipleri ve Dönüşümler

- Sayısal ve kategorik değişkenlerin belirlenmesi
- Tarih sütunlarının datetime formatına dönüştürülmesi
- Kategorik değişkenlerin uygun veri tiplerine çevrilmesi
- Analiz için veri tiplerinin düzenlenmesi

### 3. Tekrarlayan ve Tutarsız Kayıtlar

- Tekrarlayan kayıtların tespit edilmesi
- Şehir, kategori, ödeme türü ve müşteri tipi gibi alanlardaki tutarsızlıkların incelenmesi
- Büyük/küçük harf ve Türkçe karakter farklılıklarının normalize edilmesi
- Kategorik değerlerin standartlaştırılması

### 4. Aykırı Değer Analizi (Outliers)

- Sayısal değişkenlerde aykırı değerlerin incelenmesi
- IQR (Interquartile Range) yönteminin uygulanması
- Alt ve üst sınırların belirlenmesi
- Aykırı değerlerin analiz edilmesi ve düzenlenmesi

### 5. Kategorik Veri Analizi

- Kategorik değişkenlerin frekans dağılımlarının incelenmesi
- Kategori, şehir, ödeme türü ve müşteri tipi dağılımlarının karşılaştırılması
- Frekans ve oran hesaplamaları
- Kategorik verilerin görselleştirilmesi

### 6. Sayısal Veri Analizi

- Sayısal değişkenlerin tanımlayıcı istatistiklerinin incelenmesi
- Ortalama, medyan, standart sapma, minimum ve maksimum değerlerin hesaplanması
- Fiyat, toplam sipariş tutarı, teslimat süresi ve müşteri puanlarının analizi
- Sayısal değişkenlerin dağılımlarının değerlendirilmesi

### 7. Grup Bazlı Analiz (GroupBy)

- Ürün kategorilerine göre satışların incelenmesi
- Şehir ve bölgelere göre sipariş analizleri
- Müşteri tiplerine göre harcama davranışlarının karşılaştırılması
- Gruplar üzerinden toplam, ortalama ve frekans hesaplamaları

### 8. Pivot Tablo Analizi

- Çok boyutlu veri analizleri
- Şehir ve kategori bazında satış karşılaştırmaları
- Müşteri ve ödeme türü ilişkilerinin incelenmesi
- Özet tablolar oluşturulması

### 9. Veri Görselleştirme

Analiz sonuçlarını daha anlaşılır hale getirmek için farklı grafik türlerinden yararlanılmıştır:

- **Line Plot:** Zaman içerisindeki değişimlerin incelenmesi
- **Scatter Plot:** Sayısal değişkenler arasındaki ilişkilerin gösterilmesi
- **Bar Plot:** Kategoriler arası karşılaştırmalar
- **Histogram:** Sayısal verilerin dağılımı
- **Box Plot:** Veri dağılımı ve aykırı değerlerin incelenmesi

### 10. Zaman Serisi Analizi

- Sipariş tarihlerinin zaman serisi analizine uygun hale getirilmesi
- Aylara göre sipariş yoğunluğunun incelenmesi
- Ayın ilk ve ikinci yarısındaki harcama davranışlarının karşılaştırılması
- Hafta içi ve hafta sonu sipariş davranışlarının analizi
- İki haftalık dönemlerde ortalama sipariş tutarlarının incelenmesi

### 11. Değişkenler Arası İlişkiler

- Sayısal değişkenler arasındaki korelasyonun hesaplanması
- Korelasyon matrisinin oluşturulması
- Seaborn Heatmap kullanılarak ilişkilerin görselleştirilmesi
- Değişkenler arasındaki ilişkilerin yorumlanması

### 12. Veri Hikâyeleştirme ve İş Yorumları

Analiz sonuçları gerçek hayattaki iş problemleri üzerinden değerlendirilmiştir.

Cevaplanması hedeflenen sorular:

- Hangi ürün kategorileri yüksek gelir üretirken müşteri memnuniyeti açısından da güçlü görünüyor?
- Hangi ödeme türleri daha yüksek ortalama sipariş tutarı oluşturuyor?
- Şehir ve ürün kategorisi kombinasyonlarında hangi fırsatlar öne çıkıyor?

## 📈 Görselleştirme Sonuçları

Bu bölümde Google Colab üzerinde oluşturulan grafiklerin ekran görüntüleri paylaşılacaktır.

### Kategorik Veri Analizi

<img width="1485" height="618" alt="Ekran görüntüsü 2026-12-27 234405" src="https://github.com/user-attachments/assets/8bdabef1-343a-4fc1-928a-7c8c48f8e43b" />
<img width="1478" height="585" alt="Ekran görüntüsü 2026-12-27 234439" src="https://github.com/user-attachments/assets/4f4a8b86-75d3-4afb-89f1-e05d510c0ce8" />

### Sayısal Veri Analizi

<img width="1478" height="585" alt="Ekran görüntüsü 2026-12-27 234439" src="https://github.com/user-attachments/assets/7ffa5e36-ef9d-4d21-b600-1ae9a2ae5ef9" />

### Grup Bazlı Analiz

<img width="1055" height="711" alt="Ekran görüntüsü 2026-12-27 234721" src="https://github.com/user-attachments/assets/228792cd-91ea-44ab-9b78-8c191c670677" />

### Veri Görselleştirme

<img width="1175" height="605" alt="Ekran görüntüsü 2026-12-27 235006" src="https://github.com/user-attachments/assets/2d7cf3b6-d866-4736-92ad-ee57c6924f76" />
<img width="1473" height="598" alt="Ekran görüntüsü 2026-12-27 235016" src="https://github.com/user-attachments/assets/105479c7-858c-4d39-a25e-a8ccf203ea6f" />
<img width="1480" height="605" alt="Ekran görüntüsü 2026-12-27 235026" src="https://github.com/user-attachments/assets/9595f6b2-6594-4a51-abe7-873113552854" />
<img width="1477" height="602" alt="Ekran görüntüsü 2026-12-27 235038" src="https://github.com/user-attachments/assets/c45919d2-13a0-4572-a88f-67f967188728" />

### Zaman Serisi Analizi

<img width="1493" height="460" alt="Ekran görüntüsü 2026-12-27 234831" src="https://github.com/user-attachments/assets/349405f7-9058-4459-b8f4-f2ed552f40d4" />

### Korelasyon Analizi

<img width="1095" height="722" alt="Ekran görüntüsü 2026-12-27 234954" src="https://github.com/user-attachments/assets/e898f4e8-497d-4b26-a122-1805d80b1715" />

## 🔗 Proje Bağlantıları

- **GitHub Repository:** https://github.com/nisaekizoglu/VeriBilimi
- **Google Colab:** [Notebook'u Google Colab ile Aç](https://colab.research.google.com/github/nisaekizoglu/VeriBilimi/blob/main/VeriBilimi.ipynb)

---

⭐ Veri analizi, Python ve veri bilimi alanındaki çalışmalarımın bir parçasıdır.
