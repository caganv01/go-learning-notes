# 📚 Faz 1 — Go Temelleri (Adım Adım, Syntax Açık)

> Kişisel çalışma notu. A Tour of Go üzerinden öğrenilen konular, kendi cümlelerimle + C/Java karşılaştırmalı. Güvenlik/oyun senaryolarıyla pekiştirilmiş.

---

> Kod parçalarının bir bölümü yalnızca sözdizimini göstermek içindir; tek başına tam program değildir. Hatalı örnekler ayrıca işaretlenmiştir. İlerleme kutuları bağımsız tekrar için açık bırakılmıştır.

## 1️⃣ Exported vs Unexported (Erişim Kuralı)

**Ne işe yarar?** Go'da erişim (public/private) **ismin ilk harfi** ile belirtilir.

| **Harf** | **Adı** | **Anlamı** | **Örnek** |
|---|---|---|---|
| **Büyük** | Exported | Paket dışından erişilir (public) | `Pi`, `Println`, `User` |
| **küçük** | Unexported | Sadece paketi içinde (private) | `pi`, `age`, `secret` |

**Syntax:**
```go
var Pi = 3.14159      // Büyük P → dışarıdan erişilir ✅
var pi = 3.14159      // küçük p → kendi paketi içinde ✅
// Başka paketten math.pi istersen hata: unexported name ❌
```

> **Ders:** C/Java'daki `public`/`private` anahtar kelimeleri yerine Go bunu isimle çözer — daha az kelime, daha açık.

---

## 2️⃣ `fmt` Paketi — Çıktı Paketi

**Ne işe yarar?** Biçimlendirilmiş çıktı (ekrana yazdırma).

**Karşılıkları:**
- C: `stdio.h` (`printf`)
- Java: `System.out.println()`
- Go: `fmt.Printf()`, `fmt.Println()`

**Syntax (en sık kullanılanlar):**
```go
fmt.Println("Merhaba")              // Otomatik satır sonu
fmt.Printf("Port: %d\n", 443)       // Biçimli (format string)
result := fmt.Sprintf("IP: %s", ip) // String'e döndürür, basmaz
```

**Format verb'leri (% ile başlayanlar):**

