# Ayr-k-Matematik-10.Hafta-devi
Ayrık Matematik 10.Hafta Ödevi
# Ayrık Yapılar - 10. Hafta

Ders kapsamında işlenen algoritma basamakları, sahte kod (pseudocode) örnekleri, akış şemaları ve hafta sonu alıştırma çözümleri.

## Algoritma Temelleri

Bir problemin algoritması hazırlanırken izlenen üç temel basamak:
1. Değişkenlerin belirlenmesi
2. Algoritmanın oluşturulması
3. Akış diyagramının çizilmesi

Algoritmanın sahip olması gereken temel özellikler ise **giriş**, **çıkış**, **açıklık**, **sonluluk**, **verimlilik** ve **doğruluk**tur.

---

## Ders İçi Örnekler

### 1. İki Sayının Toplamı
**Değişkenler:** `a` (1. sayı), `b` (2. sayı), `Toplam`

1. Başla
2. `a` değerini oku
3. `b` değerini oku
4. `Toplam = a + b`
5. `Toplam` değerini yazdır
6. Dur

### 2. Masa Lambası Problemi (Akış Mantığı)
* Abajur yanmıyor -> Fiş takılı mı?
  * **Hayır:** Fişi tak.
  * **Evet:** Abajur sağlam mı?
    * **Evet:** Ampulü değiştir.
    * **Hayır:** Yeni bir abajur al ya da abajuru tamir et.

### 3. 1'den 100'e Kadar Sayıların Toplamı (Sahte Kod)

**For döngüsü ile:**
```text
sum := 0
for i := 1 to 100
  sum := sum + i
