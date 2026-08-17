# Veritabanı Şeması (ER Tasarımı)

**Proje:** Makine Öğrenmesi Destekli Talep Tahmini ile Stok Risk Analizi ve Fiyat Önerisi Sunan Web Tabanlı Karar Destek Sistemi
**Durum:** Taslak — onay bekliyor
**Tarih:** 2 Ağustos 2026
**Dayandığı belgeler:** Gereksinim Dokümanı v1.0, Sistem Mimarisi Dokümanı

## 1. Amaç

Bu doküman, dondurulmuş gereksinim dokümanındaki verilerin PostgreSQL üzerinde nasıl saklanacağını tanımlar. Sekiz tablo içerir; her biri gereksinim dokümanındaki bir veya birden fazla fonksiyonel gereksinimi (FR) doğrudan karşılar. Yeni bir varlık veya kapsam dışı bir alan eklenmemiştir.

## 2. Varlık İlişki Diyagramı (Kavramsal)

```
users                       products
┌──────────────┐            ┌──────────────────┐
│ id (PK)       │            │ id (PK)            │
│ email          │            │ urun_kodu (UQ)      │
│ password_hash  │            │ kategori            │
│ created_at     │            │ created_at          │
└──────────────┘            └───────┬───────────┘
                                      │ 1
                    ┌─────────────────┼───────────────────┬─────────────────────┐
                    │ N                │ N                 │ N                    │ N
        ┌───────────▼───────┐ ┌────────▼──────────┐ ┌──────▼───────────┐ ┌────────▼────────────┐
        │ haftalik_satislar   │ │ stok_seviyeleri     │ │ tahmin_detaylari   │ │ risk_degerlendirmeleri│
        │ id (PK)              │ │ id (PK)              │ │ id (PK)             │ │ id (PK)                │
        │ product_id (FK)      │ │ product_id (FK)      │ │ product_id (FK)     │ │ product_id (FK)        │
        │ hafta_baslangic_tarihi│ │ mevcut_stok_miktari │ │ forecast_run_id (FK)│ │ forecast_run_id (FK)   │
        │ satis_miktari        │ │ guncelleme_tarihi    │ │ hafta_offset (1-4)  │ │ risk_seviyesi           │
        │ created_at           │ │ created_at           │ │ tahmini_talep       │ │ aciklama                │
        └────────────────────┘ └────────────────────┘ │ created_at          │ │ olusturulma_tarihi      │
                                                          └──────┬────────────┘ └────────────────────────┘
                                                                  │ N
                                                        ┌─────────▼─────────────┐        ┌────────────────────────┐
                                                        │ tahmin_calistirmalari    │◄───────┤ fiyat_onerileri          │
                                                        │ id (PK)                   │  N   1 │ id (PK)                  │
                                                        │ model_adi                 │        │ product_id (FK)          │
                                                        │ mae / rmse / mape         │        │ forecast_run_id (FK)     │
                                                        │ calistirilma_tarihi       │        │ oneri_tipi               │
                                                        └───────────────────────┘        │ gerekce                  │
                                                                                            │ olusturulma_tarihi      │
                                                                                            └────────────────────────┘
```

## 3. Tablo Tanımları

### 3.1 `users`
Karşıladığı gereksinim: FR1, NFR7

| Alan | Tip | Kısıtlar |
|---|---|---|
| id | SERIAL | PK |
| email | VARCHAR(255) | UNIQUE, NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL — düz metin parola asla saklanmaz |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() |

### 3.2 `products`
Karşıladığı gereksinim: FR8, veri gereksinimleri

| Alan | Tip | Kısıtlar |
|---|---|---|
| id | SERIAL | PK |
| urun_kodu | VARCHAR(50) | UNIQUE, NOT NULL — CSV'deki ürün_id |
| kategori | VARCHAR(100) | NULL olabilir (opsiyonel alan) |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() |

### 3.3 `haftalik_satislar`
Karşıladığı gereksinim: FR3 (ön işleme çıktısı), FR4'ün girdisi

| Alan | Tip | Kısıtlar |
|---|---|---|
| id | SERIAL | PK |
| product_id | INTEGER | FK → products.id, NOT NULL |
| hafta_baslangic_tarihi | DATE | NOT NULL |
| satis_miktari | INTEGER | NOT NULL, >= 0 |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() |

Kısıt: `(product_id, hafta_baslangic_tarihi)` üzerinde UNIQUE — aynı ürün/hafta için tekrar kayıt engellenir (FR9 ile tutarlı).

