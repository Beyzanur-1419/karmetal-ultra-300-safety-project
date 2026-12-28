
# Risk Değerlendirmesi: EN ISO 12100 Yaklaşımı (Akademik Taslak)

> **Akademik çalışma uyarısı:** Bu belge, otomatik şerit testere makinesi örneği üzerinden hazırlanmış bağımsız bir risk değerlendirmesi taslağıdır. Herhangi bir üretici tarafından hazırlanmış veya onaylanmış resmî risk değerlendirmesi değildir. Gerçek makine üzerinde inceleme, test ve doğrulama yapılmamıştır. Bu nedenle belirtilen tehlikeler ve önlemler teknik varsayım ve öneri niteliğindedir.

| Bilgi | Açıklama |
|---|---|
| İncelenen sistem | Otomatik şerit testere makinesi örneği |
| Hazırlayan | Beyza Nur Ozanalp |
| Referans yaklaşım | EN ISO 12100:2010 - Makine emniyeti, tasarım için genel prensipler ve risk değerlendirmesi |
| Belge sürümü | Akademik taslak |

## 1. Makine Sınırlarının Belirlenmesi

EN ISO 12100 yaklaşımında risk değerlendirmesinin ilk aşaması, makinenin sınırlarının belirlenmesidir. Gerçek makineye ait teknik dokümanlar ve saha bilgileri bulunmadığından aşağıdaki kapsam genel bir otomatik şerit testere senaryosu üzerinden hazırlanmıştır.

| Sınır | Değerlendirme |
|---|---|
| Kullanım amacı | Metal malzemelerin şerit testere yardımıyla kesilmesi |
| Kullanıcılar | Eğitimli operatörler ve bakım personeli |
| Kullanım aşamaları | Taşıma, kurulum, normal çalışma, ayar, temizlik, bakım ve arıza giderme |
| Çalışma alanı | Kesim bölgesi, malzeme besleme alanı, kontrol bölümü ve elektrik donanımının bulunduğu alan |
| Enerji kaynakları | Elektrik enerjisi ve makinede bulunması durumunda hidrolik veya pnömatik enerji |
| Kontrol sistemi | Gerçek donanım ve yazılım mimarisi bilinmediğinden ayrıca incelenmelidir |

**Sınırlama:** Makinenin kapasitesi, motor gücü, kontrol paneli, tahrik sistemi ve diğer donanım özellikleri doğrulanmış teknik dokümanlarla desteklenmediği için bu belgede kesin değer olarak kullanılmamıştır.

## 2. Risk Değerlendirme Yaklaşımı

Risk değerlendirmesinde EN ISO 12100 standardının genel yaklaşımı esas alınmıştır.

Bir tehlikenin değerlendirilmesinde aşağıdaki unsurlar dikkate alınmalıdır:

- Oluşabilecek zararın şiddeti.
- Tehlikeye maruz kalma sıklığı ve süresi.
- Tehlikeli olayın meydana gelme olasılığı.
- Tehlikeden kaçınma veya zararı sınırlama imkânı.

Bu çalışmada makineye özgü saha verileri bulunmadığından sayısal risk puanları verilmemiştir. Risk seviyelerinin belirlenmesi, gerçek makinenin incelenmesi ve ilgili teknik bilgilerin elde edilmesi sonrasında yapılmalıdır.

## 3. Risk Azaltma Hiyerarşisi

Risk azaltma önlemleri aşağıdaki öncelik sırasına göre değerlendirilmelidir:

1. **Tasarım yoluyla riskin ortadan kaldırılması veya azaltılması:** Tehlikenin kaynağında giderilmesi, hareketli parçaların güvenli tasarlanması ve tehlikeli bölgelere erişimin azaltılması.
2. **Koruyucu önlemlerin uygulanması:** Sabit veya hareketli koruyucular, kilitleme sistemleri ve gerekli güvenlik fonksiyonlarının değerlendirilmesi.
3. **Kullanım bilgileri ve uyarılar:** Kullanım talimatları, güvenlik işaretleri, operatör eğitimi ve kişisel koruyucu donanım bilgileri.

