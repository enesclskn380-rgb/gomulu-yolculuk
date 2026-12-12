
# Dış Kesme (EXTI) ile Hız Kontrollü Kara Şimşek

STM32 Nucleo-F401RE geliştirme kartı üzerinde **External Interrupt (EXTI)** ve yazılım kullanarak 4 LED'li Kara Şimşek animasyonunun hızını kesintisiz değiştiren gömülü sistem uygulaması.

## Donanım ve Pin Bağlantıları
- **LED Çıkışları (`GPIO_Output`):** `PA0`, `PA1`, `PA4`, `PA6`
- **Kesme Butonu (`GPIO_EXTI13`):** `PC13` (Nucleo üzerindeki dahili mavi kullanıcı butonu, *Falling Edge* tetiklemeli)

## Çalışma Mantığı
- Ana döngü (`while(1)`) `PA0 -> PA1 -> PA4 -> PA6` pinleri arasında Kara Şimşek akışını yürütür.
- `PC13` butonuna basıldığında donanım kesmesi tetiklenir ve `HAL_GPIO_EXTI_Callback()` fonksiyonu çalışır.
- `HAL_GetTick()` tabanlı `200 ms` yazılımsal debounce filtresi buton arkını (bouncing) engeller.
- Her geçerli basışta LED geçiş süresi sırasıyla **500 ms -> 250 ms -> 150 ms** olarak güncellenir.
- 
- ## Öğrendiklerim
- **Polling vs. Interrupt (EXTI):** `HAL_Delay()` gibi bloklayıcı gecikmeler sırasında ana döngü (`while(1)`) duraklasa bile donanım kesmelerinin (EXTI) butona basıldığı an milisaniyeler içinde tepki verebildiğini öğrendim.
- **CubeMX Pin ve NVIC Yapılandırması:** Bir pini `GPIO_EXTI` olarak atamanın tek başına yeterli olmadığını, **NVIC** üzerinden ilgili hattın (`EXTI line[15:10]`) etkinleştirilmesi (*Enabled*) ve tetikleme kenarının (*Falling Edge*) seçilmesi gerektiğini kavradım.
- **`volatile` Anahtar Kelimesi:** Hem ana döngüde okunan hem de kesme fonksiyonu (`ISR`) içinde değeri güncellenen global değişkenlerin derleyici optimizasyonu yüzünden önbelleğe alınmaması için `volatile` tanımlanması gerektiğini öğrendim.
- **Yazılımsal Debounce (Buton Arkı Önleme):** Mekanik butonlardaki fiziksel kontak titreşimlerinin tek basışta birden fazla kesme üretmesini engellemek için `HAL_GetTick()` ile zaman farkı (`200 ms`) kontrolü kurmayı uyguladım.
