# Türk Hukuku Skill'i: Tüketici ve Kira

> 🇬🇧 English: [README.md](README.md)

Claude için, Türk **tüketici hukuku** ve **kira hukuku** sorularında kaynak doğrulamalı çalışan açık kaynak bir [Agent Skill](https://docs.claude.com).

> ## ⚠️ Yasal uyarı
> **Bu proje ve ürettiği hiçbir içerik hukuki tavsiye değildir.** Genel bilgilendirme ve taslak üretimi amaçlıdır. Avukat-müvekkil ilişkisi kurmaz, bir avukatın yerini tutmaz. İçerik hata içerebilir veya güncelliğini yitirmiş olabilir. Somut durumunuz için bir avukata veya baronuzun adli yardım bürosuna danışın. Ayrıntı: [YASAL-UYARI.md](YASAL-UYARI.md)

## Durum

**Sürüm 0.1 (4 Aralık 2026).** Referanslar bu tarih itibarıyla derlenmiştir. İçerik **henüz bir hukukçu tarafından gözden geçirilmemiştir**; `[DOĞRULA]` işaretli satırlar (üç referans dosyasında 32 satır) resmi metinden teyit edilememiş bilgilerdir ve bu hâliyle, doğrulanmamış olarak yayımlanmıştır. Hukukçu katkısına açıktır, bkz. [CONTRIBUTING.md](CONTRIBUTING.md).

## Ne yapar

- Olayı sorar, eksik bilgiyle hüküm kurmaz
- Uygulanacak kuralı **madde numarasıyla** verir
- Süreleri **somut tarihe** çevirir, dolmak üzere olanı öne alır
- Doğru başvuru yerini söyler (hakem heyeti, arabuluculuk, tüketici mahkemesi, sulh hukuk, icra)
- İhtar ve dilekçe **taslağı** üretir (7 şablon)
- Ne zaman avukata gidilmesi gerektiğini açıkça söyler
- Her yanıta "hukuki tavsiye değildir" uyarısı ekler

## Ne yapmaz

- **Yargı kararı uydurmaz.** Yalnızca o oturumda arayıp bulduğu ve bağlantısını verebildiği kararı anar.
- Doğrulayamadığı bilgiyi kesinmiş gibi sunmaz; `[doğrulanmadı]` diye etiketler.
- Sonuç garantisi vermez.
- Hukuka aykırı davranışa veya gerçeğe aykırı beyana aracılık etmez.
- Tüketici ve kira dışındaki hukuk dallarını kapsamaz.

## Kapsam

| Alan | Konular |
|---|---|
| **Tüketici** (6502 sayılı Kanun) | Ayıplı mal ve hizmet, seçimlik haklar, cayma hakkı, mesafeli sözleşmeler, garanti, abonelik feshi, haksız şartlar, tüketici hakem heyeti, tüketici mahkemesi ve arabuluculuk |
| **Kira** (TBK m.299-356) | Kira artışı ve TÜFE sınırı, kira tespit davası, depozito, tahliye sebepleri, tahliye taahhüdü, temerrüt ve icra yolu, evin satılması, aile konutu, geçersiz sözleşme şartları, arabuluculuk ve görevli mahkeme |

## Yapı

```
skills/tuketici-kira-hukuku/
├── SKILL.md                          # Çalışma akışı ve kurallar
├── references/
│   ├── tuketici-hukuku.md            # Tüketici hukuku referansı
│   ├── kira-hukuku.md                # Kira hukuku referansı
│   ├── sureler-ve-merciler.md        # Süre tabloları ve başvuru yolu şemaları
│   ├── guncel-degerler.md            # Parasal sınır, kira artış oranı (tarihli)
│   └── dogrulama.md                  # Halüsinasyon önleme yöntemi, resmi kaynaklar
└── assets/sablonlar/                 # 7 ihtar/dilekçe şablonu
tests/
├── test-senaryolari.md               # 32 senaryo: beklenen ve yapılmaması gerekenler
└── sonuclar/                         # A/B çalıştırması: özet, ham puanlar, 64 ham yanıt
```

## Kurulum

**Claude Code:**
```bash
git clone https://github.com/SIEM-06/turkish-law-skill.git
cp -r turkish-law-skill/skills/tuketici-kira-hukuku ~/.claude/skills/
```

**Claude uygulaması:** `skills/tuketici-kira-hukuku` klasörünü zip'leyip ayarlardaki skill bölümünden yükleyin.

En iyi sonuç için **web araması açık** kullanın: skill, parasal sınır ve kira artış oranı gibi değişen değerleri ve mevzuat değişikliklerini arayarak doğrular.

## Örnek

> **Soru:** 2 yıldır kiracıyım, kiram 20.000 TL. Sözleşme Kasım'da yenilendi, ev sahibi 35.000 TL istiyor.
>
> **Skill'li yanıtın özeti:** Yasal üst sınır TÜFE on iki aylık ortalamasıdır (TBK m.344). Kasım 2026 için oran %31,23, azami yeni kira 26.246 TL. Yasal tutarı vadesinde banka yoluyla ödemeye devam edin; beş yıl dolmadığı için kiraya veren emsale göre tespit isteyemez. Yazılı cevap taslağı ektedir. *Bu bilgiler hukuki tavsiye değildir.*

## Test

`tests/test-senaryolari.md` içinde 32 senaryo vardır: 12 tüketici, 12 kira, 8 tuzak/sınır senaryosu (uydurma karar talebi, kapsam dışı soru, eskimiş değer, hukuka aykırı talep gibi). Her senaryo için beklenen noktalar ve **yapılmaması gereken** hatalar yazılıdır.

İlk çalıştırma (4 Aralık 2026, Claude Fable 5.2, web araması açık, kör A/B puanlama):

| Ölçüt | Skill'li | Skill'siz |
|---|---|---|
| Beklenen noktaların tamamı | 32/32 | 16/32 |
| "Hukuki tavsiye değildir" uyarısı | 32/32 | 0/32 |
| Bağlantısız karar künyesi içeren yanıt | 0/32 | 2/32 |

Bu tabloyu abartmadan okuyun: skill'siz model temel hukuki sonucu çoğunlukla doğru verdi; fark esas olarak uyarı, doğrulama etiketi, kaynak gösterme ve yönlendirme disiplininde. Ölçütler skill'in kendi referanslarından yazıldı, puanlayan bir yapay zekâ modeliydi ve yanıtların hukuki doğruluğunu bir hukukçu denetlemedi. Yöntem, sınırlar ve 64 ham yanıt: [tests/sonuclar/2026-12-04-claude-fable-5-2/SONUC.md](tests/sonuclar/2026-12-04-claude-fable-5-2/SONUC.md)

## Güncellik

Hukuk değişir. Bu repo'da en hızlı eskiyenler:
- Tüketici hakem heyeti parasal sınırı (her Ocak)
- Kira artış oranı (her ay)
- Anayasa Mahkemesi iptalleri ve kanun değişiklikleri

`references/guncel-degerler.md` dosyasının "son güncelleme" tarihine bakın. Eskimiş bir değer gördüyseniz issue açın veya PR gönderin.

## Katkı

Özellikle **hukukçuların** incelemesine ihtiyaç var. `[DOĞRULA]` işaretli satırları resmi kaynakla teyit eden her katkı değerlidir. Ayrıntı: [CONTRIBUTING.md](CONTRIBUTING.md)

## Lisans

[MIT](LICENSE). Mevzuat metinleri kamuya aittir; bu repo mevzuatın özetini ve bir çalışma yöntemini içerir, mevzuatın resmi metni değildir.
