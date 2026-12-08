# Go Learning Notes / Go Öğrenme Notları

[Türkçe](#turkce) · [English](#english)

<a id="turkce"></a>
## Türkçe

Go öğrenirken tuttuğum notlar ve yazdığım küçük alıştırmalar. Dilin temellerini C ile karşılaştırarak, güvenlik odaklı örneklerle çalışıyorum.

### Notlar

- [Kurulum ve temel komutlar](notlar/00-kurulum.md)
- [Temel alıştırmalar](notlar/01-alistirmalar.md)
- [Go temelleri](notlar/Faz1-Temeller.md)
- [Kontrol akışı: for, if, switch, defer](notlar/Faz2-KontrolAkisi.md)
- [Proje fikirleri ve görevler](notlar/Faz2-Projeler.md)
- [Öğrenme yol haritası](notlar/YOL-HARITASI.md)

### Alıştırmalar

| Alıştırma | Konu |
| --- | --- |
| [IP raporu](projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go) | Sabit IP/port verileriyle slice, range ve özet hesaplama |
| [Parola kontrolü](projeler/SIFRE-KONTROL/sifre.go) | Girdi uzunluğu, karakter türleri ve switch |
| [defer denemesi](projeler/deneme.go) | Ertelenen çağrıların çalışma sırası |

Ayrıntılar: [Alıştırma dizini](projeler/README.md).

### Çalıştırma

[Go](https://go.dev/dl/) kurulu olmalı. Repo kökünde her dosyayı ayrı çalıştır:

```sh
go run projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go
go run projeler/SIFRE-KONTROL/sifre.go
go run projeler/deneme.go
```

### Kaynaklar

[A Tour of Go](https://go.dev/tour/) · [Go dil belirtimi](https://go.dev/ref/spec) · [Effective Go](https://go.dev/doc/effective_go) · [Go by Example](https://gobyexample.com/)

---

## English

Personal notes and small exercises from learning Go. I study the fundamentals through comparisons with C and security-themed examples.

### Notes

- [Setup and basic commands](notlar/00-kurulum.md)
- [Basic exercises](notlar/01-alistirmalar.md)
- [Go fundamentals](notlar/Faz1-Temeller.md)
- [Control flow: for, if, switch, defer](notlar/Faz2-KontrolAkisi.md)
- [Project ideas and tasks](notlar/Faz2-Projeler.md)
- [Learning roadmap](notlar/YOL-HARITASI.md)

### Exercises

| Exercise | Topic |
| --- | --- |
| [IP report](projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go) | Slices, range, and summary calculations over hardcoded IP/port data |
| [Password checker](projeler/SIFRE-KONTROL/sifre.go) | Input length, character categories, and switch |
| [defer demo](projeler/deneme.go) | Execution order of deferred calls |

Details: [Exercise index](projeler/README.md).

### Run

Install [Go](https://go.dev/dl/) and run each file separately from the repository root:

```sh
go run projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go
go run projeler/SIFRE-KONTROL/sifre.go
go run projeler/deneme.go
```

### References

[A Tour of Go](https://go.dev/tour/) · [Go language specification](https://go.dev/ref/spec) · [Effective Go](https://go.dev/doc/effective_go) · [Go by Example](https://gobyexample.com/)
