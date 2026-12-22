# Dokümanlar

Bu klasörde projenin ders raporu ve rapordan alınan görseller bulunur.

| Dosya | İçerik |
|---|---|
| `Proje_Raporu.pdf` | Nesnelerin İnterneti dersi proje raporu: "Nesnelerin İnterneti Tabanlı Otomatik Bahçe Sulama ve Veri Takip Sistemi Tasarımı" |
| `gorseller/akis_diyagrami.jpg` | Sulama algoritmasının akış şeması (raporun 3. bölümü) |
| `gorseller/devre_semasi.jpg` | Devre şeması (raporun 4. bölümü) |
| `gorseller/business_model_canvas.png` | İş modeli kanvası (raporun 5. bölümü) |

## Raporun bölümleri

1. **Projenin tanımı:** Suyun verimsiz kullanımı sorunu ve NodeMCU ile Arduino Uno'nun birlikte kullanılma gerekçesi.
2. **Teorik altyapı:** IoT katmanları (algı, ağ, uygulama) ile NodeMCU, Arduino Uno, DHT11, LDR, MQ-2, yağmur, toprak nem ve su seviye sensörlerinin, röle ile pompanın teknik özellikleri.
3. **Akış diyagramı:** Sulama için gereken koşullar.
4. **Devre şeması.**
5. **Business Model Canvas.**
6. **Büyük veri senaryosu:** Sistemin binlerce noktada kullanılması halinde Hadoop, MongoDB ve Kafka ile çevresel veri analizi, su tüketimi analizi ve gerçek zamanlı anomali tespiti.
7. **Maliyet analizi.**
8. **Sonuç ve öneriler, kaynakça.**

## Rapor ile güncel kod arasındaki farklar

Depodaki kod ile rapor arasında şu farklar var. Sistemin nasıl çalıştığını anlamak için **geçerli olan koddur**.

| Konu | Raporda | Güncel kodda |
|---|---|---|
| Sulama kararını veren kart | NodeMCU (özet bölümü) | Arduino Uno |
| Veri paketi biçimi | `Sıcaklık\|Nem\|Işık\|...` | `<ID:...,T:...,SOIL:...,...>` |
| Gaz alarmı eşiği | > 800 (akış diyagramı) | > 600 |
| Sıcaklık koşulu | < 45 °C (akış diyagramı) | 10 °C ile 40 °C arası |
| Döngü süresi | 5 saniye bekleme | Sensör okuma 2 sn, NodeMCU'ya gönderim 5 sn, Firebase'e yazma 10 sn |
| Pompa koruması | Yok | En fazla 30 sn çalışma, ardından 60 sn bekleme |
| Sensör arıza tespiti | Yok | Bağlı değil, kısa devre ve donmuş sensör tespiti |

Toprak nemi (700), ışık (700), yağmur (500) ve su seviyesi (200) eşikleri raporla kodda aynıdır.

## Raporda düzeltilebilecek noktalar

- **Maliyet toplamı:** Tablodaki kalemlerin toplamı 1.155 TL, tabloda ise 1.200 TL yazıyor. Metindeki "20.000 TL – 40.000 TL" ifadesi işçilik ve kurulum dahil tahmin olarak verilmiş, tabloyla karıştırılmaması için ayrıca belirtilebilir.
- **Sensör kodu:** Maliyet tablosunda su seviye sensörü "HW-028" olarak geçiyor. Bölüm 2.2.6'da HW-028 yağmur sensörü, bölüm 2.2.8'de su seviye sensörü HW-038. Tabloda yağmur sensörü kalemi de yok.
- **Kart açıklaması:** Raporun 2.2.1 bölümünde UART için D1 ve D2 pinleri anılıyor; kodda NodeMCU ile Arduino arasındaki haberleşme D5 ve D6 pinleri üzerinden yapılıyor.
