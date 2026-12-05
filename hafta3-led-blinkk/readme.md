# Hafta 1: GPIO, LED ve Buton

## Ne yaptım?
Nucleo kartında LD2 LED'ini yaktım, HAL_GPIO_WritePin ile yanıp söndürdüm ve  butonu B1 butonunu okuyup LED'i kontrol ettim.

## Nasıl çalışıyor?
Butona basınca PC13 pini GND'ye bağlanır, `HAL_GPIO_ReadPin` GPIO_PIN_RESET döndürür. Kod bunu `if` ile kontrol eder ve LD2'yi yakar.

## Nerede takıldım?
fonksiyonların syntaxlarında takıldım.

## Neler öğrendim ?
pull up - pull down nedir?
toggle ve readPim nedir?
led yakmak için hangi fonksiyon kullanılır?
