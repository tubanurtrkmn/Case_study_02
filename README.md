## veri dosyasnı büyüklüğü nedeniyle githuba ekleneyemedim.Dosya çalıştırılmadan önce eklenmelidir
## Senaryo

Amasya ilindeki 3 ilçenin (Hamamözü, Gümüşhacıköy, Göynücek) elektrik tüketim ve
ödeme verilerini analiz ederek müşteri davranışlarını anlama çalışması. Veri seti
2023-2025 arası ~2.74M kayıt içerir (Tahsilat, Tahsilat 1, Tahakkuk × 3 ilçe).

## Notebook Özetleri

### notebook_01 — Veri Keşfi ve Tanımlayıcı İstatistik
- 5 sayfanın yüklenmesi ve `.info()` / `.describe()` / `.head()` incelemesi
- İlçe bazında benzersiz müşteri sayıları (Hamamözü: 2,981 · Gümüşhacıköy: 18,190 · Göynücek: 7,128)
- `pd.concat` ile 3 Tahakkuk sayfasının birleştirilmesi (toplam 1,185,698 kayıt)
- `kwh` sütununda eksik/negatif/aykırı değer tespiti (151 negatif kayıt, eksik değer yok)
- Hesap sınıfına göre ortalama/medyan/std tüketim tablosu (Mesken oranı %86.6)

### notebook_02 — Veri Görselleştirme
- 3 ilçenin hesap sınıfı dağılımı — subplot
- Aylık ortalama tüketim — mevsimsel trend çizgi grafiği
- Tahsilat sayfası İlçe/Şube dağılımları — bar chart
- Zamanında/geç ödeme oranları — pasta grafiği (%86 zamanında/erken)
- kWh dağılımı — histogram + box plot (outlier işaretlemeli)

### notebook_03 — Veri Hikayesi Anlatımı
Problem tanımı → hipotez → analiz → bulgular → iş önerisi akışıyla üç görev:
1. **İlçe Karşılaştırma:** Hamamözü'nün düşük tüketiminin hem hesap kompozisyonu
   hem de yapısal (konut başı) nedenlerinin ayrıştırılması
2. **Müşteri Segmentasyonu:** Tüketim × ödeme davranışına göre 9 segment,
   4 öne çıkan iş grubu ve öneriler
3. **(Bonus) Tahsilat Performans Analizi:** En riskli hesap sınıflarının
   bireysel değil kurumsal/belediye hesapları olduğu bulgusu

## Doğrulanan Referans Değerler

| Metrik | Değer |
|---|---|
| Toplam Tahakkuk kaydı | 1,185,698 |
| Toplam benzersiz müşteri | 28,290 |
| Genel ortalama tüketim | 92.6 kWh |
| Genel medyan tüketim | 46.6 kWh |
| Std sapma | 950.4 |
| Min / Max kWh | -25,371 / 153,576 |
| Mesken oranı | %86.6 |
| Zamanında/erken ödeme oranı | %86.0 |

Tüm değerler case study dokümanındaki referans tablolarla doğrulanmıştır.

## Kurulum

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```
