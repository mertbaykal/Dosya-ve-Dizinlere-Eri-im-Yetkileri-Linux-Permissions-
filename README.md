# Dosya ve Dizinlere Erişim Yetkileri (Linux Permissions)

Linux işletim sisteminde dosya ve dizinlerle ilgili oldukça güçlü bir koruma sistemi bulunur.

**Root kullanıcısı**, sistemdeki en yetkili kullanıcıdır.

---

## Temel İzinler

* **R (Read)** → Okuma
* **W (Write)** → Yazma
* **X (Execute)** → Çalıştırma

Klasör ve dosya izinlerini görmek için:

```
ls -l
ls -lsa
```

---

## Dosya Türleri

Listeleme çıktısındaki ilk karakter dosya türünü belirtir:

* `-` → Dosya (örneğin: emre.txt, emre.pdf)
* `d` → Dizin (örneğin: egitim/)
* `l` → Sembolik link (Windows’taki kısayol gibi)

Örneğin:

```
lrwxrwxrwx 1 root root ... → sembolik link
```

---

## İzinlerin Kullanıcı Gruplarına Göre Dağılımı

Linux’ta izinler **üç farklı kullanıcı tipi** için belirlenir:

1. **Owner (Dosya Sahibi)**
2. **Group (Dosyanın bağlı olduğu grup)**
3. **Other (Diğer tüm kullanıcılar)**

Örneğin:

```
-rwxr-xr-- 1 emre emre 1234 Oct 8 10:00 dosya.txt
```

Açıklama:

* **rwx** → Owner izinleri
* **r-x** → Group izinleri
* **r--** → Others izinleri

---

## Çekirdek (Kernel) İzin Kontrol Sırası

Bir kullanıcı dosyayla işlem yapmaya çalıştığında Linux çekirdeği şu sırayla kontrol eder:

1. Kullanıcı **dosyanın sahibi** ise → owner izinleri uygulanır
2. Değilse, kullanıcı **dosyanın grubuna üyeyse** → group izinleri uygulanır
3. Her iki koşul da sağlanmıyorsa → others izinleri uygulanır

---

# Sayısal (Octal) İzinler

| İzin | Açıklama             | Binary | Sayısal |
| ---- | -------------------- | ------ | ------- |
| r    | read (okuma)         | 100    | 4       |
| w    | write (yazma)        | 010    | 2       |
| x    | execute (çalıştırma) | 001    | 1       |
| -    | izin yok             | 000    | 0       |

Toplam hesap:
**4 + 2 + 1 = 7 (rwx)**

---

## Örnekler

### Herkese tam yetki (ÖNERİLMEZ)

```
chmod 777 dosya.txt
```

Bu izin sonucu:

```
-rwxrwxrwx
```

Tam bir **güvenlik felaketi**.

### Belirli bir izin seti örneği

```
chmod 240 dosya.txt
```

Sonuç:

```
--w-r----
```

---

## Pratikte kullanılan ideal izin setleri

* **chmod 755** → Komut dosyaları, programlar

  * Sahibi yazar, herkes çalıştırabilir.

* **chmod 644** → Metin dosyaları, web sayfaları

  * Sahibi yazar, herkes okur.

* **chmod 700** → Kişiye özel dosyalar

  * Sadece sahibi erişebilir.

* **chmod 600** → SSH anahtarları gibi kritik dosyalar

  * `rw-` (sahibi okur-yazar, diğerleri erişemez)

---

## Örnek Kullanım

Dosyaya içerik eklemek:

```
echo "dosya1" >> dosya.txt
```

---

# /proc, /sys, /run, /root Dizini Kısa Açıklamaları

Bu kısımda temel dizinlerin kısa tanımlarını bulabilirsiniz.

### `/proc`

* Fiziksel olmayan,
* RAM üzerinde çalışan,
* Çekirdek ve işlem bilgilerini tutan **sanal dosya sistemi**.

Örnek:

```
/proc/cpuinfo
```

### `/sys`

* RAM üzerinde çalışan,
* Donanım bilgilerini tutan sistem dizinidir.

### `/run`

* Sistemin çalışma zamanı (runtime) bilgilerini içerir.

### `/root`

* Root kullanıcısının home dizinidir.

---

# Sistem Çökmesine Yol Açabilecek Tehlikeli Komutlar

### ❌ **chmod -R 777 /**

Tüm sistemi güvenliksiz hale getirir.

### ❌ `mv /bin /egitim`

/bin taşındığında:

```
ls → /bin/ls
ls çalışmaz → hiçbir komut çalışmaz :)
```

