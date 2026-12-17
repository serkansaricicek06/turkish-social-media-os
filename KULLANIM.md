# Kullanım Rehberi (sosyal medya ekibi için)

Bu sistem, Claude'un her marka için sosyal medya stratejisi kurmasını, markanın dilini öğrenmesini ve o markaya yakışan, doğal Türkçe içerikler yazmasını sağlar. **Sistem siz onu doğru kullandıkça gelişir.** Claude'un öğrendiği her şey bu klasördeki dosyalarda, sizin bilgisayarınızda birikir. Aşağıdaki kurallara uyulmazsa Claude öğrenemez, her seferinde sıfırdan başlar.

---

## ⭐ Kesinlikle yapılması gerekenler

### 1. Claude'u her zaman bu klasörde açın
Claude Code'da proje olarak sistemin kurulu olduğu klasörü (ör. **sosyal-medya-sistemi**) seçin. Başka bir klasörde açarsanız Claude markaları, kuralları ve Türkçe rehberini görmez; sıradan, genel metinler yazar.

### 2. Her işte markanın adını söyleyin
❌ "Bir yılbaşı postu yaz"
✅ "**X Markası** için yılbaşı postu yaz"

### 3. Revizyonu metni kendiniz düzelterek değil, Claude'a söyleyerek verin
**Sistemin öğrenmesinin tek yolu bu.** Metni kopyalayıp kendiniz düzeltirseniz Claude o düzeltmeyi hiç görmez ve bir dahaki sefere aynı hatayı yapar.

❌ Metni alıp Word'de düzeltmek
✅ "İlk cümle çok uzun, kısalt" · "X Markası'nda 'lezzet şöleni' deme" · "Emoji koyma"

### 4. "Kalıcı kural yapayım mı?" sorusunu mutlaka cevaplayın
Revizyondan sonra Claude şunu sorar:
> Bunu kalıcı kural olarak kaydedeyim mi? 1) Sadece bu marka · 2) Bütün markalar · 3) Sadece bu seferlik

- Bu markada hep böyle olmalıysa → **1**
- Ajansın genel kuralıysa (ör. "çeviri gibi bir kalıp") → **2**
- Sadece bu metne özelse → **3**

Cevap vermeden geçerseniz düzeltme kaybolur.

### 5. Revizyonu net verin
Claude net revizyondan net kural çıkarır.

| Belirsiz ❌ | Net ✅ |
|---|---|
| "Daha iyi yap" | "İlk cümle soru olsun" |
| "Çok yapay olmuş" | "'Keşfedin' ve 'özenle hazırladık' çeviri gibi duruyor, kullanma" |
| "Biraz daha samimi" | "'Siz' yerine 'sen' kullan, cümleleri kısalt" |
| "Beğenmedim" | "Fiyatı en sona değil, ikinci satıra koy" |

### 6. Yayınlanan ve beğenilen postu Claude'a bildirin
> "Bu postu yayınladık, örnek postlara ekle"

Markanın örnek postları arttıkça Claude o markanın sesine daha çok yaklaşır.

### 7. `[DOĞRULA]` yazan yerler doldurulmadan yayınlamayın
Claude bilmediği fiyatı, tarihi, gramajı, kampanya koşulunu uydurmaz, yerine `[DOĞRULA: ...]` yazar. Bu yerleri müşteriden teyit edip doldurun.

### 8. Yeni müşteri gelince markayı sisteme tanıtın ve stratejisini kurun
> "Yeni marka ekle: **Kahve Durağı**. Sitesi: … Instagram'ı: @…"

Ardından Claude'a markanın **gerçekten paylaşılmış 10–20 postunun metnini** verin. Markanın ses rehberi bunlardan çıkar; bu olmadan Claude markanın sesini tahmin ederek yazar. Rakipleri ve anahtar kelimeleri de sorduğunda söyleyin. Sonra "X Markası için sosyal medya stratejisi hazırla" deyin; içerikler bu stratejiye göre yazılır.

### 9. AI görsellerde "AI bilgisi" etiketini açın
AI ile üretilen ya da düzenlenen görsel/videoyu Instagram'da paylaşırken "AI bilgisi" etiketini açın (Meta kuralı).

---

