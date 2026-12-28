
# Otomatik Şerit Testere Makinesi: Makine Emniyeti ve Siber Güvenlik İncelemesi

> **Akademik çalışma uyarısı**
>
> Bu depo, bir otomatik şerit testere makinesi örneği üzerinden yürütülen bağımsız bir akademik incelemeyi içermektedir. Herhangi bir üretici veya firma tarafından hazırlanmış, onaylanmış ya da yetkilendirilmiş bir çalışma değildir.
>
> Belgelerdeki teknik değerlendirmeler akademik çalışma kapsamında hazırlanmıştır. Gerçek makine üzerinde doğrulama, test veya sertifikasyon yapıldığı anlamına gelmez.

## 1. Projenin Amacı

Bu projenin amacı, otomatik şerit testere makinelerinde makine emniyeti ve siber güvenlik konularını birlikte ele almaktır.

Çalışma kapsamında EN ISO 12100 yaklaşımı temel alınarak risk değerlendirmesi yapılmış, ilgili standartlar incelenmiş ve endüstriyel makinelerde siber güvenlik gereksinimleri değerlendirilmiştir.

Proje aşağıdaki başlıklara odaklanmaktadır:

- Makine üzerindeki olası tehlikelerin belirlenmesi.
- Risklerin değerlendirilmesi ve azaltılmasına yönelik önlemlerin incelenmesi.
- İlgili makine emniyeti standartlarının araştırılması.
- Elektriksel ve mekanik tehlikelerin değerlendirilmesi.
- Endüstriyel ağ güvenliği ve siber güvenlik yaklaşımının incelenmesi.
- Yazılım bileşenlerinin envanteri için SBOM yaklaşımının ele alınması.

## 2. Proje Kapsamındaki Belgeler

| Belge | Açıklama |
|---|---|
| [SWOT Analizi](SWOT_Analizi.md) | Çalışmanın güçlü ve zayıf yönleri ile fırsat ve tehditlerin değerlendirilmesi |
| [Risk Değerlendirmesi](docs/ce-technical-file/risk-assessment-iso-12100.md) | Tehlikelerin, risklerin ve önerilen önlemlerin incelenmesi |
| [Standartlar Matrisi](docs/ce-technical-file/standards-matrix.md) | İlgili standartların ve mevzuatın değerlendirilmesi |
| [Siber Güvenlik ve SBOM Notu](docs/cybersecurity/compliance-and-sbom-note.md) | Endüstriyel ağ güvenliği, SBOM ve ilgili düzenlemelerin incelenmesi |

## 3. Kullanılan Yaklaşım

### Makine Emniyeti

Risk değerlendirmesinde EN ISO 12100 standardının temel yaklaşımı esas alınmıştır.

Bu yaklaşım üç temel aşamadan oluşur:

1. Tasarım yoluyla risklerin ortadan kaldırılması veya azaltılması.
2. Koruyucu önlemlerin ve tamamlayıcı korumaların uygulanması.
3. Kullanım bilgileri ve uyarılarla kalan risklerin açıklanması.

### Standartlar ve Mevzuat

Makine emniyeti, elektriksel güvenlik, kontrol sistemlerinin güvenlikle ilgili bölümleri ve elektromanyetik uyumluluk konuları incelenmiştir.

İlgili standartların makineye uygulanabilirliği ayrıca doğrulanmalıdır. Standartların listelenmesi, makinenin bu standartlara uygun olduğunun kanıtı değildir.

### Siber Güvenlik

Endüstriyel kontrol sistemlerinin güvenliği kapsamında IEC 62443 yaklaşımı ele alınmıştır.

Ayrıca yazılım bileşenlerinin izlenmesi ve güvenlik değerlendirmesinin desteklenmesi amacıyla SBOM (Software Bill of Materials) yaklaşımına yer verilmiştir.

## 4. Proje Sınırlamaları

Bu çalışma akademik bir inceleme ve teknik değerlendirme niteliğindedir.

- Gerçek makine üzerinde fiziksel test ve ölçüm yapılmamıştır.
- Performans seviyesi (PL) doğrulaması gerçekleştirilmemiştir.
- Gürültü, elektromanyetik uyumluluk ve elektriksel güvenlik testleri yapılmamıştır.
- Risk skorları akademik değerlendirme ve mevcut varsayımlara dayanmaktadır.
- Makinenin gerçek donanım ve yazılım mimarisi doğrulanmadığından bazı teknik değerlendirmeler varsayımsaldır.
- Hazırlanan belgeler resmî uygunluk değerlendirmesi, CE belgesi veya üretici beyanı niteliğinde değildir.

## 5. Sonuç

Bu çalışma ile otomatik şerit testere makinelerinde makine emniyeti ve siber güvenlik konuları birlikte değerlendirilmiştir.

Risk değerlendirmesi, standartlar matrisi ve siber güvenlik incelemesi aracılığıyla teknik dokümantasyonun temel bileşenleri ele alınmıştır.

Çalışmanın temel amacı, makine emniyeti ve endüstriyel siber güvenlik konularındaki teorik bilgileri uygulamalı bir akademik incelemeyle pekiştirmektir.

---

**Hazırlayan:** Beyza Nur Ozanalp

**Çalışma türü:** Akademik teknik inceleme

**Not:** Bu depo yalnızca eğitim ve bilgilendirme amacı taşımaktadır. Gerçek makinelerde uygulanmadan önce yetkin kişiler tarafından teknik doğrulama yapılmalıdır.
