# finalprojeECommerceApp
# 🛒 E-Ticaret Test Otomasyonu (Final Projesi)

Bu repo, MTH2005 Yazılım Test ve Kalitesi dersi final projesi kapsamında geliştirilmiştir. İçerisinde .NET 10.0 ve NUnit altyapısı kullanılarak yazılmış bir e-ticaret sepet sistemi bulunmaktadır. 

Sistemin içerisine bilerek **mantıksal hatalar (bug)** gizlenmiş ve uygulanan test teknikleriyle (BVA, EP vb.) bu hataların yakalanması sağlanmıştır.

## 🚀 Projeyi Nasıl Çalıştırabilirsiniz?

Projeyi tek parça halinde kolayca indirip çalıştırabilmeniz için `.zip` arşivi olarak yükledim. Aşağıdaki adımları takip ederek testleri kendi ortamınızda koşturabilirsiniz.

### Gereksinimler
* Bilgisayarınızda en az **.NET 10.0 SDK** kurulu olmalıdır.

### Adım Adım Kurulum ve Çalıştırma
1. Bu repoda bulunan projeyi (zip dosyasını) bilgisayarınıza indirin.
2. Zip dosyasını masaüstünde veya uygun bir dizinde klasöre çıkartın.
3. Çıkarttığınız klasörü **Visual Studio Code** (veya Visual Studio) ile açın.
4. VS Code kullanıyorsanız, üst menüden **Terminal -> New Terminal** seçeneğine tıklayarak terminali açın.
5. Açılan komut satırına aşağıdaki kodu yazıp `Enter`'a basın:
   ```bash
   dotnet test
