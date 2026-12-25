# Diyabet Tahmini

**Bu depo bir veri madenciliği ödevidir.**

Sekiz sağlık ölçümüne bakarak bir kişinin diyabet hastası olup olmadığını tahmin eden, Python ile hazırlanmış basit bir veri madenciliği projesi.

Kodun, grafiklerin ve açıklamaların tamamı [diyabet_tahmini.ipynb](diyabet_tahmini.ipynb) defterinde.

> Bu çalışma eğitim amaçlıdır, tıbbi teşhis için kullanılamaz.

## Sonuç

Seçilen model, eğitimde hiç görmediği 154 kişilik test verisinde 54 hastanın 38'ini yakaladı.

| Ölçüt | Değer | Anlamı |
|---|---|---|
| Duyarlılık | 0,70 | Gerçek hastaların ne kadarı yakalandı |
| Kesinlik | 0,60 | "Hasta" denenlerin ne kadarı gerçekten hasta |
| Doğruluk | 0,73 | Tüm tahminlerin ne kadarı doğru (herkese "hasta değil" demek 0,65 verir) |

![Karışıklık matrisi](grafikler/karisiklik_matrisi.png)

Tahmini en çok glikoz ve vücut kitle indeksi etkiliyor:

![Model katsayıları](grafikler/katsayilar.png)

## Neler yapıldı?

1. **Veri temizleme:** İnsülin, glikoz gibi sütunlardaki 0 değerlerinin aslında eksik ölçüm olduğu görüldü ve öyle işaretlendi.
2. **Görselleştirme:** Hasta olan ve olmayan grupların dağılımları ile korelasyon haritası çizildi.
3. **Modelleme:** Lojistik regresyon, karar ağacı ve SVM, 5 katlı çapraz doğrulamayla karşılaştırıldı.
4. **Değerlendirme:** Hastaları daha iyi yakaladığı ve kolay yorumlandığı için ağırlıklı lojistik regresyon seçildi, test verisinde bir kez denendi.

## Çalıştırma

```
pip install -r requirements.txt
jupyter lab diyabet_tahmini.ipynb
```

## Veri

Pima Indians Diabetes veri seti: 21 yaş ve üstü 768 kadın, 8 özellik, 268 hasta. Dosya [plotly/datasets](https://github.com/plotly/datasets/blob/master/diabetes.csv) deposundan alındı. Veri setinin tanıtımı [Kaggle sayfasında](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database).

## Kaynak

Proje fikri Caner Erden'in *Python ile Veri Madenciliği* kitabındaki (Kodlab) diyabet örneğinden alındı, kod baştan yazıldı. Kitaptaki örnekten başlıca farkları:

- Eksik değerler verinin tamamına göre değil, yalnızca eğitim verisine göre dolduruluyor. Böylece test verisinden modele bilgi sızmıyor.
- Yalnızca doğruluğa değil, hastaların ne kadarının yakalandığına da bakılıyor.
