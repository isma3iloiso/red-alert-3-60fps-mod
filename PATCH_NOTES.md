# Red Alert 3 v1.12 - FPS Patch Notes

---

## 🇹🇷 Türkçe

`ImageBase = 0x400000` → `FileOffset = VA - 0x400000`

### FPS Kontrol Değişkenleri

| VA           | FileOffset   | Değer | Açıklama                      |
|--------------|--------------|-------|-------------------------------|
| 0x00CAF9D4   | 0x008AF9D4   | 30    | Orijinal 30fps (kullanılmıyor)|
| 0x00CAD5F4   | 0x008AD5F4   | 60    | Aktif render_fps değeri       |

**Byte formatı (little-endian int32):**

```
60 fps  →  3C 00 00 00
```

### Neden Oyun Hızlanmıyor?

v1.12'de `render_fps` ve `logic_fps` **ayrı değişkenlerdir.**  
`0x8AD5F4` sadece render hızını etkiler, oyun mantığını değil.

### Kurulum

1. Bu repodaki `Data\60FPS\ra3_1.13.game` dosyasını al
2. Oyunun Data klasörüne kopyala:
   ```
   ...\Steam\steamapps\common\Command and Conquer Red Alert 3\Data\
   ```
3. Adını `ra3_1.13.game` yap (mevcut dosyanın üzerine yaz)
4. Steam'den başlat

### Neden Çalışır?

`RA3_english_1.13.SkuDef` içeriği: `set-exe Data\RA3_1.13.game`  
Steam bu ismi arar, versiyonu doğrulamaz.  
Patch'li v1.12 dosyası bu isimle konulunca doğrudan yüklenir.

### Sonuç

- 60fps test edildi, **ÇALIŞIYOR.** Oyun hızı normal, animasyonlar sorunsuz.
- render_fps ve logic_fps ayrı olduğu için oyun hızlanmıyor.
- Hiçbir ek araca gerek yok.

---

## 🇬🇧 English

`ImageBase = 0x400000` → `FileOffset = VA - 0x400000`

### FPS Control Variables

| VA           | FileOffset   | Value | Description                   |
|--------------|--------------|-------|-------------------------------|
| 0x00CAF9D4   | 0x008AF9D4   | 30    | Original 30fps (unused)       |
| 0x00CAD5F4   | 0x008AD5F4   | 60    | Active render_fps value       |

**Byte format (little-endian int32):**

```
60 fps  →  3C 00 00 00
```

### Why Doesn't the Game Speed Up?

In v1.12, `render_fps` and `logic_fps` are **separate variables.**  
FileOffset `0x8AD5F4` only affects the render rate, not game logic.

### Installation

1. Take `Data\60FPS\ra3_1.13.game` from this repo
2. Copy it to your game's Data folder:
   ```
   ...\Steam\steamapps\common\Command and Conquer Red Alert 3\Data\
   ```
3. Rename it to `ra3_1.13.game` (overwrite the existing file)
4. Launch from Steam

### Why This Works

`RA3_english_1.13.SkuDef` contains: `set-exe Data\RA3_1.13.game`  
Steam looks for this filename and does not validate the version.  
The patched v1.12 binary loads directly under this name.

### Result

- 60fps tested and **WORKING.** Game speed is normal, animations are correct.
- No speedup because render_fps and logic_fps are separate.
- No additional tools required.