Uyarılar ve kişisel koruyucu donanımlar, tasarım ve koruyucu önlemlerin yerine geçmemelidir.

## 4. Tehlike ve Risk İncelemesi

Aşağıdaki tablolar, otomatik şerit testere makinelerinde karşılaşılabilecek genel tehlike senaryolarını ve değerlendirilmesi önerilen önlemleri içermektedir. Bunların incelenen makinede kesin olarak bulunduğu veya uygulandığı anlamına gelmediği unutulmamalıdır.

### 4.1 Kesim Bölgesi

| ID | Olası tehlike | Olası sonuç | Önerilen önlemler |
|---|---|---|---|
| KB-01 | Hareketli şerit bıçağa temas | Kesilme veya uzuv kaybı | Tehlikeli bölgeye erişimi önleyen koruyucuların ve gerekli kilitleme sistemlerinin değerlendirilmesi |
| KB-02 | Bıçağın kopması veya parçanın fırlaması | Çarpma ve yaralanma | Uygun bıçak seçimi, bakım kontrolleri ve koruyucu muhafaza dayanımının incelenmesi |
| KB-03 | İş parçasının kesim sırasında kayması veya dönmesi | Sıkışma, çarpma ve kesilme | İş parçasını güvenli biçimde sabitleyen sistemlerin ve sıkma kontrolünün değerlendirilmesi |
| KB-04 | Sıcak talaş veya soğutma sıvısı sıçraması | Yanık, cilt tahrişi ve kayma | Talaş yönlendirme, sıçrama koruması ve çalışma alanının düzenlenmesi |
| KB-05 | Kesim sırasında oluşan gürültü | İşitme kaybı | Gürültü seviyesinin ölçülmesi, uygun mühendislik önlemleri ve gerekli koruyucu donanım |
| KB-06 | Hareketli testere kafasının düşmesi | Ezilme ve ağır yaralanma | Makinenin mekanik yapısına uygun dengeleme, frenleme ve bakım sırasında mekanik sabitleme önlemlerinin incelenmesi |

### 4.2 Mengene ve Hareketli Mekanizmalar

| ID | Olası tehlike | Olası sonuç | Önerilen önlemler |
|---|---|---|---|
| SM-01 | Mengene çenelerinin kapanması | El veya parmak ezilmesi | Sıkıştırma bölgesine erişimin sınırlandırılması ve uygun koruyucu önlemlerin değerlendirilmesi |
| SM-02 | Hareketli mekanizmaların beklenmedik şekilde çalışması | Ezilme veya çarpma | Beklenmedik çalışmayı önleyen kontrol ve güvenlik fonksiyonlarının incelenmesi |
| SM-03 | Hareketli mekanizmaların uyumsuz çalışması | İş parçasının kayması veya fırlaması | Çalışma sırasının ve kontrol mantığının güvenli şekilde tasarlanması |
| SM-04 | İş parçasının yeterince desteklenmemesi | Parçanın düşmesi ve yaralanma | Uygun destek ve malzeme taşıma düzeneklerinin değerlendirilmesi |

### 4.3 Elektriksel Tehlikeler

