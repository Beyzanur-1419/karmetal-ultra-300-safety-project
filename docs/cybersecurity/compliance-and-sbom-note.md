# Siber Güvenlik Uyumluluk ve SBOM Notu (Akademik Taslak)

> ⚠️ **AKADEMİK SİMÜLASYON / TASLAK.** Bu not resmî bir siber güvenlik değerlendirmesi, penetrasyon testi veya sertifikasyon değildir. Onaylanmış kuruluş / akredite kuruluş yerine geçmez. Bileşen listesi **varsayımsal örnektir**, gerçek makine envanteri değildir.

## 1. Amaç ve Kapsam

ULTRA 300x300 şerit testere makinesinin 15,6" endüstriyel PC'si ve ağ bağlantıları üzerinden oluşabilecek siber risklerin, makine emniyetiyle (risk değerlendirmesi HP-01…HP-05) bağlantısını kurmak. Güvenlik fonksiyonlarının (E-stop, siperlik kilidi, STO) ağdan ve PC'den **bağımsız** olması temel ilkedir.

## 2. IEC 62443 Zone / Conduit Segmentasyonu (önerilen)

```text
[Kurumsal / İnternet]  ── (Güvenlik duvarı / VPN, yalnızca izleme)
        │  C1: Conduit (IEC 62443-3-3 SR 5.x)
┌───────▼─────────────── Zone Z1: Makine Üstü Ağ (DMZ) ────────────────┐
│  Switch / Router, uzaktan izleme geçidi (salt-okunur)                │
└───────┬───────────────────────────────────────────────────────────────┘
        │  C2: Conduit (kısıtlı portlar, kimlik doğrulamalı)
┌───────▼──────────────── Zone Z2: Makine Kontrol ──────────────────────┐
│  15,6" Endüstriyel PC (HMI + kontrol yazılımı), servo sürücüler,      │
│  I/O, varsayım: PLC                                                   │
└───────┬───────────────────────────────────────────────────────────────┘
        │  C3: Donanım hatları (ağ DEĞİL)
┌───────▼──────────────── Zone Z3: Güvenlik Fonksiyonu ─────────────────┐
│  Emniyet rölesi / güvenlik PLC, E-stop, siperlik kilit, STO girişleri │
│  → Ağ erişimi YOK                                                     │
└───────────────────────────────────────────────────────────────────────┘
```

| Zone | Hedef SL (SL-T, öneri) | Gerekçe |
|------|------------------------|---------|
| Z1 | SL 2 | Dış bağlantı yüzeyi |
| Z2 | SL 2 | Operasyonel veri bütünlüğü |
| Z3 | SL 3 (donanımsal izolasyon) | Emniyet fonksiyonu bütünlüğü |

**Temel kurallar:** varsayılan şifre yok; gereksiz portlar kapalı; rol bazlı yetki (operatör/bakım/üretici); USB denetimi; güvenlik parametresi değişiminde ayrı yetki ve günlük kaydı; zaman damgalı olay günlüğü; IEC TS 63074'e göre güvenlik fonksiyonunun siber saldırı ile devre dışı bırakılamaması.

## 3. SBOM (Yazılım Malzeme Listesi) Envanteri: ŞABLON

> Aşağıdaki satırlar **örnek kategorilerdir**. Gerçek sürüm, tedarikçi ve lisans bilgileri **DOLDURULACAK**. Uydurma sürüm numarası verilmemiştir.

**Biçim önerisi:** CycloneDX veya SPDX. Asgari alanlar: tedarikçi, bileşen adı, sürüm, benzersiz kimlik (PURL/CPE), bağımlılık ilişkisi, SBOM yazarı, zaman damgası (NTIA asgari unsurları ile uyumlu).

| # | Katman | Bileşen (kategori) | Sürüm | Tedarikçi | Lisans | Ağ ile temas | Bilinen açık takibi |
|---|--------|--------------------|-------|-----------|--------|--------------|---------------------|
| 1 | İşletim sistemi | Endüstriyel PC işletim sistemi | DOLDURULACAK | DOLDURULACAK | DOLDURULACAK | Evet | CVE/KEV takibi |
| 2 | Uygulama | HMI/kontrol uygulaması (üretici) | DOLDURULACAK | Üretici | Ticari | Evet | Üretici PSIRT |
| 3 | Çalışma zamanı | .NET / Qt / Python vb. | DOLDURULACAK | DOLDURULACAK | DOLDURULACAK | Dolaylı | Evet |
| 4 | Kütüphane | TLS/kripto kütüphanesi | DOLDURULACAK | DOLDURULACAK | DOLDURULACAK | Evet | Evet |
| 5 | Haberleşme | Fieldbus yığını (ör. EtherCAT/CANopen, **varsayım**) | DOLDURULACAK | DOLDURULACAK | DOLDURULACAK | Evet (yerel) | Evet |
| 6 | Firmware | Servo sürücü yazılımı | DOLDURULACAK | Sürücü üreticisi | Ticari | Fieldbus | Üretici bülteni |
| 7 | Firmware | Güvenlik rölesi / PLC | DOLDURULACAK | DOLDURULACAK | Ticari | Hayır (hedef) | Üretici bülteni |
| 8 | Firmware | Switch/Router | DOLDURULACAK | DOLDURULACAK | DOLDURULACAK | Evet | Evet |
| 9 | Uzak erişim | Uzaktan izleme/servis aracı (varsa) | DOLDURULACAK | DOLDURULACAK | DOLDURULACAK | Evet | Evet |
| 10 | Sürücü/Aygıt | Ekran, dokunmatik, ağ kartı sürücüleri | DOLDURULACAK | DOLDURULACAK | DOLDURULACAK | Hayır | Evet |

