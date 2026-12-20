# Çırak Kalkanı: sistem şeması
Tarih: 2026-12-20. Durum: taslak. Ayrıntılı konsept için [cirak-gunlugu.md](cirak-gunlugu.md).

MESEM'deki 14-18 yaş çırakları yasak işten korur (**SDG 8.8**) ve okulu bırakmadan önce yakalar (**8.6**). Çırağın sesli notunu yapay zeka işaretler, eski çırak mentor yerinde bakar, öğretmen onaylar ve işyerinin durumu değişir. Güvenlik çekirdeğini İşsizlik Sigortası Fonu öder.

Özgün olan, parçaların birleşimi: yasak iş ve saat denetimi + eski çırak mentor + yapay zekanın yönlendirmesi. Benzerleri: Almanya'da Zubido (yapay zekalı çırak raporu), İsveç'te bölgesel iş güvenliği temsilcileri, Avustralya'da çırak mentorları.

## Ana akış
```mermaid
flowchart LR
    C["1. Çırak<br/>15 yaş, MESEM<br/>Gün sonu 30 sn sesli not"]
    Y["2. Yapay zeka<br/>Notu yazıya döker,<br/>işleri yönetmelikle karşılaştırır"]
    A["3. Abi / Abla<br/>20-23 yaş kalfa<br/>İşaretli atölyeye önce gider"]
    K["4. Koordinatör öğretmen<br/>Bulguyu onaylar,<br/>ustayla konuşur"]
    D["5. İşyeri durumu"]

    C -- "sesli not" --> Y
    Y -- "öncelik listesi" --> A
    A -- "yerinde bulgu" --> K
    K -- "onay" --> D

    subgraph Kovalar["Yapay zekanın üç kovası"]
        direction TB
        Y1["Öğretici iş → portföy"]
        Y2["Öğretmeyen iş: çay, temizlik → uyarı"]
        Y3["Yasak iş / fazla saat → işaret"]
    end
    Y --- Kovalar

    subgraph Durumlar["İşyeri durumları"]
        direction TB
        D1["Güvenli Usta: rozet, çırak önceliği"]
        D2["İzlemede: rehberlik, düzeltme süresi"]
        D3["Bildirildi: yeni çırak yok, müfettişe bildirim"]
    end
    D --- Durumlar

    D3 -. "çırak yönlendirilir" .-> M["Çırak güvenli bir atölyeye geçer,<br/>okulu bırakmaz<br/>↺ döngü 1. adımdan sürer"]

    classDef iyi fill:#d4edda,stroke:#2e7d32,color:#000
    classDef uyari fill:#fff3cd,stroke:#b8860b,color:#000
    classDef ihlal fill:#f8d7da,stroke:#c62828,color:#000
    class Y1,D1 iyi
    class Y2,D2 uyari
    class Y3,D3 ihlal
```
Renkler: yeşil iyi, sarı uyarı, pembe ihlal.

## Güvenceler
- **Çırak neden anlatsın?** Onaylı işler CV'ye dönüşür: çırak kendini ispiyonlamaz, kendi CV'sini yazar.
- **Mentorun ücreti:** Sabit ücret + çırağın devamına bağlı prim. İhlal başına ödeme yok.
- **Mentorun bir rolü daha:** Ustayla çatışmada arabulucu.
- **Kırmızıya düşmek için üçü birden gerekir:** yapay zeka işareti + mentorun yerinde gözlemi + öğretmenin onayı. Tek kaynak yetmez.
- **Çocuk asla cezalandırılmaz**, raporlarda adı geçmez.

## Kim öder?
| Kısım | Kaynak |
|---|---|
| Güvenlik çekirdeği (günlük, mentor ziyaretleri, işyeri durumu) | %100 İşsizlik Sigortası Fonu |
| Ek hizmetler (portföy erişimi, kalfa önceliği) | İsteyen işyeri |
| Pilot | Kalkınma ajansı ya da AB, ILO, UNICEF projeleri |

## Hangi hedefe dokunuyor?
- **8.8:** Çırak yasak işten ve fazla saatten korunur.
- **8.6:** Bırakma riski erken görülür, çırak sistemde kalır.
- **8.5:** Genç kalfaya düzenli ek gelir, meslekte kalır.

