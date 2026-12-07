# Go Öğrenme Yol Haritası

Bu plan kişisel çalışma hedeflerini kaydeder. Tarih veya süre tahmini yerine, depoda bulunan çalışmaları ve sıradaki adımları esas alır. Bir dosyanın varlığı tek başına konunun tamamlandığı anlamına gelmez.

## Mevcut içerik

| Konu | Depodaki çalışma | Durum |
| --- | --- | --- |
| Kurulum ve araçlar | [Kurulum notu](00-kurulum.md) | Not mevcut; kendi ortamında komutları doğrula |
| Değişkenler, tipler, sabitler ve fonksiyonlar | [Temeller](Faz1-Temeller.md), [alıştırma görevleri](01-alistirmalar.md) | Notlar mevcut; bağımsız tekrar gerekiyor |
| for, if, switch ve defer | [Kontrol akışı](Faz2-KontrolAkisi.md), [defer denemesi](../projeler/deneme.go) | Not ve çalışan örnek mevcut |
| Sabit verilerle raporlama | [IP raporu](../projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go) | Başlangıç alıştırması mevcut; gerçek tarama yok |
| Girdi ve karakter sınıflandırma | [Parola alıştırması](../projeler/SIFRE-KONTROL/sifre.go) | Başlangıç alıştırması mevcut; girdi sınırları incelenecek |

## Önce mevcut çalışmaları pekiştir

- [ ] Üç alıştırmadaki her satırı kendi cümlelerimle açıklayabiliyorum.
- [ ] Notlardaki tam programları bağımsız çalıştırıp çıktılarını kaydettim.
- [ ] Parola alıştırmasında bayt, rune ve kullanıcı tarafından görülen karakter ayrımını çalıştım.
- [ ] `fmt.Scanln` davranışını ve hata kontrolünü uyguladım.
- [ ] IP raporunda `defer` ile argüman değerlendirmesi ve closure davranışını açıklayabiliyorum.
- [ ] Görev dosyalarındaki yönergelerle kendi çözümlerimi karşılaştırdım.
- [ ] Küçük bir alıştırmayı çözüme bakmadan tekrar yazdım.

## Sonraki konular

| Sıra | Çalışma konusu | Olası uygulama | Durum |
| --- | --- | --- | --- |
| 1 | Slice, map, struct, pointer ve sahiplik kavramları | Veri gruplama ve kelime sayacı | Plan |
| 2 | Fonksiyonlar, metotlar, interface ve hata değerleri | Küçük paketlere ayrılan CLI | Plan |
| 3 | `os`, `flag`, `bufio`, dosya işlemleri ve JSON | Dosyadan veri okuyup raporlama | Plan |
| 4 | `testing` ve tablo güdümlü testler | Mevcut hesaplamalar için testler | Plan |
| 5 | TCP, zaman aşımı ve `net` | Yerel bağlantı denemesi | Plan |
| 6 | `net/http` ve HTTP yanıtları | Küçük HTTP istemcisi | Plan |
| 7 | Goroutine, channel, context ve sınırlı eşzamanlılık | İptal edilebilir iş kuyruğu | Plan |
| 8 | HTTP sunucusu ve veritabanı | Önceki kavramları birleştiren mini proje | Plan |

[Proje görevleri](Faz2-Projeler.md) başlangıç fikirleridir. Yalnızca iki görev için kaynak dosyası vardır; diğerlerini uygulanmış proje gibi sunma. Yeni klasörleri içinde gerçek çalışma olduğunda ekle.

## Çalışma yöntemi

1. Konuyu birincil kaynaktan oku.
2. Mekanizmayı Türkçe notlarla kendi cümlelerinle açıkla.
3. İngilizce adlar ve yorumlarla küçük bir örnek yaz.
4. Normal ve hatalı durumları dene; komut ve çıktıyı kaydet.
5. Sınırlamaları ve kalan soruları yaz.
6. Konuyu bağımsız uygulayabildiğinde ilgili ilerleme kutusunu işaretle.

## Kaynaklar

- [A Tour of Go](https://go.dev/tour/)
- [Go dil belirtimi](https://go.dev/ref/spec)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go by Example](https://gobyexample.com/)
