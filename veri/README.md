# Çırak Kalkanı veri setleri

CSV dosyaları noktalı virgülle ayrılır; Türkçe Excel'de doğrudan açılır.

| Dosya | İçinde ne var? | Ne için? |
|---|---|---|
| `01_istatistikler.csv` | Kaynaklı sayılar ve bulunamayanlar | Sunum, jüri soruları |
| `02_is_kurallari.csv` | Etiketleme kuralları ve dayanakları | Yapay zekaya verilecek kurallar |
| `03_kurgusal_notlar.csv` | 160 **kurgusal** çırak notu, 8 meslek | Yapay zekayı deneme, demo |
| `04_demo_ziyaret_sirasi.csv` | 24 **kurgusal** işletmenin ziyaret sırası | Öğretmen ekranı demosu |

## Etiketler
- **yesil:** gözetim altında öğretici iş, CV'ye aday
- **sari:** meslek öğretmeyen iş ya da istenip yapılmayan riskli iş
- **kirmizi:** öğretmen kontrol etmeli. "Hukuken yasak" demek **değildir**
- **belirsiz:** bilgi yetersiz, çırağa soru sorulur
- **acil = evet:** çocuk yaralandı, şiddet gördü, bedensel belirtisi sürüyor ya da tehlike yarın da sürecek

## Nasıl hazırlandı?
1. Neon 160 notu kurallara göre yazdı ve etiketledi.
2. Neon, etiketleri görmeden notları yeniden etiketledi. Uyum %100 çıktı.
3. Claude notları okudu. 12 notun etiketini, 6 notun acil bilgisini değiştirdi (`duzeltme` sütunu).
4. `04` dosyası `03`'ten hesaplandı. Sıralama: acil, kırmızı, reddedilen riskli iş, sarı, kayıtsız hafta.

## Sınırlar
- Notlar gerçek çocuklara ait değildir. "Çıraklar böyle söylüyor" ya da "çırakların şu kadarı risk altında" demek için **kullanılamaz**. Dağılımı biz seçtik.
- %100 uyum başarı ölçüsü değildir: aynı model, aynı kurallarla etiketledi. Gerçek konuşma daha zor olacaktır.
- Yapay zekayı ayarlarken yalnızca `gelistirme` bölümünü kullanın, `test` bölümünü en sona saklayın.
- MESEM öğrencilerinin yapabileceği işleri MEB belirliyor (Yönetmelik md. 5/A). Kuralları pilottan önce bir iş güvenliği uzmanı ve koordinatör öğretmen kontrol etmeli.
