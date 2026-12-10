# Katkı Rehberi

Katkılar memnuniyetle karşılanır. Bu proje hukuki tavsiye değildir; ama insanlar ona güvenebilir. Bu yüzden doğruluk her şeyden önce gelir.

## En çok ihtiyaç duyulan katkılar

1. **`[DOĞRULA]` işaretlerini kapatmak.** Referans dosyalarında bu işareti taşıyan satırları resmi kaynakla (mevzuat.gov.tr, Resmî Gazete) teyit edip düzeltmek veya işareti kaldırmak.
2. **Hukukçu incelemesi.** Avukat, stajyer avukat veya hukuk öğrencisiyseniz referans dosyalarını ve test senaryolarındaki "beklenen" yanıtları gözden geçirmeniz çok değerlidir.
3. **Güncel değerler.** `references/guncel-degerler.md` dosyasını yeni tebliğ ve TÜİK verileriyle güncellemek.
4. **Test sonuçları.** Senaryoları skill'li ve skill'siz çalıştırıp sonuçları `tests/sonuclar/` altına eklemek.
5. **Yeni test senaryoları.** Özellikle skill'in yanlış yaptığı gerçek sorular.

## Kurallar

- **Her hukuki bilginin kaynağı olmalı.** PR açıklamasında kanun maddesi veya Resmî Gazete tarih/sayısını ve bağlantısını yazın. "Bildiğim kadarıyla" kabul edilmez.
- **Yargı kararı eklerken** künyeyi (daire, esas, karar, tarih) ve resmi karar arama sistemindeki bağlantıyı verin. Blogdan alınmış, resmi sistemde doğrulanmamış karar eklemeyin.
- **Tarih yazın.** Eklediğiniz her değişken değerin yanına derleme tarihini yazın.
- **Emin değilseniz işaretleyin.** `[DOĞRULA]` eklemek, yanlış bilgi eklemekten iyidir.
- **Uyarıları kaldırmayın.** "Hukuki tavsiye değildir" uyarıları her dosyada kalmalıdır.
- **Kişisel veri eklemeyin.** Test senaryoları ve örneklerde gerçek kişi adı, T.C. kimlik numarası, adres, dosya numarası kullanmayın.
- **Tarafsız kalın.** Skill hem kiracıya hem kiraya verene, hem tüketiciye doğru bilgi vermelidir; bir tarafı kayıracak biçimde hukuku eğip bükmeyin.

## Yeni hukuk dalı eklemek

Kapsamı genişletmek isterseniz (iş hukuku, kat mülkiyeti vb.) ayrı bir skill klasörü olarak ekleyin (`skills/<alan-adi>/`). Aynı yapıyı izleyin: çalışma akışı, referans, süreler, doğrulama, şablonlar ve en az 10 test senaryosu. Önce issue açıp kapsamı tartışmak iyi olur.

## PR kontrol listesi

- [ ] Değişikliğin hukuki dayanağını ve kaynak bağlantısını yazdım
- [ ] Değişken değerlere tarih ekledim
- [ ] Emin olmadığım yerleri `[DOĞRULA]` ile işaretledim
- [ ] İlgili test senaryosunu güncelledim veya yenisini ekledim
- [ ] Yasal uyarılar yerinde
- [ ] Kişisel veri yok
