
# Siber Güvenlik ve SBOM İncelemesi (Akademik Taslak)

> **Akademik çalışma uyarısı:** Bu belge, otomatik şerit testere makinelerinde değerlendirilebilecek siber güvenlik konularını ve SBOM yaklaşımını incelemek amacıyla hazırlanmıştır. Gerçek bir makine üzerinde siber güvenlik testi, ağ analizi, zafiyet taraması veya uygunluk değerlendirmesi yapılmamıştır. Herhangi bir üretici tarafından hazırlanmış ya da onaylanmış bir belge değildir.

## 1. Amaç ve Kapsam

Bu çalışmanın amacı, endüstriyel makinelerde makine emniyeti ile siber güvenlik arasındaki ilişkiyi incelemek ve yazılım bileşenlerinin takibinde kullanılan SBOM yaklaşımını açıklamaktır.

Çalışma kapsamında aşağıdaki konular ele alınmaktadır:

- Endüstriyel kontrol sistemlerinde olası siber güvenlik riskleri.
- Ağ erişimi ve kullanıcı yetkilendirmesi.
- Yazılım güncellemelerinin güvenli yönetimi.
- Makine emniyeti fonksiyonlarının siber olaylardan etkilenmesinin önlenmesi.
- Yazılım bileşenlerinin envanterinin oluşturulması.
- IEC 62443 standart ailesi ve Cyber Resilience Act (CRA) hakkında genel inceleme.

Makinenin gerçek kontrol sistemi, ağ bağlantıları, yazılım bileşenleri ve donanım mimarisi bilinmediğinden bu belge genel bir akademik değerlendirme niteliğindedir.

## 2. Endüstriyel Sistemlerde Siber Güvenlik

Endüstriyel makinelerde kullanılan kontrol sistemleri, yazılım ve ağ bileşenleri üzerinden çeşitli güvenlik risklerine maruz kalabilir.

Bu riskler yalnızca veri kaybına değil, üretim süreçlerinin kesintiye uğramasına ve bazı durumlarda makine emniyetinin olumsuz etkilenmesine de neden olabilir.

### 2.1 Olası Riskler

| Risk ID | Risk | Olası sonuç |
|---|---|---|
| SG-01 | Kontrol ekranının veya yazılımının çalışmayı durdurması | Üretim kesintisi veya kontrol kaybı |
| SG-02 | Yetkisiz kullanıcı erişimi | Kontrol ayarlarının izinsiz değiştirilmesi |
| SG-03 | Ağ üzerinden gerçekleştirilen saldırılar | Kontrol sisteminin veya üretim sürecinin etkilenmesi |
| SG-04 | Güvenilir olmayan yazılım güncellemeleri veya harici ortamlar | Zararlı yazılım bulaşması ve sistem bütünlüğünün bozulması |
| SG-05 | Yetkisiz parametre değişiklikleri | Güvenli çalışma koşullarının bozulması |

Bu riskler olası senaryolardır. Makinede bu risklere neden olabilecek belirli bir donanım veya bağlantının bulunduğu doğrulanmış değildir.

### 2.2 Önerilen Güvenlik Önlemleri

| Güvenlik alanı | Önerilen önlem | Amaç |
|---|---|---|
| Ağ güvenliği | Ağ segmentasyonu ve güvenlik duvarı | Sistemler arasındaki erişimi sınırlandırmak |
| Kullanıcı yönetimi | Rol tabanlı erişim kontrolü (RBAC) | Kullanıcıların yalnızca yetkili oldukları işlemleri yapmasını sağlamak |
| Kimlik doğrulama | Güçlü parola ve uygun olduğunda çok faktörlü kimlik doğrulama | Yetkisiz erişim riskini azaltmak |
| Uzaktan erişim | Güvenli ve kontrollü uzaktan erişim yöntemleri | Dış bağlantılardan kaynaklanan riskleri azaltmak |
| USB ve harici ortamlar | Harici ortamların kontrol edilmesi | Zararlı yazılım bulaşma ihtimalini azaltmak |
| Yazılım güncellemeleri | Güvenilir kaynaktan alınan ve bütünlüğü doğrulanan güncellemeler | Yazılım bütünlüğünü korumak |
| Olay kayıtları | Güvenlik olaylarının kayıt altına alınması | Şüpheli işlemlerin incelenmesini kolaylaştırmak |
| Yedekleme | Düzenli ve güvenli yedekleme | Arıza veya saldırı sonrasında kurtarmayı kolaylaştırmak |

