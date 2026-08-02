# Sistem Mimarisi Dokümanı (Software Architecture Document)

**Proje:** Makine Öğrenmesi Destekli Talep Tahmini ile Stok Risk Analizi ve Fiyat Önerisi Sunan Web Tabanlı Karar Destek Sistemi
**Durum:** Taslak — onay bekliyor
**Tarih:** 31 Temmuz 2026
**Dayandığı belge:** Gereksinim Dokümanı v1.0 (donduruldu)

## 1. Amaç ve Kapsam

Bu doküman, dondurulmuş gereksinim dokümanında tanımlanan sistemin yazılım mimarisini tanımlar. Yeni modül, yeni teknoloji veya kapsam genişletmesi içermez; yalnızca master prompt'ta belirlenen teknoloji yığınının (FastAPI, React, PostgreSQL, Scikit-learn/Pandas/NumPy) nasıl katmanlara ve bileşenlere organize edileceğini açıklar. Detaylı veritabanı şeması ve API sözleşmeleri (request/response şemaları) Hafta 2'nin konusudur; burada yalnızca genel mimari ve bileşenler arası ilişki ele alınır.

## 2. Mimari Yaklaşım

Sistem, klasik **katmanlı (layered) monolitik mimari** ile geliştirilecektir. Mikroservis kullanılmayacaktır (gereksinim dokümanı, madde 9). Tek bir FastAPI uygulaması, tek bir React uygulaması ve tek bir PostgreSQL veritabanı yeterlidir. Bu tercih, bitirme projesi kapsamına uygun en basit ve savunulabilir yaklaşımdır: az sayıda hareketli parça, kolay çalıştırma, kolay anlatım.

## 3. Yüksek Seviye Bileşen Diyagramı

```
┌─────────────────────────────────────────────────────┐
│                  FRONTEND (React)                    │
│  Dashboard | Ürün Listesi | Ürün Detayı | Veri Yükleme│
│  Tahmin Sonuçları | Risk Analizi | Fiyat Önerileri     │
└───────────────────────┬───────────────────────────────┘
                         │ HTTP/REST (JSON)
┌───────────────────────▼───────────────────────────────┐
│                  BACKEND (FastAPI)                     │
│  ┌─────────────────────────────────────────────────┐  │
│  │  API Katmanı (Routers)                            │  │
│  │  /auth  /upload  /forecast  /risk  /price  /dash   │  │
│  └───────────────────┬────────────────────────────┘  │
│  ┌───────────────────▼────────────────────────────┐  │
│  │  Servis / İş Mantığı Katmanı                      │  │
│  │  - AuthService                                     │  │
│  │  - DataValidationService (FR9)                     │  │
│  │  - PreprocessingService (FR3)                      │  │
│  │  - ForecastService (FR4, ML)                        │  │
│  │  - RiskAnalysisService (FR5, kural tabanlı)          │  │
│  │  - PriceRecommendationService (FR6, kural tabanlı)   │  │
│  └───────────────────┬────────────────────────────┘  │
│  ┌───────────────────▼────────────────────────────┐  │
│  │  Veri Erişim Katmanı (SQLAlchemy ORM / Repository) │  │
│  └───────────────────┬────────────────────────────┘  │
└──────────────────────┼──────────────────────────────┘
                        │
        ┌───────────────┴───────────────┐
        ▼                                ▼
┌───────────────┐              ┌───────────────────────┐
│  PostgreSQL     │              │  Model Deposu           │
│  (kalıcı veri)  │              │  (eğitilmiş model dosyası,│
│                 │              │   .pkl/.joblib, yerel disk)│
└───────────────┘              └───────────────────────┘
```

## 4. Katmanlar ve Sorumluluklar

**Sunum Katmanı (Frontend — React)**
Gereksinim dokümanındaki 7 sayfayı (FR8) render eder. Backend API'sine HTTP istekleriyle bağlanır. Grafikler için Chart.js kullanılır (Plotly kullanılmayacak — tek grafik kütüphanesi yeterli, gereksinim dokümanı kapsam disiplinine uygun).

**API Katmanı (FastAPI Routers)**
HTTP isteklerini karşılar, girdi doğrulaması (Pydantic ile) yapar, ilgili servisi çağırır, yanıtı JSON olarak döner. İş mantığı içermez — yalnızca yönlendirme ve şema doğrulama.

**Servis / İş Mantığı Katmanı**
Gereksinim dokümanındaki fonksiyonel gereksinimlerin gerçek karşılığıdır:

| Servis | Karşıladığı Gereksinim | Doğası |
|---|---|---|
| AuthService | FR1, NFR7 | Basit login, parola hash doğrulama |
| DataValidationService | FR9 | Kural tabanlı (sütun/format/tekrar kontrolü) |
| PreprocessingService | FR3 | Kural tabanlı (temizleme, haftalık agregasyon) |
| ForecastService | FR4 | ML (Moving Average, Random Forest; XGBoost isteğe bağlı) |
| RiskAnalysisService | FR5 | Kural tabanlı (ML yok) |
| PriceRecommendationService | FR6 | Kural tabanlı (ML yok) |

