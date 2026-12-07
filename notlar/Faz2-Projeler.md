# 🎯 Faz 2 — Proje Görevleri (Gündelik + Siber Güvenlik)

> Faz 1-2'yi kullanarak 4 proje. Her birini `projeler/` altında kendi klasöründe yap.
> Bu belge alıştırma yönergeleridir. Mevcut çözümler [alıştırma dizininde](../projeler/README.md) listelenir; işletim sistemi tahmini ve denetim simülasyonu henüz uygulanmamıştır.

> Aşağıdaki hedef çıktılar görev tanımıdır; doğrulanmış program çıktısı değildir. Tam program olmayan parçalar gerekli import ve çevre kodunu içermez.

---

## Proje 1 — Şifre Gücü Kontrolörü 🔐

**Senaryo:** Uzunluk ve karakter sınıflarını inceleyen bir başlangıç alıştırması. “Güçlü” gibi etiketler alıştırmanın kendi basit kurallarıdır; gerçek parola güvenliğini ölçmez.

**Hedef:**
```
Şifrenizi girin: 123
Şifre Gücü: ZAYıF (Sadece rakam)

Şifrenizi girin: MyPassword2024!
Şifre Gücü: GÜÇLÜ (Harf + Rakam + Sembol)
```

**Yapılacaklar:**
1. Uydurma bir deneme girdisi al. Mevcut çözüm `fmt.Scanln` kullanıyor; boşluk içeren satırı bütünüyle okumadığını ve hata kontrolü gerektiğini gözlemle.
2. Şifre **uzunluğuna** göre kontrol et:
   - 0-5 → Çok kısa ❌
   - 6-8 → Zayıf ⚠️
   - 9-12 → Orta 📊
   - 13+ → Güçlü ✅
3. Şifrede ne var kontrol et:
   - Sadece harf → "sadece harf"
   - Harf + rakam → "harf + rakam"
   - Harf + rakam + sembol → "çok güçlü"
4. Switch kullanarak sonucu yazdır

**Başarı Kriteri:**
```go
// Komut satırı:
// go run password.go
// Şifrenizi girin: Test123!
// Uzunluk: 8 bayt (ASCII) | İçerik: Harf+Rakam+Sembol
// Sonuç: ZAYIF (bu alıştırmanın 6-8 aralığına göre)
```

**İpuçları:**
- `strings.Contains()` kullan (paket: `strings`)
- `len(string)` bayt sayısı verir. `utf8.RuneCountInString` Unicode kod noktalarını sayar; ikisi de her zaman kullanıcının gördüğü karakter sayısı değildir.
- `rune` ile her karakteri kontrol et
- Switch + if birlikte kullan

**Mevcut çözüm:** [projeler/SIFRE-KONTROL/sifre.go](../projeler/SIFRE-KONTROL/sifre.go)

---

## Proje 2 — IP Tarama Raporu 📡

**Senaryo:** Sabit IP/port listelerini konsola yazıp özetleyen simülasyon. Mevcut çözüm ağ taramaz ve dosyaya yazmaz; bunlar ileride ayrı görevler olabilir.

**Hedef:**
```
Hedef: 192.168.1.1 | Açık Portlar: 80, 443, 22
Hedef: 10.0.0.5   | Açık Portlar: 3306, 5432
---
Toplam Hedef: 2
Toplam Açık Port: 5
Ortalama: 2.5
```

**Yapılacaklar:**
1. **Hedef IP'ler** tanımla (const olarak 3-4 tane):
   ```go
   const hedef1 = "192.168.1.1"
   const hedef2 = "10.0.0.5"
   ```
2. **Açık portlar** (simulate):
   ```go
   var hedef1Portlari []int = []int{80, 443, 22}
   var hedef2Portlari []int = []int{3306, 5432}
   ```
3. **For + range** ile her hedefi tara:
   ```go
   for i, port := range hedef1Portlari {
       // her portu raporla
   }
   ```
4. **Defer** ile sonunda özet yazılsın (program bittiğinde)
5. **Toplam, ortalama** hesapla

**Başarı Kriteri:**
```
Tarama Raporu
---
192.168.1.1 → 80, 443, 22
10.0.0.5 → 3306, 5432
---
Toplam Portlar: 5
Ortalama/Hedef: 2.5
[Program kapanıyor...]  ← defer çalıştı
```

