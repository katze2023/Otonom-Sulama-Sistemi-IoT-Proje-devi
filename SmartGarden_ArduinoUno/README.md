# Arduino Uno: Sensör, Karar ve Pompa Birimi

`SmartGarden_ArduinoUno.ino`, sistemin **beyni** olan Arduino Uno R3 yazılımıdır. Sensörleri okur, ölçümleri süzer, sensör arızalarını tespit eder, sulama kararını verir, röle üzerinden pompayı çalıştırır ve topladığı verileri NodeMCU'ya gönderir.

İnternet bağlantısına ihtiyaç duymaz. NodeMCU kapalı olsa bile sulama kararı vermeye devam eder.

## Gerekenler

- Kart: **Arduino Uno** (Arduino IDE'de hazır gelir)
- Kütüphaneler: **DHT sensor library** (Adafruit) ve **Adafruit Unified Sensor**. `SoftwareSerial` Arduino ile birlikte gelir.

## Pinler

| Pin | Bağlanan | Koddaki sabit |
|---|---|---|
| A1 | Yağmur sensörü (HW-028) | `PIN_RAIN_SENSOR` |
| A2 | MQ-2 gaz sensörü | `PIN_MQ2_SENSOR` |
| A3 | Toprak nem sensörü (YL-69) | `PIN_SOIL_SENSOR` |
| A4 | Su seviye sensörü (HW-038) | `PIN_WATER_LEVEL_SENSOR` |
| A5 | LDR | `PIN_LDR_SENSOR` |
| D8 | DHT11 | `PIN_DHT11` |
| D9 | Röle modülü IN | `PIN_RELAY` |
| D10 | NodeMCU D6'dan gelen veri (RX) | `PIN_SOFT_RX` |
| D11 | NodeMCU D5'e giden veri (TX), voltaj bölücü ile | `PIN_SOFT_TX` |

## Kodun katmanları

Kod, her biri tek bir işten sorumlu beş katmana ayrılmıştır. Fonksiyon adının başındaki kısaltma katmanı gösterir.

| Katman | Açılımı | Ne yapar? |
|---|---|---|
| `hal_` | Hardware Abstraction Layer | Pinleri hazırlar, analog değeri 3 kez okuyup ortalamasını alır, röleyi açıp kapatır |
| `spl_` | Sensor Processing Layer | Tüm sensörleri okur, son 8 ölçümün hareketli ortalamasını hesaplar, DHT11'i okur |
| `shl_` | System Health Layer | Her sensörün bağlı, kısa devre, donmuş ya da sağlıklı olduğunu belirler; hata maskesini oluşturur |
| `del_` | Decision Engine Layer | Sulama koşullarını değerlendirir, pompayı açar/kapatır, aşırı çalışma korumasını uygular |
| `cml_` | Communication Layer | Verileri `<...>` biçiminde pakete dönüştürüp NodeMCU'ya gönderir |
| `sys_` | System | Sistem durumunu günceller, seri porta ayrıntılı tablo yazar |

## Ana döngü (`loop`)

`delay()` kullanılmaz. Her görev `millis()` ile kendi zamanı geldiğinde çalışır, bu yüzden hiçbir görev diğerini bekletmez.

| Görev | Sıklık | Sabit | Yaptığı iş |
|---|---|---|---|
| Sensör okuma ve karar | 2 sn | `INTERVAL_SENSOR_READ` | Oku → arıza kontrolü → karar → pompa kontrolü |
| NodeMCU'ya gönderim | 5 sn | `INTERVAL_UART_SEND` | Paketi oluşturup gönderir |
| Sağlık kontrolü | 10 sn | `INTERVAL_HEALTH_CHECK` | Hata maskesini ve sistem durumunu günceller |
| Seri port tablosu | 3 sn | `INTERVAL_DEBUG_PRINT` | Değerleri ve karar gerekçesini yazdırır |

## Sulama kararı (`del_evaluate`)

Aşağıdaki koşulların **hepsi** sağlanırsa `shouldIrrigate` doğru olur ve pompa açılır:

| Koşul | Sabit | Varsayılan |
|---|---|---|
| Toprak kuru | `THRESHOLD_SOIL_DRY` | > 700 |
| Yağmur yok | `THRESHOLD_RAIN_ABSENT` | > 500 |
| Depoda su var | `THRESHOLD_WATER_OK` | > 200 |
| Hava karanlık | `THRESHOLD_LDR_NIGHT` | > 700 |
| Sıcaklık uygun | `THRESHOLD_TEMP_MIN`, `THRESHOLD_TEMP_MAX` | 10 °C ile 40 °C arası |
| Gaz tehlikesi yok | `THRESHOLD_MQ2_DANGER` | < 600 |
| Kritik sensör arızası yok | toprak, su seviyesi, DHT11 | arıza yok |
| Pompa güvenli | `PUMP_MAX_ON_TIME`, `PUMP_COOLDOWN_TIME` | 30 sn çalışma, 60 sn bekleme |

Karar verilmediğinde sebebi `decision.reason` alanına yazılır ve seri port tablosunun sonunda görünür (ör. "Toprak yeterince nemli.", "Gunduz: Buharlasma riski, ertelendi.").

Eşikleri değiştirmek için dosyanın başındaki **BÖLÜM 1** içindeki `#define` satırlarını düzenlemek yeterlidir.

## Sensör arıza tespiti (`shl_checkAnalogSensor`)

| Durum | Ne zaman? |
|---|---|
| `SENSOR_DISCONNECTED` | Değer ≤ 10 (kablo kopuk) ya da ≥ 1010 (kısa devre) |
| `SENSOR_FROZEN` | Değer 30 saniye boyunca ±5'ten fazla değişmemiş |
| `SENSOR_OK` | Diğer durumlar |

DHT11 değer döndürmezse (NaN) ya da sıcaklık −10 °C ile 80 °C aralığının dışındaysa arızalı sayılır. Toprak, su seviyesi ve DHT11 sensörlerinden biri arızalıysa sulama yapılmaz, çünkü bu üç sensör olmadan güvenli karar verilemez.

## Pompa kontrolü (`del_runPumpControl`)

1. Karar olumluysa ve acil durum yoksa röle açılır, durum `IRRIGATING` olur.
2. Pompa 30 saniyeyi aşarsa kapatılır, `overTimeProtection` devreye girer ve durum `COOLDOWN` olur.
3. 60 saniye geçince koruma kalkar ve koşullar hâlâ uygunsa pompa yeniden açılabilir.
4. Koşullardan biri bozulursa pompa hemen kapatılır ve sebebi seri porta yazılır.
5. Açılışta röle her zaman kapalı konumda başlatılır.

## Gönderilen paket (`cml_buildPacket`)

```
<ID:ARD-GW-01,PKT:00042,T:24.5,H:58.0,SOIL:752,RAIN:830,WATER:460,LDR:795,MQ2:180,PUMP:1,FAULT:0x00,STATE:MONITORING>
```

Alanların ve hata maskesi bitlerinin anlamı ana [README](../README.md#7-arduino-ile-nodemcu-arasındaki-veri-paketi) dosyasında açıklanıyor.

## Bilinen sorunlar

- Kod röleyi `HIGH` ile açıyor. Röle modülünüz `LOW` ile tetikleniyorsa pompa açılışta çalışır; `hal_setRelay` ve `hal_initPins` içindeki seviyeleri ters çevirmek gerekir.
- `SENSOR_UNSTABLE` durumu atandıktan hemen sonra `SENSOR_OK` ile eziliyor, bu yüzden ani sıçramalar yalnızca seri porta yazılıyor, durum olarak saklanmıyor.
