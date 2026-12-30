# Son nakarat

Tarayıcıda çalışan, üç boyutlu ve sesli bir arcade oyunu. Hayali müzisyen Elan, yasaklı bir dilde şarkı söylerken salon ikiye bölünür. Oyuncu tarafını seçer.

- **Koru:** Tepsiyle uçan çatal, bıçak ve kaşıkları yakala, gülleri geçir.
- **Fırlat:** Hoparlörleri, mikrofonu ve spotları vurup sahneyi sustur. Garsonlar alçaktan gelen parçaları keser. Müzisyenin kendisi hedef değildir.

## Çalıştırma

`index.html` dosyasını tarayıcıda aç. Kurulum gerekmez. Three.js r128 ve yazı tipleri internetten yüklenir.

## Kontroller

| | Dokunmatik | Fare | Klavye |
|---|---|---|---|
| Koru | Sürükle | Hareket ettir | Ok tuşları |
| Fırlat | Sürükle, bırak | Nişan al, tıkla | Ok tuşları, boşluk |

Esc oyunu durdurur.

## Teknik

- Tek dosya: HTML, CSS ve JavaScript.
- Grafikler Three.js ile kodda üretilir, dış model veya görsel yoktur.
- Müzik ve ses efektleri Web Audio ile kodda üretilir. Beste özgündür.

Bütün kişiler hayal ürünüdür.
