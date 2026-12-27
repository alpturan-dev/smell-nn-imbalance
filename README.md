# smell-nn-imbalance

Bu depo, Java projelerinde metrik tabanlı kod kokusu tespiti için yapılan sinir ağı, dengeleme ve veri bölme deneylerinin veri hazırlama ve deney kodlarını, sonuç dosyalarını ve şekillerini içerir. İlgili makalenin bilgisi yayımlandıktan sonra eklenecektir.

## Araştırma soruları ve defterler

| Defter | İçerik | Makaledeki yeri |
|---|---|---|
| `01_veri_hazirlama_ve_taban_cizgileri` | Verinin birleştirilmesi, sistem bazlı bölme; tek eşikli kural, Naive Bayes, Random Forest | Bölüm 4.1–4.4, AS1, Tablo 3 ve 5 |
| `02_mlp_as1` | MLP ve taban çizgisi yöntemlerle karşılaştırma | AS1, Tablo 5 |
| `03_dengeleme_as3` | SMOTE, NearMiss, ağırlıklı kayıp, focal loss | AS3, Tablo 7 ve 8 |
| `04_veri_bolme_as4` | Sistem bazlı ve rastgele bölmenin karşılaştırılması | AS4, Tablo 9 |
| `04b_pozitifsiz_sistem_kontrolu` | Kokulu örneği bulunmayan sistemlere ilişkin ek kontrol | Bölüm 6 |
| `05_tablo_mimarileri_as2` | ResNet-MLP ve FT-Transformer | AS2, Tablo 6 |
| `06_kayip_egrileri` | Eğitim ve doğrulama kaybının kaydedilmesi | Şekil 3 |
| `07_ek_kontroller` | Epoch sınırı, sürümler arası kopya oranı, az kokulu doğrulama sistemleri | Bölüm 4.1, 4.4.2, 5.2 ve 6 |
| `08_makale_sekilleri` | Makaledeki dört şekil | Şekil 1–4 |

Defterlerde kokulu örnekler "pozitif", kokusuz örnekler "negatif" olarak da adlandırılır.

## Klasörler

- `defterler/`: Jupyter defterleri. 1–6 numaralı defterlerdeki çıktılar, sonuçların üretildiği çalıştırmaya aittir.
- `ciktilar/`: Deney sonuçları (`sonuclar_*.csv`), istatistiksel testler (`testler_*.csv`), özet ve kontrol tabloları. Makalede ana ölçüt MCC'dir; sonuç dosyalarında F1, kesinlik (precision), duyarlılık (recall) ve PR-AUC değerleri de yer alır.
- `sekiller/`: Makaledeki şekiller (400 dpi).

## Veri

Çalışmada, aşağıdaki makalenin çevrim içi eki kullanılmıştır:

> F. Pecorelli, D. Di Nucci, C. De Roover, and A. De Lucia, "A large empirical assessment of the role of data balancing in machine-learning-based code smell detection," *J. Syst. Softw.*, vol. 169, Art. no. 110693, 2020, doi: [10.1016/j.jss.2020.110693](https://doi.org/10.1016/j.jss.2020.110693).

Veri bu depoda yeniden dağıtılmamaktadır. Ek, makaledeki bağlantıdan indirilip `veri/OnlineAppendix` klasörüne açılmalıdır; kod, içindeki `input/OOsmells` klasörünü kendisi bulur. Defter 1, birleştirilmiş tabloları `ciktilar/birlesik_sinif.pkl` ve `ciktilar/birlesik_metot.pkl` olarak kaydeder. Defter 2–7 bu iki dosyayı kullanır.

## Kurulum ve çalıştırma

```
pip install -r requirements.txt
jupyter notebook
```

Ekran kartı kullanılacaksa PyTorch, karta uygun CUDA sürümüyle kurulmalıdır (<https://pytorch.org/get-started/locally/>). Deneyler PyTorch 2.11.0 (CUDA 12.8) ve NVIDIA GeForce RTX 5060 ile çalıştırılmıştır.

Defterler numara sırasıyla çalıştırılır. Defter 2, 3, 4 ve 5, `ciktilar/` klasöründe sonuç dosyası bulduğunda bitmiş deneyleri atlar ve yalnızca tabloları, testleri ve grafikleri yeniden üretir. Deneyleri baştan çalıştırmak için ilgili `sonuclar_*.csv` dosyası silinmelidir. Bu durumda en uzun süren bölüm Defter 5'tir (yukarıdaki ekran kartıyla yaklaşık 6 saat).

Rastgele tohumlar sabittir. Ekran kartındaki hesaplamalar her zaman birebir tekrarlanmadığından, baştan yapılan çalıştırmalarda küçük farklar görülebilir.

## Lisans

Kod, `LICENSE` dosyasındaki koşullarla paylaşılmaktadır. Veri setinin hakları kendi yazarlarına aittir.
