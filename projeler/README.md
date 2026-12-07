# Exercises / Alıştırmalar

## Türkçe

Bu dizinde üç bağımsız Go programı vardır. Her dosya kendi `main` fonksiyonunu içerir; repo kökünden aşağıdaki komutlarla ayrı çalıştırılır.

| Dosya | Çalışılan kavramlar | Mevcut davranış |
| --- | --- | --- |
| [IP-SCAN-REPORT.go](IP-SCAN-REPORT/IP-SCAN-REPORT.go) | const, slice, range, defer, ortalama hesabı | Sabit verilerde 3 hedef ve 6 port kaydını raporlar. Tarama veya dosyaya yazma yapmaz. |
| [sifre.go](SIFRE-KONTROL/sifre.go) | Girdi, Unicode karakter sınıfları, if ve switch | Uzunluğa göre bir etiket, karakter türlerine göre ayrı bir açıklama üretir. |
| [deneme.go](deneme.go) | Döngü içinde defer | Önce `counting` ve `Done`, ardından 9'dan 0'a sayıları yazdırır. |

```sh
go run projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go
go run projeler/SIFRE-KONTROL/sifre.go
go run projeler/deneme.go
```

### Parola alıştırmasının sınırları

- `fmt.Scanln` boşluk içeren bir satırı bütünüyle okumaz; mevcut kod okuma hatasını kontrol etmez.
- `len(pass)` karakter sayısını değil bayt sayısını verir. ASCII dışındaki girdilerde bu ayrım önemlidir.
- Uzunluk etiketi ile karakter türü açıklaması ayrı hesaplanır. Uzun ve tekrar eden bir girdinin “Güçlü” yazdırması, onun güvenli olduğunu göstermez.
- Yalnızca uydurma deneme girdileri kullan; bu bir temel dil alıştırmasıdır.

Mevcut programlarda `go.mod` yoktur. Dosya bazında çalıştırma mümkündür. Bir alıştırma ileride paketlere veya bağımlılıklara ayrılırsa o proje için modül eklenebilir.

## English

These are three standalone beginner programs. Run each file separately from the repository root using the commands above.

The IP report summarizes hardcoded data without making network connections. The password exercise classifies input using byte length and Unicode character categories; it is not a password-security assessment and does not handle full lines or input errors robustly. The defer example demonstrates reverse execution order.

No project modules have been created yet. Future socket clients, HTTP tools, and other ideas are tracked in the [roadmap](../notlar/YOL-HARITASI.md), rather than listed as existing projects here.

## Verification / Doğrulama

Windows, Go 1.26.5:

| Kontrol / Check | Sonuç / Result |
| --- | --- |
| IP report: totals | 3 targets, 6 port entries, average 2.0 |
| Password exercise: short, mixed ASCII, long ASCII, Unicode, and spaced input | Existing behavior observed; limitations above apply |
| Defer demo | Deferred values printed from 9 down to 0 |
| `go vet` for each source file | Passed |

Bu kontroller belirtilen denemelerle sınırlıdır. Notlardaki tüm kod parçalarının bağımsız çalıştığı veya bütün girişlerin doğru işlendiği iddia edilmez.

## References / Kaynaklar

- [fmt.Scanln](https://pkg.go.dev/fmt#Scanln)
- [Go string types](https://go.dev/ref/spec#String_types)
