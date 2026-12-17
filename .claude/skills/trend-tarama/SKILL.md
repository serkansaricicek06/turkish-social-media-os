---
name: trend-tarama
description: Sosyal medyada neyin değiştiğini takip etmek için haftalık tarama. Türkiye gündemi, yaklaşan özel günler, yeni içerik formatları ve Instagram/TikTok/LinkedIn'deki platform değişikliklerini web aramasıyla tarar; her marka için uygun fikirleri süzüp trendler/YYYY-hafta-NN.md dosyasına yazar. Kullanıcı "trendleri tara", "bu hafta ne var", "gündem ne", "sosyal medyada neler değişti", "haftalık trend raporu" dediğinde ya da haftalık zamanlanmış görev olarak çalıştır.
---

# Trend Tarama

## Neyi yapabilir, neyi yapamaz (dürüst ol)
- **Yapabilir:** Web aramasıyla haberleri, platform duyurularını, sektör yazılarını, Türkiye gündemini, yaklaşan özel günleri bulmak; bunları markalara uyarlamak.
- **Web aramasıyla yapamaz:** Instagram/TikTok uygulama içindeki popüler sesleri, keşfet algoritmasını, hesap istatistiklerini görmek. Bunlar için iki yol var: ScrapeCreators API anahtarı tanımlanırsa `trend-discovery` gerçek veri çeker; yoksa ekip gördüğü trendleri (ses, format) bu skill'e girdi olarak verir.
- Tek bir marka için derin araştırma gerekiyorsa `marka-gundem` kullan.

## Adım 1: Tara (web araması)
Son 7 günü hedefle. Arama örnekleri (yılı ve ayı güncelle):
1. **Platform değişiklikleri:** "Instagram yeni özellik {ay yıl}", "Instagram Reels algoritma değişikliği", "TikTok yeni özellik", "LinkedIn algoritma {yıl}"
2. **Türkiye gündemi ve viral içerik:** "Türkiye sosyal medya gündemi bu hafta", "viral olan reklam {ay yıl}", "markaların sosyal medya paylaşımları gündem"
3. **Yaklaşan özel günler (önümüzdeki 3–5 hafta):** resmî ve dini bayramlar, anneler/babalar/sevgililer günü, öğretmenler günü, yılbaşı, Black Friday / Efsane Cuma, okulların açılışı, sektöre özel günler
4. **Markalara göre:** `markalar/` altındaki her markanın `takip.md`'sindeki kategori, rakip ve anahtar kelimelerle arama yap ("pastane sosyal medya kampanya {ay}", "{rakip} yeni kampanya" gibi).
5. **ScrapeCreators API anahtarı varsa** (`SCRAPECREATORS_API_KEY`): `trend-discovery` ile Türkiye için TikTok/Instagram'da popüler hashtag, ses ve formatları gerçek veriyle çek. Ücretli olduğu için sorgu sayısını düşük tut.

Her bulgu için kaynağı (link) not al. Kaynağı olmayan bilgiyi rapora koyma.

## Adım 2: Süz (her marka için üç kapı)
`trend-jacking` skill'inin üç kapısını uygula:
1. **Uyum:** Markanın kimliğine, kitlesine ve sesine uyuyor mu? (brand-profile.md)
2. **Risk:** Siyasi, dini, trajik, tartışmalı bir konuya mı dayanıyor? Markanın kırmızı çizgilerine takılıyor mu? Şüphedeysen önerme.
3. **Zamanlama:** Hâlâ zamanı var mı, yoksa geçti mi? Ekip üretip yayınlayana kadar ölür mü?

Üç kapıdan geçemeyen fikri o markaya önerme.

## Adım 3: Raporu yaz
Dosya: `trendler/YYYY-hafta-NN.md` (NN = yılın kaçıncı haftası; ör. `2026-hafta-51.md`)

```markdown
# Trend Raporu: {yıl}, {hafta}. hafta ({tarih aralığı})

## Platformlarda neler değişti
- {değişiklik}: {ne anlama geliyor, ne yapmalıyız} ([kaynak](link))

## Gündem ve formatlar
- {trend}: {kısa açıklama, ne kadar süre yaşar} ([kaynak](link))

## Yaklaşan özel günler
| Tarih | Gün | Hangi markalara uyar |

## Markalara göre fikirler
### {marka}
1. **{fikir başlığı}** ({format}): {2 cümle}. Neden uyuyor: {tek satır}. Son tarih: {}
### {marka 2}
...

## Uzak durulması gerekenler
- {riskli gündem ve neden}
```

Fikir başlıkları ve açıklamalar da Türkçe yazım rehberine uygun, doğal Türkçe olmalı.

## Adım 4: Kaydet
`.claude/yerel/git-senkron` dosyası varsa (yoksa bu adımı sessizce atla, git komutu çalıştırma): `git add markalar ortak trendler && git commit -m "trend: {yıl} hafta {NN}" && git push`

Kullanıcıya 3–5 satırlık özet ver: en önemli platform değişikliği, en güçlü 2–3 marka fikri.

## Haftalık otomatik çalıştırma
Kullanıcı isterse Claude Code'da haftalık zamanlanmış görev olarak kurulabilir (ör. her pazartesi 09.00, "trend-tarama skill'ini çalıştır"). Kurmadan önce kullanıcıya sor.
