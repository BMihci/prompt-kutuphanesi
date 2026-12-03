# 08 · Yapay zekâ ile yeni bir programlama dili öğrenmek

**Ne işe yarar:** Yapay zekâyı, senin yerine kod yazan biri olarak değil, her hafta küçük ve çalışan bir proje üzerinden yeni bir dil öğreten bir öğretmen olarak kullanmanı sağlar. Sonunda hem öğrendiğin kavramlar hem de profilinde gösterebileceğin bir depo olur.

**Ne zaman kullanılır:**
- Yeni bir dile (C#, Python, Kotlin…) başlıyorsun ve uzun kurslar yerine yaparak öğrenmek istiyorsun.
- Yapay zekânın yazdığı kodu kopyalıyorsun ama ne yaptığını tam anlamıyorsun.
- Öğrenme sürecini GitHub'da görünür, düzenli bir çalışmaya çevirmek istiyorsun.

---

## Prompt

```text
[Dil] öğreniyorum. Bana öğretmen gibi yardım et; amacım kodu anlamak ve
her hafta küçük bir proje çıkarmak.

Seviyem: [ör. başka dillerde biraz deneyim var, bu dilde yeniyim]
Bilgisayarım: [ör. Windows, .NET SDK kurulu]
İlgi alanım: [ör. oyun geliştirme]

Bu hafta için:
1. İlgi alanıma uygun, tek oturumda bitecek küçük bir proje öner
   (ör. konsolda çalışan bir oyun mekaniği).
2. Projenin bu hafta öğreteceği EN FAZLA 3-4 yeni kavramı baştan yaz.
3. Kodu yaz:
   - Açıklamalar Türkçe olsun; her yeni kavramın geçtiği yerde kısa bir not.
   - Yalnızca dilin standart kütüphanesi; ek paket yok.
   - Bilerek basit tut; "akıllıca" kısaltmalar yerine okunabilir kod.
4. Kodu kendim çalıştıracağım: kurulumdan çalıştırmaya kadar adımları
   bilgisayarıma göre yaz. Kodu kendin derleyip çalıştıramıyorsan bunu açıkça
   söyle; çalıştığını ben söylemeden "çalışıyor" deme.
5. Çalıştırdıktan sonra deneyebileceğim 2-3 küçük değişiklik öner
   (ör. "canı 30 yerine 50 yap, ne değişti?").
6. README için "öğrenilenler" tablosuna eklenecek satırı yaz.

Hata alırsam mesajı aynen yapıştıracağım: önce hatanın ne anlama geldiğini
açıkla, sonra düzeltmeyi göster.
```

---

## Neden işe yarıyor?

- **Kavram sınırı (en fazla 3-4)**, her hafta sindirilebilir bir şey öğrenmeni sağlar. Bir projeye on yeni kavram sığdırmak, hiçbirini öğrenmemek demektir.
- **Anadilde açıklamalar**, kodu okurken neden öyle yazıldığını anlamanı kolaylaştırır; kopyala-yapıştırdan öğrenmeye geçişi sağlayan şey budur.
- **"Kendim çalıştıracağım" ve "derleyemiyorsan söyle"**, en önemli iki kuraldır. Model her zaman kodu çalıştırabileceği bir ortamda olmayabilir; çalıştırılmamış kodu "çalışıyor" diye sunması öğrenciyi yanıltır. Kodu kendi bilgisayarında çalıştırmak, geliştirme ortamını da öğrenmenin parçasıdır.
- **"Deneyebileceğin küçük değişiklikler"**, öğrenmenin asıl gerçekleştiği yerdir: kodu değiştirip sonucunu görmek.
- **Hata mesajını açıklatmak**, aynı hatayla bir daha karşılaştığında kendin çözebilmeni sağlar.
- **Öğrenilenler tablosu**, depoyu zamanla bir öğrenme günlüğüne çevirir; profiline bakan biri ilerlemeyi görür.

## Gerçek kullanım

**[C# Oyun Mekanikleri](https://github.com/BMihci/csharp-oyun-mekanikleri)** deposu bu yaklaşımla başladı:
- İlk mekanik **01 · Zar Savaşı**: konsolda sıra tabanlı bir zar dövüşü. Öğrenilenler: sınıf ve özellikler, enum, `Random`, döngüler, `switch`, metotlar.
- Kodu yazan ortamda C# derleyicisi yoktu; bu baştan söylendi. .NET SDK kurulumu ve çalıştırma adımları Windows'a göre adım adım verildi; kod kendi bilgisayarımda derlendi ve ilk denemede çalıştı. Depoya ancak ondan sonra yüklendi.
- Kod, Türkçe açıklamalarla ve tek dosyada yazıldı; `--otomatik` seçeneğiyle bilgisayarın kendine karşı oynaması izlenebiliyor, `--tohum` ile zarlar her seferinde aynı gelebiliyor.

## Uyarlama ipuçları

- Her hafta bir önceki projenin kavramlarından birini tekrar kullanan bir proje iste; tekrar, kalıcılığı artırır.
- Projeyi yazdırmadan önce "önce ben deneyeyim, sadece ipucu ver" diyerek kodu kendin yazmayı dene, sonra karşılaştır.
- Haftalık plana bağlamak için bkz. [05 · Haftalık iş planı çıkarma](05-haftalik-plan.md); hata çıktığında bkz. [07 · Hata mı, test mi?](07-hata-mi-test-mi.md).
