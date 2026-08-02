# Ortam Kurulumu ve Proje Sonuna Kadar İlerleme Rehberi

**Tarih:** 31 Temmuz 2026
**Amaç:** (1) Bilgisayarında hangi araçların kurulu olduğunu kontrol etmen, (2) proje sonuna kadar hangi adımlardan geçeceğimizi ve her adımda kimin ne yapacağını netleştirmek.

---

## Bölüm 1 — Ortam Kontrolü (Şimdi Yapman Gereken)

### Terminali Aç

Windows tuşuna bas, "cmd" yaz, Enter'a bas. (Komut İstemi açılır.) İstersen "PowerShell" arayarak onu da kullanabilirsin, fark etmez.

### Sırayla Bu Komutları Çalıştır

Her birini tek tek yaz, Enter'a bas, çıktıyı not al.

| Komut | Ne İşe Yarar | Beklenen Çıktı |
|---|---|---|
| `python --version` | Python kurulu mu, hangi sürüm | `Python 3.10.x` veya üzeri (bazı sistemlerde `py --version` dene) |
| `node --version` | Node.js kurulu mu | `v18.x` veya üzeri |
| `npm --version` | npm (Node ile birlikte gelir) | bir sürüm numarası |
| `psql --version` | PostgreSQL komut satırı aracı | `psql (PostgreSQL) 15.x` gibi bir çıktı |
| `git --version` | Git kurulu mu | `git version 2.x` |

**Eğer bir komut için** `'python' is not recognized as an internal or external command` **gibi bir hata alırsan** → o araç kurulu değil ya da PATH'e eklenmemiş demektir.

**Not (PostgreSQL için):** `psql` komutu çalışmasa bile PostgreSQL kurulu olabilir, sadece PATH'e eklenmemiş olabilir. Emin olmak için Windows'ta "Uygulamalar ve Özellikler" (Add or Remove Programs) açıp listede "PostgreSQL" ara.

### Eksik Olanları Kurma

- **Python:** python.org/downloads → indir, kurarken **"Add Python to PATH"** kutucuğunu mutlaka işaretle.
- **Node.js:** nodejs.org → **LTS** sürümünü indir ve kur (npm otomatik gelir).
- **PostgreSQL:** postgresql.org/download/windows → indir, kurulum sırasında bir şifre belirleyip **not al** (unutma), portu değiştirme (varsayılan 5432 kalsın).
- **Git:** git-scm.com/download/win → indir, kurulum ekranlarında varsayılan ayarları değiştirmeden ilerleyebilirsin.

**Not (psql "not recognized" ama PostgreSQL kurulu görünüyorsa):** PATH'e eklenmemiş demektir. Başlat menüsünde "ortam değişkenleri" yaz → "Sistem ortam değişkenlerini düzenle" → "Ortam Değişkenleri" → alt kutuda `Path` satırını seç → "Düzenle" → "Yeni" → PostgreSQL kurulum klasöründeki `bin` yolunu ekle (örn. `C:\Program Files\PostgreSQL\16\bin`) → tüm pencerelerde Tamam'a bas → cmd'yi kapatıp yeniden aç → `psql --version` tekrar dene.

### Git'i Kendine Tanıtma (bir kereye mahsus)

Git kurulduktan sonra, cmd'de şu iki komutu kendi ad-soyad ve e-postanla çalıştır (bu bilgi commit'lerinde görünecek):

```
git config --global user.name "Adın Soyadın"
git config --global user.email "gullerbalta@gmail.com"
```

### GitHub Reposu Aç

1. github.com → hesabına giriş yap (yoksa ücretsiz hesap oluştur).
2. Sağ üstteki **"+"** ikonu → **New repository**.
3. **Repository name:** ör. `stok-karar-destek-sistemi`
4. **Public** seç (bitirme projesi GitHub portföyünde sergilenebilir olması hedefleniyor).
5. **"Add a README file"** kutucuğunu işaretle.
6. **.gitignore template:** açılır listeden "Python" seç.
7. **Create repository**'ye tıkla.

### Repoyu Bilgisayarına İndirme (Clone)

