# Go Learning Notes / Go Öğrenme Notları

## Türkçe

Go öğrenirken tuttuğum kişisel notlar ve yazdığım küçük alıştırmalar. C geçmişimle karşılaştırmalar yaparak dilin temellerini, kontrol akışını ve ileride güvenlik araçları geliştirmekte kullanabileceğim kavramları çalışıyorum.

Bu depo devam eden bir öğrenme arşividir. Çalışma planları gelecekteki hedefleri gösterir; mevcut dosyalar aşağıda ayrı listelenmiştir. Notların bulunması veya bir alıştırmanın çalışması, konunun tamamen öğrenildiği anlamına gelmez.

### İçerik

| Dosya | Kapsam |
| --- | --- |
| [Kurulum ve araçlar](notlar/00-kurulum.md) | Go kurulumu ve temel komutlar |
| [Temel alıştırmalar](notlar/01-alistirmalar.md) | Değişkenler, tipler, sabitler ve fonksiyon görevleri |
| [Go temelleri](notlar/Faz1-Temeller.md) | Tanımlamalar, kapsam, tip dönüşümü ve dönüş değerleri |
| [Kontrol akışı](notlar/Faz2-KontrolAkisi.md) | for, if, switch ve defer |
| [Proje görevleri](notlar/Faz2-Projeler.md) | Alıştırma hedefleri ve henüz uygulanmamış fikirler |
| [Yol haritası](notlar/YOL-HARITASI.md) | Mevcut içerik ve sonraki çalışma adımları |
| [Alıştırma dizini](projeler/README.md) | Depodaki üç Go programı ve çalıştırma komutları |

### Mevcut alıştırmalar

- [IP raporu](projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go): Sabit IP/port listelerini özetler; ağ bağlantısı veya port taraması yapmaz.
- [Parola kontrolü](projeler/SIFRE-KONTROL/sifre.go): Girdi uzunluğunu ve karakter türlerini sınıflandıran başlangıç alıştırmasıdır. Sonucu gerçek bir güvenlik değerlendirmesi olarak kullanma.
- [defer denemesi](projeler/deneme.go): Ertelenen çağrıların ters sırada çalışmasını gösterir.

### Çalıştırma

[Go](https://go.dev/dl/) kurulu olmalı. Repo kökünde her dosyayı ayrı çalıştır:

```sh
go run projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go
go run projeler/SIFRE-KONTROL/sifre.go
go run projeler/deneme.go
```

Mevcut programlar standart kütüphaneyle çalışan bağımsız dosyalardır; bu kullanım için `go.mod` gerekmez. Henüz oluşturulmamış modüller için `go test ./...` gibi komutları repo kökünde çalıştırmak yerine [kurulum notundaki](notlar/00-kurulum.md) açıklamayı izle.

Notlar Türkçe tutulur. Yeni alıştırmalarda İngilizce adlar ve yorumlar kullanılır; mevcut başlangıç kodlarının dili ve program mantığı korunmuştur. Çalışan tam örneklerle kavramsal kod parçaları notlarda ayrıca belirtilir.

## English

Personal notes and small exercises written while learning Go, with comparisons to C and an interest in future security tooling.

This is an ongoing learning archive. The [note index above](#içerik), [exercise index](projeler/README.md), and [roadmap](notlar/YOL-HARITASI.md) distinguish existing work from planned topics.

The repository currently contains three standalone programs:

- A report over hardcoded IP/port data, with no network scanning.
- A basic password-input classification exercise, with limitations documented in the exercise index.
- A demonstration of deferred calls running in reverse order.

Install Go and run each source file separately using the commands above. The current programs use only the standard library and do not require a module for these file-based commands.

Learning notes remain in Turkish. New exercises use English identifiers and comments; the original beginner programs are retained with their existing language and logic.

## Verification / Doğrulama

Windows üzerinde Go 1.26.5 ile üç alıştırmanın çalıştırılması ve dosya bazında `go vet` kontrolü doğrulanmıştır. Ayrıntılar [alıştırma dizinindedir](projeler/README.md#verification--doğrulama).

The three exercises were run and checked with file-based `go vet` on Windows with Go 1.26.5. This verifies those runs, not every input or every snippet in the notes.

## References / Kaynaklar

- [A Tour of Go](https://go.dev/tour/)
- [Go language specification](https://go.dev/ref/spec)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go by Example](https://gobyexample.com/)