Bu önlemler öneri niteliğindedir; makinede uygulandıkları anlamına gelmez.

## 3. IEC 62443 Yaklaşımı: Zone ve Conduit

IEC 62443 standart ailesi, endüstriyel otomasyon ve kontrol sistemlerinin siber güvenliğinin değerlendirilmesinde kullanılan temel referanslardan biridir.

Bu yaklaşımda sistemler güvenlik ihtiyaçlarına göre bölgelere (Zone), bölgeler arasındaki iletişim yolları ise bağlantılara (Conduit) ayrılabilir.

Örnek bir kavramsal mimari aşağıdaki gibi düşünülebilir:

```text
       Kurumsal Ağ / İnternet
                 |
        Güvenlik Duvarı
                 |
       +-------------------+
       |   Zone 1          |
       | Ağ Geçidi ve      |
       | İzleme Sistemleri |
       +-------------------+
                 |
          Kontrollü İletişim
                 |
       +-------------------+
       |   Zone 2          |
       | Makine Kontrol    |
       | Sistemleri        |
       +-------------------+
                 |
       Güvenli Donanım ve
       Kontrol Bağlantıları
                 |
       +-------------------+
       |   Zone 3          |
       | Güvenlik          |
       | Fonksiyonları     |
       +-------------------+
```

**Önemli:** Bu şema gerçek makinenin ağ mimarisini göstermemektedir. Yalnızca Zone ve Conduit yaklaşımını açıklamak için hazırlanmış kavramsal bir örnektir. Gerçek mimari, makineye ait elektrik ve ağ şemaları incelenerek oluşturulmalıdır.

### 3.1 Güvenlik Fonksiyonlarının Bağımsızlığı

Acil durdurma ve koruyucu kilitleme gibi makine emniyeti fonksiyonları, sıradan bir kontrol bilgisayarına veya güvenilirliği doğrulanmamış ağ bağlantısına bağımlı bırakılmamalıdır.

Güvenlikle ilgili kontrol sistemlerinin tasarımı, gerekli performans ve güvenilirlik koşulları dikkate alınarak ilgili makine emniyeti standartlarına göre değerlendirilmelidir.

Siber güvenlik önlemleri, fonksiyonel güvenlik gerekliliklerinin yerine geçmez.

## 4. SBOM (Software Bill of Materials)

SBOM, bir yazılım ürününde kullanılan bileşenlerin ve bunlar arasındaki bağımlılıkların kayıt altına alınmasını sağlayan yazılım malzeme listesidir.

SBOM sayesinde:

- Kullanılan yazılım bileşenleri takip edilebilir.
- Bileşenlerin sürüm bilgileri incelenebilir.
- Bilinen güvenlik açıklarıyla ilişkili bileşenler belirlenebilir.
- Lisans bilgilerinin takibi kolaylaştırılabilir.
- Yazılım güncellemelerinin etkileri değerlendirilebilir.

### 4.1 SBOM İçeriğinde Bulunabilecek Bilgiler

| Alan | Açıklama |
|---|---|
| Bileşen adı | Yazılım veya kütüphanenin adı |
| Sürüm | Kullanılan bileşenin sürümü |
| Tedarikçi | Bileşeni sağlayan kuruluş |
| Lisans | Yazılımın lisans bilgisi |
| Benzersiz kimlik | PURL veya CPE gibi tanımlayıcılar |
| Bağımlılıklar | Bileşenler arasındaki ilişkiler |
| Üretim bilgisi | SBOM'un oluşturulma tarihi ve hazırlayan bilgisi |
| Güvenlik bilgisi | İlgili bileşenlere ait bilinen zafiyet kayıtları |

SBOM oluşturmak için CycloneDX veya SPDX gibi yaygın biçimler kullanılabilir.

### 4.2 Akademik SBOM Şablonu

Aşağıdaki tablo gerçek bir makine envanteri değildir. SBOM hazırlanırken doldurulabilecek örnek bir şablondur.

