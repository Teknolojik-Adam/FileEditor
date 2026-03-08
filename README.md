# FileEditor - WPF Metin Düzenleyici

Modern ve özellik zengini WPF tabanlı metin düzenleme uygulaması.

## 📋 Özellikler

### Temel İşlevler
- 📄 Dosya açma ve düzenleme (TXT, JSON vb.)
- 💾 Dosya kaydetme ve Farklı Kaydet
- 🔍 Arama ve Değiştirme (Regex desteği ile)
- ✂️ Kes / 📋 Kopyala / 📥 Yapıştır
- ↩️ Geri Al / ↪️ Yinele

### Biçimlendirme
- **B** Kalın / *I* İtalik / <u>U</u> Altı Çizili
- Font ailesi seçimi (Arial, Times New Roman, Verdana)
- Font boyutu ayarlama (8, 12, 16, 24)

### Gelişmiş Özellikler
- 🌙 **Koyu/Açık Tema** desteği
- ⏱️ **Otomatik Kaydetme** (30 saniyede bir)
- 🇹🇷 **Türkçe** / 🇬🇧 **İngilizce** dil desteği
- 📊 Kelime ve Karakter sayacı
- 🔁 Çoklu sekme düzenleme

### Klavye Kısayolları
| Kısayol | İşlev |
|---------|-------|
| `Ctrl+N` | Yeni Belge |
| `Ctrl+O` | Dosya Aç |
| `Ctrl+S` | Kaydet |
| `Ctrl+Shift+S` | Farklı Kaydet |
| `Ctrl+Z` | Geri Al |
| `Ctrl+Y` | Yinele |
| `Ctrl+X` | Kes |
| `Ctrl+C` | Kopyala |
| `Ctrl+V` | Yapıştır |
| `Ctrl+F` | Bul |
| `Ctrl+H` | Değiştir |

## 🖼️ Ekran Görüntüleri

### Açık Tema
![Light Theme](https://github.com/user-attachments/assets/d42524c0-a5f8-4981-a2d4-4ac583850a80)

### Koyu Tema
![Dark Theme](https://github.com/user-attachments/assets/b4217e85-430b-45bd-9974-2d7c26cd0d8c)

## 🛠️ Teknik Detaylar

- **Framework:** .NET 8.0
- **UI:** WPF (Windows Presentation Foundation)
- **Dil:** C#
- **Test:** xUnit

## 📦 Kurulum

1. .NET 8.0 SDK'yı indirin: https://dotnet.microsoft.com/download
2. Projeyi klonlayın:
```bash
git clone https://github.com/kullanici/FileEditor.git
```
3. Visual Studio 2022 ile açın veya CLI kullanın:
```bash
cd FileEditor-master
dotnet restore
dotnet build
dotnet run
```

## 🧪 Testleri Çalıştırma

```bash
cd FileEditor-master
dotnet test
```

## 📁 Proje Yapısı

```
FileEditor/
├── MainWindow.xaml          # Ana pencere UI
├── MainWindow.xaml.cs       # Ana pencere mantığı
├── App.xaml                 # Uygulama giriş noktası
├── Resources/
│   ├── Resources.resx       # İngilizce kaynaklar
│   └── Resources.tr-TR.resx # Türkçe kaynaklar
├── FileEditor.Tests/        # Unit testler
│   ├── LocalizationTests.cs
│   └── DocumentTabTests.cs
└── README.md
```

## 🚀 Geliştirme Geçmişi

### v2.0 (2026) - Yeni Özellikler
- ✅ Kes/Kopyala/Yapıştır butonları
- ✅ Farklı Kaydet (Save As) özelliği
- ✅ Otomatik Kaydetme (Auto-save)
- ✅ Koyu/Açık Tema desteği
- ✅ Gelişmiş Arama/Değiştirme
- ✅ Unit Test projesi
- ✅ Klavye kısayolları (Ctrl+S, Ctrl+F, Ctrl+H)
- ✅ Dil kaynakları (.resx dosyaları)

### v1.0 (İlk Sürüm)
- Temel metin düzenleme
- Dosya açma/kaydetme
- Geri Al/Yinele
- Font biçimlendirme
- Çoklu sekme desteği

## 📝 Lisans

MIT License - Detaylar için LICENSE dosyasına bakınız.

## 🤝 Katkıda Bulunma

1. Projeyi fork edin
2. Feature branch oluşturun (`git checkout -b feature/YeniOzellik`)
3. Değişikliklerinizi commit edin (`git commit -m 'Yeni özellik eklendi'`)
4. Branch'inizi push edin (`git push origin feature/YeniOzellik`)
5. Pull Request oluşturun

## 📧 İletişim

Sorularınız için issue açabilirsiniz.

---

**Made with ❤️ using WPF**
