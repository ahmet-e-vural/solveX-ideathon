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

## Sorunun büyüklüğü
- MEB'in 3 Eylül 2026'da TBMM'ye verdiği yanıta göre 2025-2026'da MESEM öğrencileri **9.950 iş kazası** geçirdi, **37 öğrenci öldü**. ([Evrensel](https://www.evrensel.net/haber/6000138/egitim-is-mesemde-rakamlar-celiskili-cocuk-olumleri-13ten-37ye-cikti))
- Bakanlığın Haziran 2026 yanıtında ise 2016'dan beri 3.080 kaza ve 13 ölüm yazıyordu. İki yanıt birbiriyle çelişiyor; İSİG Meclisi en az 20 ölüm sayıyor. ([Evrensel](https://www.evrensel.net/haber/5990397/meb-mesem-ler-hakkinda-verileri-paylasti-3-bin-80-is-kazasi-13-is-cinayeti), [Gazete Oksijen](https://gazeteoksijen.com/turkiye/mesem-bilancosu-10-yilda-13-cocuk-mebin-programinda-oldu-280711)) Güvenilir bir kayıt sisteminin olmaması, bizim sistemin çözmeye çalıştığı sorunun ta kendisi.
- Aynı habere göre iş güvenliği ihlali gerekçesiyle feshedilmiş bir MESEM protokolü yok.

## Açık sorular: bulunanlar (2026-12-20, web taraması)
**1. MESEM'de çıraklığı bırakma oranı kaç?** Bulunamadı.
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
- Koordinatör öğretmen sayısı bulunamadı. Bakanın "öğretmenler haftada bir ziyaret ediyor" açıklaması hâlâ doğrulanmadı.

**4. Çırakların ne kadarı büyük işletmede, ne kadarı küçük esnafta?** Bulunamadı.
- Resmi bir dağılım yok.
- Haberler oto tamirci, elektrikçi, kasap ve berber gibi küçük işletmelerin ağırlıkta olduğunu gösteriyor. ([Diken](https://www.diken.com.tr/?p=1700894))

**Sıradaki adım:** Bulunamayan rakamlar için TBMM soru önergesi yanıtları, MEB'in MESEM istatistikleri ve Sayıştay raporları taranabilir.
