---
name: icerik-yaz
description: Bir marka için herhangi bir sosyal medya içeriği yazılacağında ANA AKIŞ. Post, caption, carousel, Reels/TikTok senaryosu, story, LinkedIn postu, kampanya, özel gün içeriği, içerik takvimi. Markanın dosyalarını ve revizyonlarını yükler, doğru uzman skill'i seçer, ilk cümle–akış–tek CTA standardını uygular, Türkçe kontrolden geçirir ve çıktıyı markanın klasörüne kaydeder. Kullanıcı "X markası için post yaz", "caption lazım", "Reels senaryosu", "kampanya içeriği", "anneler günü postu" gibi bir şey istediğinde çalıştır.
---

# İçerik Yaz (ana akış)

## Adım 1: Markayı ve brief'i netleştir
Eksikse en fazla 2 soru sor:
- **Marka** (klasörü yoksa → `yeni-marka`)
- **Platform ve format** (Instagram post, carousel, Reels, TikTok, LinkedIn, story)
- **Konu / ürün / kampanya** ve **hedef** (sipariş, farkındalık, kaydetme, paylaşım, yorum)
- Bilinen somut bilgiler: fiyat, tarih, koşul. Bilinmeyen her şey `[DOĞRULA]`.

## Adım 2: Hafızayı yükle (sırayla, atlamadan)
1. `ortak/turkce-yazim-rehberi.md`
2. `ortak/genel-revizyonlar.md`
3. `markalar/<marka>/brand-profile.md`
4. `markalar/<marka>/voice.md` (doluysa)
5. `markalar/<marka>/revizyonlar.md`
6. `markalar/<marka>/ornek-postlar.md` (varsa ses örneği olarak)
7. `markalar/<marka>/gundem/` altındaki en yeni rapor ve `trendler/` altındaki son rapor: markaya uyan güncel bir fikir varsa kullan ya da öner. Kampanya veya takvim işiyse ve son 2 haftada gündem raporu yoksa önce `marka-gundem` çalıştırmayı öner.

Kullanıcıya bir satırla neyi gerçekten yüklediğini söyle (sayıları dosyadan say, uydurma): "{Marka} profili ve {N} aktif revizyon kuralı yüklendi ({en önemli 2 kural})."

## Adım 3: Uzman skill'i seç
| Format | Skill |
|---|---|
| Caption / post metni | `caption-writer` (giriş için `hook-writer`) |
| Carousel | `carousel-writer` |
| Reels | `reels-script` |
| TikTok | `tiktok-script` |
| Tek bir özel gün postu | ilgili format skill'i; uygunluk için `trend-jacking`'in üç kapısı (yıllık plan gerekiyorsa `seasonal-and-moment-marketing`) |
| İçerik takvimi | `content-calendar` |
| Fikir listesi | `idea-generation-and-ideation` |
| Trend uyarlama | `trend-jacking` |

Skill'in yöntemini uygula, ama İngilizce örnek ve kalıplarını Türkçeye çevirme. CTA ve giriş kalıpları için rehberin 2d bölümündeki Türkçe karşılıkları kullan. **Türkçe düşün, Türkçe yaz.**

## Adım 4: Yaz (standart)
1. **Önce giriş cümlesi:** 3–5 aday yaz, en güçlüsünü seç. İlk ~125 karakterde dursun. Selamlama, hashtag, görseli tekrar eden cümle yok.
2. **Gövde girişe bağlansın:** İkinci cümle girişin açtığı merakı/derdi/vaadi sürdürsün. Her cümle bir öncekinden doğsun.
3. **Tek fikir, tek CTA.**
4. **Somut ol:** ürünün detayı, saat, yer, duygu. Boş sıfat yok.
5. **2–3 farklı açı** yaz (farklı giriş ve yaklaşım), birini gerekçesiyle öner.

## Adım 5: Türkçe kontrol (zorunlu)
Bütün seçenekleri `turkce-kontrol` skill'inden geçir. Takılan cümleyi baştan yaz.

## Adım 6: Teslim ve kayıt
- Kullanıcıya seçenekleri göster: her birinin altında tek satır "ne zaman/neden".
- Görsel/video gerekiyorsa prompt'ları ekle (marka profilindeki AI politikasına uyarak).
- Çıktıyı `markalar/<marka>/icerikler/YYYY-AA-konu/` altına `.md` olarak kaydet.
- `.claude/yerel/git-senkron` dosyası varsa (yoksa bu adımı sessizce atla, git komutu çalıştırma): `git add markalar ortak trendler && git commit -m "<marka>: <konu> içerikleri" && git push`

## Adım 7: Revizyon gelirse
Kullanıcı düzeltme verirse → `revize` skill'i.
Kullanıcı bir metni beğenip yayınladığını söylerse → "Bunu örnek postlara ekleyeyim mi?" diye sor; onaylanırsa `ornek-postlar.md`'ye ekle.
