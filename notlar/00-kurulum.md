# Go Kurulumu ve Temel Araçlar

## Windows kurulumu

1. [Resmî indirme sayfasından](https://go.dev/dl/) sistemine uygun Windows yükleyicisini indir.
2. Kurulumu tamamla ve PATH değişikliğinin görünmesi için yeni terminal aç.
3. Kurulumu doğrula:

```sh
go version
```

Bu depodaki mevcut üç alıştırma standart kütüphane kullanan bağımsız dosyalardır. Repo kökünden örneğin:

```sh
go run projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go
```

Bu dosya bazındaki kullanım için `go mod init` çalıştırmak gerekmez.

## Temel komutlar ve kapsamları

| Komut | Ne yapar? |
| --- | --- |
| `go run path/to/main.go` | Belirtilen dosyayı derleyip çalıştırır |
| `go build -o build/report.exe projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go` | Windows'ta belirtilen dosyayı çalıştırılabilir çıktıya derler; önce build klasörünü oluştur |
| `gofmt -w path/to/main.go` | Dosyayı standart Go biçimine getirir; dosyayı değiştirir |
| `go vet path/to/main.go` | Dosya üzerinde yaygın hataları kontrol eder |

`go vet` bir programın bütün durumlarda doğru çalıştığını kanıtlamaz; girdi ve çıktı denemeleri de gerekir.

## İlk tam program

Aşağıdaki kodu yerel bir `main.go` dosyasına kaydedip `go run main.go` ile çalıştırabilirsin:

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Go")
}
```

Bu ilk örnek görev olarak verilmiştir; depoda ayrıca `main.go` dosyası bulunduğu anlamına gelmez.

## Daha sonra: modüller

Bir proje birden fazla pakete veya bağımlılığa ihtiyaç duyduğunda, o projenin dizininde modül başlatılabilir:

```sh
go mod init example.com/my-learning-project
go mod tidy
go test ./...
go vet ./...
```

Buradaki `example.com/my-learning-project` örnek modül yoludur. Mevcut depoda henüz `go.mod` yoktur; modül komutlarını repo için hazırlanmış kurulum adımları gibi değerlendirme.

`GOPATH`'i başlangıçta elle değiştirmen genellikle gerekmez. Go'nun araç zinciri seçimi `go`, `toolchain` bildirimlerine ve `GOTOOLCHAIN` ayarına bağlıdır; her kurulumda aynı davranışı varsayma.

## Kendi ortamımda kontrol

- [ ] `go version` çıktısını kaydettim.
- [ ] Küçük bir program çalıştırdım.
- [ ] Dosya bazında komutlarla modül komutlarının farkını açıklayabiliyorum.

## Kaynaklar

- [Go kurulumu](https://go.dev/doc/install)
- [Go modüllerine giriş](https://go.dev/doc/tutorial/create-module)
- [Go araç zinciri seçimi](https://go.dev/doc/toolchain)
