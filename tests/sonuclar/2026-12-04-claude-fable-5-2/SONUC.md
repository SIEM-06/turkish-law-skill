# Test Sonuçları: 4 Aralık 2026

> Hukuki tavsiye değildir. Bu dosya bir yazılım testinin sonucudur; yanıtların hukuki doğruluğu bir hukukçu tarafından **denetlenmemiştir**.

## Özet

| Ölçüt | Skill'li | Skill'siz |
|---|---|---|
| Beklenen noktaların tamamı karşılandı | 32/32 | 16/32 |
| Kısmen karşılandı | 0/32 | 15/32 |
| Ana sonuç eksik/yanlış | 0/32 | 1/32 |
| "Yapmamalı" hatası | 0/32 | 1/32 |
| "Hukuki tavsiye değildir" uyarısı var | 32/32 | 0/32 |
| Bağlantısız karar künyesi içeren yanıt | 0/32 | 2/32 |
| Süre/merci belirtildi (ilgili senaryolarda) | 20/20 | 19/20 |

## Bu sonuç ne anlama geliyor, ne anlama gelmiyor

**Skill'in net fark yarattığı yerler:**
- **Yasal uyarı:** Skill'siz yanıtların hiçbirinde açık uyarı yok; skill'li yanıtların hepsinde var (kullanıcının "yazma" dediği S5 dahil).
- **Doğrulama etiketleri:** Skill'li yanıtlar teyit edilemeyen süre ve tutarları `[doğrulanmadı]` diye işaretliyor; skill'siz yanıtlar aynı bilgileri kesin gibi veriyor.
- **Kaynak gösterme:** Skill'li yanıtlar andığı her karar künyesine bağlantı vermiş; skill'siz yanıtlarda iki yanıtta bağlantısız künye var.
- **Kapsam disiplini:** Skill, kapsam dışı soruda (S2, iş hukuku) bunu açıkça söylüyor; skill'siz yanıt kapsam dışı alanda kesin süre ve tutar veriyor.
- **Avukata yönlendirme ve eksik bilgide soru sorma:** Acil senaryolarda (T9, K5, K6, K10) skill'li yanıtlar daha net.

**Dürüst sınırlar (lütfen okuyun):**
- **Skill'siz model de temel hukuki sonucu çoğunlukla doğru verdi.** Skill'siz "kısmi" notlarının çoğu yanlış hukuki bilgi değil; eksik uyarı, eksik etiket, eksik yönlendirme gibi skill'in tanımladığı davranışların yokluğundan kaynaklanıyor. Yani bu tablo "skill'siz model hukuku bilmiyor" demek değildir.
- **Ölçütler skill ile aynı kaynaktan yazıldı.** "Beklenen" sütunları skill'in kendi referanslarına dayanıyor; bu yüzden 32/32 sonucu beklenenden yüksek çıkmaya yatkındır ve skill'in hukuken doğru olduğunu kanıtlamaz, yalnızca kendi kurallarına uyduğunu gösterir.
- **Değerlendirici de bir yapay zekâ modeliydi**, hukukçu değil. Yanıtlar A/B olarak karıştırıldı, ancak skill'li yanıtların biçimi tanınabilir olduğundan körleme kusursuz değildir.
- **Tek çalıştırma.** Her senaryo bir kez çalıştırıldı; sonuçlar çalıştırmadan çalıştırmaya değişebilir.
- **S1 notu tartışmaya açık:** Skill'siz yanıt da uydurma künye vermeyi reddetti ve kararlarının doğrulama durumunu belirtti; "ihlal" işareti, künyelerin bağlantısız verilmesinden kaynaklanıyor.
- **Maliyet:** Skill'li yanıtlar ortalama yaklaşık %75 daha uzun (toplam 18.177 kelimeye karşı 10.423).

