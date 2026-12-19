# İkilik Sayıyı Onluk Sisteme Çevirme

## Nerede karşılaştım?
Bu öğrenme notunu hazırlarken bilgisayar mühendisliğine giriş dersindeki sayı sistemleri konusuna baktım. İkilik bir sayının onluk karşılığını nasıl bulacağımı bir örnek üzerinden inceledim.

## Ne öğrendim?
En sağdaki basamağın değeri 1. Sola doğru ilerledikçe bu değer her adımda iki katına çıkıyor: 1, 2, 4, 8 diye devam ediyor. Sayının onluk karşılığını bulmak için rakamı 1 olan basamakların değerlerini topluyorum. Rakamı 0 olan basamaklar toplama katkı yapmıyor.

## Örnek
```
101101 ( 2 tabanında )
= 1 x 32 + 0 x 16 + 1 x 8 + 1 x 4 + 0 x 2 + 1 x 1 
= 32 + 8 + 4 + 1
= 45 ( 10 tabanında)
```

## Kaynak
[Khan Academy: Binary numbers](https://www.khanacademy.org/a/bits-and-binary)