**İpuçları:**
- `const` ile sabit IP'ler tanımla
- `var hedefler []string` ile bir dizi yap
- Nested for (IP'ler + portlar)
- `defer` + `fmt.Println()` sonunda özet için
- Ortalama = `float64(toplamPort) / float64(toplamHedef)`; hedef sayısı sıfırsa bölme yapma.

**Mevcut çözüm:** [projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go](../projeler/IP-SCAN-REPORT/IP-SCAN-REPORT.go)

---

## Proje 3 — İşletim Sistemi Dedektörü 🖥️

**Senaryo:** Bir sistemin kullanıcı agent'ine bakarak ne OS kullandığını tahmin eden tool.

**Hedef:**
```
User Agent: Mozilla/5.0 (Windows NT 10.0)
Sonuç: Windows 10 ✓

User Agent: Mozilla/5.0 (iPhone OS 15_0)
Sonuç: iOS 15 ✓

User Agent: Mozilla/5.0 (Linux; U; Android 11)
Sonuç: Android 11 ✓
```

**Yapılacaklar:**
1. **Örnek User Agent'ler** tanımla (const):
   ```go
   const ua1 = "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"
   const ua2 = "Mozilla/5.0 (iPhone OS 15_0) AppleWebKit"
   const ua3 = "Mozilla/5.0 (X11; Linux x86_64)"
   ```
2. **Switch** ile her UA'yı kontrol et:
   - "Windows" varsa → Windows
   - "iPhone" varsa → iOS
   - "Android" varsa → Android
   - "Linux" varsa → Linux

Android User-Agent metinleri genellikle Linux ifadesini de içerir; daha özel kontrolü önce yap. User-Agent kullanıcı tarafından değiştirilebildiği için sonucu doğrulanmış işletim sistemi bilgisi olarak sunma.
   - Yoksa → Bilinmeyen
3. **If + short statement** kullanarak version bilgisi çıkar
4. Sonucu yaz

**Başarı Kriteri:**
```go
// User Agent'te "Windows NT 10.0" → "Windows 10"
// User Agent'te "iPhone OS 15" → "iOS 15"
// User Agent'te "Linux" → "Linux (Unknown Version)"
```

**İpuçları:**
- `strings.Contains(ua, "Windows")` ile kontrol et
- `strings.Index()` ile pozisyon bul
- Switch + case'ler farklı OS'ler için
- If-else ile version parsing

**Durum:** Planlanan görev; henüz çözüm dosyası yok.

---

## Proje 4 — Zamanlanmış Güvenlik Denetimi 🔔

**Senaryo:** Her X saniyede sistemin belli durumlarını kontrol et, sonunda rapor ver.

**Hedef:**
```
[00:00] Kontrol 1: Firewall AÇIK ✓
[01:00] Kontrol 2: Şüpheli bağlantı yok ✓
[02:00] Kontrol 3: Dosya bütünlüğü: TAMAM ✓
---
Toplam Kontrol: 3
Hata Sayısı: 0
Durum: SİSTEM SAĞLIKLI ✅

[Temizlik işlemleri yapılıyor...]  ← defer
[Denetim sonlandırıldı]
```

**Yapılacaklar:**
1. **Kontrol listesi** (sabitler):
   ```go
   const kontrol1 = "Firewall durumu"
   const kontrol2 = "SSH erişimi"
   const kontrol3 = "Dosya izinleri"
   ```
2. **For döngüsü** (3 tur, her turda 1 kontrol):
   ```go
   for i := 1; i <= 3; i++ {
       // kontrol et, sonucu yaz
       time.Sleep(1 * time.Second)  // simülasyon
   }
   ```
3. **Switch** ile kontrol türüne göre mesaj ver
4. **Sayaçlar** (başarılı, başarısız):
   ```go
   var basarili, basarisiz int
   ```
5. **Defer** ile temizlik mesajını ver
6. Sonunda özet (toplam, başarı oranı)

**Başarı Kriteri:**
```
Güvenlik Denetimi Başlıyor...
[01] Firewall → AÇIK ✓
[02] SSH Port → AÇIK ✓
[03] Şifreler → GÜÇLÜ ✓
---
Denetim Tamamlandı
Başarılı: 3/3
Durum: SAĞLIKLI
[Cleanup: Temizlik yapılıyor...]  ← defer
```

**İpuçları:**
- `time.Sleep()` için `"time"` paketini import et
- For + i++ ile turları say
- Her turda if-else ile rastgele başarı/başarısızlık ver:
  ```go
  if rand.Intn(2) == 0 {
      fmt.Println("✓")
      basarili++
  }
  ```
- Defer'ı main'in başında yaz
- `float64(basarili) / float64(toplam) * 100` ile yüzde hesapla

**Durum:** Planlanan simülasyon; henüz çözüm dosyası yok. Rastgele üretilen sonuçlar gerçek firewall, SSH veya dosya bütünlüğü denetimi değildir.

---

## 📋 Proje Zorluk Sırası

| # | Proje | Faz 1 Kullanımı | Faz 2 Kullanımı | Zorluk |
|---|-------|---|---|---|
| 1 | Password Checker | var, const, if-else | if-else, switch, for | ⭐ Kolay |
| 2 | Scan Report | const, slice | for, range, defer | ⭐⭐ Orta |
| 3 | UA Detector | const, string ops | switch, if-statement | ⭐⭐ Orta |
| 4 | Security Audit | const, int ops | for, defer, switch | ⭐⭐⭐ Zor |

---

## 🚀 Başlama Adımları

1. **Proje 1**'den başla (Password Checker)
2. Kodu **tam sen yaz** — AI'a "nasıl yazabilirim" sor, kodu sen yapıştır
3. `go run` ile çalıştır
4. Başarı kriterini karşılıyor mu kontrol et
5. Tamamlayınca **commit + push**:
   ```bash
   git add projeler/SIFRE-KONTROL/
   git commit -m "Proje 1: Password Checker tamam"
   git push
   ```
6. Sonraki projeye geç

---

## Mevcut durum

- Password Checker: Başlangıç çözümü depoda mevcut; yönergenin tamamı doğrulanmış sayılmaz.
- Scan Report: Sabit veri kullanan başlangıç çözümü depoda mevcut.
- UA Detector: Plan.
- Security Audit: Plan.

**Tamamlayınca:** Faz 3'e (Slice, Map, Struct) geçeriz.

---

## 💡 Bonus Zorluk Seviyeleri
Her proje için ileri sürüm:
- **Password Checker v2:** Dosyadan şifre listesi oku, rapor ver
- **Scan Report v2:** Gerçek portları (net paketini) test et
- **UA Detector v2:** Tarayıcı sürümünü de çıkar
- **Security Audit v2:** Denetim sonuçlarını dosyaya kaydet
