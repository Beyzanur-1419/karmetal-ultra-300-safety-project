\# Risk Değerlendirmesi: EN ISO 12100 (Akademik Taslak)



> ⚠️ \*\*AKADEMİK SİMÜLASYON / TASLAK.\*\* Bu belge resmi bir onaylanmış kuruluş değerlendirmesi veya üretici risk dosyası yerine geçmez. Doğrulama kanıtları "planlandı" ise henüz \*\*yapılmamıştır\*\*.



| | |

|---|---|

| Makine | Karmetal ULTRA 300x300 otomatik şerit testere |

| Hazırlayan | Beyza Nur Ozanalp, Gündüz 4B |

| Referans | EN ISO 12100:2010 (genel prensipler), EN 13898 (soğuk metal testere makineleri) |

| Sürüm | v0.1 taslak |



\## 1. Makine Sınırları (ISO 12100 § 5.3)



| Sınır | Tanım (varsayım dahil) |

|-------|------------------------|

| Kullanım sınırı | Metal profil/boru/dolu malzemenin otomatik kesimi; kapasite 300×300 mm. Yanıcı/patlayıcı ortam, ahşap ve kompozit kesimi \*\*kapsam dışı\*\* |

| Kullanıcılar | Eğitimli operatör, bakım teknisyeni; ziyaretçiler kesim alanına yaklaşmamalı |

| Zaman sınırı | Bıçak ve rulman ömrü, periyodik bakım aralıkları DOLDURULACAK |

| Uzay sınırı | Kesim bölgesi, mengene alanı, tezgâh/besleme tablası, elektrik panosu, 15,6" kontrol paneli |

| Enerji kaynakları | 21 kW ana motor (3\~ şebeke), servo sürücüler, kontrol gerilimi (24 V DC; varsayım), \*\*varsayım:\*\* soğutma sıvısı pompası, hidrolik/pnömatik yok |

| Ağ | Endüstriyel PC ağ arayüzü (Ethernet/USB; Wi-Fi varsa ayrıca değerlendirilecek) |



\## 2. Risk Skorlama Yöntemi (akademik)



\*\*Risk = Ş × O\*\* (basitleştirilmiş)



| Ş (Şiddet) | O (Olasılık: maruziyet sıklığı + olay olasılığı + kaçınılabilirlik) |

|------------|---------------------------------------------------------------------|

| 1 Hafif, iyileşen | 1 Çok düşük |

| 2 Ciddi, iyileşen | 2 Düşük |

| 3 Kalıcı hasar | 3 Orta |

| 4 Ölüm / ağır sakatlık | 4 Yüksek |



| Skor | Seviye | Gereklilik |

|------|--------|------------|

| 1–3 | Düşük | Kabul edilebilir |

| 4–6 | Orta | Azaltma önerilir |

| 8–9 | Yüksek | Azaltma zorunlu |

| 12–16 | Çok yüksek | Önlem alınmadan kullanılamaz |



\*(Not: 7, 10, 11, 13, 14, 15 skorları iki sayının çarpımı olarak oluşamaz.)\*



\## 3. Koruma Hiyerarşisi (ISO 12100 § 6)



\- \*\*Adım 1: Tasarımla doğal güvenlik\*\* (tehlikeyi kaynağında ortadan kaldırma/azaltma)

\- \*\*Adım 2: Koruyucu ve tamamlayıcı koruma önlemleri\*\* (siperlik, kilitleme, emniyet fonksiyonları, acil durdurma)

\- \*\*Adım 3: Kullanım bilgisi\*\* (kullanım kılavuzu, işaretler, eğitim, KKD)

\- KKD ve prosedürler hiyerarşide \*\*son\*\* sıradadır, ilk çözüm olamaz.



\## 4. Ayrıntılı Risk Tabloları



\*\*Kısaltmalar:\*\* İR = ilk risk, KR = kalan risk, PLr = gereken performans seviyesi (EN ISO 13849-1), STO = Safe Torque Off, SLS = Safely Limited Speed.



\### 4.1 Kesim Bölgesi (şerit bıçak, testere kafası, talaş)



| ID | Tehlike / Tehlikeli durum | Olay \& zarar | İR (Ş×O) | Adım 1: Tasarım | Adım 2: Koruma | Adım 3: Bilgi | KR | Doğrulama kanıtı (durum) |

|----|---------------------------|--------------|----------|-----------------|----------------|----------------|----|---------------------------|

