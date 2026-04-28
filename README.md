# E-Ticaret Test Otomasyon Projesi

Bu proje, bir e-ticaret sistemindeki kritik iş akışlarını ve bu akışlardaki kasıtlı hataları tespit etmek amacıyla geliştirilmiş bir **Eğitim ve Test Simülasyonu** uygulamasıdır.

## 🚀 Teknolojiler
- **Backend:** ASP.NET Core 10.0 (Minimal API)
- **Frontend:** Vanilla JS, HTML5, CSS3 (Modern Glassmorphism Tasarımı)
- **Test Araçları:** NUnit, C# Core Logic

## 🛠️ Proje Yapısı
- `Core/`: Sepet, Sipariş ve Ödeme servislerinin ana mantığı. (8 adet kasıtlı hata içerir)
- `Tests/`: White Box (Unit), Black Box, Gray Box ve Integration test senaryoları.
- `wwwroot/`: Test sonuçlarını ve ürünleri görselleştiren web arayüzü.
- `tests.html`: Tüm testlerin detaylı çalıştırılabildiği Admin Test Paneli.

## 🐞 Kasıtlı Hatalar (Bugs)
Proje içerisinde test edilmek üzere bekleyen 8 temel hata bulunmaktadır:
1. **Aynı ürünün birleştirilememesi:** Sepete aynı ürün eklendiğinde miktar artmak yerine yeni satır oluşur.
2. **Negatif adet girişi:** Sepete -1 adet ürün eklenebilmektedir.
3. **Yanlış indirim hesabı:** %10 yerine %1 indirim uygulanmaktadır.
4. **Boş sepetle sipariş:** Sepet boş olsa dahi sipariş oluşturulabilmektedir.
5. **Sepetin temizlenmemesi:** Sipariş sonrası sepet dolu kalmaktadır.
6. **Sıfır TL ödeme:** 0 TL tutarlı ödemeler banka tarafından onaylanmaktadır.
7. **Ödeme hatası yönetimi:** Ödeme reddedilse bile sipariş onaylı duruma geçmektedir.
8. **Negatif fiyat:** Ürün fiyatı negatif olarak tanımlanabilmektedir.

## 💻 Nasıl Çalıştırılır?
1. Proje ana dizininde terminali açın.
2. `dotnet run` komutunu çalıştırın.
3. Tarayıcıdan `http://localhost:5000` adresine gidin.
4. Sağ üstteki **"Test Paneli"** linkine tıklayarak 15 farklı test senaryosunu deneyimleyin.
