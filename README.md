# Data Science Project 25 — TatlıDükkanı Satış Dashboard

**Modül**: Power BI Temelleri (Module 301) • **Süre**: 2-3 saat
**Dersler**: Ders 1 (PowerBI Nedir?) sonrası. Derste henüz görmediğin adımlar (iki yılı birleştirme, slicer) aşağıda anlatılıyor.

---

## 🎯 Proje Senaryosu

İstanbul'da 5 şubesi olan **TatlıDükkanı** zincirinde **junior data analyst** olarak işe başladın. Yöneticin "geçen yılla bu yılı karşılaştıran tek sayfalık bir satış dashboard'u" istiyor — yarın yönetim kuruluna sunulacak.

Bu projede **Ders 1'de gördüğümüz 7 farklı chart tipini** kullanarak satış verilerinden bilgi çıkaracaksın.

---

## 📊 Veri Setleri

`veri-setleri/` klasöründe 2 CSV var (toplam 730 satır):

| Dosya | Satır | Açıklama |
|-------|-------|----------|
| `tatlidukkani_2024.csv` | 365 | 2024 yılı tüm satışlar |
| `tatlidukkani_2025.csv` | 365 | 2025 yılı tüm satışlar (karşılaştırma) |

**Sütunlar**:
```
Tarih, Sube, Musteri_ID, Urun_Kategorisi, Urun_Adi,
Miktar, Birim_Fiyat, Toplam_Tutar, Musteri_Tipi, Odeme_Yontemi
```

**Kategoriler**: Pasta, Kurabiye, İçecek, Dondurma, Kek
**Şubeler**: Beşiktaş, Kadıköy, Şişli, Bakırköy, Üsküdar
**Müşteri tipleri**: Üye (%10 indirim alır), Misafir
**Ödeme yöntemleri**: Nakit, Kredi Kartı, Banka Kartı, Yemek Kartı

---

## 📋 Görevler

Power BI Desktop'ta aşağıdaki **7 chart**'ı içeren tek bir dashboard yap:

### 1. **Bar / Column Chart** — Şubelere Göre Toplam Satış
- X ekseni: Sube
- Y ekseni: SUM(Toplam_Tutar)
- 2024 + 2025 toplam ya da yıl bazında karşılaştırma

