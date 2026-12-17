# Turkish Social Media OS

**A social media strategy and content system for Claude Code, built for Turkish brands.**
It builds a social media strategy for any brand, learns each brand's voice separately, writes posts, captions, carousels and Reels/TikTok scripts in **natural Turkish that doesn't read like a translation**, learns from your revisions over time, and researches what's happening on social media *for that specific brand*.

Made for social media agencies, freelance social media managers and in-house teams working in Turkish.

> 🇹🇷 **Türkçe kullanım rehberi: [KULLANIM.md](KULLANIM.md).** Sistemi kullanacak herkes okumalı. Claude da sistem bir bilgisayarda ilk açıldığında bu kuralları kişiye kendisi anlatır.

---

## 🚀 Install: give Claude the link

Open a new chat in Claude Code (desktop app or terminal) and type:

> Install this social media system on my computer: https://github.com/serkansaricicek06/turkish-social-media-os

or in Turkish:

> Bu sosyal medya sistemini bilgisayarıma kur: https://github.com/serkansaricicek06/turkish-social-media-os

Claude downloads it, opens the folder, checks the setup and walks you through how to use it, including the rules you **must** follow for the system to learn.

**Manual install:** Click **Code → Download ZIP**, extract it, and open the folder as a project in Claude Code.

### 🤖 Installation instructions for Claude
If a user gives you this repository's link and asks you to install it:
1. Ask where to install it (suggest a `sosyal-medya-sistemi` folder in Documents). Use the suggestion if the user has no preference.
2. Download it: `git clone -c core.longpaths=true https://github.com/serkansaricicek06/turkish-social-media-os.git <folder>` (on Windows, `core.longpaths` avoids "Filename too long" errors; install close to the drive root or in Documents). If git is not installed, download `https://github.com/serkansaricicek06/turkish-social-media-os/archive/refs/heads/main.zip` and extract it into the folder. Then run `git -C <folder> remote remove origin` so the user's copy is not linked to this public repo (brands stay local; nothing is ever pushed). Never ask for passwords or tokens.
3. Open the downloaded folder as the working directory. If you can do this yourself (e.g. with a change-directory tool in the desktop app), do it; otherwise tell the user exactly how, in Turkish: in the desktop app, start a new chat and pick the folder as the project; in a terminal, `cd "<folder>"` then `claude`. Skills and `CLAUDE.md` only load once Claude Code is opened in that folder.
4. Once the folder is open, read `CLAUDE.md` and follow **step 0**: run the `ilk-kurulum` skill. It checks the setup and tells the user, in Turkish, how to use the system and what they must always do.
5. Guide the user to add their first brand: "Yeni marka ekle: … Sitesi: … Instagram'ı: @…"

---

## What it does

| | |
|---|---|
| 🎯 **Builds a strategy** | For each brand: goal and KPIs, audience, which platforms to focus on (and which to drop), the angle that sets it apart, content pillars, weekly rhythm and a first-month calendar. All in one client-ready Turkish strategy document. |
| 🗣 **Learns each brand's voice separately** | Every brand has its own folder: profile, a voice guide derived from real posts, revision rules, example posts. Brands never bleed into each other. |
| ✍️ **Hooks that stop the scroll, copy that flows** | Strong first line → a body that follows from the hook → one CTA. Two or three genuinely different angles every time. |
| 🇹🇷 **Human Turkish, not translated Turkish** | A banned list of translation patterns ("keşfedin", "ile tanışın", "yolculuk", "lezzet şöleni"…), before/after examples by industry, Turkish equivalents of English CTA templates, and a casualness scale. Every text passes a mandatory Turkish check before delivery. |
| 🔁 **Learns from revisions** | When you correct a text, Claude asks "should I make this a permanent rule?" If you say yes, the rule is saved and applied to every future text for that brand (or for all brands). |
| 📈 **Researches social media, per brand** | A weekly trend scan (platform changes, Turkish agenda, upcoming dates and new formats) plus brand-specific research (industry, competitors, what people are saying), with sources. |
| 📊 **Learns from performance** | Give it your post stats and it finds what worked; the lessons become rules once you approve them. |

## How the "learning" works
Claude doesn't remember chats. It remembers **files**. `CLAUDE.md` is loaded automatically at the start of every chat, and each brand's files and the shared rules are read before every piece of content. As revisions and lessons are written into those files, the system gets to know each brand better.

Each computer runs its own copy: every social media manager works on their own brands on their own machine. GitHub is only needed for the first download. Shared Turkish rules can be sent to teammates with the "ortak kuralları paylaş" command.

> ⚠️ Your brands (clients) stay in your local copy. `markalar/*/` is git-ignored so client data can't be pushed to a public repo by accident.

---