| KB-01 | Hareketli şerit bıçağa temas | Kesik, uzuv kaybı | 4×3=12 | Bıçak çıplak bölümünü minimize eden bıçak kılavuz tasarımı | Sabit + kilitli hareketli siperlik (EN ISO 14120, EN ISO 14119), kilit açıldığında motor STO (PLr=d, varsayım), siperlik arkasına ulaşma mesafesi EN ISO 13857 | "Kesici bıçak, kilitli siperliği açmadan temas etmeyin" levhası, kılavuz | 3×1=3 | Siperlik açık/kapalı fonksiyon testi (\*\*planlandı\*\*); durma süresi ölçümü (\*\*planlandı\*\*) |

| KB-02 | Bıçak kopması / parça fırlaması | Kesilme, çarpma | 4×2=8 | Bıçak gerginliği izleme ve doğru bıçak seçimi | Bıçak kopma/gevşeme sensörü, siperlik darbe dayanımı (EN ISO 14120 § 5.3) | Bıçak değişim ve gerdirme talimatı | 4×1=4 | Siperlik mukavemet hesabı veya test (\*\*planlandı\*\*) |

| KB-03 | Kesim sırasında iş parçası kayması/dönmesi | Sıkışma, bıçak kırılması | 3×3=9 | Servo mengene ile kuvvet kontrollü sıkma | Sıkma doğrulama sensörü; sıkılmadan kesim başlamaz | Parça bağlama talimatı | 3×1=3 | Sıkma kuvveti/kilitleme fonksiyon testi (\*\*planlandı\*\*) |

| KB-04 | Sıcak talaş, soğutma sıvısı spreyi | Yanık, cilt tahrişi, kayma | 2×3=6 | Talaş yönlendirme, sızdırmaz sıvı tankı | Siperlik + talaş tepsisi | Sıvı güvenlik bilgi formu (SDS), kaymaz zemin | 2×2=4 | Görsel muayene (\*\*planlandı\*\*) |

| KB-05 | Gürültü (kesim) | İşitme kaybı | 3×3=9 | Bıçak/hız parametrelerinin optimizasyonu | Kapalı siperlik, titreşim sönümleme | Gürültü seviyesi beyanı (EN ISO 3744/11202), kulaklık | 3×2=6 | Gürültü ölçümü (\*\*yapılmadı\*\*) |

| KB-06 | Testere kafasının kendi ağırlığıyla düşmesi (varsayım: gravite etkili eksen) | Ezilme | 4×2=8 | Eksende dengeleme veya servo fren | Servo fren, STO sonrası tutma, bakım blokajı | "Kafa kilitleme pimi" prosedürü | 4×1=4 | Fren tutma testi (\*\*planlandı\*\*) |



\### 4.2 Servo Mengene / Servo Gövde



| ID | Tehlike | Olay \& zarar | İR | Adım 1 | Adım 2 | Adım 3 | KR | Doğrulama kanıtı (durum) |

|----|---------|--------------|----|--------|--------|--------|----|---------------------------|

| SM-01 | Mengene çenesinin kapanması | Parmak/el ezilmesi | 3×3=9 | Çene kuvvet/hız sınırlaması (hız düşürülmüş kurulum modu) | Kapanma kuvvetinin sınırlandırılması (ISO 13854 ezilme aralıkları, ISO 13855 konumlandırma), iki elli kumanda veya SLS ayar modu (varsayım) | Ezilme uyarı etiketi | 3×1=3 | Ezilme kuvveti ölçümü (\*\*planlandı\*\*) |

| SM-02 | Servo sürücü arıza veya yazılım hatasıyla beklenmedik hareket | Ezilme, çarpma | 4×2=8 | Servo hız/tork parametre sınırları | STO fonksiyonu (EN 61800-5-2), güvenlik rölesi/PLC, PLr=d (varsayım) | Servo arıza prosedürü | 4×1=4 | PL hesabı SISTEMA ile (\*\*planlandı\*\*); STO testi (\*\*planlandı\*\*) |

| SM-03 | Mengene ile gövde hareketlerinin eşzamansız çalışması | Ezilme, parça fırlama | 3×2=6 | Kesim ancak "sıkma OK" ve "bıçak hazır" ise başlar | Güvenlik ilişkili kontrol mantığı | Çalışma sırası şeması | 3×1=3 | Çok kanallı mantık test senaryosu (\*\*planlandı\*\*) |

| SM-04 | Parça düşmesi (sıkma kaybı / kesim sonu) | Ayak/bacak ezilmesi | 3×2=6 | Parça destek tablası/besleme masası | Kesim sonrası mengene açılmadan parça tutma | Kaldırma/taşıma talimatı | 3×1=3 | Görsel muayene ve kullanım testi (\*\*planlandı\*\*) |



