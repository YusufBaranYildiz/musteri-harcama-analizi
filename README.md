# Müşteri Harcama Analizi

Farklı dosya biçimlerindeki müşteri kayıtlarını Pandas ile okuyup satın alma günlüğüyle birleştiren bir veri hazırlama ve keşifsel analiz projesi. Proje, müşterileri ortak anahtarlar üzerinden eşleştirir, satın alma yapmayan kayıtları ayıklar ve en yüksek harcamayı yapan müşteriyi ürünleriyle birlikte bulur.

## Öne Çıkanlar

- CSV, tablo ve metin biçimindeki müşteri listelerini Pandas ile okuma
- Satır ve sütun dilimleme, koşullu filtreleme ve metin değerlerini standartlaştırma
- Müşteri, kimlik ve satın alma tablolarını `merge` ile birleştirme
- `groupby` ile müşteri bazında toplam harcamayı hesaplama ve en yüksek harcamalı müşterinin ürünlerini çıkarma
- Birleştirilmiş satış tablosunu CSV ve pickle biçiminde dışa aktarma

## Dosyalar

| Dosya | Açıklama |
| --- | --- |
| [musteri-harcama-analizi.ipynb](musteri-harcama-analizi.ipynb) | Veri okuma, dilimleme, filtreleme, birleştirme ve harcama özetinin tamamı |

## Veri Seti

Notebook aşağıdaki dosyaların depo kökünde bulunmasını bekler.

| Dosya | Kullanımı |
| --- | --- |
| `client_list.csv` | Virgülle ayrılmış müşteri listesi |
| `client_list.table` | Alternatif tablo biçimindeki müşteri listesi |
| `client_list.txt` | Metin biçimindeki müşteri listesi |
| `customer_id_list.csv` | Müşteri kimlik eşleştirmeleri |
| `purchase_log.csv` | Satın alma kayıtları |

Veri setleri depoya eklenmedi. Notebook çalıştırıldığında `df_out.csv` ve `df_out.p` dosyaları yeniden üretilir ve sürüm kontrolüne dahil edilmez.

## Kurulum ve Çalıştırma

```powershell
python -m pip install pandas jupyter
jupyter notebook
```

Ardından `musteri-harcama-analizi.ipynb` dosyasını açıp hücreleri sırasıyla çalıştırabilir veya GitHub üzerindeki kayıtlı çıktıları inceleyebilirsiniz.
