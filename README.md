# 🖥️ HelloWindowsApp (Sube2.HelloWindowsApp)

Bu proje, C# ve .NET Windows Forms (WinForms) teknolojileri kullanılarak geliştirilmiş kapsamlı, çok formlu bir masaüstü uygulamasıdır. Uygulama içerisinde başlangıç/giriş ekranları, formlar arası veri ve pencere geçişleri, matematiksel toplama modülleri ve fare etkileşimli eğlenceli arayüz bileşenleri yer almaktadır.

## 🌟 Özellikler

* **Kapsamlı Çoklu Form Mimarisi:** Giriş ekranı (`frmGiris`), başlangıç menüsü (`frmBaslangic`), dinamik açılan alt pencereler (`frmAcilan`) ve temel formlar (`Form1`) arasında modüler geçiş yapısı.
* **Etkileşimli ve Dinamik Kontroller (`frmKacanButon`):** Fare hareketlerine (`MouseEnter` / `MouseMove`) duyarlı, imleç yaklaştığında form sınırları içerisinde rastgele konum değiştiren etkileşimli buton uygulaması.
* **Matematiksel İşlem Modülleri (`frmToplam` & `foormToplam`):** Kullanıcıdan alınan sayısal verilerin doğrulanması, toplanması ve sonucun arayüzde anlık olarak hesaplanıp gösterilmesi.
* **Olay Güdümlü Programlama (Event-Driven):** Form yaşam döngüsü olayları, buton tıklamaları ve kullanıcı etkileşimlerine dayalı temiz C# kod yapısı.

## 📂 Proje Dizin Yapısı

```text
HelloWindowsApp-main/
│
├── Sube2.HelloWindowsApp.slnx              # Visual Studio Çözüm (Solution) dosyası
├── .gitattributes                          # Git nitelik ayarları
├── .gitignore                              # Git tarafından yoksayılacak dosya kuralları
│
└── Sube2.HelloWindowsApp/                  # Ana proje dizini
    ├── Sube2.HelloWindowsApp.csproj        # Proje yapılandırma ve .NET hedef sürüm dosyası
    ├── Program.cs                          # Uygulamanın ana giriş noktası (Main metodu)
    │
    ├── Form1.cs                            # Temel uygulama formu iş mantığı kodları
    ├── Form1.Designer.cs                   # Temel uygulama formu tasarım arayüzü
    ├── Form1.resx                          # Temel uygulama formu kaynak dosyası
    │
    ├── frmBaslangic.cs                     # Başlangıç/ana menü formu iş mantığı
    ├── frmBaslangic.Designer.cs            # Başlangıç/ana menü formu tasarım kodları
    ├── frmBaslangic.resx                   # Başlangıç/ana menü formu kaynak dosyası
    │
    ├── frmGiris.cs                         # Kullanıcı giriş ekranı iş mantığı
    ├── frmGiris.Designer.cs                # Kullanıcı giriş ekranı tasarım kodları
    ├── frmGiris.resx                       # Kullanıcı giriş ekranı kaynak dosyası
    │
    ├── frmAcilan.cs                        # Diğer formlardan tetiklenen alt pencere iş mantığı
    ├── frmAcilan.Designer.cs               # Alt pencere tasarım kodları
    ├── frmAcilan.resx                      # Alt pencere kaynak dosyası
    │
    ├── frmKacanButon.cs                    # Fare imlecinden kaçan buton oyunu/uygulaması kodları
    ├── frmKacanButon.Designer.cs           # Kaçan buton formu tasarım kodları
    ├── frmKacanButon.resx                  # Kaçan buton formu kaynak dosyası
    │
    ├── frmToplam.cs                        # Toplama işlemi formu iş mantığı
    ├── frmToplam.Designer.cs               # Toplama işlemi formu tasarım kodları
    ├── frmToplam.resx                      # Toplama işlemi formu kaynak dosyası
    │
    ├── foormToplam.cs                      # Alternatif/deneme toplama formu kodları
    ├── foormToplam.Designer.cs             # Alternatif/deneme toplama formu tasarım kodları
    └── foormToplam.resx                    # Alternatif/deneme toplama formu kaynak dosyası
```

## 🛠️ Gereksinimler

Projeyi derlemek ve çalıştırmak için sisteminizde aşağıdakilerin kurulu olması gerekmektedir:

* **İşletim Sistemi:** Windows 10 veya Windows 11
* **IDE:** Visual Studio 2022 (".NET masaüstü geliştirme" iş yükü kurulu olmalıdır)
* **Framework:** .NET SDK (Proje `.csproj` dosyasında belirtilen hedef sürüm)

## 🚀 Kurulum ve Çalıştırma

1. **Projeyi İndirin veya Klonlayın:**
   ```bash
   git clone https://github.com/kullanici-adiniz/HelloWindowsApp.git
   ```

2. **Çözüm Dosyasını Açın:**
   Klasör içerisindeki `Sube2.HelloWindowsApp.slnx` dosyasına çift tıklayarak projeyi Visual Studio ile açın.

3. **Başlangıç Formunu Kontrol Edin (İsteğe Bağlı):**
   Uygulama çalıştırıldığında ilk açılacak ekranı değiştirmek için `Program.cs` dosyasındaki `Application.Run(...)` satırını test etmek istediğiniz form sınıfıyla (örneğin `new frmBaslangic()`, `new frmGiris()` veya `new frmKacanButon()`) güncelleyebilirsiniz.

4. **Derleyin ve Çalıştırın:**
   Visual Studio üst menüsünden **Başlat (Start)** butonuna tıklayarak veya klavyeden `F5` tuşuna basarak uygulamayı başlatın.

## 🧩 Form ve Modül Açıklamaları

* **`Program.cs`:** Uygulamanın başlangıç noktasıdır. Görsel stilleri (`EnableVisualStyles`) yapılandırır ve ana formu başlatır.
* **`frmBaslangic` & `frmGiris`:** Uygulamanın açılış ve kullanıcı giriş/karşılama akışını yöneten formlardır.
* **`frmAcilan`:** Ana formlardan veya menülerden dinamik olarak çağrılan (`Show()` / `ShowDialog()`) ikincil pencere yapısını örneklendirir.
* **`frmKacanButon`:** `Random` sınıfı ve fare olayları kullanılarak, kullanıcının üzerine gelmeye çalıştığı butonun form sınırları içerisinde farklı koordinatlara kaçmasını sağlayan etkileşimli modüldür.
* **`frmToplam` & `foormToplam`:** Metin kutularından (`TextBox`) alınan değerlerin sayısal türlere dönüştürülerek toplandığı ve sonucun görüntülendiği hesaplama formlarıdır.
* **`Form1`:** Temel bileşen testleri ve genel kontroller için kullanılan standart Windows Form penceresidir.
