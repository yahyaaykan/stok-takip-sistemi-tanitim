# Stok Takip ve Cari Hesap Yönetim Sistemi

Bu proje, işletmelerin stoklarını, satışlarını, tedariklerini ve cari hesaplarını (müşteri borç/alacak) kolayca takip edebilmeleri için geliştirilmiş modern bir web tabanlı ERP uygulamasıdır.

## 🚀 Özellikler

- **Çoklu Satış (Sepet) Sistemi:** Tek seferde birden fazla ürünü sepete ekleyerek satış yapabilirsiniz.
- **Gelişmiş Stok Takibi:** Ürünlerin mevcut stokları, maliyetleri ve karlılık oranları otomatik hesaplanır.
- **Cari Hesap Yönetimi:** Müşteri borç ve alacakları kuruşu kuruşuna takip edilir.
- **İade ve İptal Takibi:** Satış iptallerinde ve iadelerde stoklar ve cari hesaplar otomatik senkronize olur.
- **Premium Excel Raporları:** Göz alıcı ve profesyonel formatta Excel raporları indirebilirsiniz.
- **Güvenli Silme (Arşiv):** Yanlışlıkla veri kaybını önlemek için müşteriler silinmez, arşive alınır.
- **Gelişmiş Filtreleme:** Tarih, tedarikçi ve ürün bazlı detaylı aramalar yapabilirsiniz.

## 🛠️ Teknolojiler

- **Backend:** .NET 8.0 (C#)
- **Frontend:** HTML5, CSS3 (Vanilla), JavaScript, Bootstrap 5
- **Veritabanı:** SQLite (Entity Framework Core)
- **Raporlama:** ClosedXML

## 📦 Kurulum ve Çalıştırma

### Gereksinimler
- .NET 8.0 SDK

### Çalıştırma
1. Projeyi klonlayın veya indirin.
2. Proje dizininde bir terminal açın.
3. Aşağıdaki komutu çalıştırın:
   ```bash
   dotnet run
   ```
4. Tarayıcınızda `http://localhost:5090` adresine giderek uygulamayı kullanmaya başlayabilirsiniz.

### Yayınlama (Publish)
Müşterinizle paylaşmak için bağımsız (Self-Contained) bir paket oluşturmak isterseniz:
```bash
dotnet publish -c Release -r win-x64 --self-contained true
```
Oluşan `bin/Release/net8.0/win-x64/publish` klasörünü ZIP'leyip gönderebilirsiniz.
