# Evidence Pack — 15 Başlık Durum Tablosu

"Yarın denetçi geldi — masaya hangi dosyaları koyacaksınız?"

Durum merdiveni sunumdaki kanıt hiyerarşisidir: **Yok → Taslak → Var → Doğrulanmış.** "Firma teyidi" sütunu, kamuya açık kaynaklarda doğrulanamayan şirket kayıtları için doğrudan teyit gerektiğini gösterir; belgeye erişilememesi belgenin bulunmadığını kanıtlamaz. "Bu çalışmadan sonra" sütunu, föylerin ürettiği taslakları gösterir.

**Sonuç:** Bu çalışmada 9 taslak hazırlandı; 5 çıktı (08, 09, 11, 12, 14) üretilmedi. EP 15 için gerçek test kayıtları gerekir. Bunlar şirketin belge durumuna ilişkin yokluk iddiası değildir. Katalog açıklaması, sahaya ait test tutanağının yerini tutmaz.

| EP | Başlık | Firma teyidi | Bu çalışmadan sonra | Kaynak föy / dosya | Sıradaki adım |
| --- | --- | --- | --- | --- | --- |
| 01 | Asset Inventory | Teyit gerekli | Taslak | [01-varlik-envanteri.md](01-varlik-envanteri.md) | Pano içi elektronik ve firmware sürümleri firmadan alınır |
| 02 | Network Architecture | Teyit gerekli | Taslak | Lab 4, [08-mimari.md](08-mimari.md) | Kablolama şemasıyla tek yönlü bağlantı kanıtlanır |
| 03 | Safety Functions | Teyit gerekli | Taslak (güncellenmiş) | Lab 1, Lab 7 | Siber bağımlılıklar mevcut emniyet dokümanına eklenir |
| 04 | Cyber Risk Assessment | Teyit gerekli | Taslak | Lab 3 | Grup ve firma ile puanlar kalibre edilir |
| 05 | Zone & Conduit | Teyit gerekli | Taslak | Lab 2 | Pilot sahada doğrulanır |
| 06 | Remote Access Procedure | Teyit gerekli | Taslak | Lab 2 Görev B, Lab 4 | Yazılı prosedür + onay akışı |
| 07 | User/Role Matrix | Teyit gerekli | Taslak | Envanter "Hesaplar" | Rollere izin tablosu çıkarılır |
| 08 | Software/Firmware Inventory | Teyit gerekli | Üretilmedi* | — | Pano ve dizel ünitesi sürümleri toplanır |
| 09 | SBOM | Teyit gerekli | Üretilmedi* | Lab 5 | Kutu tasarlanırken otomatik SBOM üretimi |
| 10 | Vulnerability Records | Teyit gerekli | Taslak (karar akışı) | Lab 5 | Açık bildirim politikası yayımlanır |
| 11 | Patch/Update Records | Teyit gerekli | Üretilmedi* | Lab 5 | İmzalı güncelleme altyapısı kurulur |
| 12 | Backup & Restore | Teyit gerekli | Üretilmedi* | — | Pano ayarlarının yedeği ve geri yükleme prosedürü |
| 13 | Incident Response | Teyit gerekli | Taslak | Lab 6 | Tatbikat yapılır, RACI imzalanır |
| 14 | Change Management | Teyit gerekli | Üretilmedi* | — | Pano ayar değişikliği için iş emri + kayıt formu |
| 15 | Verification/Test | Teyit gerekli | Belge gerekli | Katalog | Siber güvenlik testleri (sızma testi) eklenir |

*Üretilmedi: Bu eğitim çalışmasında gerçek envanter/SBOM/işletim kaydı oluşturulmadı; firmanın böyle bir kaydı olmadığı söylenmiyor. "Taslak" durumları saha doğrulaması yapılmadığı için korunmuştur.

**Hedef (sunumdaki kural):** Her başlıkta bir basamak yukarı. 90 günlük plan bunu takvime bağlar: [03-raci-90-gun.md](03-raci-90-gun.md).
