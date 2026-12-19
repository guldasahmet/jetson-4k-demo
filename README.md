# Jetson AGX Orin • 4K canlı görüntü işleme

**3840 × 2160** görüntüyü küçültmeden işleyen ve sonucu WebRTC üzerinden tarayıcıya ileten bir uygulama geliştirdim. Amacım, yayın açıkken saniyede 30 kareyi korumaktı.

![WebRTC yayınında sahilden bir kare ve uygulama sayaçları](docs/assets/playback.jpg)

*Demo kaydından bir kare. Uygulamanın işlediği görüntü 4K, ekran kaydı 1080p. README önizlemesi web için küçültüldü.*

## Ölçümler

| Ortam | İşleme hızı | Atlanan kare | Ortalama güç |
| --- | ---: | ---: | ---: |
| JetPack 6.2 | 30 FPS | 0 | 27,27 W |
| JetPack 7.2.2 | 30 FPS | 0 | 28,59 W |

Her iki testte de yayın iki dakika açıktı. Tablodaki güç, izlenen üç güç hattının ortalamasını ifade eder. Bellek beslemesi (VDDQ) bu toplama dahil değildir. Ekrandaki anlık güç değeri test ortalamasından farklı olabilir.

Kare hızı cihaz üzerindeki işleme hızıdır. Kameradan tarayıcıya kadar geçen süre bu deneyde ölçülmedi.

---

[Ahmet Güldaş](https://github.com/guldasahmet) · Spikedge staj çalışması, 2026. Bu depo yalnızca sonuçları ve demo görüntülerini içerir. Kaynak kod ve iç mimari paylaşılmamaktadır.