**Nasıl ölçeriz?**
| Hedef | Gösterge | Başlangıç değeri | Hedefimiz | Kaynak |
|---|---|---|---|---|
| 8.8 (ana) | Ziyaretlerin uygunsuz işletmeye denk gelme oranı | ~%9,2 (2024: 23.252 / 253.940) | ≥%27, yani 3 kat (pilotta ölçülecek) | MEB'in TBMM yanıtı (NTV, Evrensel aktarımı) |
| 8.6 | Meslek ve teknik ortaöğretimde 20 gün ve üzeri devamsız öğrenci oranı | **%49,78 (2025)**; 2023'te %46,61 | Pilot çıraklarında ≤%42, yani MEB'in kendi 2025 hedefi | [MEB 2025 Yıl Sonu İzleme Raporu, Tablo 6, s. 17](https://orgm.meb.gov.tr/meb_iys_dosyalar/2026_03/69bbb0883fe1f089402773_2024-2028_Stratejik_Plani_2025_Yil_Sonu_Izleme_ve_Degerlendirme_Raporu.pdf) |

MESEM'e özgü bırakma oranı yayımlanmadığı için devamsızlığı kullanıyoruz: bırakmanın en erken ve ölçülebilir işareti devamsızlık. Rapor da devamsızlığın nedenleri arasında çalışma saatlerinin okulla çakışmasını sayıyor. Sınırlılık: oran tüm meslek liselerini kapsıyor; pilotta kendi çıraklarımızın oranını e-Okul'dan ölçeceğiz.

## Sorunun büyüklüğü
- MEB'in 3 Eylül 2026'da TBMM'ye verdiği yanıta göre 2025-2026'da MESEM öğrencileri **9.950 iş kazası** geçirdi, **37 öğrenci öldü**. ([Evrensel](https://www.evrensel.net/haber/6000138/egitim-is-mesemde-rakamlar-celiskili-cocuk-olumleri-13ten-37ye-cikti))
- Bakanlığın Haziran 2026 yanıtında ise 2016'dan beri 3.080 kaza ve 13 ölüm yazıyordu. İki yanıt birbiriyle çelişiyor; İSİG Meclisi en az 20 ölüm sayıyor. ([Evrensel](https://www.evrensel.net/haber/5990397/meb-mesem-ler-hakkinda-verileri-paylasti-3-bin-80-is-kazasi-13-is-cinayeti), [Gazete Oksijen](https://gazeteoksijen.com/turkiye/mesem-bilancosu-10-yilda-13-cocuk-mebin-programinda-oldu-280711)) Güvenilir bir kayıt sisteminin olmaması, bizim sistemin çözmeye çalıştığı sorunun ta kendisi.
- Aynı habere göre iş güvenliği ihlali gerekçesiyle feshedilmiş bir MESEM protokolü yok.

## Açık sorular: bulunanlar (2026-12-20, web taraması)
**1. MESEM'de çıraklığı bırakma oranı kaç?** MESEM'e özgü oran yok, ama MEB'in kendi raporunda güçlü bir yakın gösterge var (2026-12-20 eklendi).
- **Meslek ve teknik ortaöğretimde 20 gün ve üzeri devamsız öğrenci oranı (PG-2.1.2.3, MTEGM):** 2023'te %46,61, 2024'te %40,64, **2025'te %49,78**. 2025 hedefi %42'ydi, tutmadı. Rapor bunun bir nedeni olarak çalışma saatlerinin okulla çakışmasını sayıyor.
- **Meslek ve teknik ortaöğretimde 9. sınıf tekrar oranı (PG-2.1.3.3):** 2023'te %24,86, 2024'te %28,47, **2025'te %38,43** (hedef %23).
- Kaynak: [MEB 2024-2028 Stratejik Planı, 2025 Yıl Sonu İzleme ve Değerlendirme Raporu, Tablo 6, s. 17](https://orgm.meb.gov.tr/meb_iys_dosyalar/2026_03/69bbb0883fe1f089402773_2024-2028_Stratejik_Plani_2025_Yil_Sonu_Izleme_ve_Degerlendirme_Raporu.pdf). Birincil kaynak, PDF'ten okundu.
- Dikkat: bu oran meslek liselerinin tamamını kapsıyor, MESEM'e özgü değil. Sunumda "8.6 için yakın gösterge" diye sunulmalı.
- Eski not:
- Resmi bir oran yayımlanmıyor.
- Okul müdürleri ve öğretmenler, iş bulamayan öğrencilerin kaydının silinmeyip sistemde tutulduğunu söylüyor. Bunlar tanıklık, resmi veri değil. ([Sözcü](https://www.sozcu.com.tr/is-bulamayanlar-okuldan-da-oldu-wp7056614), [Sol haber](https://haber.sol.org.tr/haber/mebin-garantisi-verdigi-sistem-coktu-ogrencilerin-kaydi-siliniyor-331708))
- Yani gerçek bırakma kayıtlarda görünmüyor olabilir. Sunumda "ölçülmüyor" demek daha doğru.

**2. Fondan çırak ücretlerine yılda ne kadar ödeniyor?** ⚠️ Önemli değişiklik var.
- İşletmelere verilen devlet katkısı **2025-2026 eğitim yılının sonunda bitti**. Dayanağı olan 3308 sayılı kanunun geçici 12. maddesinin süresi doldu. Öğrencinin ücret hakkı sürüyor ama ücreti artık tamamen işletme ödüyor. Katkının yeniden başlaması için kanun değişikliği gerekiyor ve çalışma sürüyor. Kaynaklar çoğunlukla haber siteleri, Resmî Gazete'den doğrulanmalı. ([Milli Gazete](https://www.milligazete.com.tr/mesem-devlet-destegi-neden-kesildi-2026-isletmelere-odeme-neden-yapilmiyor-destek-tamamen-kaldirildi-mi), [Karar](https://www.karar.com/ekonomi-haberleri/2026-mesem-devlet-destegi-kaldirildi-mi-ogrencilerin-staj-maaslarini-2082593))
- Geçmişte ödenen tutar için resmi rakam bulunamadı. Eğitim-İş, İşsizlik Fonu'ndan MESEM yoluyla 7,1 milyar TL'den fazla aktarıldığını iddia ediyor; bu bir sendika iddiası. ([BirGün](https://www.birgun.net/haber/mesem-somurusu-suruyor-patrona-tesvik-maaslara-fren-743599))
- **Fon argümanına etkisi:** "Devlet zaten ödüyor" cümlesi artık geçerli değil. Onun yerine: *"Devlet katkısı yeniden başlayacaksa şartsız başlamasın; katkı, çırağın güvende olduğunu ve gerçekten öğrendiğini gösteren bir sisteme bağlansın."* Yeni kanun yazılırken önerilecek bir şart olarak sunmak zamanlama açısından daha güçlü.

**3. Öğretmen başına kaç çırak düşüyor, ziyaret ne sıklıkta?** Bulunamadı.
- 2025-2026'da yaklaşık **492.277 MESEM öğrencisi** var. Başka bir raporda 509.085 geçiyor. ([BirGün](https://www.birgun.net/haber/mesem-somurusu-suruyor-patrona-tesvik-maaslara-fren-743599), [Sol haber](https://haber.sol.org.tr/haber/ogrenci-sayilarinda-mesleki-teknik-liseler-geriliyor-mesemler-yukseliyor-409302))
- 2024'te **253.940 işletme denetlendi, 23.252'si uygunsuz bulundu** (yaklaşık %9). ([NTV](https://www.ntv.com.tr/turkiye/meslek-liselerini-tercihte-dikkat-cekici-artis-1723031), [Evrensel](https://www.evrensel.net/haber/6000138/egitim-is-mesemde-rakamlar-celiskili-cocuk-olumleri-13ten-37ye-cikti))
- **Kural:** Ortaöğretim Kurumları Yönetmeliği'ne göre aynı işletmede en fazla 15 öğrenci için bir koordinatör öğretmen görevlendirilir ve aynı öğrenci grubu için koordinatörlük haftada bir defa verilir. "Haftada bir" ziyaret sıklığı değil, görevlendirme kuralıdır; yönetmelikte sabit bir ziyaret sıklığı bulunamadı. ([mevzuat.gov.tr](https://mevzuat.gov.tr/File/GeneratePdf?mevzuatNo=18812&mevzuatTur=KurumVeKurulusYonetmeligi&mevzuatTertip=5); madde numarası teyit edilmeli)
- **Tek il örneği (Tekirdağ, MEB sitesinden haberde derlenmiş):** 11 MESEM, 2.388 işletme, 16.762 öğrenci, 1.515 öğretmen, yani öğretmen başına yaklaşık 11 öğrenci. ([Kısa Dalga, 05.11.2026](https://kisadalga.net/amp/haber/ozel-haber/mesemde-denetim-cikmazi-bakanlik-sorulari-yanitsiz-birakiyor-cocuklar-risk-altinda-141397))
- **Ziyaret sayısı:** MEB bilgi edinme başvurularında ziyaret sayısını ve sıklığını yanıtlamamış (aynı haber). Eski bir öğrenci "ayda bir geliyordu" diyor; bu tek kişinin tanıklığı.
- **Yorum:** Ziyaret verisinin hiç yayımlanmaması bizim argümanımızı destekliyor: bugün hangi atölyeye ne sıklıkla gidildiği ölçülmüyor, sistem bunu kaydeder.

**4. Çırakların ne kadarı büyük işletmede, ne kadarı küçük esnafta?** Bulunamadı.
- Resmi bir dağılım yok.
- Haberler oto tamirci, elektrikçi, kasap ve berber gibi küçük işletmelerin ağırlıkta olduğunu gösteriyor. ([Diken](https://www.diken.com.tr/?p=1700894))
- Ulusal dağılım yine bulunamadı. Tekirdağ'da (OSB ağırlıklı) MESEM'e bağlı işletme başına ortalama yaklaşık 73 çalışan var (173.305 işçi / 2.388 işletme, Kısa Dalga haberindeki MEB verisinden bizim hesabımız). Yani OSB illerinde büyük işletmeler de çırak alıyor; bu, ilk müşteri olarak OSB ve büyük şirketler fikrini destekliyor.

**Not: kaza rakamları kaynağa göre çelişiyor.** 9.950 kaza / 37 ölüm (2025-26, Evrensel), 31 Aralık 2025'e kadar 2.068 kaza / 10 ölümlü (başka bir TBMM yanıtı, haber aktarımı), toplam 31.747 öğrenci kazası (TBMM yanıtı, Kısa Dalga aktarımı). Sunumda tek rakam kullanılacaksa kaynağıyla birlikte, "MEB'in kendi verileri bile çelişkili" notuyla verilmeli.

**Sıradaki adım:** Bulunamayan rakamlar için TBMM soru önergesi yanıtları, MEB'in MESEM istatistikleri ve Sayıştay raporları taranabilir.
