# Python'da Listeler

## Nerede karşılaştım?
Python'da temel programlama uygulamaları yaparken birden fazla veriyi bir arada saklamak için listelerin kullanıldığını gördüm.

## Ne öğrendim?
Listelerin birden fazla değeri tek bir değişkende saklamamızı sağladığını öğrendim. Python'da listeler köşeli parantezlerle oluşturulur. Elemanların indeksleri sıfırdan başladığı için ilk elemana [0] ile ulaşılır. Ayrıca append() metodu kullanılarak listenin sonuna yeni eleman eklenebilir.

## Örnek
```python
sayilar = [10, 20, 30]

print(sayilar[0])

sayilar.append(40)

print(sayilar)
```

Bu örnekte listenin ilk elemanı olan 10 ekrana yazdırılır. Daha sonra listeye 40 eklenir ve yeni liste [10, 20, 30, 40] olur.

## Kaynak
[Python Resmî Dokümantasyonu - Listeler](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists)
