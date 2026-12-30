# Küçük bir dil modelini iki katına büyütmek

Kolektif Öğrenme 2026/1, konu 7. SmolLM2-360M modelinin MLP bölümleri genişletilerek parametre sayısı 362 milyondan 724 milyona çıkarıldı ve model CommonsenseQA ile eğitildi.

## Modeller

- **A:** Özgün model, eğitimsiz
- **B:** Özgün model + SFT (bütün ağırlıklar eğitilir)
- **C:** 32 katmanın tamamı geniş, yalnızca yeni ağırlıklar eğitilir
- **D:** SFT'de ağırlığı en çok değişen 16 katman geniş, yalnızca yeni ağırlıklar eğitilir
- **E:** C ile aynı yapı, özgün ağırlıklar da eğitilir

## Test doğruluğu (%, 1.221 soru)

| Model | 1. tur (3.000 soru, 3 epoch) | 2. tur (3.000 soru, 6 epoch) | 3. tur (9.000 soru, 3 epoch) |
|---|---|---|---|
| A | 20,0 | 20,0 | 20,0 |
| B | 56,4 | 58,1 | 70,8 |
| C | 56,3 | 48,9 | 67,0 |
| D | 36,1 | 44,2 | 57,2 |
| E | - | bellek yetmedi | 69,6 |

## 4. tur: önce eğit, sonra büyüt

Eğitilmiş B modeli iki katına çıkarıldı (F) ve 17.297 soruyla (CommonsenseQA + OpenBookQA + ARC) eğitime devam edildi. G, aynı ikinci eğitimi büyütülmeden aldı.

| Model | Başlangıç doğrulama | 1. epoch | 2. epoch |
|---|---|---|---|
| G (362 M) | 66,0 | 63,4 | 64,4 |
| F (724 M) | 66,0 | 63,0 | 63,2 |

İkinci eğitim doğrulamayı artırmadığı için başlangıç ağırlıkları korundu. Bu yüzden B, G ve F'nin test doğruluğu aynıdır: %70,8.

## 5. tur: 4.500 + 4.500 soru

B ilk 4.500 soruyla eğitildi. F büyütülerek, G büyütülmeden, görülmemiş 4.500 soruyla eğitime devam etti.

| Model | Doğrulama | Test | B'ye fark |
|---|---|---|---|
| B (362 M) | 58,2 | 63,3 | - |
| G (362 M) | 63,0 | 66,5 | +3,2 (p = 0,003) |
| F (724 M) | 63,2 | 65,0 | +1,7 (p = 0,258) |

Öğrenme oranı ve epoch, 500 soruluk doğrulama kümesine göre seçildi.

## Dosyalar

- `tur1.ipynb`, `tur2.ipynb`, `tur3.ipynb`, `tur4.ipynb`, `tur5.ipynb`: her turun kodu ve çıktıları
- `tur1_tur2_sonuclar.json`: ilk iki turun sonuçları

`tur3.ipynb` içindeki son tablo E bitmeden üretildiği için yalnızca A-D'yi gösterir.

## Çalıştırma

Defteri Kaggle'da açın, GPU (T4) ve internet seçeneklerini etkinleştirin, hücreleri sırayla çalıştırın.
