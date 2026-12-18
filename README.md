# \# Karmetal ULTRA 300x300 Otomatik Şerit Testere: Makine Emniyeti Projesi

# 

# > ⚠️ \*\*AKADEMİK SİMÜLASYON / TASLAK UYARISI\*\*

# > Bu depodaki tüm CE teknik dosya belgeleri, risk değerlendirmeleri, uygunluk beyanı ve siber güvenlik notları \*\*ders kapsamında hazırlanmış akademik simülasyon / taslak çalışmalarıdır\*\*. Resmi bir \*\*onaylanmış kuruluşun (Notified Body)\*\*, akredite test laboratuvarının veya üreticinin yetkili mühendislerinin yerine \*\*geçmez\*\*; hukuki veya ticari bağlayıcılığı yoktur. Gerçek bir CE işareti, uygunluk beyanı veya sertifika \*\*içermez\*\*.

# 

# | | |

# |---|---|

# | \*\*Hazırlayan\*\* | Beyza Nur Ozanalp |

# | \*\*Grup\*\* | Gündüz 4B |

# | \*\*Konu\*\* | Karmetal Sanayi ve Ticaret Ltd. ULTRA 300x300 otomatik şerit testere makinesi |

# | \*\*Makine özeti\*\* | 21 kW ana motor · 15,6" endüstriyel PC (IPS) · servo mengene / servo gövde |

# | \*\*Durum\*\* | Akademik taslak (v0.1) |

# 

# \---

# 

# \## 1. Proje Amacı

# 

# Otomatik şerit testere makinesi için \*\*EN ISO 12100\*\* koruma hiyerarşisine dayalı bir risk değerlendirmesi, standartlar matrisi, AB uygunluk beyanı taslağı ve siber güvenlik / SBOM notu hazırlamak. Ayrıca daha önce yapılan 5 emniyet/tehlike/SWOT föyünü ve şişeleme hattı ile PaketPro 3000 karşılaştırmalarını bu çalışmaya bağlamak.

# 

# \## 2. Klasör Ağacı

# 

# ```text

# karmetal-ultra-300-safety-project/

# ├── README.md

# └── docs/

# &#x20;   ├── foyler/                          # Mevcut föyler (dosya adlarını repodakiyle eşleyin)

# &#x20;   │   ├── foy-1-\*.md                   # Güvenlik / tehlike föyü 1

# &#x20;   │   ├── foy-2-\*.md                   # Güvenlik / tehlike föyü 2

# &#x20;   │   ├── foy-3-\*.md                   # Güvenlik / tehlike föyü 3

# &#x20;   │   ├── foy-4-\*.md                   # SWOT föyü

# &#x20;   │   └── foy-5-\*.md                   # Güvenlik / tehlike föyü 5

# &#x20;   ├── karsilastirmalar/

# &#x20;   │   ├── sisseleme-hatti-\*.md         # Şişeleme hattı karşılaştırması

# &#x20;   │   └── paketpro-3000-\*.md           # PaketPro 3000 karşılaştırması

# &#x20;   ├── ce-technical-file/

# &#x20;   │   ├── risk-assessment-iso-12100.md

# &#x20;   │   ├── standards-matrix.md

# &#x20;   │   └── declaration-of-conformity-draft.md

# &#x20;   └── cybersecurity/

# &#x20;       └── compliance-and-sbom-note.md

# ```

# 

# > Not: `foyler/` ve `karsilastirmalar/` altındaki gerçek dosya adlarını repodaki adlarla güncelleyin.

# 

# \## 3. Özet Tablo

# 

# | # | Doküman | Konum | Ne işe yarar? | Durum |

# |---|---------|-------|---------------|-------|

# | 1 | Emniyet/Tehlike/SWOT föyleri (5 adet) | `docs/foyler/` | Genel tehlike ve SWOT arka planı | Mevcut |

# | 2 | Şişeleme hattı karşılaştırması | `docs/karsilastirmalar/` | Otomatik hat emniyet yaklaşımı karşılaştırması | Mevcut |

# | 3 | PaketPro 3000 karşılaştırması | `docs/karsilastirmalar/` | Paketleme makinesi ile emniyet kıyası | Mevcut |

# | 4 | Risk değerlendirmesi (EN ISO 12100) | `docs/ce-technical-file/risk-assessment-iso-12100.md` | Tehlike → risk → önlem → doğrulama | Taslak |

# | 5 | Standartlar matrisi | `docs/ce-technical-file/standards-matrix.md` | Uygulanabilir standartlar ve 2023/1230 geçiş notu | Taslak |

# | 6 | AB Uygunluk Beyanı taslağı | `docs/ce-technical-file/declaration-of-conformity-draft.md` | Doldurulabilir DoC şablonu | Taslak, \*\*imzasız\*\* |