| Verb | Ne için |
|---|---|
| `%s` | String (metin) |
| `%d` | Integer (tam sayı) |
| `%f` | Float (ondalık sayı) |
| `%t` | Boolean (true/false) |
| `%v` | Herhangi bir değer (otomatik) |
| `%x` | Hexadecimal (16'lı sayı) |

> **Ders:** `Printf` satırın sonuna `\n` koymadığın sürece sonraki çıktı yapışır — hatırlat.

---

## 3️⃣ Değişken Tanımlama — `:=` vs `var` (ÇOK ÖNEMLİ)

Go'da **iki farklı** değişken tanımlama yöntemi var. Hangisini ne zaman kullanacağını anlamak **kritik**.

### A) Kısa Tanımlama: `:=` (Short Variable Declaration)

**Ne işe yarar?** Değişkeni oluştur + türünü otomatik belirle + değer ata — **tek satırda**.

**Kuralı:** ⚠️ **SADECE FONKSİYON İÇİNDE KULLAN.**

**Syntax:**
```go
func main() {
    x := 5              // int (Go otomatik belirler)
    y := "merhaba"      // string (Go otomatik belirler)
    z := 3.14           // float64 (Go otomatik belirler)
    
    // Aynı blokta yeni değişken olmadan tekrar x := 5 yazmak hatadır.
    // Fonksiyon dışında := kullanmak da ayrıca geçersizdir.
}
```

**Ne olur arka planda?**
```go
x := 5
// Gerçekten bu yapılır:
// var x int = 5  (Go derleyicisi otomatik belirler)
```

**Neden `:=`?** Yazı yazarken hızlı (2 karakter), `var x int = 5` yerine.

---

### B) Klasik Tanımlama: `var` (Açık Tip)

**Ne işe yarar?** Değişken oluştur, türünü **sen belirt** (opsiyonal olarak).

**Kural:** Fonksiyon dışında **ve** içinde kullanılabilir.

**Syntax — Tek tanım:**
```go
var x int = 5         // Açıkça int dedik
var y string = "ip"   // Açıkça string dedik
var z = 3.14          // Tip yazmadık, Go float64 bulur (type inference)
```

**Syntax — Çoklu tanım (factored declaration):**
```go
var (
    minPort    int    = 1
    maxPort    int    = 65535
    protokol   string = "tcp"
)
// Paket seviyesinde yazıldı (fonksiyon dışında)
```

**Syntax — Tür yazılmazsa (type inference):**
```go
var x = 5          // Go bunu int yapar (5 tam sayı olduğu için)
var y = "merhaba"  // Go bunu string yapar
```

---

### C) Zero Value (Değer Atamadığında Ne Olur?)

Eğer `var` kullanıp değer **atamadan** bırakırsan Go **otomatik bir sıfır değeri** atar:

```go
var x int       // x = 0 (tam sayılar için sıfır)
var s string    // s = "" (metin için boş string)
var b bool      // b = false (boolean için yanlış)
var f float64   // f = 0.0 (ondalık için sıfır)
```

> **Ders:** `:=` **her zaman değer ister**; `var` değer yoksa zero value atar.

---

### ⭐ `:=` vs `var` — Özet Tablo

| Yön | `:=` | `var` |
|---|---|---|
| **Yazım** | `x := 5` | `var x int = 5` |
| **Nerede kullan** | Sadece fonksiyon içinde | Her yerde |
| **Tür belirtmek** | Sol tarafta yazılmaz; ifadeden çıkarılır | İsteğe bağlı |
| **Değer ister mi** | Zorunlu | Opsiyonel (yoksa zero value) |
| **Hız** | Daha kısa yazmak | Açık olmak, global değişken |

**Pratik kod:**
```go
package main

import "fmt"

var globalX int = 100  // Paket seviyesi, var ile

func main() {
    x := 5              // Fonksiyon içi, := ile (hızlı)
    var y int = 10      // Fonksiyon içi, var ile (açık)
    
    fmt.Println(globalX, x, y)  // 100 5 10
}
```

---

## 4️⃣ Type-Last (Türün Sonda Yazılması)

**Fark ne?** C, Java: `int x` | Go: `x int`

**Neden?** Go'yu okumayı daha doğal yaptı — "x adında bir integer" → `x int`.

**Syntax:**
```go
// ❌ YANLIIŞ (C/Java stili):
int x;
float y;

// ✅ DOĞRU (Go stili):
var x int
var y float64
```

**Çoklu tanım (type-last faydalı olur):**
```go
var x, y int              // İkisi de int
var minPort, maxPort int  // İkisi de int (bir kez yazarsın)
var port int             // Farklı tipler ayrı bildirilir
var host string

// Çoklu ve değer:
var x, y int = 1, 2       // x=1, y=2
```

> **Ders:** Type-last'e alışınca `var a, b, c int` yazıp üç satırdan bir satırda tanımlarsın.

---

## 5️⃣ Kapsam (Scope) — Nerede Erişilir?

**Paket ve fonksiyon bildirimlerinin kapsamını ayıralım:**

| Seviye | Nerede | Kapsam |
|---|---|---|
| **Paket** | Fonksiyon dışında bildirilen değişken | Aynı paketin dosyaları; dışarıdan erişim için exported ad |
| **Yerel** | Fonksiyon veya iç blokta bildirilen değişken | Bildirimden sonra içinde bulunduğu en iç bloğun sonuna kadar |

Kapsam ile bellek ömrü aynı şey değildir. Örneğin bir closure, fonksiyon döndükten sonra da bir değişkeni kullanabilir.

**Syntax:**
```go
package main

var globalX = 100  // Paket seviyesi — main ve diğer fonksiyonlar görür

func fonk1() {
    var localX = 5  // Local — sadece fonk1 içinde yaşar
}

func fonk2() {
    // localX burada kapsam dışında; fonk1 içinde ise kullanılmadığı için
    // o örnek ayrıca derleme hatası verir.
    // globalX paket kapsamında erişilebilir.
}
```

---

## 6️⃣ Paket Seviyesinde Bildirimler

Kaynak dosyası `package` bildirimiyle başlar. Ardından import bildirimleri ve üst düzey bildirimler gelir. Paket seviyesinde atama veya `:=` gibi bağımsız ifadeler kullanılamaz. Bildirim türleri:

- `var` — değişken
- `func` — fonksiyon
- `import` — paket
- `type` — kendi tipi
- `const` — sabit

**Syntax (HATALAR):**
```go
package main

x := 5              // ❌ HATA! Paket seviyesinde := kullanamazsın

var x = 5           // ✅ DOĞRU

ipAdresi = "1.1.1.1" // ❌ HATA! Paket seviyesinde bağımsız atama yapılamaz

var ipAdresi = "1.1.1.1"  // ✅ DOĞRU

func main() {
    y := 10         // ✅ Fonksiyon içinde := tamam
}
```

---

## 7️⃣ Named Return + Naked Return

**Ne işe yarar?** Fonksiyonun dönüş değerlerine imzada isim ver, sonda sadece `return` yaz.

### Sıradan dönüş (named değil):
```go
func topla(a, b int) (int, int) {
    return a + b, a - b
}
```

### Named return (isimli):
```go
func topla(a, b int) (toplam int, fark int) {
    // toplam ve fark zaten var, var ile tanımlananlar gibi
    toplam = a + b
    fark = a - b
    return  // ← Naked return — sonuçları otomatik döndürür
}
```

**Pratik:**
```go
func hedefOzeti(ip string, port int) (adres string, guvenli bool) {
    adres = ip
    guvenli = false
    return  // Bu adres ve guvenli değerlerini döndürür
}

func main() {
    a, g := hedefOzeti("1.1.1.1", 80)
    fmt.Println(a, g)  // 1.1.1.1 false
}
```

> **Ders:** Kısa fonksiyonlarda naked return okunur; uzun fonksiyonlarda açık `return adres, guvenli` daha iyidir.

---

## 8️⃣ Temel Tipler (Basic Types)

### Blok Tanımlama (Factored Declaration):
```go
var (
    yapı      bool       = false
    maxPort   uint64     = 65535
    hedefIP   string     = "127.0.0.1"
    hiz       float64    = 120.5
)
```

### Mimariye Bağlı Tipler (`int`, `uint`):
Sistem 32-bit ise 32 bit, 64-bit ise 64 bit.

```go
var x int   // Sistemin native size'ı (genellikle 64-bit günümüzde)
```

### Özel Boyutlu Tipler:
```go
var kanal uint8   // 1 byte (0-255 arası)
var port uint16   // 2 byte

// Takma adlar:
byte   = uint8      // Ağ paketi, ham veri
rune   = int32      // Unicode karakter ('A', 'Ş', '😀')
```

---

## 9️⃣ Explicit Conversion — Tür Dönüştürme

**Kural:** Go tip dönüştürmeyi **otomatik yapmaz**. Sen `T(value)` ile yaparsın.

**Syntax:**
```go
var x int = 100
var y float64 = float64(x)    // ✅ Açıkça dönüştür

// var y float64 = x  // ❌ HATA! Tipi belli int, float64'e atanamaz
var z = x             // ✅ DOĞRU: z de int olur; dönüşüm yapılmaz

// int'ten float'a:
sonuc := float64(1000) / 40.0  // ✅ İki taraf float64
tam := int(sonuc)              // ✅ float64 → int (kesme yapılır)
```

**int() kesme (truncate) yapar, yuvarlamaz:**
```go
var konum float64 = 105.89
pixel := int(konum)  // 105 (0.89 atılır, 106 değil)
```

> **Ders:** C'de sessizce kaybolan `0.89` Go'da seni açıkça dönüştürmeye zorlayarak bulur.

---

## 🔟 Type Inference (Tip Çıkarımı)

**Sağ tarafın tipi belliyse:**
```go
var x int = 100
y := x          // y de int (x'in tipini alır)
```

**Ham sayıysa, varsayılan tip:**
```go
x := 42              // int (tam sayı olduğu için)
y := 3.14            // float64 (ondalık olduğu için — hassasiyet)
z := 0.5 + 0.3i      // complex128 (karmaşık sayı)
```

> **Ders:** `:=` en geniş tipi seçmez. Tipi belli bir ifade kendi tipini taşır; türsüz sabitler varsayılan tipe dönüşür (`42` için `int`, `3.14` için `float64`). Değer o tipe sığmazsa daha geniş tip seçilmez, derleme hatası oluşur. İstenen tipi `var x uint8 = 42` veya `x := uint8(42)` ile belirt.

---

## 1️⃣1️⃣ Sabitler (`const`)

**Kural:** Derleme anında koda gömülür, **asla değişmez**.

**Syntax:**
```go
const MaxPort = 65535      // Paket seviyesi
const TaramaModuAktif = true

func main() {
    const ZamanAsimi = 30  // Fonksiyon içi de olabilir
    // MaxPort = 100       ❌ HATA! Sabit değiştirilemez
}
```

### Neden `const` ile `:=` kullanılamaz?

`:=`, başlangıç ifadeleri olan bir değişken bildiriminin kısa biçimidir. Sabit bildirimleri ise dilin ayrı `const` sözdizimini kullanır:

```go
const FixedPort = 443
var configurablePort int = 443
// const otherPort := 80 // Geçersiz sözdizimi
```

Sabitler değiştirilemez. `FixedPort = 80` bir derleme hatasıdır. Sabit değerlerin nasıl makine koduna dönüştürüldüğü uygulama ayrıntısıdır; `:=` kullanmak da tek başına stack veya heap yerleşimini belirlemez.

---

## 📊 Hepsini Bir Satırda Özet

| Konsept | Syntax | Ne zaman |
|---|---|---|
| Exported | `Büyük` harf | Dışarıdan erişilsin |
| Unexported | `küçük` harf | Paketi içinde kalsın |
| Kısa tanımlama | `x := 5` | Fonk. içinde, hızlı |
| Açık tanımlama | `var x int = 5` | Açık olmak, global |
| Type-last | `var x, y int` | Birden çok, aynı tip |
| Naked return | `return` (named ise) | Kısa fonksiyon |
| Conversion | `float64(x)` | Tür değiştirmek |
| Sabit | `const x = 5` | Değişmeyecek değer |

---

## Önceki çalışma kaydı

Bu işaretler ilk notlardaki kişisel ilerleme kaydıdır; bu düzenlemede bağımsız yeterlilik doğrulaması yapılmadı. Güncel tekrar adımları [yol haritasındadır](YOL-HARITASI.md).
- [x] Exported/unexported (ilk harf kuralı)
- [x] `fmt`, `:=`, `var`, type-last, zero value
- [x] Scope (paket vs blok), paket seviyesindeki bildirimler
- [x] Named return + naked return
- [x] Basic types, `byte`/`rune` alias, mimariye bağlı `int`
- [x] Explicit conversion `T(v)` (Go otomatik çevirmez)
- [x] Type inference & default tipler
- [x] `const` kuralları + overflow compile-time yakalama

## Kaynaklar

- [Go dil belirtimi — değişkenler](https://go.dev/ref/spec#Variable_declarations)
- [Kapsam](https://go.dev/ref/spec#Declarations_and_scope)
- [Sabitler](https://go.dev/ref/spec#Constants)