Bu ayrım gereksinim dokümanıyla birebir uyumludur: ML yalnızca ForecastService içinde yer alır, diğer servisler saf iş kuralı mantığıdır.

**Veri Erişim Katmanı**
SQLAlchemy ORM modelleri ve repository fonksiyonları üzerinden PostgreSQL ile konuşur. Servis katmanı doğrudan SQL yazmaz, bu katman üzerinden veriye erişir — bu ayrım test edilebilirliği ve sürdürülebilirliği artırır (NFR3).

**Kalıcılık Katmanı**
PostgreSQL: kullanıcı, ürün, satış geçmişi, stok, tahmin sonucu, risk seviyesi, fiyat önerisi tabloları (detaylı şema Hafta 2).
Model Deposu: eğitilmiş ML modelinin dosya olarak (`.pkl`/`.joblib`) yerel diskte saklanması. Ayrı bir model sunucusu/servisi kurulmayacaktır — kapsam dışı.

## 5. Uçtan Uca Veri Akışı

1. Kullanıcı (Frontend) → CSV yükler → API (`/upload`)
2. API → DataValidationService: sütun/format/tekrar kontrolü (FR9). Hata varsa kullanıcıya rapor döner, akış durur.
3. Doğrulama geçerse → PreprocessingService: temizleme + haftalık agregasyon (FR3)
4. Temiz veri → ForecastService: model(ler) çalıştırılır, en iyi model seçilir (FR4)
5. Tahmin sonucu + güncel stok → RiskAnalysisService: risk seviyesi hesaplanır (FR5)
6. Tahmin + risk → PriceRecommendationService: fiyat önerisi + gerekçe üretilir (FR6)
7. Tüm sonuçlar → Veri Erişim Katmanı → PostgreSQL'e yazılır (FR7)
8. Frontend, Dashboard/Tahmin/Risk/Fiyat sayfalarında bu sonuçları API üzerinden okuyup görüntüler (FR8)

Bu akış, gereksinim dokümanındaki "Sistemin Çalışma Mantığı" sırasıyla birebir örtüşür.

## 6. Yüksek Seviye API Yüzeyi (kavramsal — detaylar Hafta 2'de)

- `POST /auth/login`
- `POST /upload/sales`, `POST /upload/stock`
- `POST /forecast/run`, `GET /forecast/results`
- `GET /risk/results`
- `GET /price/recommendations`
- `GET /dashboard/summary`
- `GET /products`, `GET /products/{id}`

Bu liste kavramsaldır; kesin istek/yanıt şemaları, HTTP durum kodları ve hata formatları Hafta 2'deki API tasarım çalışmasında netleştirilecektir.

## 7. Teknoloji Eşlemesi

| Katman | Teknoloji |
|---|---|
| Frontend | React |
| Backend / API | Python, FastAPI |
| ORM | SQLAlchemy |
| Veritabanı | PostgreSQL |
| ML | Scikit-Learn, Pandas, NumPy (Random Forest; XGBoost isteğe bağlı) |
| Grafik | Chart.js |
| Versiyon Kontrol | Git, GitHub |

Bu tablo, master prompt'ta belirlenen "Teknoloji Tercihleri" bölümüyle birebir aynıdır. Yeni bir teknoloji eklenmemiştir.

## 8. Dağıtım Görünümü

Sistem, tek bir geliştirici makinesinde çalışacak şekilde tasarlanmıştır: yerel FastAPI sunucusu, yerel PostgreSQL örneği, yerel React geliştirme sunucusu. Docker zorunlu değildir (NFR5). Bulut dağıtımı, çok sunuculu kurulum veya konteyner orkestrasyonu (Kubernetes) kapsam dışıdır.

## 9. Mimari Tasarım Prensipleri

- **Ayrım (Separation of Concerns):** API, iş mantığı ve veri erişimi ayrı katmanlarda tutulur.
- **Tek Sorumluluk:** Her servis tek bir gereksinim grubuna karşılık gelir (bkz. madde 4 tablosu).
- **Basitlik:** Mikroservis, mesaj kuyruğu, önbellekleme katmanı gibi ek karmaşıklıklar bilinçli olarak eklenmemiştir.
- **Şeffaflık:** Servis katmanındaki her sonucun (risk, fiyat) gerekçesi API yanıtında taşınır, frontend'de gösterilir (NFR4).

## 10. Kapsam Dışı Mimari Kararlar

Gereksinim dokümanıyla tutarlı olarak şunlar bu mimaride yer almaz: mikroservis ayrıştırması, mesaj kuyruğu/event-driven mimari, API Gateway, ayrı model-serving servisi, çok katmanlı önbellekleme, gerçek zamanlı veri akışı (streaming), ERP entegrasyon katmanı, çoklu veritabanı/çok kiracılı (multi-tenant) yapı.

## 11. Onay

Bu doküman onaylandıktan sonra Hafta 2'nin konusu olan veritabanı şeması (ER diyagramı) ve detaylı API tasarımına geçilecektir.
