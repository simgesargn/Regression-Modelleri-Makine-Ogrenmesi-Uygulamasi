# Arabaların Yakıt Tüketimini Tahmin Etmek

Bir arabanın gücüne, ağırlığına ve model yılına bakarak ne kadar yaktığını tahmin etmeye çalıştım. Üç regresyon modelini aynı veride karşılaştırdım.

![Modellerin ortalama hatası](sonuc.png)

## Sonuç

Ortalama hata mil/galon cinsinden, düşük olan iyi.

| Model | Yıl olmadan | Yıl eklenince |
|---|---|---|
| Hep ortalamayı söyleyen | 6.56 | 6.56 |
| Doğrusal regresyon | 3.30 | 2.67 |
| Karar ağacı | 3.99 | 2.65 |
| **Rastgele orman** | **3.05** | **2.08** |

Benim için asıl sonuç şu oldu: model yılını eklemek, modeli değiştirmekten daha çok işe yaradı. Yılı ekleyince basit doğrusal regresyon bile yılsız rastgele ormanı geçiyor.

## İlk sürümden farkı

- Veriyi bir kez bölmek yerine 5 parçaya bölüp ortalamasını aldım. Tek bölmede sonuç şansa kalabiliyor.
- Hep ortalamayı söyleyen bir model ekledim. Diğerlerinin gerçekten bir şey öğrenip öğrenmediği böyle görünüyor.
- `random_state` verdim, tekrar çalıştırınca aynı sayılar çıkıyor.

## Veri

seaborn'un [mpg veri seti](https://github.com/mwaskom/seaborn-data). 1970-1982 arası 398 araba var, beygir gücü eksik olan 6 tanesini çıkardım. Arabalar eski olduğu için bu sonuçlar bugünün arabalarına uymaz.

## Çalıştırmak için

```bash
pip install -r requirements.txt
jupyter notebook
```
