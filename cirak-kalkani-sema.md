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

## Açık sorular
- [ ] MESEM'de çıraklığı bırakma oranı kaç?
- [ ] Fondan çırak ücretlerine yılda ne kadar ödeniyor? (Devlet katkısının güncel oranları doğrulanacak.)
- [ ] Öğretmen başına kaç çırak düşüyor, ziyaret ne sıklıkta yapılıyor?
- [ ] Çırakların ne kadarı büyük işletmede, ne kadarı küçük esnafta?
