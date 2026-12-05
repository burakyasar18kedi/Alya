# [CP] Ayla — Stardew Valley 1.6 NPC Modu (WIP)

> Claude'ın alanı . Gpt bu repoya dokunma ben aksini söylemeyene kadar

East Scarp'ta kendi pastanesini işleten, 19 yaşında, sıcak, kibar ve tatlıya düşkün pastacı **Ayla**'yı ekleyen, evlenilebilir NPC modu. Content Patcher ile yazıldı. Metinler İngilizce + Türkçe.

> Durum: **iskelet (v0.1.0)**. Ayla henüz oyunda doğmuyor (harita ve görseller gelene kadar kapalı, aşağıya bak).

## Kurulum

1. Gerekenler:
   - [SMAPI](https://smapi.io/) 4.x
   - [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915) 2.0+
   - [Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/7286)
   - [East Scarp](https://www.nexusmods.com/stardewvalley/mods/5787)
2. Bu repodaki `[CP] Ayla` klasörünü `Stardew Valley/Mods/` içine kopyala.
3. Oyunu SMAPI ile aç. SMAPI log'unda `[CP] Ayla` yüklendi diye görünmeli.

Güncellemek için: repoyu `git pull` et (ya da yeniden indir), eski `[CP] Ayla` klasörünü yenisiyle değiştir.

Uyumluluk hedefi: SVE, Sunberry Village, Sword & Sorcery, Cornucopia, Love of Cooking ile çakışmamak. Tüm iç adlar `burakyasar18kedi` önekiyle benzersiz.

## Klasör yapısı

```
[CP] Ayla/
├── manifest.json            UniqueID: burakyasar18kedi.Ayla
├── content.json             Sadece token'lar + Include listesi
├── data/
│   ├── character.json       Data/Characters girdisi (evlenilebilir, Sonbahar 20)
│   ├── portraits_sprites.json  Portre/sprite yükleme (dosya varsa)
│   ├── dialogue.json        Günlük replikler (i18n)
│   ├── marriage_dialogue.json  Evlilik replikleri (şimdilik boş)
│   ├── schedule.json        Günlük döngüler (şimdilik boş)
│   ├── gifts.json           Hediye zevkleri (eşya listeleri boş)
│   ├── locations.json       Pastane + üst kat haritaları/warp (sonra)
│   └── events.json          Kalp eventleri (en sona)
├── i18n/
│   ├── default.json         İngilizce
│   └── tr.json              Türkçe
└── assets/
    ├── blank.json
    ├── portraits/Ayla.png   (henüz yok)
    ├── sprites/Ayla.png     (henüz yok)
    └── maps/                (pastane + ev haritaları gelecek)
```

## Teknik notlar

- NPC iç adı: `burakyasar18kedi_Ayla` (`{{Ayla}}` token'ı). Ekranda görünen ad: **Ayla**.
- `content.json` içindeki `AylaHazir` token'ı `false` iken Ayla'nın `Data/Characters` girdisi eklenmez, böylece haritası/görseli olmayan bir NPC oyunu bozmaz. Harita ve görseller gelince `true` yapılacak.
- Ev: pastanenin üst katı. İç mekan adları (planlanan): `burakyasar18kedi_AylaBakery` (dükkan) ve `burakyasar18kedi_AylaUpstairs` (ev). East Scarp haritasındaki giriş/warp konumu henüz belirlenmedi.
- Portre/sprite dosyaları yoksa yükleme patch'leri sessizce atlanır (`HasFile` koşulu).

## Görsel ölçüleri

| Dosya | Yol | Ölçü |
|---|---|---|
| Portre | `assets/portraits/Ayla.png` | Her ifade **64×64 px**, sayfa genişliği **128 px** (yan yana 2 ifade). En az 6 ifade: 128×192 px. Sıra: 0 normal, 1 mutlu, 2 üzgün, 3 özel, 4 utangaç/aşık, 5 kızgın. |
| Sprite | `assets/sprites/Ayla.png` | Her kare **16×32 px**, sayfa genişliği **64 px** (satırda 4 kare). Satırlar: aşağı, sağ, yukarı, sol yürüme; standart sayfa 64×128 px veya daha uzun (özel animasyonlar için). |

Renkli PNG, şeffaf arka plan.

## Görünüm (sanatçı için)

Uzun, açık, kalçaya kadar menekşe saç; temiz yüz; açık yeşil gözler; soğuk pembe göz farı; 155 cm (minyon). Kıyafet henüz belirlenmedi.

## Yol haritası

- [x] İskelet: manifest, content, Data/Characters, i18n, boş dosyalar
- [ ] Günlük döngüler (schedule)
- [ ] Hediye zevkleri
- [ ] Arkadaşlar / ilişkiler
- [ ] 0–8 kalp replikleri
- [ ] Pastane + ev haritaları, East Scarp warp'ı
- [ ] Kalp eventleri, evlilik, eş odası