## 🚫 Asla yapmayın
- Şifre, API anahtarı, kart bilgisi gibi gizli bilgileri sohbete yazmayın.
- Müşteri sözleşmesi, brief PDF'i, fatura gibi belgeleri bu klasöre koymayın. Brief'teki bilgiyi Claude'a metin olarak yapıştırın.
- Görsel ve video dosyalarını bu klasöre koymayın (klasör şişer, Claude'un okuması yavaşlar).
- Bir markanın dosyasına başka markanın bilgisini yazmayın.
- Bu klasörü silmeyin ya da yedeksiz bırakmayın: markaların bütün hafızası burada. Klasörü OneDrive / Google Drive gibi yedeklenen bir yerde tutun.

---

## 💬 Ne istiyorsanız ne yazın

| İş | Claude'a yazın |
|---|---|
| **Strateji** | "X Markası için 3 aylık sosyal medya stratejisi hazırla" |
| Post | "X Markası için anneler günü Instagram postu yaz" |
| Carousel | "X Markası için 'ürün nasıl kullanılır' carousel'i yaz, 6 kare" |
| Reels | "X Markası için yılbaşı Reels senaryosu yaz, 20 saniye, yüz yok" |
| TikTok | "X Markası için TikTok senaryosu, ürünün hazırlanma süreci" |
| Story | "X Markası için anket story'si, iki ürün arasında tercih" |
| İçerik takvimi | "X Markası için ocak ayı içerik takvimi hazırla, haftada 3 post" |
| Fikir | "X Markası için şubat ayına 10 içerik fikri ver" |
| Görsel/video prompt'u | "Bu postun Nano Banana prompt'larını ver" · "Bu Reels'in Veo prompt'larını ver" |
| Marka araştırması | "X Markası için sosyal medyada neler oluyor, rakipler ne paylaşıyor?" |
| Haftalık trend | "Bu haftanın trendlerini tara" |
| Performans analizi | "X Markası'nın son 20 postunun istatistikleri bunlar, ne tutmuş?" (erişim, kaydetme, paylaşım, yorum sayılarını yapıştırın) |
| Revizyon | "İlk cümle zayıf, daha merak uyandırıcı olsun" |
| Beğenilen post | "Bunu yayınladık, örnek postlara ekle" |
| Yeni marka | "Yeni marka ekle: …" |
| Kurallar | "X Markası'nın kurallarını göster" · "Genel kuralları göster" |
| Ortak kuralları ekip arkadaşına göndermek | "Ortak kuralları paylaş" → çıkan metni WhatsApp/e-postayla gönderin |
| Ekip arkadaşından gelen kuralları eklemek | "Bu ortak kuralları ekle:" + gelen metni yapıştırın |
| Yardım | "Sistemi nasıl kullanırım?" |

---

## 📅 Önerilen rutin

| Ne zaman | Ne |
|---|---|
| **Her pazartesi** | "Bu haftanın trendlerini tara". Bütün markalar için fikir raporu çıkar. |
| **Kampanyadan / aylık takvimden önce** | "{Marka} için sosyal medyada neler oluyor?". Markaya özel araştırma. |
| **Her içerikte** | Revizyonu Claude'a söyle, kural sorusunu cevapla. |
| **Post yayınlanınca** | "Örnek postlara ekle". |
| **Ayda bir** | Her markanın son ay istatistiklerini verip "ne tutmuş?" diye sor. Çıkan dersler kural olur. |
| **3 ayda bir** | "{Marka}'nın profilini ve stratejisini gözden geçirelim". Ürün, kampanya, kitle değiştiyse güncelle. |
| **Yeni ortak kural kaydedince** | "Ortak kuralları paylaş" ile ekip arkadaşına gönder. |

---

## ❓ Sık sorulanlar

**Claude bir sohbette öğrendiğini sonraki sohbette hatırlıyor mu?**
Sohbeti hatırlamaz; **dosyaları** hatırlar. Kural olarak kaydedilen her şey her sohbette yeniden okunur. Bu yüzden 3. ve 4. kurallar çok önemli.

**Arkadaşımın verdiği revizyon bana da geçer mi?**
Marka kuralları geçmez; herkes kendi markalarına baktığı için gerek de yok. Bütün ajansı ilgilendiren Türkçe kuralları ise "ortak kuralları paylaş" ile arkadaşınıza gönderebilirsiniz; o da "bu ortak kuralları ekle" diyerek kendi sistemine ekler.

**GitHub hesabı lazım mı?**
Hayır. GitHub sadece sistemi ilk kez indirmek için. Sonrasında her şey sizin bilgisayarınızda çalışır.

**Claude yazdığı Türkçe yine çeviri gibi duruyorsa?**
"Bu çeviri gibi duruyor" deyin ve hangi kelimenin ya da cümlenin rahatsız ettiğini söyleyin. Kalıcı kural yapmayı seçerseniz o kalıp bütün markalarda yasaklanır.

**Instagram'daki popüler sesleri biliyor mu?**
Web aramasıyla göremez. Siz bir trend ses ya da format gördüğünüzde Claude'a söyleyin: "Şu format trend: …, X Markası'na uyar mı?" (Ücretli ScrapeCreators API'si tanımlanırsa gerçek veriye de bakabilir.)

**Claude yanlış bir bilgi yazarsa?**
Düzeltin ve "bunu markanın profiline yaz" deyin. Fiyat, adres, şube, ürün adı gibi bilgiler profilde doğru durmalı.

---

## 🛠 Sorun giderme

| Sorun | Çözüm |
|---|---|
| Claude markayı tanımıyor, genel yazıyor | Claude'u sistemin kurulu olduğu klasörde açtığınızdan emin olun. "X Markası'nın profilini yükle" deyin. |
| Bilgisayar değişti | Eski bilgisayardaki klasörü (yedeğini) yeni bilgisayara kopyalayın, Claude Code'da açın. |
| Kurulumu baştan kontrol etmek | "Kurulumu kontrol et" |
