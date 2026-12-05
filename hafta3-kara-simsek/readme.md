# Hafta 3 (Bölüm 2) - 6 LED Kara Şimşek Uygulaması

STM32 Nucleo-F401RE ve breadboard kullanarak 6 adet LED ile simetrik Kara Şimşek animasyonu uygulaması.

## Öğrendiğim Kavramlar
* **Breadboard İç Yapısı:** Ortak `GND` (-) şeridi ile birbirinden bağımsız 5'li harfli satırların (`a-e`, `f-j`) devre kurulumunda kullanımı.(tam olarak anlamadım)
* **Direnç ve Kutup Mantığı:** LED'lerin akım sınırlaması için seri direnç bağlanması; uzun bacağın (`+` anot) sinyal pinine, kısa bacağın (`-` katot) ortak `GND` hattına bağlanması.
* **C Dizileri (Arrays):** Birden fazla GPIO pinini `uint16_t ledler[6]` dizisinde toplayarak indeks üzerinden yönetme.
* **Simetrik Döngü Mantığı:** İleri (`0 -> 5`) ve geri (`4 -> 1`) `for` döngü sınırlarını uç LED'lerde çift yanma (bekleme) olmayacak şekilde kurgulama.
* **Donanım–Yazılım Eşleşmesi:** Breadboard üzerindeki fiziksel LED sırası ile dizideki pin sırasının (`PB4`, `PB5`, `PB6`, `PB8`, `PB9`, `PB10`) birebir örtüşmesi.(zorlandığım kısım burasıydı)

## kodu anlamaya çalıştım sonrasında kendim yakıp çalıştırmaya başladım ilk fiziksel ledi bu projede yaktım.
