# Perakende Satış ve Kârlılık Analiz Paneli

Perakende (Superstore) satış verisi üzerinde Tableau ile hazırladığım, interaktif bir satış ve kârlılık gösterge paneli. Proje; satışların zaman, coğrafya, kargo türü, ürün kategorisi ve müşteri segmentine göre nasıl dağıldığını ve hangi ürünlerin kâr ettirdiğini ya da zarar ettirdiğini tek bir ekranda göstermeyi amaçlıyor.

**İnteraktif sürüm (Tableau Public):** [Dashboard'u Görüntüle](https://public.tableau.com/views/B221306028_Elanur_Cicek_AraSnav/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
![Perakende Satış ve Kârlılık Analiz Paneli](dashboard.png)

## Proje Özeti

| Özellik | Detay |
| :--- | :--- |
| **Araç** | Tableau Desktop / Tableau Public |
| **Veri seti** | Superstore (Orders sayfası), 2014–2017 siparişleri |
| **Görselleştirme** | 6 grafik, 3 KPI göstergesi |
| **Etkileşim** | 9 filtre, dashboard filtre aksiyonları (grafiklere tıklayarak filtreleme) |

## Panelde Neler Var?

### KPI Göstergeleri
* **Toplam Satış:** $2.30M
* **Toplam Kâr:** $286.40K (yaklaşık %12,5 kâr marjı)
* **Satılan Ürün Adedi:** 37,873

### Grafikler
1. **Aylık Satış Trendi:** Çizgi grafik; aylık satışların yıllara göre seyri ve mevsimsellik.
2. **Eyalet Bazlı Bölgesel Satış Haritası:** ABD haritası; satış yoğunluğuna göre renklendirilmiş eyaletler.
3. **Kargo Türüne Göre Sipariş Hacmi:** Çubuk grafik; kargo türlerine göre sipariş adedi.
4. **Alt Kategorilere Göre Satışlar ve Kârlılık:** Yatay çubuk grafik; çubuk rengi kârlılığı gösterir (koyu mavi: yüksek kâr, turuncu/pembe: zarar).
5. **Müşteri Segmentlerine Göre Satış Payı:** Pasta grafik; Consumer, Corporate ve Home Office dağılımı.
6. **Kategori Bazlı Satış ve Kâr Analizi:** Saçılım grafiği; sıfır çizgisinin altındaki noktalar zarar eden ürünleri gösterir.

### Filtreler
Kategori, Müşteri Segmenti, Alt-Kategori, Bölge, Taşıma Modu, Eyalet, Şehir, Sipariş Tarihi ve İndirim. Ayrıca haritadan, kargo grafiğinden, alt kategori grafiğinden ve segment grafiğinden tıklayarak tüm panoyu filtrelemek mümkün.

## Öne Çıkan Bulgular
* Satışlar yıllar içinde artış eğiliminde. Özellikle yıl sonlarında belirgin mevsimsel yükselişler var; en yüksek aylık satış 2017 sonunda görülüyor.
* Satış coğrafi olarak yoğunlaşmış. California, New York ve Texas en koyu renkli eyaletler, yani cironun ana kaynakları.
* Standart kargo (Standard Class) açık ara en çok kullanılan teslimat türü. Sipariş adedi yaklaşık 22 bini geçerken Same Day en düşük seviyede.
* Satış hacmi ile kâr aynı şey değil. Phones ve Chairs en çok satan alt kategoriler olsa da Tables gibi yüksek satışlı bazı alt kategoriler zarar tarafında yer alıyor.
* Consumer segmenti satışların yaklaşık yarısını (~%51) oluşturuyor; Corporate yaklaşık %31, Home Office yaklaşık %19 paya sahip.
* Saçılım grafiğinde yüksek ciroya rağmen sıfırın altında kalan, yani zarar ettiren ürünler net biçimde ayrışıyor.

## Repo İçeriği

```text
├── README.md
├── dashboard.png                      # Panel ekran görüntüsü
├── B221306028_Elanur_Cicek_AraSınav.twbx  # Tableau çalışma paketi
└── Superstore.xlsx                    # Kullanılan veri seti

## Nasıl Açılır?
1. `.twbx` dosyasını Tableau Desktop veya ücretsiz Tableau Public ile açın. Veri paketin içinde gömülü geldiği için ek bir bağlantı kurmaya gerek yok.
2. Ya da yukarıdaki Tableau Public bağlantısından panoyu tarayıcıda doğrudan kullanın.

## Tasarım Notları
* Başlıklar ve eksenler Türkçeleştirildi; her grafiğin altında okuyucuyu yönlendiren kısa bir yorum cümlesi var.
* Sayılar okunabilirlik için kısaltılmış biçimde gösterildi ($2.30M, 100K vb.).
* Mavi tonlu tutarlı bir renk paleti kullanıldı; zarar eden kalemler turuncu/pembe ile vurgulandı.

## Geliştirme Fikirleri
* Alt kategori ve kargo türü adlarının Türkçeleştirilmesi
* İndirim oranı ile kâr arasındaki ilişkiye ayrı bir analiz sayfası
* Müşteri bazlı (RFM) segmentasyon
* Kâr tahmini için zaman serisi tahmin (forecast) eklenmesi

## Hazırlayan
**Elanur Çiçek** – [LinkedIn](www.linkedin.com/in/elanur-cicek)
