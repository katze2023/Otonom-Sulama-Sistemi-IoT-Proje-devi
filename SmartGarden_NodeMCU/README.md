# NodeMCU ESP8266: Wi-Fi Ağ Geçidi

`SmartGarden_NodeMCU.ino`, Arduino Uno'dan gelen verileri **internete taşıyan** NodeMCU ESP8266 V3 yazılımıdır. Seri hattan gelen paketi ayrıştırır, uyarıları hesaplar ve sonuçları 10 saniyede bir Firebase Realtime Database'e yazar.

NodeMCU sulama kararı vermez ve pompaya komut göndermez. Wi-Fi bağlantısı kurulamazsa çevrimdışı modda çalışmaya devam eder ve bağlantıyı 30 saniyede bir yeniden dener.

## Gerekenler

- Kart: **NodeMCU 1.0 (ESP-12E Module)**. Arduino IDE'ye **esp8266** kart paketinin kurulu olması gerekir.
- Kütüphaneler:
  - **Firebase ESP8266 Client** (Mobizt), `FirebaseESP8266.h` bu kütüphaneden gelir
  - **ArduinoJson**, kodda `#include` edildiği için kurulu olmalı
  - `ESP8266WiFi` ve `SoftwareSerial` kart paketiyle gelir

## Yapılandırma

Yüklemeden önce dosyanın başındaki **BÖLÜM 1** içinde şu dört satırı doldurun:

| Sabit | Ne yazılacak? |
|---|---|
| `WIFI_SSID` | Wi-Fi ağınızın adı |
| `WIFI_PASSWORD` | Wi-Fi şifresi |
| `FIREBASE_HOST` | Realtime Database adresi, başında `https://` olmadan (ör. `proje-adi-default-rtdb.firebaseio.com`) |
| `FIREBASE_AUTH` | *Project Settings → Service accounts → Database secrets* bölümündeki gizli anahtar |

> ⚠️ Gerçek bilgileri girdiğiniz dosyayı GitHub'a göndermeyin. Depo herkese açık.

## Pinler

| Pin | Bağlanan | Koddaki sabit |
|---|---|---|
| D5 (GPIO14) | Arduino D11'den gelen veri, **voltaj bölücü üzerinden** | `PIN_SOFT_RX` |
| D6 (GPIO12) | Arduino D10'a giden veri | `PIN_SOFT_TX` |
| D4 (GPIO2) | Kart üzerindeki LED (LOW = yanar) | `PIN_STATUS_LED` |
| GND | Arduino GND'si ile ortak | |

## Kodun katmanları

| Katman | Açılımı | Ne yapar? |
|---|---|---|
| `hal_` | Hardware Abstraction Layer | Durum LED'ini yakar, söndürür ve yanıp söndürür |
| `net_` | Network Layer | Wi-Fi'ye 20 sn zaman aşımıyla bağlanır, Firebase'i başlatıp test yazması yapar, kopan bağlantıyı yeniden kurar |
| `cpl_` | Communication Parse Layer | Seri hattı karakter karakter okur, `<` ile `>` arasındaki paketi ayrıştırır |
| `cll_` | Cloud Layer | Verileri Firebase'deki ilgili düğümlere yazar, uyarıları hesaplar |
| `shl_` | System Health Layer | Çalışma süresini ve paket başarı oranını hesaplar |
| `dbg_` / `utl_` | Debug / Utility | Seri port çıktıları ve yardımcı dönüşümler |

## Ana döngü (`loop`)

`millis()` tabanlıdır; görevler birbirini bekletmez.

| Görev | Sıklık | Sabit | Yaptığı iş |
|---|---|---|---|
| Seri hattı okuma | Her turda | | Tam paket geldiyse ayrıştırır ve uyarıları değerlendirir |
| Firebase'e yazma | 10 sn | `INTERVAL_FIREBASE` | Geçerli paket varsa ve Wi-Fi bağlıysa tüm düğümleri yazar |
| Wi-Fi kontrolü | 30 sn | `INTERVAL_WIFI_CHECK` | Bağlantı koptuysa yeniden bağlanır |
| Seri port çıktısı | 5 sn | `INTERVAL_DEBUG` | Sistem durumunu yazdırır |

## Paket ayrıştırma (`cpl_readUART`, `cpl_parsePacket`)

1. `<` karakteri gelince yeni paket başlar, `>` gelince paket tamamlanır.
2. Tampon 250 karakteri geçerse paket bozuk sayılıp atılır.
3. Her alan, metinde `ANAHTAR:` aranıp bir sonraki virgüle kadar okunarak çıkarılır.
4. `FAULT` alanı onaltılık (hex) sayı olarak çözülür.
5. `T:` ve `SOIL:` alanları yoksa paket eksik sayılır.

## Uyarılar (`cll_evaluateAlerts`)

| Uyarı | Ne zaman? |
|---|---|
| `gasAlert` | Hata maskesinde `0x80` biti varsa (Arduino kritik gaz bildirdiyse) |
| `waterLowAlert` | Su seviyesi 200'ün altındaysa |
| `sensorFaultAlert` | Hata maskesinin ilk 6 bitinden biri varsa (`0x3F`) |
| `pumpOvertimeAlert` | Hata maskesinde `0x40` biti varsa (pompa aşırı çalışma koruması devrede) |
| `wifiLostAlert` | Wi-Fi bağlantısı koptuysa |

## Firebase'e yazılanlar

| Düğüm | İçerik | Yazma biçimi |
|---|---|---|
| `/garden/sensors` | Son sensör değerleri | Güncelleme (üzerine yazar) |
| `/garden/pump` | Pompa durumu, sistem durumu, hata maskesi | Güncelleme |
| `/garden/system` | Wi-Fi gücü, çalışma süresi, paket sayıları, boş bellek | Güncelleme |
| `/garden/alerts` | Uyarı bayrakları | Güncelleme |
| `/garden/history` | Zaman damgalı geçmiş kaydı | Her seferinde yeni kayıt ekler |

`timestamp` alanları gerçek saat değildir, NodeMCU açıldığından beri geçen saniyeyi gösterir.

## Durum LED'i

- Wi-Fi'ye bağlanmaya çalışırken yarım saniyede bir yanıp söner.
- Wi-Fi bağlantısı kurulunca 3 kez yanıp söner.
- Her başarılı Firebase yazmasında 1 kez yanıp söner.

## Düzeltilenler

- **Sıcaklık okuma:** Anahtar artık yalnızca alan başında aranıyor. Önceden `"T:"` önce `PKT:` alanının içinde bulunduğu için `temperature` alanına paket numarası yazılıyordu.
- **Bağlanırken LED:** `hal_setLED(digitalRead(PIN_STATUS_LED))` ile LED Wi-Fi'ye bağlanırken yarım saniyede bir yanıp sönüyor.
- **Pompa uyarısı:** `pumpOvertimeAlert` hesaplanıyor, seri porta yazılıyor ve Firebase'e gönderiliyor.

## Bilinen sorunlar

- **`history` sınırsız büyüyor.** 10 saniyede bir kayıt eklendiği için günde yaklaşık 8.640 kayıt birikir.
- `ArduinoJson.h` dahil ediliyor ama kullanılmıyor (JSON için kütüphanenin kendi `FirebaseJson` sınıfı kullanılıyor).
