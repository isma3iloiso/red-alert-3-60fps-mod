# Red Alert 3 - 60FPS Patch

🇬🇧 [Click for English](README.md) &nbsp;|&nbsp; 📋 [Patch Notes](PATCH_NOTES.md)

---

**Red Alert 3 v1.12** için FPS kilidini kaldırır, 30 FPS'den 60 FPS'e yükseltir.  
Oyun mantığı normal hızda çalışır — sadece render hızı artırılır.

## Nasıl Çalışır

Patch, `ra3_1.12.game` dosyasındaki tek bir 4-byte değeri (`render_fps`) değiştirir.  
v1.12'de render FPS ve logic FPS ayrı değişkenler olduğu için render hızını artırmak  
oyun hızını **etkilemiyor**.

Patchli dosya `ra3_1.13.game` adıyla yeniden adlandırılıyor; Steam  
`RA3_english_1.13.SkuDef` aracılığıyla onu otomatik yüklüyor — wrapper gerekmez.

## Kurulum

1. Bu repodan `Data\60FPS\ra3_1.13.game` dosyasını oyunun Data klasörüne kopyala:
   ```
   C:\Program Files (x86)\Steam\steamapps\common\Command and Conquer Red Alert 3\Data\
   ```
2. Adını `ra3_1.13.game` yap (mevcut dosyanın üzerine yaz)
3. Steam'den başlat — bitti.

## Teknik Detay

Orijinal `ra3_1.12.game` dosyasını bir hex editörde aç ve  
**FileOffset `0x8AD5F4`** konumuna 60 FPS değerini yaz:

| FPS | Bytes (hex)   |
|-----|---------------|
| 30  | `1E 00 00 00` |
| 60  | `3C 00 00 00` |

Dosyayı `ra3_1.13.game` olarak yeniden adlandır ve Data klasörüne koy.  
Teknik detaylar için [PATCH_NOTES.md](PATCH_NOTES.md) dosyasına bak.

## Notlar

- Yalnızca **v1.12** üzerinde test edilmiştir. v1.13 binary'sinde render FPS  
  ve logic FPS aynı değişkene bağlandığından bu yöntem orada çalışmıyor.
- Online multiplayer'da versiyon uyuşmazlığı çıkabilir (binary aslında v1.12).  
  Offline ve LAN için sorunsuz çalışır.