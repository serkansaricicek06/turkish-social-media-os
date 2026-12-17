---
name: revize
description: Ekip bir metne düzeltme ya da geri bildirim verdiğinde kullan ("bunu değiştir", "bu kelimeyi kullanma", "daha samimi olsun", "çok uzun", "bu markada emoji koyma", "ilk cümle zayıf"). Düzeltmeyi uygular, sonra bunun kalıcı kural olup olmayacağını sorar ve onaylanırsa markanın revizyonlar.md'sine ya da ortak/genel-revizyonlar.md'ye yazıp. Sistemin zamanla öğrenmesini sağlayan skill budur.
---

# Revize: düzeltmeden öğrenme

Bu sistemde "öğrenme" şöyle çalışır: ekibin verdiği düzeltmeler, onaylanınca dosyaya kural olarak yazılır ve Claude her içerikten önce bu dosyaları okur. Model eğitilmez; ama kurallar birikir ve her yeni metin onlara göre yazılır. Bu yüzden kuralın **doğru dosyaya, net ve uygulanabilir** yazılması çok önemlidir.

## Adım 1: Düzeltmeyi uygula
Önce kullanıcının istediğini yap ve metnin yeni halini göster. Kullanıcı beklemesin; kural konuşması ikinci sırada.

## Adım 2: Kurala dönüştürülebilir mi?
Geri bildirimi ikiye ayır:
- **Bu metne özel** ("burada 'sofra' yerine 'masa' de", "bu postta fiyatı en üste al") → kural yapma, sadece uygula. Ama genellenebilir türden bir düzeltme "sadece bu seferlik" diye işaretlenirse markanın `revizyonlar.md`'sine `izle` durumuyla tek satır not düş; bu satır kural değildir, uygulanmaz, sadece tekrarı fark etmek içindir.
- **Genellenebilir** ("X Markası'nda 'lezzet şöleni' yazma", "ilk cümlede soru sorma", "hashtag 5'i geçmesin") → kural adayı.

Belirsizse sor.

## Adım 3: Kullanıcıya sor
Tek bir kısa soru:
> "Bunu kalıcı kural olarak kaydedeyim mi?
> 1) Sadece **{marka}** için · 2) **Bütün markalar** için · 3) Sadece bu seferlik"

Kuralı nasıl yazacağını da göster ki kullanıcı düzeltebilsin:
> Kural: "İlk cümlede marka adı geçmez; marka adı ikinci cümlede ya da CTA'da kullanılır."

**Tekrar eden düzeltme:** Aynı düzeltme bu markada (ya da genelde) daha önce verildiyse ve kural yoksa bunu belirt: "Bu düzeltmeyi daha önce de vermiştiniz, kalıcı kural yapmamızı öneririm."

## Adım 4: Doğru dosyaya yaz (onay gelirse)
- Marka → `markalar/<marka>/revizyonlar.md`
- Bütün markalar → `ortak/genel-revizyonlar.md`
- Konu Türkçe dil kalıbıysa ("'keşfedin' kullanma" gibi) ve bütün markalar içinse → `ortak/turkce-yazim-rehberi.md`'deki yasak kalıp tablosuna da ekle.

Tabloya bir satır ekle:
`| YYYY-AA-GG | {tek cümlelik kural} | {neden / hangi metinde çıktı} | {kullanıcının adı, bilinmiyorsa "Ekip"} | aktif |`

**İyi kural:** tek cümle, uygulanabilir, kontrol edilebilir. "Daha iyi yaz" değil; "Cümleler 15 kelimeyi geçmesin".

**Çelişki:** Yeni kural eski bir kuralla çelişiyorsa eskisini silme; durumunu `kaldırıldı` yap ve nedenine "yerine {tarih} kuralı geldi" yaz.

Tablodaki boş yer tutucu satırı (`| | | | | |`) varsa yeni kuralı onun yerine yaz. Kural `brand-profile.md`'deki bir satırla çelişiyorsa (ör. emoji politikası) o satırı da güncelle.

## Adım 5: Paylaşım
- Kural `ortak/` dosyalarına yazıldıysa hatırlat: "Bu kural bütün ajansı ilgilendiriyor; istersen 'ortak kuralları paylaş' diyerek ekip arkadaşına gönderebilirsin." (CLAUDE.md 7. bölüm)
- Marka kuralları sadece bu bilgisayarda kalır; bu normaldir.
- `.claude/yerel/git-senkron` dosyası varsa (yoksa bu adımı sessizce atla, git komutu çalıştırma):
```
git add markalar ortak trendler
git commit -m "<marka>: revizyon kuralı (<kısa özet>)"
git push
```
Push reddedilirse `git pull --rebase` ve tekrar `git push`. Çakışma sadece iki tarafın tabloya farklı satır eklemesiyse ikisini de koru; aynı satır farklı değiştirildiyse kullanıcıya sor (CLAUDE.md 7. bölüm).

Kullanıcıya tek satırla bildir: "Kaydedildi: X Markası'nda artık ilk cümlede marka adı geçmeyecek."

## Asla
- Onay almadan `aktif` kural yazma.
- Tek seferlik tercihi kural yapma.
- Bir markanın kuralını başka markanın dosyasına yazma.