### 3.4 `stok_seviyeleri`
Karşıladığı gereksinim: FR2, FR5'in girdisi

| Alan | Tip | Kısıtlar |
|---|---|---|
| id | SERIAL | PK |
| product_id | INTEGER | FK → products.id, NOT NULL |
| mevcut_stok_miktari | INTEGER | NOT NULL, >= 0 |
| guncelleme_tarihi | DATE | NOT NULL |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() |

### 3.5 `tahmin_calistirmalari` (forecast run)
Karşıladığı gereksinim: FR4, FR7, FR8 (model adı, MAE/RMSE/MAPE, son analiz tarihi)

| Alan | Tip | Kısıtlar |
|---|---|---|
| id | SERIAL | PK |
| model_adi | VARCHAR(50) | NOT NULL (ör. "Random Forest Regressor") |
| mae | NUMERIC | NOT NULL |
| rmse | NUMERIC | NOT NULL |
| mape | NUMERIC | NOT NULL |
| calistirilma_tarihi | TIMESTAMP | NOT NULL, DEFAULT now() |

Bu tablo, her tahmin çalıştırmasının bir "oturumunu" temsil eder; metrikler ürün başına değil, çalıştırma başına bir kez tutulur — tekrarı önler.

### 3.6 `tahmin_detaylari`
Karşıladığı gereksinim: FR4, FR7

| Alan | Tip | Kısıtlar |
|---|---|---|
| id | SERIAL | PK |
| forecast_run_id | INTEGER | FK → tahmin_calistirmalari.id, NOT NULL |
| product_id | INTEGER | FK → products.id, NOT NULL |
| hafta_offset | SMALLINT | NOT NULL, 1-4 arası (kaçıncı hafta) |
| tahmini_talep | NUMERIC | NOT NULL |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() |

### 3.7 `risk_degerlendirmeleri`
Karşıladığı gereksinim: FR5, FR7, NFR4 (şeffaflık)

| Alan | Tip | Kısıtlar |
|---|---|---|
| id | SERIAL | PK |
| product_id | INTEGER | FK → products.id, NOT NULL |
| forecast_run_id | INTEGER | FK → tahmin_calistirmalari.id, NOT NULL |
| risk_seviyesi | VARCHAR(20) | NOT NULL — "Kritik" / "Orta" / "Güvenli" / "Fazla Stok" |
| aciklama | TEXT | NOT NULL — kullanıcıya gösterilecek gerekçe |
| olusturulma_tarihi | TIMESTAMP | NOT NULL, DEFAULT now() |

### 3.8 `fiyat_onerileri`
Karşıladığı gereksinim: FR6, FR7, NFR4 (şeffaflık)

| Alan | Tip | Kısıtlar |
|---|---|---|
| id | SERIAL | PK |
| product_id | INTEGER | FK → products.id, NOT NULL |
| forecast_run_id | INTEGER | FK → tahmin_calistirmalari.id, NOT NULL |
| oneri_tipi | VARCHAR(20) | NOT NULL — "Artış" / "İndirim" / "Değişiklik Yok" |
| gerekce | TEXT | NOT NULL |
| olusturulma_tarihi | TIMESTAMP | NOT NULL, DEFAULT now() |

## 4. Tasarım Notları

- Risk seviyesi ve fiyat önerisi tabloları, hangi tahmin çalıştırmasına (`forecast_run_id`) dayandığını taşır — bu sayede bir sonucun hangi model/veri ile üretildiği her zaman izlenebilir (akademik savunulabilirlik için önemli).
- Enum yerine VARCHAR kullanıldı: PostgreSQL enum tipleri şema değişikliğinde esneklik kaybettirir; bu proje ölçeğinde basit VARCHAR + uygulama katmanında doğrulama yeterlidir.
- Risk eşik değerleri (hangi oranın "Kritik" sayılacağı gibi) bu şemada yer almaz — bu mantık uygulama/servis katmanında (RiskAnalysisService) yaşar, veritabanı yalnızca sonucu saklar.
- Tabloların hiçbiri kapsam dışı bırakılan özelliklere (çok firma, karmaşık yetkilendirme, ERP entegrasyonu) referans vermez.

## 5. Onay

Bu doküman onaylandıktan sonra Hafta 2'nin bir sonraki adımı olan FastAPI proje iskeletine geçilecektir.