\### 4.3 21 kW Güç Hattı (EN 60204-1, LVD)



| ID | Tehlike | Olay \& zarar | İR | Adım 1 | Adım 2 | Adım 3 | KR | Doğrulama kanıtı (durum) |

|----|---------|--------------|----|--------|--------|--------|----|---------------------------|

| GH-01 | Doğrudan/dolaylı temas, elektrik çarpması | Ölüm, yanık | 4×3=12 | Koruyucu iletken, IP korumalı pano, \*\*varsayım:\*\* TN/TT şebeke uyumu | Kapı kilitli ana şalter (EN 60204-1 § 5.3), pano IP54 (varsayım), RCD/koruma ölçümü | Elektrik tehlike levhaları, yalnızca yetkili personel | 4×1=4 | Süreklilik ve yalıtım testi EN 60204-1 § 18 (\*\*yapılmadı\*\*) |

| GH-02 | Kısa devre / aşırı akım / yangın | Yangın, ark | 4×2=8 | Doğru kesit kablo, motor koruma | Sigorta/şalter koruması, termik röle/motor koruma | Pano şeması, işaretleme | 4×1=4 | Şema inceleme (\*\*planlandı\*\*) |

| GH-03 | Motor yeniden/beklenmedik kalkış | Ezilme, kesme | 4×2=8 | Yeniden kalkış kilidi (otomatik reset yok) | Kontaktör + sürücü STO, EN ISO 14118 | LOTO etiketleri | 4×1=4 | Güç kesme/yeniden başlatma testi (\*\*planlandı\*\*) |

| GH-04 | Kondansatör artık enerjisi (sürücüler) | Elektrik çarpması | 3×2=6 | Otomatik deşarj devresi | Kapak üstü uyarı, bekleme süresi | "Kapatmadan sonra X dk bekleyin" levhası (süre DOLDURULACAK) | 3×1=3 | Deşarj süresi ölçümü (\*\*planlandı\*\*) |

| GH-05 | Acil durdurma fonksiyonu yetersizliği | Gecikmiş durdurma | 4×2=8 | E-stop yerleşimi: operatör bölgesi ve panel | EN ISO 13850, kategori 1 durdurma (varsayım), PLr=d | E-stop sembolü, test talimatı | 4×1=4 | E-stop fonksiyon + durma süresi ölçümü (\*\*planlandı\*\*) |

| GH-06 | EMC bağlantılı yanlış davranış | Güvenlik fonksiyonu kaybı | 3×2=6 | EMC uyumlu kablolama ve filtre | EN 61000-6-2 / -6-4 uyumu | Kablolama ve topraklama kılavuzu | 3×1=3 | EMC testi (\*\*yapılmadı\*\*) |



\### 4.4 15,6" Endüstriyel Panel / Ağ



| ID | Tehlike | Olay \& zarar | İR | Adım 1 | Adım 2 | Adım 3 | KR | Doğrulama kanıtı (durum) |

|----|---------|--------------|----|--------|--------|--------|----|---------------------------|

| HP-01 | HMI ekranında yanlış/belirsiz komut veya gösterge | Operatör hatası, beklenmedik hareket | 3×3=9 | Ergonomik ve onaylı ekran akışı (EN ISO 9241 ilkeleri), tehlikeli komutlarda onay adımı | HMI \*\*güvenlik fonksiyonu yerine geçmez\*\*; güvenlik girişleri donanım üzerinden | Operatör eğitimi, ekran kılavuzu | 3×1=3 | Kullanılabilirlik muayenesi (\*\*planlandı\*\*) |

| HP-02 | HMI/PC çökmesi (donma, yeniden başlama) | Kontrolsüz hareket | 3×2=6 | Güvenli durum (fail-safe) tasarımı: izleme (watchdog) | PC'den bağımsız güvenlik PLC/rölesi | Arıza durumunda davranış açıklaması | 3×1=3 | Watchdog/fail-safe testi (\*\*planlandı\*\*) |

| HP-03 | Ağ üzerinden yetkisiz erişim, uzaktan komut | Hareketin başlatılması, güvenlik parametre değişimi | 4×2=8 | Varsayılan şifrelerin kaldırılması, gereksiz portların kapatılması | IEC 62443 zone/conduit, güvenlik ilişkili fonksiyonlar ağdan bağımsız; salt-okunur uzaktan izleme (bkz. siber not) | Ağ bağlantı talimatı | 4×1=4 | Port taraması ve yapılandırma incelemesi (\*\*planlandı\*\*) |