## Folder structure
```
CLAUDE.md                    Main instructions for Claude (auto-loaded every chat)
KULLANIM.md                  Usage guide (Turkish)
ortak/
  turkce-yazim-rehberi.md    Turkish writing guide for all brands (the most important file)
  genel-revizyonlar.md       Approved rules that apply to all brands
markalar/
  <brand>/                   One folder per brand (created when you add a brand)
    brand-profile.md         Identity, audience, voice, red lines
    strateji.md              Social media strategy (created by strateji-olustur)
    voice.md                 Voice guide derived from real posts
    revizyonlar.md           Brand-specific rules (highest priority)
    ornek-postlar.md         Real, approved posts
    takip.md                 Competitors, keywords, hashtags, brand-specific dates
    gundem/                  Brand research reports (created by marka-gundem)
    icerikler/               Generated content
sablonlar/marka/             Templates copied when a new brand is added
trendler/                    Weekly trend reports
.claude/skills/              Skills
```

## Skills
**Built for this system (Turkish):**

| Skill | What it does |
|---|---|
| `ilk-kurulum` | First-run setup check and onboarding: tells the user the rules they must follow |
| `strateji-olustur` | End-to-end social media strategy for a brand |
| `icerik-yaz` | Main content flow: loads brand context, writes hooks and copy, runs the Turkish check |
| `turkce-kontrol` | Mandatory final check that catches translated-sounding, brochure-like or AI-sounding Turkish |
| `revize` | Applies a revision and turns it into a permanent rule if approved |
| `yeni-marka` | Adds a new brand from the template and builds its profile |
| `marka-gundem` | "What's happening on social media" research for a specific brand |
| `trend-tarama` | Weekly trend scan: platform changes, Turkish agenda, upcoming dates |

**Open-source skills included (MIT, written in English; output is still Turkish):**
- [social-media-skills/skills](https://github.com/social-media-skills/skills): `social-strategy`, `goals-and-kpis`, `audience-research`, `brand-profile`, `voice-builder`, `writing-style-and-tone`, `hook-writer`, `caption-writer`, `carousel-writer`, `reels-script`, `short-form-video-script`, `tiktok-script`, `trend-jacking`, `idea-generation-and-ideation`, `content-calendar`, `content-pillars`, `seasonal-and-moment-marketing`
- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills): `social`, `copywriting`, `video`, `product-marketing`
- [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills): `trend-discovery`, `social-listening-brief`, `competitor-social-research`, `outlier-post-finder`, `comment-mining`, `scrapecreators-api`. These **require a paid ScrapeCreators API key**; without one the system falls back to web search.
- [blacktwist/social-media-skills](https://github.com/blacktwist/social-media-skills): `content-pattern-analyzer-sms`

Their licenses are in [`ucuncu-parti-lisanslar/`](ucuncu-parti-lisanslar/).

## Daily use (examples)
| Task | Tell Claude |
|---|---|
| New brand | "Yeni marka ekle: X Markası. Sitesi: … Instagram'ı: @…" |
| Strategy | "X Markası için 3 aylık sosyal medya stratejisi hazırla" |
| Post | "X Markası için anneler günü Instagram postu yaz" |
| Reels | "X Markası için yılbaşı Reels senaryosu yaz, 20 saniye, yüz yok" |
| Brand research | "X Markası için sosyal medyada neler oluyor, rakipler ne paylaşıyor?" |
| Weekly trends | "Bu haftanın trendlerini tara" |
| Revision | "İlk cümle zayıf, daha merak uyandırıcı olsun" |
| Performance | "X Markası'nın son 20 postunun istatistikleri bunlar, ne tutmuş?" |

## Optional: real Instagram/TikTok data
Web search can't see in-app trending sounds or competitors' post stats. For that you can use the [ScrapeCreators](https://scrapecreators.com) API (paid). Set the key as an environment variable and never write it into files:
```powershell
setx SCRAPECREATORS_API_KEY "your-key"
```
After restarting Claude Code, `marka-gundem` and `trend-tarama` use real data.

## Troubleshooting
- **Claude doesn't seem to load the brand's rules:** make sure Claude Code is opened inside this folder.
- **Personal skills with the same names** (e.g. a personal `caption-writer`) can be picked instead. Keep your personal skills folder (`%USERPROFILE%\.claude\skills`) free of duplicates.
- **Re-check the setup:** tell Claude "kurulumu kontrol et".

## Rules
- Don't put images or videos in this folder: text and prompts only.
- Don't put contracts, passwords or API keys in this folder.
- Mark AI-generated visuals with Instagram's "AI info" label.

## License
[MIT](LICENSE). Third-party skills keep their own MIT licenses (see `ucuncu-parti-lisanslar/`).