| No | Bileşen kategorisi | Bileşen adı | Sürüm | Tedarikçi | Lisans |
|---|---|---|---|---|---|
| 1 | İşletim sistemi | Doğrulanacak | Belirlenecek | Belirlenecek | Belirlenecek |
| 2 | Kontrol yazılımı | Doğrulanacak | Belirlenecek | Belirlenecek | Belirlenecek |
| 3 | Yazılım kütüphanesi | Doğrulanacak | Belirlenecek | Belirlenecek | Belirlenecek |
| 4 | Haberleşme bileşeni | Doğrulanacak | Belirlenecek | Belirlenecek | Belirlenecek |
| 5 | Firmware | Doğrulanacak | Belirlenecek | Belirlenecek | Belirlenecek |
| 6 | Sürücü ve yardımcı yazılımlar | Doğrulanacak | Belirlenecek | Belirlenecek | Belirlenecek |

**Not:** Makinenin yazılım envanterine erişim bulunmadığından tabloda gerçek bileşen, sürüm veya tedarikçi bilgisi verilmemiştir.

### 4.3 SBOM Yönetim Süreci

Bir SBOM yönetim süreci genel olarak aşağıdaki adımlardan oluşabilir:

1. Yazılım bileşenlerinin belirlenmesi.
2. Bileşenlerin sürüm ve tedarikçi bilgilerinin kaydedilmesi.
3. SBOM dosyasının oluşturulması.
4. Bilinen güvenlik açıklarının takip edilmesi.
5. Güncelleme ve güvenlik yamalarının değerlendirilmesi.
6. SBOM kayıtlarının yeni sürümlerle güncellenmesi.

Bu adımlar, yazılım bileşenlerinin yaşam döngüsü boyunca takip edilmesine yardımcı olur.

## 5. Cyber Resilience Act (CRA) - Regulation (EU) 2024/2847

Cyber Resilience Act (CRA), dijital öğeler içeren ürünler için Avrupa Birliği tarafından oluşturulan yatay siber güvenlik düzenlemesidir.

Düzenlemenin amacı, ürünlerin tasarımından kullanım sürecine kadar siber güvenlik gerekliliklerinin dikkate alınmasını sağlamaktır.

### 5.1 Temel Bilgiler

| Konu | Açıklama |
|---|---|
| Mevzuat | Regulation (EU) 2024/2847 |
| Yürürlüğe giriş | 10 Aralık 2024 |
| Genel uygulama tarihi | 11 Aralık 2027 |
| Güvenlik olayı bildirimleri | İlgili 14. madde kapsamındaki yükümlülükler 11 Eylül 2026 tarihinde uygulanmaya başlamıştır |
| Kapsam | AB pazarında sunulan ve dijital öğeler içeren ürünler |
| Temel yaklaşım | Güvenli tasarım, zafiyet yönetimi ve ürün yaşam döngüsü boyunca siber güvenlik |

