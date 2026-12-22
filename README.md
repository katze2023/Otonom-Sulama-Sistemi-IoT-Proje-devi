# IoT Tabanlı Otonom Bahçe Sulama ve Veri Takip Sistemi

Toprak kuruduğunda, hava karardığında, yağmur yağmıyorken ve depoda su varken bitkileri kendiliğinden sulayan, ölçtüğü verileri de internetten izlenebilsin diye buluta (Firebase) gönderen bir Nesnelerin İnterneti (IoT) projesidir.

Sakarya Üniversitesi Bilgisayar Mühendisliği Bölümü, **Nesnelerin İnterneti ve Uygulamaları** dersi proje ödevi olarak Fatih Kaya tarafından hazırlanmıştır (2025).

---

## İçindekiler

1. [Proje ne yapıyor?](#1-proje-ne-yapıyor)
2. [Sistem mimarisi](#2-sistem-mimarisi)
3. [Klasör yapısı](#3-klasör-yapısı)
4. [Kullanılan donanım](#4-kullanılan-donanım)
5. [Bağlantı şeması (pinler)](#5-bağlantı-şeması-pinler)
6. [Sulama kararı nasıl veriliyor?](#6-sulama-kararı-nasıl-veriliyor)
7. [Arduino ile NodeMCU arasındaki veri paketi](#7-arduino-ile-nodemcu-arasındaki-veri-paketi)
8. [Firebase'deki veri yapısı](#8-firebasedeki-veri-yapısı)
9. [Kurulum ve çalıştırma](#9-kurulum-ve-çalıştırma)
10. [Bilinen sorunlar ve yapılacaklar](#10-bilinen-sorunlar-ve-yapılacaklar)
11. [Rapor](#11-rapor)

---

## 1. Proje ne yapıyor?

Klasik bahçe sulamada su ya gereğinden fazla verilir ya da unutulur. Bu sistem sulamayı ölçüme dayandırır:

- **Toprak nemini** ölçer, toprak kuruysa sulama gerektiğine karar verir.
- **Işık seviyesine** bakar, buharlaşma az olsun diye sulamayı akşam ya da gece yapar.
- **Yağmur sensörüne** bakar, yağmur yağıyorsa sulamaz.
- **Depodaki su seviyesine** bakar, depo boşsa pompayı çalıştırmaz (pompanın susuz çalışıp yanmasını önler).
- **Sıcaklığa** bakar, çok soğukta ya da çok sıcakta sulamaz.
- **Gaz ya da duman (MQ-2)** algılarsa pompayı hemen kapatır ve acil durum moduna geçer.
- Pompa en fazla 30 saniye çalışır, sonra 60 saniye dinlenir (aşırı çalışma koruması).
- Ölçümleri, pompa durumunu, hataları ve uyarıları **Firebase Realtime Database**'e yazar. Böylece veriler telefondan ya da bilgisayardan anlık izlenebilir.

## 2. Sistem mimarisi

Sistem iki mikrodenetleyiciden oluşan **hibrit (Master–Slave) bir mimariye** sahiptir. Bunun nedeni, NodeMCU'nun yalnızca bir analog girişi olması, projede ise beş analog sensör bulunmasıdır.

```
 ┌──────────────── Sensörler ────────────────┐
 │ DHT11  LDR  MQ-2  Yağmur  Toprak  Su Sev. │
 └───────────────────┬───────────────────────┘
                     │ analog / dijital okuma
                     ▼
        ┌────────────────────────────┐        ┌──────────┐
        │   Arduino Uno R3           │──D9───▶│  Röle    │──▶ 12V su pompası
        │   (uç birim, karar verici) │        └──────────┘
        │ - sensörleri okur, süzer   │
        │ - arızaları tespit eder    │
        │ - SULAMA KARARINI VERİR    │
        └─────────────┬──────────────┘
                      │ UART (SoftwareSerial, 9600 baud)
                      │ <ID:...,T:...,SOIL:...,PUMP:...> paketi, 5 sn'de bir
                      ▼
        ┌────────────────────────────┐
        │   NodeMCU ESP8266 V3       │
        │   (Wi-Fi ağ geçidi)        │
        │ - paketi ayrıştırır        │
        │ - uyarıları hesaplar       │
        └─────────────┬──────────────┘
                      │ Wi-Fi / HTTPS, 10 sn'de bir
                      ▼
        ┌────────────────────────────┐
        │ Firebase Realtime Database │ ──▶ web / mobil izleme
        └────────────────────────────┘
```

| IoT katmanı | Bu projedeki karşılığı |
|---|---|
| Algı katmanı | Sensörler ve Arduino Uno |
| Ağ katmanı | Arduino ile NodeMCU arasındaki seri haberleşme ve NodeMCU'nun Wi-Fi bağlantısı |
| Uygulama katmanı | Firebase Realtime Database ve izleme arayüzü |

> **Önemli:** Sulama kararını **Arduino Uno** verir. NodeMCU karar vermez ve pompaya komut göndermez, yalnızca veriyi buluta taşır. Bu sayede internet kesilse bile sulama çalışmaya devam eder.

İki kod da katmanlı yazılmıştır. Fonksiyon adlarının başındaki kısaltma hangi katmana ait olduğunu gösterir (ör. `spl_readAllSensors`, `cll_writeSensorData`). Katmanların ayrıntısı her klasörün kendi README dosyasında anlatılıyor.

## 3. Klasör yapısı

```
.
├── README.md                          ← Bu dosya
├── SmartGarden_ArduinoUno/
│   ├── SmartGarden_ArduinoUno.ino     ← Arduino Uno kodu (sensör + karar + pompa)
│   └── README.md                      ← Arduino kodunun ayrıntılı açıklaması
├── SmartGarden_NodeMCU/
│   ├── SmartGarden_NodeMCU.ino        ← NodeMCU kodu (Wi-Fi + Firebase)
│   └── README.md                      ← NodeMCU kodunun ayrıntılı açıklaması
└── docs/
    ├── Proje_Raporu.pdf               ← Ders proje raporu
    ├── README.md                      ← Raporun özeti ve kodla farkları
    └── gorseller/
        ├── akis_diyagrami.jpg         ← Sulama algoritmasının akış şeması
        ├── devre_semasi.jpg           ← Devre şeması
        └── business_model_canvas.png  ← İş modeli kanvası
```

Arduino IDE, bir `.ino` dosyasının kendi adını taşıyan klasörde durmasını ister. Bu yüzden her kartın ayrı bir klasörü var; klasördeki `.ino` dosyasını doğrudan açabilirsiniz.

## 4. Kullanılan donanım

| Bileşen | Görevi |
|---|---|
| Arduino Uno R3 | Sensörleri okur, sulama kararını verir, röleyi sürer |
| NodeMCU ESP8266 V3 | Wi-Fi'ye bağlanır, veriyi Firebase'e gönderir |
| DHT11 | Ortam sıcaklığı ve nemi |
| YL-69 toprak nem sensörü | Toprağın kuru ya da ıslak olduğunu ölçer (değer büyüdükçe toprak daha kurudur) |
| HW-028 yağmur sensörü | Yağmur damlası algılar (değer büyüdükçe panel daha kurudur) |
| HW-038 su seviye sensörü | Depoda su olup olmadığını ölçer |
| LDR ve direnç | Ortam ışığı (değer büyüdükçe ortam daha karanlıktır) |
| MQ-2 | Yanıcı gaz ve duman algılar |
| 5V röle modülü | Pompayı açıp kapatır |
| 12V mini dalgıç pompa | Depodaki suyu bitkiye basar |
| 10 kΩ ve 20 kΩ direnç | Arduino'nun 5V'luk TX sinyalini NodeMCU için 3.3V'a düşüren voltaj bölücü |
| 9V pil, 12V adaptör, breadboard, kablolar | Besleme ve bağlantı |

Bileşenlerin teknik özellikleri ve maliyet tablosu raporda (`docs/Proje_Raporu.pdf`) yer alıyor.

## 5. Bağlantı şeması (pinler)

![Devre şeması](docs/gorseller/devre_semasi.jpg)

Aşağıdaki pin atamaları kodun kendisinden alınmıştır.

**Arduino Uno**

| Arduino pini | Bağlanan |
|---|---|
| A1 | Yağmur sensörü analog çıkışı (AO) |
| A2 | MQ-2 analog çıkışı (AO) |
| A3 | Toprak nem sensörü analog çıkışı (AO) |
| A4 | Su seviye sensörü sinyal ucu (S) |
| A5 | LDR (bir direnç ile gerilim bölücü olarak) |
| D8 | DHT11 veri ucu |
| D9 | Röle modülü IN |
| D10 (RX) | NodeMCU **D6** (TX), doğrudan |
| D11 (TX) | NodeMCU **D5** (RX), **10 kΩ + 20 kΩ voltaj bölücü üzerinden** |
| 5V / GND | Sensörlerin beslemesi |

**NodeMCU ESP8266**

| NodeMCU pini | Bağlanan |
|---|---|
| D5 (GPIO14) | Arduino D11'den gelen veri (bölücünün orta noktası) |
| D6 (GPIO12) | Arduino D10'a giden veri |
| D4 (GPIO2) | Kart üzerindeki mavi LED (Wi-Fi durum göstergesi) |
| GND | **Arduino'nun GND'si ile ortak olmalı** |

**Voltaj bölücü:** NodeMCU'nun pinleri 3.3V ile çalışır, Arduino ise 5V sinyal verir. Arduino D11 → 10 kΩ → NodeMCU D5 bağlanır, aynı noktadan 20 kΩ ile GND'ye gidilir. Böylece NodeMCU'ya 5V × 20/(10+20) ≈ 3.3V ulaşır. Bölücü olmadan NodeMCU'nun pini zarar görebilir.

**Pompa:** 12V pompa, röle modülünün **COM** ve **NO** (normalde açık) uçları üzerinden 12V adaptöre bağlanır. Röle tetiklenmediğinde pompa kapalı kalır.

## 6. Sulama kararı nasıl veriliyor?

![Akış diyagramı](docs/gorseller/akis_diyagrami.jpg)

Arduino 2 saniyede bir sensörleri okur, son 8 ölçümün ortalamasını alır (hareketli ortalama filtresi) ve aşağıdaki **sekiz koşulun hepsi** sağlanırsa pompayı açar:

| # | Koşul | Koddaki sabit | Anlamı |
|---|---|---|---|
| 1 | Toprak nemi > 700 | `THRESHOLD_SOIL_DRY` | Toprak kuru |
| 2 | Yağmur sensörü > 500 | `THRESHOLD_RAIN_ABSENT` | Yağmur yağmıyor |
| 3 | Su seviyesi > 200 | `THRESHOLD_WATER_OK` | Depoda su var |
| 4 | LDR > 700 | `THRESHOLD_LDR_NIGHT` | Akşam ya da gece |
| 5 | 10 °C < sıcaklık < 40 °C | `THRESHOLD_TEMP_MIN`, `THRESHOLD_TEMP_MAX` | Sulamaya uygun sıcaklık |
| 6 | Kritik sensör arızası yok | toprak, su seviyesi ve DHT11 | Ölçümlere güvenilebilir |
| 7 | MQ-2 < 600 | `THRESHOLD_MQ2_DANGER` | Gaz ya da duman tehlikesi yok |
| 8 | Pompa güvenli | 30 sn çalışma, 60 sn bekleme | Pompa aşırı çalışmıyor |

- Koşullardan biri bozulduğu anda pompa kapanır ve nedeni seri porta yazılır (ör. "Yagmur algilandi.").
- MQ-2 değeri 600'ü geçerse sistem **EMERGENCY** (acil durum) moduna geçer ve pompa hemen kapanır.
- Pompa 30 saniyeden uzun açık kalırsa kapatılır ve 60 saniye bekletilir (**COOLDOWN**).

**Sistem durumları:** `INIT` (açılış) → `MONITORING` (izleme) → `IRRIGATING` (sulama) → `COOLDOWN` (pompa dinleniyor). Bunlara ek olarak `FAULT` (kritik sensör arızası) ve `EMERGENCY` (gaz alarmı) durumları var.

Analog sensörler 0–1023 arasında değer verir. Eşikler kullanılan sensöre ve ortama göre değişebilir; kendi düzeneğinizde seri port çıktısına bakarak ayarlamanız önerilir.

## 7. Arduino ile NodeMCU arasındaki veri paketi

Arduino 5 saniyede bir şu biçimde tek satırlık bir paket gönderir:

```
<ID:ARD-GW-01,PKT:00042,T:24.5,H:58.0,SOIL:752,RAIN:830,WATER:460,LDR:795,MQ2:180,PUMP:1,FAULT:0x00,STATE:MONITORING>
```

| Alan | Anlamı |
|---|---|
| `ID` | Gönderen cihazın kimliği |
| `PKT` | Paket sıra numarası |
| `T`, `H` | Sıcaklık (°C) ve nem (%) |
| `SOIL`, `RAIN`, `WATER`, `LDR`, `MQ2` | Filtrelenmiş analog değerler (0–1023) |
| `PUMP` | Pompa açık mı (1 ya da 0) |
| `FAULT` | Hata maskesi (aşağıdaki tablo) |
| `STATE` | Sistem durumu |

`<` paketin başını, `>` sonunu gösterir. NodeMCU yarım kalan paketleri bu işaretler sayesinde atar.

**Hata maskesi (`FAULT`) bitleri**

| Bit | Değer | Anlamı |
|---|---|---|
| 0 | `0x01` | Toprak nem sensörü arızası |
| 1 | `0x02` | Yağmur sensörü arızası |
| 2 | `0x04` | Su seviye sensörü arızası |
| 3 | `0x08` | LDR arızası |
| 4 | `0x10` | MQ-2 arızası |
| 5 | `0x20` | DHT11 arızası |
| 6 | `0x40` | Pompa aşırı çalışma koruması devrede |
| 7 | `0x80` | Kritik gaz seviyesi |

Bir analog sensör şu durumlarda "arızalı" sayılır: değeri 10'un altındaysa (bağlı değil), 1010'un üstündeyse (kısa devre) ya da 30 saniye boyunca neredeyse hiç değişmiyorsa (donmuş).

## 8. Firebase'deki veri yapısı

NodeMCU 10 saniyede bir şu düğümlere yazar:

```
garden/
├── sensors/   temperature, humidity, soilMoisture, rainSensor, waterLevel,
│              ldr, mq2, packetID, deviceID, timestamp
├── pump/      active, systemState, faultMask, faultCount, timestamp
├── system/    status, nodeID, firmwareVersion, wifiSSID, wifiRSSI, uptimeSeconds,
│              totalPackets, failedPackets, firebaseWrites, successRate, freeHeap, timestamp
├── alerts/    gasAlert, waterLowAlert, sensorFaultAlert, wifiLostAlert, anyAlert, timestamp
└── history/   {otomatik-id}/ temperature, humidity, soilMoisture, waterLevel,
                              pumpActive, faultMask, state, timestamp
```

`timestamp` gerçek saat değildir, NodeMCU açıldığından bu yana geçen saniyeyi gösterir. `history` düğümüne her yazmada yeni bir kayıt eklenir.

## 9. Kurulum ve çalıştırma

### 9.1 Gerekenler

- [Arduino IDE 2.x](https://www.arduino.cc/en/software)
- **ESP8266 kart paketi:** Arduino IDE'de *File → Preferences → Additional boards manager URLs* alanına
  `http://arduino.esp8266.com/stable/package_esp8266com_index.json` ekleyin, ardından *Boards Manager*'dan **esp8266** paketini kurun.
- Kütüphaneler (*Library Manager*'dan):
  - **DHT sensor library** (Adafruit) ve onun istediği **Adafruit Unified Sensor**: Arduino Uno için
  - **Firebase ESP8266 Client** (Mobizt): NodeMCU için
  - **ArduinoJson**: NodeMCU kodunda `#include` edildiği için kurulu olmalı

### 9.2 Firebase'i hazırlama

1. [Firebase Console](https://console.firebase.google.com/)'da yeni bir proje açın.
2. *Build → Realtime Database* bölümünden bir veritabanı oluşturun.
3. Veritabanı adresini kopyalayın (ör. `proje-adi-default-rtdb.firebaseio.com`, başında `https://` olmadan).
4. *Project Settings → Service accounts → Database secrets* bölümünden gizli anahtarı alın.

### 9.3 NodeMCU'yu yükleme

1. `SmartGarden_NodeMCU/SmartGarden_NodeMCU.ino` dosyasını açın.
2. Dosyanın başındaki şu dört satırı kendi bilgilerinizle doldurun:
   ```cpp
   #define WIFI_SSID      "WIFI_ADINIZ"
   #define WIFI_PASSWORD  "WIFI_SIFRENIZ"
   #define FIREBASE_HOST  "PROJE_ADINIZ-default-rtdb.firebaseio.com"
   #define FIREBASE_AUTH  "FIREBASE_DATABASE_SECRET_KEY"
   ```
3. *Tools → Board* menüsünden **NodeMCU 1.0 (ESP-12E Module)** kartını ve doğru portu seçip yükleyin.

> ⚠️ Gerçek Wi-Fi şifrenizi ve Firebase anahtarınızı girdiğiniz dosyayı **GitHub'a göndermeyin**. Depo herkese açık olduğu için bu bilgileri herkes görebilir. Depodaki dosyada yalnızca yer tutucu değerler bulunuyor.

### 9.4 Arduino Uno'yu yükleme

1. `SmartGarden_ArduinoUno/SmartGarden_ArduinoUno.ino` dosyasını açın.
2. *Tools → Board* menüsünden **Arduino Uno** kartını seçip yükleyin.

Yükleme sırasında D10 ve D11 kablolarını çıkarmanız gerekmez. NodeMCU ile haberleşme SoftwareSerial üzerinden yapıldığı için USB'nin kullandığı seri port boş kalır.

### 9.5 Çalıştığını kontrol etme

- İki kartı da çalıştırın ve her birinin *Serial Monitor*'ünü **9600 baud** ile açın.
- Arduino tarafında 3 saniyede bir sensör değerlerini, sulama koşullarını ve karar gerekçesini gösteren bir tablo görürsünüz.
- NodeMCU tarafında `[CPL] Paket ayrıştırıldı` ve `[CLL] Sensör verisi Firebase'e yazıldı.` satırları görünmelidir.
- Firebase Console'da `garden` düğümünün dolduğunu kontrol edin.
- NodeMCU'daki mavi LED Wi-Fi'ye bağlanınca 3 kez, her başarılı Firebase yazmasında da 1 kez yanıp söner.

## 10. Bilinen sorunlar ve yapılacaklar

Kod incelenirken fark edilen ama **henüz düzeltilmemiş** noktalar. Bunlar kodun davranışını değiştireceği için ayrıca karar verilecek:

1. **NodeMCU sıcaklığı yanlış okuyor.** `cpl_extractField` fonksiyonu `"T:"` anahtarını metnin başından arar. Paketteki ilk `"T:"` ise `PKT:` alanının içindedir, bu yüzden Firebase'e sıcaklık yerine paket numarası yazılır. Çözüm: anahtarı alan sınırıyla birlikte (`",T:"` gibi) aramak.
2. **Wi-Fi'ye bağlanırken LED yanıp sönmüyor.** LED ters mantıkla (LOW = açık) çalıştığı için `hal_setLED(!digitalRead(PIN_STATUS_LED))` satırı durumu değiştirmez. Doğrusu `hal_setLED(digitalRead(PIN_STATUS_LED))`.
3. **Pompa aşırı çalışma uyarısı buluta gitmiyor.** Arduino `0x40` bitini gönderiyor, ancak NodeMCU'daki `pumpOvertimeAlert` alanı hiç hesaplanmıyor ve `alerts` düğümüne yazılmıyor.
4. **Röle tetikleme yönü kontrol edilmeli.** Kod röleyi `HIGH` ile açıyor. Kullanılan röle modülü `LOW` ile tetikleniyorsa pompa açılışta çalışmaya başlar. Böyle bir modülde `hal_setRelay` ve `hal_initPins` içindeki seviyeler ters çevrilmelidir.
5. **"Kararsız sensör" durumu hiç bildirilmiyor.** `shl_checkAnalogSensor` içinde `SENSOR_UNSTABLE` atandıktan hemen sonra durum `SENSOR_OK` ile eziliyor.
6. **Geçmiş kayıtları sınırsız büyüyor.** `history` düğümüne 10 saniyede bir kayıt eklendiği için günde yaklaşık 8.640 kayıt birikir. Firebase'in ücretsiz planında depolama sınırlı olduğundan eski kayıtları silmek ya da yazma aralığını uzatmak önerilir.
7. **Kimlik bilgileri kodun içinde.** Wi-Fi ve Firebase bilgileri ayrı bir `secrets.h` dosyasına taşınıp `.gitignore`'a eklenirse gerçek bilgilerin yanlışlıkla yüklenmesi önlenir.

## 11. Rapor

Projenin teorik altyapısı, bileşenlerin teknik özellikleri, iş modeli kanvası, büyük veri senaryosu ve maliyet analizi [`docs/Proje_Raporu.pdf`](docs/Proje_Raporu.pdf) dosyasında yer alıyor. Raporun özeti ve raporla kod arasındaki farklar için [`docs/README.md`](docs/README.md) dosyasına bakın.
