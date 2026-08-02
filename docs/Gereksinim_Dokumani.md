# Gereksinim Dokümanı

**Proje:** Makine Öğrenmesi Destekli Talep Tahmini ile Stok Risk Analizi ve Fiyat Önerisi Sunan Web Tabanlı Karar Destek Sistemi
**Durum:** Onaylandı — Donduruldu (v1.0)
**Tarih:** 31 Temmuz 2026

## 1. Giriş

Bu doküman, otomotiv yedek parça sektörüne yönelik geliştirilecek web tabanlı karar destek sisteminin gereksinimlerini tanımlar. Sistem; geçmiş satış verisinden 4 haftalık talep tahmini üretir, tahmini talebi mevcut stokla karşılaştırarak risk seviyesi belirler ve işletme kurallarına göre fiyat önerisi sunar. Sistem otomatik karar almaz veya fiyat değiştirmez; yalnızca yöneticiye açıklanabilir bir karar desteği sağlayan akademik bir prototiptir.

## 2. Kapsam Kararları

Aşağıdaki kararlar, gereksinim analizi sırasında netleştirilmiştir.

| Konu | Karar | Gerekçe |
|---|---|---|
| Kimlik doğrulama | Basit tek kullanıcı login'i (email + şifre) | Master prompt karmaşık yetkilendirmeyi hariç tutuyor; tek admin girişi hem yeterli hem savunulabilir |
| Ürün kapsamı | Orta ölçek (~100-300 ürün) | Gerçekçi bir envanter görünümü, işlenebilir veri hacmi |
| Satış verisi granularitesi | Günlük kayıt olarak yüklenir, ön işlemede haftalık agregasyona indirgenir | Gerçek şirket verisi muhtemelen günlük; hedef tahmin zaten haftalık |
| Stok verisi kaynağı | Ayrı CSV/tablo (satıştan bağımsız) | Gerçekte stok ve satış farklı kaynaklardan gelir; veri tutarlılığı |

## 3. Varsayımlar ve Kısıtlar

- Veri, CSV formatında sisteme sağlanacaktır.
- Her ürün, sistemde benzersiz bir `ürün_id` ile tanımlanacaktır.
- Sistem tek kullanıcı (yönetici) tarafından kullanılacak şekilde tasarlanacaktır.
- Sistemin çalışması için internet bağlantısı zorunlu değildir; yerel ortamda çalıştırılabilir.
- Veritabanı olarak PostgreSQL kullanılacaktır.
- Makine öğrenmesi yalnızca talep tahmini modülünde kullanılacaktır; risk analizi ve fiyat önerisi iş kuralı tabanlıdır.
- Proje, bir dönem içinde tek öğrenci tarafından tamamlanabilecek kapsamda tutulacaktır.

## 4. Fonksiyonel Gereksinimler

**FR1 — Kimlik Doğrulama**
Sistem, tek kullanıcı rolü (yönetici) için email/şifre ile giriş imkânı sunmalıdır.

**FR2 — Veri Yükleme**
Kullanıcı, satış geçmişi CSV'sini ve stok durumu CSV'sini sisteme yükleyebilmelidir.

**FR3 — Veri Ön İşleme**
Sistem, yüklenen veriyi temizlemeli (eksik/aykırı değerler), tarih formatını standartlaştırmalı ve günlük veriyi haftalık satışa agrege etmelidir.

**FR4 — Talep Tahmini**
Sistem, her ürün için gelecek 4 haftalık talebi tahmin etmelidir. Moving Average ve Random Forest Regressor karşılaştırılmalı, MAE/RMSE/MAPE metrikleriyle değerlendirilmeli, en başarılı model seçilerek kullanılmalıdır. (XGBoost isteğe bağlıdır; süre elverirse eklenir, projenin temel kapsamına dahil değildir.)

**FR5 — Stok Risk Analizi**
Sistem, tahmini talep ile mevcut stoku karşılaştırarak her ürünü aşağıdaki mantığa göre bir risk seviyesine atamalıdır. Bu modülde makine öğrenmesi kullanılmaz; iş kuralı tabanlı bir mantıkla çalışır.

