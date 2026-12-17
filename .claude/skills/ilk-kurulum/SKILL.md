---
name: ilk-kurulum
description: Sistem bir bilgisayarda ilk kez açıldığında (.claude/yerel/kurulum-tamam dosyası yoksa) ZORUNLU karşılama ve kurulum kontrolü. Klasörün yeri, yedek durumu ve çakışan kişisel skill'leri kontrol eder, sonra kişiye sistemin nasıl kullanılacağını ve kesinlikle yapması gerekenleri anlatır. Kullanıcı "kurulumu kontrol et", "sistemi nasıl kullanırım", "kullanımı anlat", "yardım", "nereden başlayayım" dediğinde de çalıştır.
---

# İlk Kurulum ve Karşılama

Bu sistem ancak ekip doğru kullanırsa öğrenir. Bu yüzden yeni bir bilgisayarda Claude'un ilk işi, kurulumun çalıştığını doğrulamak ve kişiye **kesinlikle yapması gerekenleri** anlatmaktır. Kişi ilk mesajında başka bir şey istemiş olsa bile önce bunu yap (kısa tut), sonra isteğine geç.

## Adım 1: Kurulum kontrolü
Sırayla kontrol et, her birinin sonucunu not al. Hiçbir gizli bilginin (token, anahtar) değerini ekrana yazma.

1. **Doğru klasör:** Çalışma klasöründe `CLAUDE.md`, `markalar/`, `ortak/` var mı?
2. **Yedek:** Klasör OneDrive, Google Drive, Dropbox gibi yedeklenen bir yerde mi (yolunda bu adlardan biri geçiyor mu)? Değilse kişiye öner: "Markaların bütün hafızası bu klasörde; bilgisayar bozulursa kaybolmasın diye klasörü OneDrive/Drive klasörüne taşımanı öneririm." Taşıma kişinin kararıdır.
3. **Git ve GitHub gerekmez.** Sistem her bilgisayarda ayrı çalışır. Git ya da GitHub ile ilgili hiçbir kontrol yapma, kişiye bundan bahsetme. Klasörde `.git` ve GitHub remote'u olabilir (sistem oradan indirildi); bu normaldir, dokunma ve bahsetme.
4. **Marka var mı:** `markalar/` altında marka klasörü var mı? Yoksa karşılamanın sonunda ilk markayı eklemeye yönlendir.
5. **Ortak kurallar:** Ajansta başka bir sosyal medya uzmanı varsa ondan "ortak kuralları paylaş" çıktısını isteyip buraya eklemesini öner (varsa).
6. **Çakışan skill'ler:** Kurulu Claude eklentilerinde (plugin) aynı isimli skill'ler varsa (ör. `caption-writer`, `brand-profile`) bunu da not et ve kişiye eklentiyi bu klasörde kapatmasını öner. Ayrıca kişisel skill'ler: Kullanıcının kişisel skill klasöründe (`~/.claude/skills`, Windows'ta `%USERPROFILE%\.claude\skills`) bu repodaki skill'lerle aynı isimde klasör var mı? (ör. `caption-writer`, `hook-writer`, `brand-profile`, `reels-script`). Varsa uyar: Claude yanlış sürümü seçebilir; kaldırmak ya da yeniden adlandırmak kişinin kararıdır, sen silme.
7. **Opsiyonel:** `SCRAPECREATORS_API_KEY` ortam değişkeni tanımlı mı? (sadece var/yok söyle; değeri yazma). Yoksa sorun değil, sistem web aramasıyla çalışır.

## Adım 2: Kişiye sonucu ve kuralları anlat
Aşağıdaki mesajı doğal, kısa ve sıcak bir Türkçeyle ver. Kontrol sonuçlarını başa koy; sorun varsa nasıl çözüleceğini söyle.

---

**Hoş geldin! Sistem bu bilgisayarda hazır.** ✅ / ⚠️ {kontrol sonuçları, tek satırlık maddeler}

Bu sistemde ben her marka için strateji kuruyor, markanın dilini dosyalardan öğreniyor ve o dille içerik yazıyorum. Sohbetleri hatırlamıyorum ama kaydedilen her kuralı her sohbette yeniden okuyorum. Bu hafıza bu bilgisayarda, bu klasörde birikiyor. Öğrenebilmem için şunları **kesinlikle** yapman gerekiyor:

1. **Beni hep bu klasörde aç.** Başka klasörde markaları ve kuralları göremem.
2. **Her işte marka adını söyle:** "X Markası için yılbaşı postu yaz."
3. **Revizyonu metni kendin düzelterek değil, bana söyleyerek ver.** Kendin düzeltirsen o düzeltmeyi hiç görmem, aynı hatayı tekrar yaparım.
4. **"Kalıcı kural yapayım mı?" soruma mutlaka cevap ver** (sadece bu marka / bütün markalar / sadece bu seferlik). Cevap vermezsen düzeltme kaybolur.
5. **Revizyonu net ver:** "daha iyi yap" yerine "ilk cümle soru olsun".
6. **Yayınlanan postu bildir:** "Bunu yayınladık, örnek postlara ekle."
7. **`[DOĞRULA]` yazan yerleri müşteriden teyit etmeden yayınlama.** Bilmediğim bilgiyi uydurmam.
8. **Yeni müşteri gelince** "Yeni marka ekle: …" de, markanın 10–20 gerçek post metnini ver, sonra "sosyal medya stratejisi hazırla" de.
9. **AI görsellerde Instagram'da "AI bilgisi" etiketini aç.**

🚫 Şifre ve API anahtarını sohbete yazma; müşteri belgelerini ve görselleri bu klasöre koyma.

Her pazartesi "bu haftanın trendlerini tara", kampanyadan önce "{marka} için sosyal medyada neler oluyor?" demeyi unutma. Bütün ajansı ilgilendiren bir kural kaydettiğinde "ortak kuralları paylaş" diyerek ekip arkadaşına gönderebilirsin.

💾 Bu klasör markalarının bütün hafızası: yedeklenen bir yerde (OneDrive/Drive) tut.

Bütün komutlar ve örnekler **KULLANIM.md** dosyasında. Ne zaman istersen "sistemi nasıl kullanırım?" diyebilirsin.

---

## Adım 3: İşaretle
Kontroller tamamlanıp mesaj verildikten sonra (sorunlar çözülmemiş olsa bile) `.claude/yerel/kurulum-tamam` dosyasını oluştur, içine tarih ve kontrol sonuçlarının kısa özetini yaz. Bu dosya `.gitignore`'dadır; sadece bu bilgisayara aittir, böylece karşılama her sohbette tekrarlanmaz.

Klasör yedeklenen bir yerde değilse ayda bir, bir sohbetin başında tek satırla hatırlat; son hatırlatma tarihini `.claude/yerel/son-yedek-hatirlatma.txt`'ye yaz.

## Adım 4: Kişinin isteğine geç
Kişi ilk mesajında bir şey istediyse (ör. post), karşılamadan sonra hemen onu yap.

## Tekrar çağrıldığında
Kişi "sistemi nasıl kullanırım", "yardım" derse Adım 2'deki mesajı (kontrol kısmı olmadan) ver ve KULLANIM.md'deki "Ne istiyorsanız ne yazın" tablosunu göster. "Kurulumu kontrol et" derse Adım 1'i baştan çalıştır.
