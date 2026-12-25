# aysecetin.github.io

Portfolyo sayfam. Derleme adımı yok: `index.html`, `assets/` altındaki görseller ve iki CV PDF'i. `main` dalına ittiğin anda GitHub Pages yeniden yayınlıyor.

Adres: <https://aysecetin.github.io/>

![Portfolyonun giriş ekranı: "I design, build and ship apps." başlığı ve yanında mini Color Gates bulmacası](assets/og.png)

## Sayfada ne var

Sayfa, işe alım yapan birinin bir dakikada bitirebileceği kadar kısa. Ayrıntı isteyen projelerdeki "Ayrıntılar" düğmesini açıyor.

| Bölüm | İçerik |
| --- | --- |
| Giriş | Kim olduğum, aradığım rol, e-posta, CV, LinkedIn, GitHub |
| Yayındaki işlerim | Tickstream, Daily Brew, Color Gates, Sanık Kim? |
| Deneyim ve eğitim | İki staj ve lisans |
| Diğer projeler | DisasterAI ve kodu açık diğer işler |
| İletişim | E-posta, CV, LinkedIn, GitHub |

**Ayrıntı pencereleri.** Ekran görüntüleri, ölçümler ve teknik notlar sayfa sonundaki `<dialog>` öğelerinde: `d-ts`, `d-db`, `d-cg`, `d-sk`.

**Mini bulmaca.** Color Gates'in kuralını gösteriyor: kırmızıyı mavinin yanına getir, mor olsun, mor kapıdan çıkar. Tahta boşalınca App Store'daki üç uygulamanın simgesi düşüyor. Fare, dokunma ve ok tuşlarıyla oynanıyor; dar ekranlarda sayfa uzamasın diye gizli.

## Nasıl güncellenir

- **Metin:** İngilizcesi doğrudan HTML'in içinde, Türkçesi sayfa sonundaki `TR` sözlüğünde. İkisini `data-i18n` anahtarı bağlıyor; birini değiştirince diğerini de değiştir. Bulmacanın iki dildeki metinleri `GAME` içinde.
- **Dil:** Türkçe tarayıcılar TR açılıyor, EN/TR seçimi tarayıcıda hatırlanıyor.
- **CV:** `Ayse_Cetin_CV.pdf` ve `Ayse_Cetin_CV_TR.pdf` dosyalarını aynı adla değiştir.
- **Paylaşım görseli:** Link paylaşılınca çıkan resim `assets/og.png` (1200×630).
- **Renkler:** Sayfanın tamamı tek düzen kullanıyor: lila, beyaz ve mor. Değişkenler `<style>` başında.

Yerelde görmek için:

```bash
python3 -m http.server 4173
```