**Minimum CycloneDX iskeleti (örnek, boş alanlı):**

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.5",
  "metadata": { "component": { "type": "device", "name": "ULTRA 300x300 (akademik simülasyon)" } },
  "components": [
    { "type": "application", "name": "HMI-kontrol-uygulamasi", "version": "DOLDURULACAK", "supplier": { "name": "DOLDURULACAK" } }
  ]
}
```

**SBOM süreci:** her yazılım sürümünde güncelleme → zafiyet taraması → etki analizi → yama/uyarı → müşteriye bildirim → SBOM sürüm kaydı.

## 4. Regulation (EU) 2024/2847, Cyber Resilience Act (CRA)

| Konu | Not (akademik özet; kaynaktan teyit edin) |
|------|-------------------------------------------|
| Kapsam | "Dijital öğeli ürünler", yani yazılım ve donanım ürünleri, uzak veri işleme dahil |
| Yürürlük | Aralık 2024'te yürürlüğe girdi |
| Zorunlu bildirim | Aktif istismar edilen zafiyet ve ciddi olay bildirimleri: **11 Eylül 2026** itibarıyla |
| Ana yükümlülükler | **11 Aralık 2027** itibarıyla (güvenli tasarım, zafiyet yönetimi, SBOM, teknik dokümantasyon, CE işaretlemesi) |
| Makine ile ilişki | Makine Yönetmeliği 2023/1230 kapsamında güvenlik ve siber bozulma gereklilikleri ile örtüşen ürünlerde CRA'nın kapsamı ve ilişkisi **hukuki olarak teyit edilmelidir**. Bu not hukuki görüş değildir |
| SBOM | Üretici, ürünün **makine tarafından okunabilir SBOM**'unu tutmakla yükümlü (teknik dokümantasyonun parçası) |
| Destek süresi | Güvenlik güncellemeleri için tanımlı destek dönemi beyanı (genelde en az 5 yıl, ürün beklenen kullanım süresine göre) |
| Zafiyet yönetimi | Koordineli zafiyet açıklama politikası ve irtibat noktası |

**Projedeki yansıması:** SBOM şablonu (§3), zone/conduit (§2) ve HP-03/04/05 riskleri CRA'nın "güvenli varsayılan yapılandırma, erişim kontrolü, güncelleme mekanizması" beklentilerine eşlenir. Tam CRA uyumu **iddia edilmez**.

## 5. Regulation (EU) 2019/881, Cybersecurity Act (CSA)

| Konu | Not |
|------|-----|
| Amaç | ENISA'yı güçlendirir; AB genelinde **siber güvenlik sertifikasyon çerçevesi** kurar |
| Sertifika şemaları | AB düzeyinde şemalar (ör. EUCC) güvence seviyeleri: temel, önemli, yüksek |
| Gönüllülük | Şemalar çoğunlukla gönüllü olup bazı mevzuatlar sertifikayı referans gösterebilir |
| CRA bağlantısı | CRA, belirli ürünler için AB siber güvenlik sertifikasyon şemalarının kullanımı yoluyla uygunluk karinesi öngörebilir |
| Bu projede | Herhangi bir CSA sertifikası **yoktur**, yalnızca bağlam notudur |

## 6. Makine Emniyeti ↔ Siber Güvenlik Eşlemesi

| Risk ID | Konu | Siber karşı önlem | Referans |
|---------|------|-------------------|----------|
| HP-02 | PC çökmesi | Güvenli durum, watchdog, güvenlik PLC bağımsız | IEC TS 63074 |
| HP-03 | Yetkisiz ağ erişimi | Zone/conduit, güvenlik duvarı, port kapatma | IEC 62443-3-3 |
| HP-04 | USB / güncelleme | İmzalı güncelleme, USB denetimi, SBOM | IEC 62443-4-1/4-2, CRA |
| HP-05 | Parametre değişimi | RBAC, değişiklik günlüğü | IEC 62443-3-3 SR 1/2 |

## 7. Açık Maddeler (gerçek uygulamada yapılacak)

1. Gerçek SBOM üretimi (araçla otomatik).
2. Zafiyet taraması ve açık port analizi (izinli ortamda).
3. IEC 62443-4-1 geliştirme süreç denetimi.
4. CRA/2023/1230 kapsam ve uygunluk hukuki teyidi.

*Bu çalışmada yukarıdakilerin **hiçbiri fiilen yapılmamıştır**.*