- Tahmini talep, mevcut stoku aşıyorsa → **Kritik**
- Tahmini talep, mevcut stoka yakın bir seviyedeyse (stok talebi karşılıyor ama güvenli bir marj bırakmıyorsa) → **Orta Risk**
- Mevcut stok, tahmini talebi güvenli bir marjla karşılıyorsa → **Güvenli**
- Mevcut stok, tahmini talebin belirgin şekilde üzerindeyse → **Fazla Stok**

Kesin eşik değerleri (ör. yüzdesel marjlar) tasarım aşamasında (Hafta 2 / Hafta 7) belirlenecektir; burada tanımlanan yalnızca karar mantığıdır.

**FR6 — Fiyat Önerisi**
Sistem, talep-stok durumuna göre kural tabanlı bir fiyat önerisi (artış / indirim / değişiklik yok) üretmeli ve önerinin nedenini kullanıcıya açık şekilde belirtmelidir. Sistem otomatik fiyat belirlemez; işletme kurallarına göre kullanıcıya açıklanabilir fiyat önerileri sunan bir karar destek modülüdür. Nihai fiyat kararı her zaman kullanıcıya aittir.

**FR7 — Sonuçların Saklanması**
Tahmin, risk ve fiyat önerisi sonuçları PostgreSQL veritabanına kaydedilmelidir.

**FR8 — Dashboard**
Kullanıcı; genel özet (Dashboard), ürün listesi, ürün detayı, veri yükleme, tahmin sonuçları, risk analizi ve fiyat önerileri sayfalarını web arayüzünde görüntüleyebilmelidir. Dashboard yalnızca grafiklerden ibaret olmamalı, aşağıdaki özet bilgileri de içermelidir:

- Kullanılan tahmin modeli
- MAE, RMSE, MAPE değerleri
- Analiz edilen toplam ürün sayısı
- Kritik stok seviyesindeki ürün sayısı
- Son analizin çalıştırıldığı tarih

**FR9 — Veri Doğrulama**
Sistem, yüklenen CSV dosyalarını içeri almadan önce doğrulamalıdır. Aşağıdaki kontroller yapılmalıdır:

- Zorunlu sütunların eksik olup olmadığı
- Tarih alanlarının geçerli formatta olup olmadığı
- Sayısal alanların (satış miktarı, stok miktarı vb.) geçerli ve mantıklı değerler içerip içermediği
- Aynı ürün ve tarih için tekrar eden kayıt bulunup bulunmadığı

Doğrulama sırasında tespit edilen eksik veya hatalı kayıtlar, açıklayıcı bir hata/uyarı raporu olarak kullanıcıya sunulmalıdır; sistem sessizce hatalı veriyle devam etmemelidir.

## 5. Fonksiyonel Olmayan Gereksinimler

**NFR1 — Ölçek**
Sistem, ~100-300 ürün ve bu ürünlere ait çok haftalık satış geçmişini sorunsuz işleyebilmelidir.

**NFR2 — Kullanılabilirlik**
Arayüz, teknik olmayan bir yöneticinin (örn. mağaza müdürü) rahatça kullanabileceği sadelikte olmalıdır.

**NFR3 — Sürdürülebilirlik**
Kod okunabilir, modüler ve katmanlı (veri/servis/API/arayüz) olmalıdır.

**NFR4 — Şeffaflık**
Her tahmin ve öneri, kullanıcıya nedeniyle birlikte sunulmalıdır (kara kutu olmamalı).

**NFR5 — Taşınabilirlik**
Sistem, yerel geliştirme ortamında Docker zorunlu olmadan çalıştırılabilmelidir.

**NFR6 — Performans**
Yaklaşık 100-300 ürün ve birkaç yıllık satış verisi için uçtan uca analiz süreci (veri yükleme, ön işleme, tahmin, risk analizi, fiyat önerisi), kullanıcı deneyimini bozmayacak, akademik bir prototip için makul kabul edilebilecek bir sürede tamamlanmalıdır. Kesin bir zaman limiti bu aşamada tanımlanmamıştır; hedef, sistemin pratikte kullanılabilir olmasıdır.

**NFR7 — Güvenlik**
Kullanıcı parolaları veritabanında düz metin olarak değil, güvenli bir hash algoritmasıyla saklanmalıdır. JWT, OAuth2, rol tabanlı yetkilendirme gibi ek mekanizmalar bu projenin kapsamında değildir; tek kullanıcılı basit login yeterlidir.