| ID | Olası tehlike | Olası sonuç | Önerilen önlemler |
|---|---|---|---|
| EL-01 | Elektriksel iletkenlerle doğrudan veya dolaylı temas | Elektrik çarpması ve yanık | Uygun yalıtım, koruyucu topraklama ve elektriksel koruma önlemlerinin incelenmesi |
| EL-02 | Kısa devre veya aşırı akım | Yangın ve donanım hasarı | Uygun kablo kesiti, sigorta ve aşırı akım koruma elemanlarının değerlendirilmesi |
| EL-03 | Enerji kesintisi sonrasında beklenmedik yeniden çalışma | Kesilme, ezilme veya çarpma | Beklenmedik çalışmayı önleyen yeniden başlatma kontrolünün değerlendirilmesi |
| EL-04 | Elektriksel donanımda depolanmış enerji | Elektrik çarpması | Enerji boşaltma yöntemlerinin ve bakım öncesi güvenli kontrol adımlarının belirlenmesi |
| EL-05 | Acil durdurma fonksiyonunun yetersizliği | Tehlikeli hareketin zamanında durdurulamaması | Acil durdurma sisteminin tasarımı, konumu ve işlevinin ilgili standartlara göre doğrulanması |
| EL-06 | Elektromanyetik etkileşimler | Kontrol sisteminde hatalı çalışma | Elektromanyetik uyumluluk gerekliliklerinin değerlendirilmesi ve gerekli testlerin yapılması |

### 4.4 Kontrol Sistemi ve Siber Güvenlik

| ID | Olası tehlike | Olası sonuç | Önerilen önlemler |
|---|---|---|---|
| SG-01 | Kontrol ekranında yanlış veya belirsiz komut | Operatör hatası ve beklenmedik hareket | Kullanıcı arayüzünün anlaşılır tasarlanması ve kritik işlemlerde uygun onay adımlarının değerlendirilmesi |
| SG-02 | Kontrol bilgisayarının donması veya yeniden başlaması | Üretim kesintisi veya kontrol kaybı | Arıza durumunda sistemin güvenli davranışının tanımlanması |
| SG-03 | Ağ üzerinden yetkisiz erişim | Kontrol sisteminin veya üretim sürecinin olumsuz etkilenmesi | Ağ segmentasyonu, erişim kontrolü ve güvenli uzaktan erişim yöntemlerinin değerlendirilmesi |
| SG-04 | Harici ortam veya yazılım güncellemesi yoluyla zararlı kod bulaşması | Sistem bütünlüğünün bozulması | Güncelleme kaynaklarının kontrol edilmesi, yetkilendirme ve güvenli yazılım yönetimi |
| SG-05 | Yetkisiz kontrol parametresi değişikliği | Güvenli çalışma koşullarının bozulması | Rol tabanlı erişim, yetki sınırlandırması ve değişiklik kayıtlarının tutulması |

**Önemli:** Bu bölümdeki senaryolar olası siber güvenlik riskleridir. Makinede Ethernet, USB, Wi-Fi veya uzaktan erişim özelliği bulunduğu doğrulanmış değildir. Gerçek bağlantı arayüzleri ve kontrol mimarisi incelenmeden bu özellikler makineye ait kesin bilgiler olarak değerlendirilmemelidir.

### 4.5 Bakım, Ayar ve Temizlik

| ID | Olası tehlike | Olası sonuç | Önerilen önlemler |
|---|---|---|---|
| BK-01 | Bıçak değişimi sırasında kesici yüzeyle temas | Kesilme | Enerji izolasyonu, güvenli bakım prosedürü ve uygun koruyucu donanım |
| BK-02 | Bakım sırasında beklenmedik enerjilenme | Ezilme, kesilme veya çarpılma | Kilitleme/Etiketleme (LOTO) prosedürünün uygulanabilirliğinin değerlendirilmesi |
| BK-03 | Depolanmış mekanik veya elektriksel enerji | Ezilme veya elektrik çarpması | Bakım öncesinde enerji kaynaklarının belirlenmesi ve güvenli şekilde boşaltılması |
| BK-04 | Koruyucular açıkken ayar veya test yapılması | Hareketli parçalara temas | Güvenli ayar modu ve gerekli güvenlik fonksiyonlarının değerlendirilmesi |
| BK-05 | Talaş, sıvı veya düzensiz çalışma alanı | Kayma ve düşme | Düzenli temizlik, uygun talaş tahliyesi ve çalışma alanının kontrolü |

## 5. Risk Değerlendirmesinin Genel Özeti