Kaynak: [EUR-Lex - Regulation (EU) 2024/2847](https://eur-lex.europa.eu/eli/reg/2024/2847/oj).

### 5.2 SBOM ve CRA İlişkisi

CRA'nın üreticilere yönelik yükümlülükleri kapsamında ürünlerde kullanılan bileşenlerin ve bilinen zafiyetlerin belirlenmesi önemlidir.

Yönetmeliğin 13. maddesi, kapsam dahilindeki ürünler için bileşenlerin ve zafiyetlerin belgelenmesini; uygun durumlarda makine tarafından okunabilir bir SBOM hazırlanmasını öngörür.

Ancak bu yükümlülüklerin hangi ürün ve ekonomik işletmeci için geçerli olduğu, ürünün kapsamı ve ilgili mevzuat hükümleri dikkate alınarak belirlenmelidir.

### 5.3 Bu Akademik Çalışmayla İlişkisi

Bu projede CRA aşağıdaki konularla ilişkilendirilmiştir:

- Yazılım bileşenlerinin envanterinin tutulması.
- Bilinen güvenlik açıklarının takip edilmesi.
- Güvenli yazılım güncelleme süreçleri.
- Yetkisiz erişimin önlenmesi.
- Ürün yaşam döngüsü boyunca güvenlik yaklaşımı.

Bu bölüm mevzuat hakkında genel bilgilendirme amacı taşır. Herhangi bir ürün için CRA uygunluğu veya hukuki yükümlülük değerlendirmesi yapıldığı anlamına gelmez.

## 6. Cybersecurity Act - Regulation (EU) 2019/881

Cybersecurity Act, Avrupa Birliği Siber Güvenlik Ajansı (ENISA) ve AB genelindeki siber güvenlik sertifikasyon çerçevesine ilişkin düzenlemedir.

| Konu | Açıklama |
|---|---|
| Mevzuat | Regulation (EU) 2019/881 |
| Kurum | ENISA |
| Amaç | AB genelinde siber güvenlik sertifikasyon çerçevesinin oluşturulması |
| Sertifikasyon | Bilgi ve iletişim teknolojisi ürünleri, hizmetleri ve süreçleri için sertifikasyon çerçevesi |
| Bu çalışmadaki yeri | Genel mevzuat ve sertifikasyon bağlamı |

Bu akademik çalışma kapsamında herhangi bir AB siber güvenlik sertifikası alınmamış veya sertifikasyon değerlendirmesi yapılmamıştır.

## 7. Makine Emniyeti ve Siber Güvenlik İlişkisi

Siber güvenlik olayları, endüstriyel makinelerin kontrol sistemlerini etkileyerek makine emniyeti açısından da risk oluşturabilir.

| Risk ID | Konu | Değerlendirilebilecek önlem | İlgili referans |
|---|---|---|---|
| SG-01 | Kontrol yazılımının çalışmayı durdurması | Arıza durumunda güvenli davranışın tasarlanması | IEC 62443 ve ilgili makine emniyeti standartları |
| SG-02 | Yetkisiz kullanıcı erişimi | Kimlik doğrulama ve rol tabanlı yetkilendirme | IEC 62443-3-3 |
| SG-03 | Ağ üzerinden saldırılar | Ağ segmentasyonu ve kontrollü iletişim | IEC 62443-3-2 / IEC 62443-3-3 |
| SG-04 | Yazılım güncellemesi ve harici ortamlar | Güvenilir güncelleme ve bileşen takibi | IEC 62443-4-1 / IEC 62443-4-2 |
| SG-05 | Kontrol parametrelerinin değiştirilmesi | Yetki sınırlandırması ve işlem kayıtları | IEC 62443-3-3 |

Buradaki önlemler öneri niteliğindedir. Makine üzerinde uygulandıkları veya test edildikleri iddia edilmemektedir.

## 8. Açık Maddeler ve Gelecekte Yapılabilecek Çalışmalar

Gerçek bir endüstriyel sistem üzerinde kapsamlı değerlendirme yapılması durumunda aşağıdaki çalışmalar gerçekleştirilebilir:

1. Makinenin gerçek donanım ve yazılım envanterinin çıkarılması.
2. Yazılım bileşenlerine ait SBOM dosyasının oluşturulması.
3. İlgili bileşenler için güvenlik açığı taramasının yapılması.
4. Ağ mimarisinin ve bağlantı noktalarının incelenmesi.
5. Kullanıcı yetkilerinin ve kimlik doğrulama yöntemlerinin değerlendirilmesi.
6. IEC 62443 yaklaşımına göre güvenlik risklerinin incelenmesi.
7. CRA kapsamının ve ilgili yükümlülüklerin teknik ve hukuki açıdan değerlendirilmesi.

**Bu akademik çalışma kapsamında yukarıdaki saha incelemeleri, taramalar ve doğrulama çalışmaları gerçekleştirilmemiştir.**

## 9. Sonuç

Bu çalışmada endüstriyel makinelerde siber güvenliğin önemi, IEC 62443 yaklaşımı, SBOM kavramı ve Avrupa Birliği'nin Cyber Resilience Act düzenlemesi incelenmiştir.

Makine emniyeti ile siber güvenlik arasındaki ilişki ele alınarak olası riskler ve değerlendirilebilecek önlemler açıklanmıştır.

Çalışma, gerçek bir makine üzerinde test veya doğrulama yapılmadan hazırlanmış akademik bir incelemedir. Bu nedenle resmî siber güvenlik değerlendirmesi, penetrasyon testi, uygunluk belgesi veya sertifikasyon niteliği taşımaz.

---

**Hazırlayan:** Beyza Nur Ozanalp

**Belge niteliği:** Akademik siber güvenlik ve SBOM incelemesi
