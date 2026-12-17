---
name: strateji-olustur
description: Bir marka için uçtan uca sosyal medya stratejisi hazırlar. Hedef ve KPI, kitle, kanal seçimi, markayı farklılaştıracak açı, içerik sütunları, paylaşım ritmi ve aylık içerik takvimi; hepsi tek, Türkçe bir strateji belgesinde. Kullanıcı "sosyal medya stratejisi", "strateji hazırla", "X markası için yol haritası", "yeni müşteri için plan", "3 aylık plan", "hangi platformlarda olalım", "içerik planı" dediğinde ya da yeni bir marka eklendikten sonra çalıştır.
---

# Strateji Oluştur

Bu skill, açık kaynak strateji skill'lerini (`social-strategy`, `goals-and-kpis`, `audience-research`, `content-pillars`, `content-calendar`) tek bir akışta birleştirir ve sonucu ekibin ve müşterinin okuyabileceği Türkçe bir belgeye çevirir. İngilizce skill'lerin yöntemini kullan, çıktıyı **doğal Türkçeyle** yaz.

## Adım 0: Temeli yükle
- `markalar/<marka>/brand-profile.md` (yoksa önce `yeni-marka`)
- `markalar/<marka>/takip.md`, `voice.md`, `revizyonlar.md`
- Son 30 gün içinde `markalar/<marka>/gundem/` raporu yoksa önce `marka-gundem` çalıştır. Strateji güncel bilgiye dayanmalı.
- `ortak/turkce-yazim-rehberi.md`

## Adım 1: Hedef ve ölçüt (`goals-and-kpis`)
Kullanıcıya en fazla 3 soru sor:
- Bu markanın sosyal medyadan asıl beklentisi ne? (sipariş/satış, rezervasyon, marka bilinirliği, topluluk, işe alım)
- Elde ölçülebilir veri var mı? (mevcut takipçi, aylık erişim, sitedeki sipariş, kampanya kodu)
- Süre ve kaynak: kaç ay, haftada kaç içerik üretilebilir, video çekilebiliyor mu, bütçe var mı?

**Tek bir ana hedef** seç ve onu ölçecek 1–3 ölçüt yaz. Takipçi sayısı tek başına hedef olamaz. Mevcut veri yoksa rakam uydurma; "ilk ay ölçüm, ikinci ay hedef" diye yaz.

## Adım 2: Kitle (`audience-research`)
1–2 net kitle: kim, ne derdi var, ne zaman ve nerede sosyal medyada, neye tıklar, neyi paylaşır. Brand-profile'daki kitleyi temel al; yeni bilgi çıkarsa kullanıcıya sorup profile ekle. Kitleyi uydurma; kanıt yoksa "varsayım" olarak işaretle.

## Adım 3: Kanallar ve rekabet açısı (`social-strategy`)
- **Kanal seçimi:** Odaklanılacak 1–3 platform ve **neden**; bilerek bırakılan platformlar ve neden. Kaynağa göre seç; her yerde olmak, hiçbir yerde iyi olmamaktır.
- **Fark yaratacak açı:** `marka-gundem` raporundaki rakip boşluklarından çık. Rakiplerin yapmadığı, markanın inandırıcı şekilde sahiplenebileceği tek bir açı.

## Adım 4: İçerik sütunları (`content-pillars`)
Markaya özgü 3–5 sütun. "Eğitici / kamera arkası / tanıtım" gibi genel kovalar sütun değildir; her sütun markanın konumlandırmasından çıkan sahiplenilebilir bir tema olmalı. Her sütun için: amaç, örnek 3 içerik fikri, uygun formatlar, oranı (%).

## Adım 5: Ritim ve takvim (`content-calendar`)
- Ekibin gerçek kapasitesine göre haftalık ritim (platform × gün × format).
- Tekrarlayan seriler (ör. her salı "Ustanın Masası").
- Önümüzdeki 1 ayın takvimi: tarih, platform, format, sütun, konu, giriş cümlesi önerisi. Yaklaşan özel günleri `takip.md` ve gündem raporundan al.
- Gündeme ve trendlere ayrılan boşluk (haftada 1 slot).

## Adım 6: Ölçüm ve gözden geçirme
- Hangi ölçüt, ne sıklıkla, nereden bakılacak.
- Ayda bir: istatistikleri `content-pattern-analyzer-sms` ile analiz et, dersleri `revize` akışıyla kural yap.
- 3 ayda bir: strateji gözden geçirilir.

## Adım 7: Strateji belgesini yaz
Dosya: `markalar/<marka>/strateji.md` (eski strateji varsa `strateji-YYYY-AA.md` olarak arşivle).

```markdown
# {Marka} · Sosyal Medya Stratejisi
Dönem: {başlangıç–bitiş} · Hazırlayan: {kişi} · Tarih: {}

## Özet (5 satır)
## 1. Hedef ve ölçütler
## 2. Kitle
## 3. Kanallar (odak / bırakılan ve neden)
## 4. Bizi farklı kılacak açı
## 5. İçerik sütunları
| Sütun | Amaç | Oran | Formatlar | Örnek fikirler |
## 6. Haftalık ritim ve seriler
## 7. İlk ay takvimi
| Tarih | Platform | Format | Sütun | Konu | Giriş cümlesi |
## 8. Ölçüm ve gözden geçirme
## 9. Riskler ve kırmızı çizgiler
## Kaynaklar (gündem raporu, rakip analizi linkleri)
```

Belgenin dili de içerik kadar önemli: müşteriye gösterilebilir, sade, doğal Türkçe. Danışman jargonu ("sinerji", "holistik", "360 derece", "değer önerisi") kullanma. Teslimden önce `turkce-kontrol`'den geçir. Bilinmeyen her şey `[DOĞRULA]`.

## Adım 8: Teslim
- Kullanıcıya özet + belgenin yolunu ver.
- "İlk haftanın içeriklerini yazalım mı?" diye sor; evet derse takvimdeki ilk içerikleri `icerik-yaz` ile yaz.
