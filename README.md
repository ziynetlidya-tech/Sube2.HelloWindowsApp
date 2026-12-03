# 🖥️ Sube2.HelloWindowsApp

Bu proje, C# ve .NET Windows Forms (WinForms) teknolojileri kullanılarak geliştirilmiş temel bir masaüstü uygulamasıdır. Uygulama içerisinde farklı form yapıları, temel kullanıcı etkileşimleri ve toplama işlemi gibi basit hesaplama arayüzleri yer almaktadır.

## 🌟 Özellikler

* **Çoklu Form Yapısı:** Uygulama içerisinde ana form (`Form1`) ile birlikte toplama işlemleri için tasarlanmış yardımcı formlar (`frmToplam` / `foormToplam`) bulunur.
* **Kullanıcı Dostu Arayüz:** Windows Forms bileşenleri (TextBox, Button, Label vb.) ile oluşturulmuş sade ve anlaşılır masaüstü arayüzü.
* **Temel Olay Yönetimi (Event Handling):** Buton tıklamaları ve kullanıcı girdilerine dayalı anlık işlem ve sonuç gösterimi.

```

## 🛠️ Gereksinimler

Projeyi derlemek ve çalıştırmak için sisteminizde aşağıdakilerin kurulu olması gerekmektedir:

* **İşletim Sistemi:** Windows 10 veya Windows 11
* **IDE:** Visual Studio 2022 (".NET masaüstü geliştirme" iş yükü kurulu olmalıdır)
* **Framework:** .NET SDK (Proje `.csproj` dosyasında belirtilen hedef sürüm)

## 🚀 Kurulum ve Çalıştırma

1. **Projeyi İndirin veya Klonlayın:**
   ```bash
   git clone https://github.com/kullanici-adiniz/Sube2.HelloWindowsApp.git
   ```

2. **Çözüm Dosyasını Açın:**
   Klasör içerisindeki `Sube2.HelloWindowsApp.slnx` dosyasına çift tıklayarak projeyi Visual Studio ile açın.

3. **Başlangıç Formunu Kontrol Edin (İsteğe Bağlı):**
   Uygulama ilk açıldığında hangi formun başlayacağını değiştirmek isterseniz `Program.cs` dosyasındaki `Application.Run(new Form1());` satırını ilgili form adıyla güncelleyebilirsiniz.

4. **Derleyin ve Çalıştırın:**
   Visual Studio üst menüsünden **Başlat (Start)** butonuna tıklayarak veya klavyeden `F5` tuşuna basarak uygulamayı çalıştırın.

## 🧩 Form Açıklamaları

* **`Program.cs`:** Uygulamanın başlatıldığı ana sınıftır. Görsel stilleri etkinleştirir ve başlangıç formunu ekrana getirir.
* **`Form1`:** Uygulamanın varsayılan ana penceresidir. Temel karşılama ve yönlendirme kontrollerini barındırır.
* **`frmToplam` & `foormToplam`:** Kullanıcıdan alınan sayısal değerlerin toplanması ve sonucun ekranda gösterilmesi amacıyla oluşturulmuş Windows Forms pencereleridir.
