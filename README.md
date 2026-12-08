# Go Learning Notes / Go Öğrenme Notları

Go öğrenirken tuttuğum kişisel notlar ve başlangıç alıştırmaları.  
Personal notes and beginner exercises from my Go learning journey.

[Türkçe](#turkce) · [English](#english)

---

<a id="turkce"></a>
## Türkçe

### Amaç ve bağlam

C geçmişimle karşılaştırmalar yaparak Go'nun temellerini ve kontrol akışını çalışıyorum. Bu arşiv, ileride güvenlik araçları geliştirmekte kullanabileceğim kavramları küçük örneklerle öğrenme sürecimi kaydeder.

### Durum

**Devam eden öğrenme arşivi.** Depoda altı not ve çalışma planı dosyası ile üç bağımsız Go alıştırması vardır. Mevcut çalışmalar aşağıda listelenmiştir; gelecekteki hedefler [yol haritasında](notlar/YOL-HARITASI.md) tutulur. Bir notun bulunması veya bir programın çalışması, konunun tamamen öğrenildiği anlamına gelmez.

### Mevcut içerik

| Not veya dizin | Kapsam |
| --- | --- |
| [Kurulum ve araçlar](notlar/00-kurulum.md) | Go kurulumu, dosya bazında komutlar ve modüllere giriş |
| [Temel alıştırmalar](notlar/01-alistirmalar.md) | Değişkenler, tipler, sabitler ve fonksiyon görevleri |
| [Go temelleri](notlar/Faz1-Temeller.md) | Tanımlamalar, kapsam, tip dönüşümü ve dönüş değerleri |
| [Kontrol akışı](notlar/Faz2-KontrolAkisi.md) | for, if, switch ve defer |
| [Proje görevleri](notlar/Faz2-Projeler.md) | Alıştırma yönergeleri ve henüz uygulanmamış fikirler |
| [Yol haritası](notlar/YOL-HARITASI.md) | Mevcut çalışmalar ve sonraki öğrenme adımları |
| [Alıştırma dizini](projeler/README.md) | Üç programın açıklamaları, sınırları ve doğrulama kaydı |

- [IP raporu](projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go): Sabit IP/port listelerini özetler; ağ bağlantısı kurmaz veya port taramaz.
- [Parola kontrolü](projeler/SIFRE-KONTROL/sifre.go): Girdi uzunluğunu ve karakter türlerini sınıflandıran başlangıç alıştırmasıdır.
- [defer denemesi](projeler/deneme.go): Ertelenen çağrıların ters sırada çalışmasını gösterir.

Notlar Türkçe tutulur. Yeni alıştırmalarda İngilizce adlar ve yorumlar kullanılır. Mevcut başlangıç kodları kendi dilleri ve program mantıklarıyla korunur. Notlarda kavramsal parçalarla çalıştırılabilir tam örnekler ayrıca belirtilir.

### Klasör yapısı

```text
.
├── README.md
├── notlar/
│   ├── 00-kurulum.md
│   ├── 01-alistirmalar.md
│   ├── Faz1-Temeller.md
│   ├── Faz2-KontrolAkisi.md
│   ├── Faz2-Projeler.md
│   └── YOL-HARITASI.md
└── projeler/
    ├── README.md
    ├── IP-SCAN-REPORT/IP-SCAN-REPORT.go
    ├── SIFRE-KONTROL/sifre.go
    └── deneme.go
```

### Kurulum ve kullanım

[Go](https://go.dev/dl/) kurulu olmalı. Terminalde repo köküne geçip sürümü kontrol et; her programı ayrı çalıştır:

```sh
go version
go run projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go
go run projeler/SIFRE-KONTROL/sifre.go
go run projeler/deneme.go
```

Programlar standart kütüphane kullanan bağımsız dosyalardır. Bu dosya bazındaki komutlar için `go.mod` gerekmez. Modül tabanlı komutların kapsamı [kurulum notunda](notlar/00-kurulum.md) açıklanır.

### Doğrulananlar ve bilinen eksikler

Önceki doğrulama Windows üzerinde Go 1.26.5 ile yapıldı:

| Kontrol | Kaydedilen sonuç |
| --- | --- |
| Üç alıştırmanın derlenmesi ve dosya bazında `go vet` | Başarılı |
| IP raporunun toplamları | 3 hedef, 6 port kaydı, ortalama 2.0 |
| Parola alıştırmasında kısa, karma, uzun ASCII; Unicode ve boşluklu girdi | Mevcut davranış ve sınırlamalar gözlendi |
| defer denemesi | Ertelenen değerler 9'dan 0'a yazdırıldı |
| Kontrol akışı notundaki tam program | Çalıştırıldı |

Parola alıştırmasının etiketi gerçek bir güvenlik değerlendirmesi değildir. Uzunluk bayt olarak hesaplanır; boşluklu girdi bütünüyle okunmaz ve girdi hataları yeterince ele alınmaz. Ayrıntılar [alıştırma dizinindedir](projeler/README.md#verification--doğrulama).

Bu kayıt belirtilen denemeleri kapsar; her girdi veya notlardaki her kod parçası için doğruluk iddiası taşımaz.

### Sonraki adımlar

1. Mevcut üç alıştırmayı bağımsız açıklayıp tekrar yazmak.
2. Girdi hatalarını, bayt/rune ayrımını ve defer davranışını uygulamayla pekiştirmek.
3. Slice, map, struct ve hata yönetimini çalışmak; ardından dosya işlemleri ve testlere geçmek.

Ayrıntılı hedefleri [yol haritasından](notlar/YOL-HARITASI.md) takip et. Yeni klasörleri gerçek çalışma eklendiğinde oluştur.

### Kaynaklar

- [A Tour of Go](https://go.dev/tour/)
- [Go dil belirtimi](https://go.dev/ref/spec)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go by Example](https://gobyexample.com/)

[Türkçe bölümün başına dön](#turkce) · [English](#english)

---

## English

### Purpose and context

I study Go fundamentals and control flow through comparisons with my C background. This archive records my learning through small examples, with an interest in concepts I may later use for security tooling.

### Status

**Ongoing learning archive.** The repository contains six note and study-plan files and three standalone Go exercises. Existing work is listed below; future goals are tracked in the [roadmap](notlar/YOL-HARITASI.md). Having a note or a working program does not by itself establish mastery of a topic.

### Current content

| Note or index | Scope |
| --- | --- |
| [Setup and tools](notlar/00-kurulum.md) | Installing Go, file-based commands, and an introduction to modules |
| [Basic exercises](notlar/01-alistirmalar.md) | Tasks on variables, types, constants, and functions |
| [Go fundamentals](notlar/Faz1-Temeller.md) | Declarations, scope, type conversions, and return values |
| [Control flow](notlar/Faz2-KontrolAkisi.md) | for, if, switch, and defer |
| [Project tasks](notlar/Faz2-Projeler.md) | Exercise instructions and ideas not yet implemented |
| [Roadmap](notlar/YOL-HARITASI.md) | Existing work and next learning steps |
| [Exercise index](projeler/README.md) | Descriptions, limitations, and verification records for the three programs |

- [IP report](projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go): Summarizes hardcoded IP/port lists without network connections or port scanning.
- [Password checker](projeler/SIFRE-KONTROL/sifre.go): A beginner exercise classifying input length and character categories.
- [defer demo](projeler/deneme.go): Demonstrates deferred calls running in reverse order.

Learning notes remain in Turkish. New exercises use English identifiers and comments. Existing beginner programs retain their original language and logic. The notes distinguish conceptual snippets from complete runnable examples.

### Repository structure

```text
.
├── README.md
├── notlar/
│   ├── 00-kurulum.md
│   ├── 01-alistirmalar.md
│   ├── Faz1-Temeller.md
│   ├── Faz2-KontrolAkisi.md
│   ├── Faz2-Projeler.md
│   └── YOL-HARITASI.md
└── projeler/
    ├── README.md
    ├── IP-SCAN-REPORT/IP-SCAN-REPORT.go
    ├── SIFRE-KONTROL/sifre.go
    └── deneme.go
```

### Setup and usage

Install [Go](https://go.dev/dl/). Open a terminal at the repository root, check the installed version, and run each program separately:

```sh
go version
go run projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go
go run projeler/SIFRE-KONTROL/sifre.go
go run projeler/deneme.go
```

The programs are standalone files using the standard library. These file-based commands do not require `go.mod`. The [setup note](notlar/00-kurulum.md) explains the scope of module-based commands.

### Verification and known limitations

Previous verification was performed on Windows with Go 1.26.5:

| Check | Recorded result |
| --- | --- |
| Building the three exercises and file-based `go vet` | Passed |
| IP report totals | 3 targets, 6 port entries, average 2.0 |
| Short, mixed, and long ASCII; Unicode and spaced input in the password exercise | Existing behavior and limitations observed |
| defer demo | Deferred values printed from 9 down to 0 |
| Complete program in the control-flow note | Run successfully |

The password exercise's label is not a real security assessment. Length is measured in bytes; spaced input is not read in full, and input errors are not handled robustly. Details are in the [exercise index](projeler/README.md#verification--doğrulama).

This record covers the listed runs, not every input or every code snippet in the notes.

### Next steps

1. Explain and rewrite the three existing exercises independently.
2. Practice input-error handling, the byte/rune distinction, and defer behavior.
3. Study slices, maps, structs, and error handling, then move to file operations and testing.

Track detailed goals in the [roadmap](notlar/YOL-HARITASI.md). Create new directories when actual work is added.

### References

- [A Tour of Go](https://go.dev/tour/)
- [Go language specification](https://go.dev/ref/spec)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go by Example](https://gobyexample.com/)

[Back to English](#english) · [Türkçe](#turkce)