| HP-04 | USB/yazılım güncellemesiyle zararlı kod / yetkisiz parametre | Güvenlik parametre bozulması | 4×2=8 | USB portlarının devre dışı bırakılması/kilitlenmesi, imzalı güncelleme (hedef) | Rol bazlı yetki (operatör/bakım/üretici) | Güncelleme prosedürü | 4×1=4 | Güncelleme akışı incelemesi (\*\*planlandı\*\*) |

| HP-05 | Güvenlik parametrelerinin HMI'dan değiştirilmesi | Koruma devre dışı | 4×2=8 | Güvenlik parametreleri ayrı yetki + parola | Değişiklik günlüğü | Yetki matrisi | 4×1=4 | Yetki testi (\*\*planlandı\*\*) |



\### 4.5 Bakım, Ayar ve LOTO



| ID | Tehlike | Olay \& zarar | İR | Adım 1 | Adım 2 | Adım 3 | KR | Doğrulama kanıtı (durum) |

|----|---------|--------------|----|--------|--------|--------|----|---------------------------|

| BK-01 | Bıçak değişiminde temas | Kesik | 4×3=12 | Kolay erişimli bıçak değişim tasarımı, bıçak kapağı | Bıçak değişim modunda hareket kilitli (STO), kilitli siperlik | Bıçak değişimi talimatı, kesilmeye dayanıklı eldiven | 4×1=4 | Bakım modu fonksiyon testi (\*\*planlandı\*\*) |

| BK-02 | Bakım sırasında beklenmedik enerjilenme | Ezilme, kesilme, çarpılma | 4×3=12 | Kilitlenebilir ana şalter, izole edilebilir enerji kaynakları | LOTO noktaları (elektrik, \*\*varsayım:\*\* soğutma pompası), gerilimsizlik doğrulama noktası | LOTO prosedürü, kilit/etiket seti | 4×1=4 | LOTO tatbikatı (\*\*planlandı\*\*) |

| BK-03 | Kurtulmayan enerji: servo/gövde ağırlığı, mengene | Ezilme | 4×2=8 | Mekanik kilit pimi veya fren | Basamaklı enerji boşaltma | Enerji boşaltma adımları | 4×1=4 | Prosedür incelemesi (\*\*planlandı\*\*) |

| BK-04 | Ayar/test için siperlik açık çalıştırma | Temas | 4×2=8 | Düşük hız ayar modu | Anahtarlı mod seçici, SLS, hold-to-run | Ayar modu uyarısı | 4×1=4 | Mod seçici testi (\*\*planlandı\*\*) |

| BK-05 | Kayma, düşme, ergonomi (talaş/sıvı) | Yaralanma | 2×3=6 | Zemin tasarımı, talaş tahliye | Basamak/tutamak | Kullanım kılavuzu | 2×2=4 | Muayene (\*\*planlandı\*\*) |



\## 5. Özet Risk Tablosu



| Bölge | Tehlike sayısı | En yüksek ilk risk | En yüksek kalan risk | Durum |

|-------|----------------|--------------------|-----------------------|-------|

| Kesim bölgesi | 6 | 12 | 6 | Doğrulama bekliyor |

| Servo mengene/gövde | 4 | 9 | 4 | Doğrulama bekliyor |

| 21 kW güç hattı | 6 | 12 | 4 | Doğrulama bekliyor |

| 15,6" panel/ağ | 5 | 9 | 4 | Doğrulama bekliyor |

| Bakım / LOTO | 5 | 12 | 4 | Doğrulama bekliyor |



\## 6. Kalan Risk ve Kullanım Bilgisi



Tüm tehlikeler için \*\*kalan risk "kabul edilebilir" sayılabilmesi, doğrulama kanıtlarının gerçekten toplanmasına bağlıdır\*\*. Bu akademik çalışmada hiçbir test fiilen yapılmamıştır.



\## 7. Doğrulama Planı Özeti (yapılmamış testler)



1\. Güvenlik fonksiyonu PL hesabı (EN ISO 13849-1, SISTEMA).

2\. Durma süresi ve mesafesi ölçümü.

3\. Siperlik kilitleme ve acil durdurma fonksiyon testleri.

4\. Elektrik testleri (EN 60204-1 § 18).

5\. Gürültü ölçümü, EMC testi.

6\. Siber güvenlik: yapılandırma ve açık port incelemesi.



\## 8. Değişiklik ve Onay



| Sürüm | Tarih | Açıklama | Hazırlayan |

|-------|-------|----------|------------|

| v0.1 | DOLDURULACAK | Akademik taslak | Beyza Nur Ozanalp |



\*Onay/imza alanı kasıtlı olarak boştur. Resmî onay verilmemiştir.\*