# | 7 | Siber güvenlik ve SBOM notu | `docs/cybersecurity/compliance-and-sbom-note.md` | IEC 62443, SBOM, CRA, CSA bağlantıları | Taslak |

# 

# \## 4. Hocaya Sunum Özeti (3–5 dakika)

# 

# \*\*0:00–0:30 – Giriş.\*\* Konum Karmetal ULTRA 300x300 otomatik şerit testere. 21 kW ana motor, 15,6" endüstriyel PC ve servo mengene/gövde içeriyor. Amaç, makineyi CE mantığıyla uçtan uca değerlendirmek. Tüm belgeler akademik simülasyondur ve onaylanmış kuruluş yerine geçmez.

# 

# \*\*0:30–1:15 – Arka plan.\*\* Önce 5 föyle genel tehlike ve SWOT analizini yaptım. Şişeleme hattı ve PaketPro 3000 karşılaştırmalarıyla otomatik makinelerde emniyet felsefesinin nasıl değiştiğini gördüm. Şerit testere bu çerçevenin kesme enerjisi yüksek, operatör müdahalesi sık bir örneği.

# 

# \*\*1:15–2:30 – Risk değerlendirmesi.\*\* EN ISO 12100'ün üç adımlı hiyerarşisini kullandım: (1) tasarımla doğal güvenlik, (2) koruyucu ve ek önlemler, (3) kullanım bilgisi. Beş bölgeyi inceledim:

# \- kesim bölgesi,

# \- servo mengene,

# \- 21 kW güç hattı,

# \- 15,6" panel/ağ,

# \- bakım/LOTO.

# 

# Her tehlikede önlem ve doğrulama kanıtı sütunu var. Henüz yapılmamış testler "planlandı" olarak işaretli, hiçbiri uydurulmadı.

# 

# \*\*2:30–3:30 – Standartlar ve mevzuat.\*\* EN 13898, EN ISO 13849-1, EN 60204-1, EMC/LVD ve IEC 62443 matriste eşleştirildi. \*\*20 Ocak 2027\*\*'de Machinery Directive 2006/42/EC yerini Regulation (EU) 2023/1230'a bırakıyor. Yeni düzenleme yazılım ve siber bozulmaya karşı korumayı da zorunlu kılıyor.

# 

# \*\*3:30–4:30 – Siber güvenlik ve belgeler.\*\* Makine ağı IEC 62443'e göre zone/conduit olarak bölündü, SBOM şablonu çıkarıldı. CRA (2024/2847) ve Cybersecurity Act (2019/881) ile bağlantı kuruldu. Uygunluk beyanı taslağı doldurulabilir, ancak imza ve kaşe \*\*bilerek boş\*\*.

# 

# \*\*4:30–5:00 – Kapanış.\*\* Çıktı, hocanın izleyebileceği bir teknik dosya iskeleti. Sınırlar açık: gerçek ölçüm, test ve sertifika yok. Bunlar bir sonraki adım olarak listelendi.

# 

# \## 5. Nereden Başlanır?

# 

# 1\. \*\*Önce bu README'yi okuyun\*\* (uyarı bandı ve özet tablo).

# 2\. \*\*Arka plan için\*\* `docs/foyler/` ve `docs/karsilastirmalar/` dosyalarına göz atın (isteğe bağlı).

# 3\. \*\*Asıl çalışma:\*\* `docs/ce-technical-file/risk-assessment-iso-12100.md`

# 4\. Sonra `standards-matrix.md` ve `declaration-of-conformity-draft.md`

# 5\. En son `docs/cybersecurity/compliance-and-sbom-note.md`

# 

# \*\*Süre kısıtlıysa:\*\* README § 4 → risk değerlendirmesinde "Özet Risk Tablosu" → standartlar matrisinde 2023/1230 geçiş notu.

# 

# \## 6. Sınırlamalar

# 

# \- Gerçek makine üzerinde ölçüm, performans seviyesi (PL) doğrulaması, gürültü/EMC testi \*\*yapılmamıştır\*\*.

# \- Risk skorları akademik tahmindir.

# \- Makinenin gerçek elektrik/yazılım mimarisi bilinmediğinden bazı satırlar \*\*varsayım\*\* olarak işaretlenmiştir.

# \- Üretici adı yalnızca akademik inceleme konusunu belirtmek için kullanılmıştır. Firma ile resmi bir ilişki yoktur.

# 

# \## 7. Lisans / Kullanım

# 

# Yalnızca eğitim amaçlıdır. Gerçek bir makineye CE işareti iliştirmek için kullanılamaz.