1. Repo sayfasında yeşil **Code** butonuna tıkla, HTTPS linkini kopyala.
2. cmd'de proje klasörü açmak istediğin yere git, ör. `cd Desktop`.
3. `git clone <kopyaladığın-link>` yaz, Enter'a bas. Repo, bilgisayarına iner; backend/frontend kodlarını buraya birlikte koyacağız.

### Bana Bildir

Yukarıdaki 5 komutun çıktısını (ya da hangilerinin hata verdiğini) paylaş. Hepsi tamamsa Hafta 2'nin bir sonraki adımına (veritabanı şeması) geçiyoruz.

---

## Bölüm 2 — Proje Sonuna Kadar Genel Akış

Bu bölüm, her haftada **senin görevin** ile **benim görevimin** ne olduğunu özetler. Her haftanın teknik detayları, o haftaya geldiğimizde netleştirilecek — çünkü bazı kararlar (ör. tam veritabanı alan adları) henüz verilmedi. Genel akış şu şekilde işleyecek:

> Ben tasarım/kod/doküman hazırlarım → sen kendi bilgisayarında çalıştırıp doğrularsın (veya dokümanı okuyup onaylarsın) → birlikte kısa bir gözden geçirme yaparız → onaylanırsa sıradaki adıma geçeriz.

### Hafta 2 (şu an) — Veritabanı Tasarımı & Proje İskeleti
- **Senin görevin:** Ortam kurulumunu tamamlamak (Bölüm 1), GitHub reposu açmak.
- **Benim görevim:** Veritabanı şeması (ER diyagram) taslağı hazırlamak; onay sonrası FastAPI ve React proje iskeletlerini oluşturup sana teslim etmek.
- **Senin görevin (devamı):** İskelet dosyalarını kendi bilgisayarında çalıştırıp (`pip install`, `npm install` gibi komutlarla) her şeyin ayağa kalktığını doğrulamak.

### Hafta 3 — Veri Ön İşleme
- **Senin görevin:** Elindeyse gerçek satış verisini paylaşmak; yoksa birlikte seçtiğimiz açık veri setiyle ilerleriz.
- **Benim görevim:** Veri temizleme ve haftalık agregasyon kodunu yazmak.
- **Senin görevin:** Kodu çalıştırıp çıktıyı (temizlenmiş veri) kontrol etmek.

### Hafta 4-6 — Talep Tahmini Modeli
- **Benim görevim:** Moving Average ve Random Forest modellerini yazmak, MAE/RMSE/MAPE ile karşılaştırmak.
- **Senin görevin:** Kodu çalıştırıp sonuçları paylaşmak; hangi modelin seçildiğini birlikte değerlendirmek.

### Hafta 7 — Stok Risk Analizi
- **Benim görevim:** Kural tabanlı risk hesaplama servisini yazmak (eşik değerlerini veri setine bakarak birlikte belirleyeceğiz).
- **Senin görevin:** Sonuçların mantıklı olup olmadığını örnek ürünler üzerinden doğrulamak.

### Hafta 8 — Fiyat Önerisi & Frontend Kurulumu
- **Benim görevim:** Fiyat öneri kurallarını yazmak; React proje iskeletini genişletmek.
- **Senin görevin:** Önerileri ve gerekçelerini gözden geçirmek.

### Hafta 9-10 — Frontend Tamamlama, Entegrasyon, Test, Sunum Hazırlığı
- **Benim görevim:** Kalan sayfaları (Tahmin Sonuçları, Risk Analizi, Fiyat Önerileri) ve grafikleri kodlamak.
- **Senin görevin:** Backend ve frontend'i aynı anda kendi bilgisayarında çalıştırıp uçtan uca test etmek (CSV yükle → dashboard'da sonucu gör), karşılaştığın hataları/ekran görüntülerini paylaşmak.
- **Birlikte:** README, kurulum talimatları ve savunma/sunum notlarını hazırlamak.

---

## Bölüm 3 — Genel Kurallar (Hatırlatma)

- Kapsam büyütülmeyecek, yeni modül/teknoloji eklenmeyecek.
- Her görev bitiminde onayın alınmadan bir sonrakine geçilmeyecek.
- Kod ve dokümanlardaki her değişiklik önce sana açıklanacak.