### 2. **Line Chart** — Aylık Satış Trendi
- X ekseni: Ay (Tarih'ten ay çıkar)
- Y ekseni: SUM(Toplam_Tutar)
- 2024 vs 2025 — iki seri (legend): iki yılı tek tabloda birleştirdikten sonra (bkz. Proje Kurulumu)
  X eksenine Tarih hiyerarşisinden **Month**, Legend'a **Year** koy

### 3. **Pie / Donut Chart** — Ödeme Yöntemi Dağılımı
- Dilimler: Odeme_Yontemi
- Yüzdelikler görünsün

### 4. **Ribbon Chart** — Kategori Sıralamasının Aylık Değişimi
- Eksen: Ay
- Değer: SUM(Toplam_Tutar)
- Lejand: Urun_Kategorisi
- Hangi kategorinin hangi aylarda öne çıktığı görünsün (örneğin yazın dondurma)

### 5. **Scatter Plot** — Şube × Müşteri Davranışı
- Her nokta bir müşteri olsun: **Values** (detay) alanına `Musteri_ID` koy
- X ekseni: AVG(Miktar) per müşteri
- Y ekseni: SUM(Toplam_Tutar) per müşteri
- Renk: Sube (5 farklı renk)
- Outlier'lar (en çok harcayan) göze çarpsın

### 6. **Funnel Chart** — Müşteri Tipi Hunisi
- Aşamalar: Tüm siparişler → Misafir → Üye
- En pratik kurulum: Category → `Musteri_Tipi`, Values → SUM(Toplam_Tutar).
  "Tüm siparişler" kademesini yanına bir Card ile toplam ciro olarak koyabilirsin
- Üye ve Misafir harcamalarını karşılaştır, **çıkan sonucu yorumla**: üyeler %10
  indirim alıyor — bu farkı nasıl etkilemiş? 1-2 cümle yeter, dashboard'a metin kutusu
  olarak ya da teslim mesajına yazabilirsin
- *(Bonus)* 4. aşama ekle: Üye + premium kategoriler (birim fiyatı en yüksek
  2 kategori: Pasta ve Kek). "Premium" ayrı bir sütun değil, senin koyacağın bir filtre

### 7. **KPI Card'lar** — 3 Önemli Metrik
- **Toplam Ciro 2025**: sadece 2025'in SUM(Toplam_Tutar) değeri. Kartı seç → Filters paneline Tarih
  hiyerarşisinden **Year**'ı sürükle → 2025'i seç
- **Ortalama Sipariş**: AVERAGE(Toplam_Tutar), iki yıl birlikte
- **Tekrar Eden Müşteri**: **hem** 2024'te **hem** 2025'te alışveriş yapan farklı müşteri sayısı.
  Oran olarak da verebilirsin, o zaman neye böldüğünü yaz (örneğin 2024 müşteri sayısı).
  Bu hesap sürükle-bırakla yapılmıyor: DAX ölçüsü yazabilir (Ders 3) ya da sayıyı SQL, Python veya
  Excel ile bulup metin kutusuna yazabilirsin. İkisi de kabul

---

## 📦 Proje Kurulumu

```bash
git clone <your-fork-url>
cd data-science-project-25
```

Power BI Desktop'a yükleme:
- **Get Data → Text/CSV** → `tatlidukkani_2024.csv` ve `tatlidukkani_2025.csv`'yi tek tek yükle
- Transform Data → sütun tiplerini kontrol et (Tarih → Date, sayılar → Decimal)
- İki tabloyu birleştir (önerilir, 2024-2025 karşılaştırmasının en kolay yolu):
  Transform Data → Home → **Append Queries as New** → iki tabloyu seç → adını `tatlidukkani_tum` yap.
  Grafiklerin hepsini bu tablodan kur. Append, Ders 2'de ayrıntılı anlatılıyor

> ### ⚠️ ÖNEMLİ — Fiyat kolonlarını yüklerken (bunu atlarsan tüm sayılar yanlış çıkar)
>
> CSV'deki fiyatlar **nokta ondalıklı**: `71.83` = 71 lira 83 kuruş.
> Power BI **Türkçe** ayarda çalışıyorsa noktayı *binlik ayraç* sanıp atar → `71.83` **`7183`** olur.
> Rakamlar ~100 kat şişer; üstelik bazı satır 10, bazısı 100 kat şiştiği için
> **şube/kategori sıralaman bile yanlış çıkar** — grafiğe bakınca fark edemezsin.
>
> **Doğru yükleme:** Transform Data → `Birim_Fiyat` ve `Toplam_Tutar` kolonlarını seç →
> sağ tık → **Change Type → "Using Locale..."** → Data Type: `Decimal Number`,
> Locale: **English (United States)** → OK. Power BI "Change Column Type" diye sorarsa **Replace current** seç.
> Bunu birleştirmeden önce **iki tabloda da** yap.
>
> Sayılar hâlâ büyükse sütun daha önce tam sayıya çevrilmiştir: Applied Steps'te ilk **Changed Type** adımını seç,
> iki fiyat kolonlarını **Text** yap (**Replace current**), sonra son adımı seçip Using Locale adımını tekrarla.
>
> **Kontrol:** İki yılın toplam cirosu **330.134,75 TL**, ortalama sipariş **452,24 TL**
> çıkmalı. Milyonlar görüyorsan yukarıdaki adımı atlamışsın demektir.

---

## 📤 Submission — Pumble'dan .pbix ve Ekran Görüntüsü Gönder

1. **Dashboard'u tek sayfada topla** — 7 chart yan yana sığsın
2. **Tüm dashboard'un ekran görüntüsünü al** (full screen, 1080p+)
3. **Pumble'dan Burak Alparslan'a özel mesaj (DM) olarak `.pbix` dosyanla birlikte gönder**
   (ölçüler ve ilişkiler ekran görüntüsünde görünmüyor)
4. Mesaj formatı:
   ```
   DS-25 Submission
   Repo: <senin GitHub fork URL'in>
   Ek: proje25.pbix, dashboard.png
   ```
5. Eğitmen kontrol edip "geçti" işaretler — Kaizu'da skor 100 görünür

---

## ✅ Başarı Kriterleri

**Geçmek için şart:**
- [ ] 7 chart hepsi var ve doğru veri
- [ ] 2024 vs 2025 karşılaştırması yapılabiliyor
- [ ] 3 KPI doğru: Toplam Ciro 2025, Ortalama Sipariş, Tekrar Eden Müşteri
- [ ] Funnel'da üye ve misafir farkı 1-2 cümleyle yorumlanmış
- [ ] Sayılar doğru — toplam ciro 330.134,75 TL (bkz. Proje Kurulumu'ndaki locale uyarısı)
- [ ] Slicer (Sube veya Urun_Kategorisi) eklenmiş ve interaktif

**Öneri** (geçmeyi etkilemez):
- [ ] Dashboard tek sayfada toplu (overlapping yok)
- [ ] Renk seçimi tutarlı (tek bir tema)
- [ ] Mevsimsellik göze çarpıyor (örneğin yazın dondurma)
- [ ] Funnel'daki bonus 4. aşama

> 💡 **Slicer'ı henüz görmedik** — Ders 4'te detaylıca işleyeceğiz, ama tek tıklık bir iş:
> Visualizations panelinden **Slicer** görselini seç, Data panelinden `Sube` alanını sürükle.
> Bir tane de `Yıl` için ekle. Şimdiden denemeni istiyoruz.

---

## 💡 İpuçları

- **Tema seç**: Power BI'ın hazır temalarından bir tatlı dükkanı için pastel renkler iyi durur
- **Append Queries**: 2024 + 2025'i tek tabloda birleştirip "Yıl" kolonu ile filter edebilirsin
- **Tarih hierarchy**: Power BI otomatik Year/Quarter/Month hierarchy oluşturur — line chart'ta drill-down kullan
- **Conditional formatting**: KPI kartlarında 2024'e göre büyüme yüzdesi (yeşil/kırmızı) göster

---

## 🚫 Dikkat

- `veri-setleri/` içindeki CSV'leri değiştirme
- `.pbix` dosyasını commit etmene gerek yok (büyük dosya, .gitignore'da exclude)
- Eğitmen kabul kriterleri: görsel kalite + doğru veri analizi
