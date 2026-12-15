# BOZ213m02u03L06: 3.4.10 LAB Üçgen

## Açıklama (Description)

Bu projede önceki LAB'da oluşturulan Point sınıfı
kullanılarak Triangle sınıfı oluşturulmuştur.
Üç noktadan meydana gelen üçgenin çevresi hesaplanmıştır.

## 1. Proje ne yapıyor?

Üç farklı noktanın koordinatlarını kullanarak
üçgenin kenar uzunluklarını ve çevresini hesaplıyor.

## 2. Proje neden faydalıdır?

Nesne tabanlı programlama, sınıfların birlikte
kullanılması, nesnelerin listelerde saklanması
ve matematiksel hesaplamaların öğrenilmesini sağlar.

## 3. Projede hangi yapılar kullanılmıştır?

- import math: Matematik modülünü programa dahil eder.
- class: Sınıf oluşturmak için kullanılır.
- Point: Düzlem üzerindeki noktaları temsil eden sınıftır.
- Triangle: Üçgeni temsil eden sınıftır.
- self: Nesnenin kendi özelliklerine ve metotlarına erişir.
- __init__(): Nesnenin başlangıç değerlerini belirler.
- __x ve __y: Koordinatları saklayan gizli özelliklerdir.
- __vertices: Üçgenin köşelerini saklayan gizli listedir.
- float(): Değerleri ondalıklı sayı türüne dönüştürür.
- getx(): Noktanın x koordinatını döndürür.
- gety(): Noktanın y koordinatını döndürür.
- math.hypot(): Hipotenüs uzunluğunu hesaplar.
- distance_from_xy(): İki nokta arasındaki mesafeyi hesaplar.
- distance_from_point(): İki Point nesnesi arasındaki
  mesafeyi hesaplar.
- perimeter(): Üçgenin çevresini hesaplar.
- Composition: Bir sınıfın başka bir sınıfa ait
  nesneleri kendi içerisinde kullanmasını sağlar.
- for: Kenar uzunluklarının sırayla hesaplanmasını sağlar.
- range(): Döngünün tekrar sayısını belirler.
- %: Bölme işleminden kalan değeri hesaplar.
- +=: Hesaplanan değeri mevcut değere ekler.
- return: Metodun sonucunu döndürür.
- print(): Sonucu ekrana yazdırır.

## 4. Proje nasıl çalışır?

Point sınıfı kullanılarak üç farklı nokta oluşturulur.
Bu noktalar Triangle sınıfına parametre olarak gönderilir
ve gizli bir liste içerisinde saklanır.

perimeter() metodu for döngüsü kullanarak üçgenin
kenar uzunluklarını hesaplar.

Mod alma işlemi sayesinde son nokta ile ilk nokta
arasındaki mesafe de hesaplanır.

Hesaplanan üç kenar uzunluğu toplanarak üçgenin
çevresi bulunur ve ekrana yazdırılır.

## 5. Proje nasıl çalıştırılır?

Python ortamında kod çalıştırılır.
Kullanıcıdan herhangi bir veri alınmaz.
math modülü Python'un standart kütüphanesinde
bulunduğu için ek kurulum gerektirmez.

Beklenen çıktı:

3.414213562373095

## 6. Kullanıcılar nereden yardım alabilir?

Python dokümantasyonundan ve ders materyallerinden
yardım alabilirler.

## 7. Projeyi kim geliştirdi?

Nesne Tabanlı Programlama dersi kapsamında
geliştirilmiştir.

## Lisans (License)

Bu proje MIT lisansı altında lisanslanmıştır.