| İnceleme alanı | Ele alınan tehlikeler | Değerlendirme durumu |
|---|---|---|
| Kesim bölgesi | Bıçak teması, parça fırlaması, sıcak talaş ve gürültü | Akademik senaryo |
| Mengene ve hareketli mekanizmalar | Sıkışma, ezilme ve beklenmedik hareket | Akademik senaryo |
| Elektriksel sistem | Elektrik çarpması, kısa devre ve beklenmedik yeniden çalışma | Akademik senaryo |
| Kontrol sistemi ve siber güvenlik | Yetkisiz erişim, yazılım ve kontrol hataları | Akademik senaryo |
| Bakım ve temizlik | Enerji izolasyonu, kesilme ve kayma | Akademik senaryo |

Bu tabloda herhangi bir riskin kabul edilebilir olduğu veya önerilen önlemlerin yeterli olduğu sonucuna varılmamıştır. Böyle bir değerlendirme için makineye özgü risk analizi ve doğrulama gerekir.

## 6. Kalan Risk ve Kullanım Bilgileri

Risk azaltma önlemleri uygulandıktan sonra kalan riskler yeniden değerlendirilmelidir.

Bu çalışma kapsamında gerçek makine üzerinde doğrulama yapılmadığından kalan risk seviyeleri belirlenmemiştir. Uygulanacak önlemlerin yeterliliği ve güvenlik fonksiyonlarının performansı teknik inceleme ve testlerle doğrulanmalıdır.

Kullanım ve bakım dokümantasyonunda aşağıdaki konuların açıklanması önerilir:

- Makinenin güvenli kullanım koşulları.
- Tehlikeli bölgelere erişim kuralları.
- Acil durdurma sisteminin kullanımı.
- Bıçak değişimi ve bakım prosedürleri.
- Enerji izolasyonu ve yeniden çalıştırma adımları.
- Gerekli kişisel koruyucu donanımlar.
- Arıza ve olağan dışı durumlarda izlenecek adımlar.

## 7. Doğrulama İçin Önerilen Çalışmalar

Gerçek makine üzerinde değerlendirme yapılması durumunda aşağıdaki çalışmaların gerçekleştirilmesi önerilir:

1. Makinenin teknik dokümanlarının ve elektrik devre şemalarının incelenmesi.
2. Tehlikeli bölgelerin ve koruyucu donanımların yerinde kontrol edilmesi.
3. Acil durdurma ve koruyucu kilitleme fonksiyonlarının test edilmesi.
4. Gerekli güvenlik fonksiyonları için performans seviyesi değerlendirmesinin yapılması.
5. Elektriksel güvenlik kontrollerinin gerçekleştirilmesi.
6. Gürültü ve elektromanyetik uyumluluk ölçümlerinin yapılması.
7. Bakım ve enerji izolasyonu prosedürlerinin incelenmesi.
8. Ağ bağlantıları, kullanıcı yetkileri ve yazılım güncelleme yöntemlerinin değerlendirilmesi.

**Bu çalışmalar bu akademik proje kapsamında gerçekleştirilmemiştir.** Liste, ileride yapılabilecek doğrulama çalışmalarına yönelik öneridir.

## 8. Sonuç

Bu risk değerlendirmesi taslağında otomatik şerit testere makinelerinde karşılaşılabilecek mekanik, elektriksel, operasyonel ve siber güvenlik kaynaklı tehlikeler ele alınmıştır.

EN ISO 12100 yaklaşımı doğrultusunda tehlikelerin belirlenmesi ve risklerin azaltılmasına yönelik önlemler incelenmiştir.

Çalışma, gerçek makine üzerinde test ve doğrulama yapılmadan hazırlanmış akademik bir değerlendirmedir. Bu nedenle resmî uygunluk değerlendirmesi, CE belgesi veya üretici risk dosyası yerine geçmez.

---

**Hazırlayan:** Beyza Nur Ozanalp

**Belge niteliği:** Akademik çalışma taslağı
