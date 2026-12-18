# BMM4111 Makine Öğrenmesi — Dönem Ödevi (Diamonds)

**Bir veri kümesi, üç problem:** sınıflandırma, regresyon ve kümeleme.

Öğrenci: İrem İclal Karapınar — Balıkesir Üniversitesi, Bilgisayar Mühendisliği

## Veri kümesi
- **Diamonds**: 53.940 elmas, 10 sütun (carat, cut, color, clarity, depth, table, price, x, y, z).
- Kaynak: `ggplot2` R paketi (H. Wickham). Açık kopyalar: Kaggle `shivam2503/diamonds`, seaborn-data GitHub deposu
  (`https://raw.githubusercontent.com/mwaskom/seaborn-data/master/diamonds.csv`).
- Depoda `data/diamonds.csv` olarak da bulunur; dosya yoksa defter veriyi yukarıdaki adresten indirir.

| Görev | Hedef | Kullanılan özellikler |
|---|---|---|
| Sınıflandırma | `cut` (5 sınıf) | carat, depth, table, x, y, z, color, clarity (price yok) |
| Regresyon | `price` | carat, depth, table, x, y, z, color, clarity (cut yok) |
| Kümeleme (K-Means) | — | carat, depth, table, color, clarity |

## Çalıştırma
**Google Colab:** `ML_Donem_Odevi.ipynb` dosyasını GitHub'dan Colab'da açın (File → Open notebook → GitHub sekmesi) ve
*Runtime → Run all* deyin. Ek kurulum gerekmez.

**Yerel:**
```bash
pip install -r requirements.txt
jupyter notebook ML_Donem_Odevi.ipynb   # ardından tüm hücreleri çalıştırın
```
Tüm çalıştırma 2 çekirdekli bir makinede yaklaşık 5 dakika sürer.

## Yeniden üretilebilirlik
- Tüm rastgelelikler `SEED = 42` ile sabitlenmiştir (bölme, çapraz doğrulama katlamaları, modeller, K-Means).
- Bölme: %80 eğitim / %20 test, `cut`'a göre katmanlı; sınıflandırma ve regresyon aynı bölmeyi kullanır.
- Eksik doldurma, ölçekleme ve kodlama `Pipeline` içindedir; çapraz doğrulamada yalnız eğitim katlamalarından öğrenilir.
- Defterin ürettiği tablolar `results/`, grafikler `figures/` klasörüne yazılır.

## Klasör yapısı
```
ML_Donem_Odevi.ipynb   ana defter (çıktılarıyla)
data/diamonds.csv      veri
results/               sonuç tabloları (CSV)
figures/               grafikler (PNG)
requirements.txt       kütüphane sürümleri
```
