# 09 · Küçük işletme için araç fikrini sınamak

**Ne işe yarar:** Bir kafe, dükkân ya da atölye için aklına gelen bir yazılım fikrini, tek satır kod yazmadan önce sorgulatır: kimin hangi işini kolaylaştıracak, ilk sürümde ne olmalı, ne şimdilik dışarıda kalmalı. Sonunda bir öğleden sonrada yapılabilecek kadar küçük, ama gerçekten işe yarayan bir ilk sürüm tanımı çıkar.

**Ne zaman kullanılır:**
- "Şunun için bir uygulama yapsam iyi olur" diye düşündüğünde, yazmaya başlamadan önce.
- Fikir büyüdükçe büyüyor ve nereden başlayacağını bilemiyorsun.
- Bir işletme sahibine bir şey göstermek istiyorsun ve ilk izlenimin işe yarar olması gerekiyor.

---

## Prompt

```text
Küçük bir işletme için bir araç fikrim var. Kod yazmadan önce fikri benimle sına.

Fikir: [ör. kafeler için telefonda çalışan kasa ve stok defteri]
Kimin için: [ör. 1-3 çalışanı olan mahalle kafesinin sahibi]

Sırayla şunları yap; her adımda kısa ve somut ol:
1. Kullanıcı bu işi BUGÜN nasıl yapıyor? (kâğıt defter, Excel, aklında,
   hiç yapmıyor…) Bugünkü yöntemin en çok can sıkan 2-3 noktası ne?
2. Kullanıcının bu araçla en sık yapacağı 3 işi yaz; her biri tek cümle,
   "…mak istiyorum" biçiminde.
3. İlk sürüm için OLMAZSA OLMAZ 3-5 özelliği seç. Her biri yukarıdaki
   işlerden birine bağlansın.
4. "Şimdilik dışarıda" listesi yap: güzel olurdu ama ilk sürümü
   geciktirecek her şey (hesap/kullanıcı girişi, bulut eşitleme, raporlar…).
   Her birinin yanına "ne zaman eklenebilir" notu düş.
5. İlk sürüm tek oturumda (birkaç saatte) yapılabilir mi? Değilse 3. adımı
   küçült ve tekrar sor.
6. Başarı ölçütü: ilk sürümü kullanan kişi bir hafta sonra neyi söylerse
   "işe yaradı" diyeceğiz?
7. İlk sürümü kimle, nasıl deneyeceğim? (ör. tanıdık bir kafede bir gün
   boyunca, örnek verilerle bir ekran görüntüsü göstererek)

Sonunda tek sayfalık bir "ilk sürüm tanımı" ver. Bu aşamada kod YAZMA.
Benim söylemediğim bir ihtiyacı varsayıyorsan bunu açıkça "varsayım"
diye işaretle.
```

---

## Neden işe yarıyor?

- **"Bugün nasıl yapıyor?"** sorusu, aracın neyle yarışacağını gösterir. Rakip çoğu zaman başka bir uygulama değil, kâğıt defter ya da hiçbir şey yapmamaktır; araç onlardan daha kolay olmak zorundadır.
- **Sık yapılan 3 iş**, özellik listesini kullanıcının gününe bağlar. Bir özellik bu işlerden birine hizmet etmiyorsa ilk sürüme girmez.
- **"Şimdilik dışarıda" listesi** en değerli çıktıdır. Fikirleri öldürmez, sıraya koyar; ilk sürümün bitmesini sağlar.
- **Tek oturum sınırı**, küçük işletme araçlarında doğru ölçüdür: denenmeyen mükemmel bir araç, bir gün kullanılan basit bir araçtan daha az şey öğretir.
- **Başarı ölçütü ve deneme planı**, aracı "yaptım" noktasından "işe yaradı mı?" sorusuna taşır.
- **Varsayımları işaretletmek**, modelin kullanıcı adına ihtiyaç uydurmasını görünür kılar.

## Gerçek kullanım

- **[Kafe Stok ve Kasa Defteri](https://github.com/BMihci/kafe-stok-kasa-defteri):** İlk sürümün çekirdeği hızlı satış, gider, gün sonu kasa sayımı ve azalan stok uyarısıydı; çünkü bir kafede her gün yapılan işler bunlar. Gün sonu raporunu paylaşma (v1.1) ve ürün kategorileri (v1.2) sonraki sürümlere bırakıldı ve haftalar içinde birer birer eklendi; aylık özet de sıradaki iş olarak listede. Uygulama her sürümde tek dosya ve internetsiz kaldı; hesap ve bulut eşitleme hâlâ "şimdilik dışarıda".
- **[Menü Fiyat Hesaplayıcı](https://github.com/BMihci/menu-fiyat-hesaplayici):** Olmazsa olmaz iş "bu ürünü kaça satmalıyım?" sorusuydu: reçete maliyeti, hedef maliyet oranı, KDV ve yuvarlama. "Kendi fiyatını yaz" alanı da ilk sürüme girdi, çünkü kullanıcı çoğu zaman zaten bir fiyatla satıyor. Bu alan sayesinde örnek verilerde Brownie'nin %64 maliyet oranıyla, zarara yakın satıldığı ilk bakışta görünüyor. Yazdırılabilir menü kartı ikinci sürüme (v1.1) kaldı.

## Uyarlama ipuçları

- Fikri gerçek bir işletme sahibine danışabiliyorsan 1. ve 2. adımları ona sor; modelin cevaplarını onunkilerle karşılaştır.
- Çıkan "ilk sürüm tanımı"nı [06 · Tek dosya web uygulaması](06-tek-dosya-web-uygulamasi.md) promptuna "Ne yapmalı" listesi olarak ver.
- "Şimdilik dışarıda" listesini depoda yol haritası olarak sakla; her hafta bir maddeyi ele almak, [05 · Haftalık iş planı](05-haftalik-plan.md) ile iyi çalışır.