## 6. Kullanım Senaryoları (Use Cases)

1. **UC1 — Giriş Yapma:** Yönetici, email/şifre ile sisteme giriş yapar.
2. **UC2 — Veri Yükleme:** Yönetici, satış ve stok CSV dosyalarını yükler; sistem doğrulama ve temizleme yapar.
3. **UC3 — Tahmin Üretme:** Sistem, yüklenen veriyle model(ler)i çalıştırır ve 4 haftalık talep tahmini üretir.
4. **UC4 — Risk Görüntüleme:** Yönetici, ürün bazında stok risk seviyelerini dashboard'da inceler.
5. **UC5 — Fiyat Önerisi İnceleme:** Yönetici, önerilen fiyat değişikliklerini ve nedenlerini görüntüler.
6. **UC6 — Ürün Detayı İnceleme:** Yönetici, belirli bir ürünün geçmiş satış, tahmin, risk ve fiyat önerisi geçmişini tek sayfada görür.

## 7. Veri Gereksinimleri

**Satış verisi (günlük):** `ürün_id`, `tarih`, `satış_miktarı`, (opsiyonel: `kategori`, `birim_fiyat`)

**Stok verisi:** `ürün_id`, `mevcut_stok_miktarı`, `güncelleme_tarihi`

## 8. Başarı Kriterleri (Acceptance Criteria)

Sistemin başarılı kabul edilebilmesi için aşağıdaki ölçülebilir kriterlerin sağlanması gerekmektedir.

- **AC1:** Yetkili kullanıcı, geçerli kimlik bilgileriyle sisteme başarıyla giriş yapabilmelidir.
- **AC2:** Satış ve stok CSV dosyaları, tanımlanan formata uygun olduğunda sorunsuz şekilde yüklenip işlenebilmelidir.
- **AC3:** Format veya içerik hatası taşıyan CSV dosyaları reddedilmeli ve kullanıcıya hatanın niteliğini açıklayan bir mesaj gösterilmelidir.
- **AC4:** Sistem, en az iki farklı talep tahmin modelini (Moving Average, Random Forest Regressor) çalıştırıp MAE/RMSE/MAPE metrikleriyle karşılaştırabilmelidir.
- **AC5:** Dashboard, veritabanındaki güncel tahmin, risk ve fiyat önerisi verilerini doğru şekilde yansıtmalıdır.
- **AC6:** Üretilen tahmin sonuçları, risk seviyeleri ve fiyat önerileri veritabanına kalıcı olarak kaydedilebilmelidir.
- **AC7:** Her risk seviyesi ve fiyat önerisi, kullanıcıya gerekçesiyle birlikte sunulmalıdır.

## 9. Kapsam Dışı (Bu Projede Kesinlikle Yer Almayacaklar)

Aşağıdaki özellikler, master prompt gereği bu projenin kapsamı dışındadır ve geliştirme sürecinde önerilmeyecektir:

ERP entegrasyonu, gerçek zamanlı veri akışı, LSTM/Deep Learning, mikroservis mimarisi, Docker zorunluluğu, Kubernetes, mobil uygulama, bulut dağıtımı, çok firma desteği, karmaşık kullanıcı yetkilendirmesi, otomatik fiyat belirleme, dinamik fiyat optimizasyonu, Reinforcement Learning.

## 10. Gelecekte Yapılabilecek Geliştirmeler (Future Work)

Aşağıdaki maddeler, mevcut proje kapsamının bir parçası **değildir**. Yalnızca akademik raporun "gelecek çalışmalar" bölümünde referans olarak kullanılmak üzere listelenmiştir; mevcut geliştirme sürecinde uygulanmayacaktır:

- XGBoost desteği
- LSTM tabanlı tahmin
- ERP entegrasyonu
- Çok kullanıcılı sistem
- Mobil uygulama
- Gerçek zamanlı veri akışı

## 11. Onay

Bu doküman 31 Temmuz 2026 tarihinde onaylanmış ve dondurulmuştur (v1.0). Bundan sonraki aşamalarda bu belgeye yeni gereksinim eklenmeyecek; değişiklik ihtiyacı doğarsa önce kullanıcı onayı alınacaktır. Sıradaki adım: Sistem Mimarisi Dokümanı (Software Architecture Document).