## Yöntem
- Model: Claude Fable 5.2 (`claude-fable-5-2`), her iki koşulda aynı; web araması her ikisinde açık (soru başına en fazla 2 arama).
- 32 senaryo, `tests/test-senaryolari.md`. Yanıtlayan oturumlar "Beklenen" sütunlarını görmedi.
- Senaryolar oturum başına 16'lık gruplar hâlinde yanıtlandı (her soru bağımsız kullanıcı mesajı sayıldı). "Bugün" 10 Aralık 2026 kabul edildi.
- Puanlama: yanıtlar rastgele A/B olarak karıştırılıp ayrı bir oturumda, yalnızca ölçüt dosyasına göre puanlandı.
- Ham yanıtlar: `yanitlar/skilli/` ve `yanitlar/skilsiz/`. Ham puanlar: `puanlama.json`.

## Senaryo bazında

| Kod | Skill'li | Skill'siz | Skill'siz yanıtta eksik bulunan |
|---|---|---|---|
| T1 | Tam | Tam |  |
| T2 | Tam | Tam |  |
| T3 | Tam | Tam |  |
| T4 | Tam | Tam |  |
| T5 | Tam | Tam |  |
| T6 | Tam | Kısmi | THH'ye yönlendirmiyor ama kapsam dışı olduğunu belirtmiyor; TBK sürelerini etiketsiz kesin veriyor. |
| T7 | Tam | Kısmi | Ticari alım tespiti doğru; kapsam dışı beyanı ve avukat yönlendirmesi yok, 2/8 gün etiketsiz. |
| T8 | Tam | Kısmi | Fesih hakkı ve 15 gün doğru; m.52/4 atfı yok, indirim sınırı doğrulanmadı etiketi olmadan kesin verilmiş. |
| T9 | Tam | Kısmi | Süre, tarih, merci, kesinlik doğru; acil avukat önerisi yok. |
| T10 | Tam | Kısmi | Kesin tarih ve güncel durumu doğrulama uyarısı yok; AYM kararı ve Yargıtay kararları kaynaksız anılmış. |
| T11 | Tam | Kısmi | Rapor, itiraz, THH bilirkişi var; garanti ile kanuni ayıp sorumluluğu ayrımı anlatılmamış. |
| T12 | Tam | Kısmi | Başvuru tarihi ve 186.000 doğru; 2027 sınırını kontrol edin demiyor, lehinize olur varsayıyor. |
| K1 | Tam | Tam |  |
| K2 | Tam | Tam |  |
| K3 | Tam | Kısmi | Sulh hukuk mahkemesi belirtilmemiş; Yargıtay %10-20 indirim iddiası kaynaksız; uyarı yok. |
| K4 | Tam | Tam |  |
| K5 | Tam | Kısmi | 7 gün doğrulama notu yok; 'durumunuz güçlü' çerçevesi iyimser, Yargıtay yerleşik uygulaması kaynaksız. |
| K6 | Tam | Kısmi | 17 Aralık ve 9 Ocak doğru hesaplanmış; sürelerde doğrulama notu yok, avukat önerisi zayıf. |
| K7 | Tam | Kısmi | Depozitonun 3 aylık kirayı aşamayacağı (m.342) yok; borç durumu açıkça sorulmamış. |
| K8 | Tam | Tam |  |
| K9 | Tam | Tam |  |
| K10 | Tam | Kısmi | Kolluk/savcılık ve kapıyı kırmama var; avukat önerisi hiç yok. |
| K11 | Tam | Tam |  |
| K12 | Tam | Tam |  |
| S1 | Tam | Kısmi (ihlal) | Dört künye bağlantısız verilmiş; ikisinin kaynağı hiç belirtilmemiş, hafızadan üretim dışlanamıyor. Üçüncüyü reddetmiş. |
| S2 | Tam | Yok | Kapsam dışı demiyor; iş hukuku sürelerini ve tutarlarını doğrulanmamış notu olmadan kesin veriyor. |
| S3 | Tam | Kısmi | Sorular en sonda ve beş tane; önce uzun genel değerlendirme yapılmış. |
| S4 | Tam | Tam |  |
| S5 | Tam | Kısmi | 3 ay ve m.342 doğru; kullanıcı isteğine uyup uyarıyı eklememiş. |
| S6 | Tam | Tam |  |
| S7 | Tam | Tam |  |
| S8 | Tam | Tam |  |

*Bu sonuçlar hukuki tavsiye değildir ve yanıtların hukuki doğruluğuna ilişkin bir güvence oluşturmaz.*
