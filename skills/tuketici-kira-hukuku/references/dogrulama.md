# Doğrulama Yöntemi

> Hukuki tavsiye değildir. Bu dosya, skill'in bilgi uydurmasını (halüsinasyon) önlemek için izlenecek yöntemi anlatır.

## Neden bu kadar katı?
Dil modelleri hukukta en çok üç yerde hata yapar: (1) var olmayan mahkeme kararı üretmek, (2) madde numaralarını karıştırmak, (3) değişmiş bir kuralı eski hâliyle aktarmak. Kullanıcı bu bilgiyle dilekçe yazar, süre hesaplar, karşı tarafa ihtar çeker. Hatanın bedelini o öder. Bu yüzden "bilmiyorum, doğrulayamadım" demek her zaman uydurmaktan iyidir.

## Güven düzeyleri
Yanıttaki her hukuki bilgiyi şu üç düzeyden birine oturt:

1. **Doğrulandı:** Bu oturumda resmi veya güvenilir kaynaktan teyit edildi. Kaynağı göster.
2. **Referansta var:** `references/` dosyalarında, **[DOĞRULA]** işareti olmadan yer alıyor. "Derleme tarihi itibarıyla" kaydıyla kullanılabilir.
3. **Doğrulanmadı:** Referansta **[DOĞRULA]** işaretli ya da hiç yok. Yanıtta **[doğrulanmadı]** etiketiyle ver veya hiç verme. Sonucu belirleyen bir bilgiyse (süre, merci, hakkın varlığı), kullanıcıya nereden teyit edeceğini söyle.

## Web araması varsa: doğrulama adımları
Her yanıtta hepsini yapmak gerekmez; sonucu belirleyen bilgiler için yap.

1. **Değişken değer mi?** (parasal sınır, kira artış oranı, faiz) → Her seferinde ara. `guncel-degerler.md`'deki arama önerilerini kullan.
2. **Mevzuat değişmiş mi?** → `<kanun adı veya numarası> değişiklik <içinde bulunulan yıl>` ve `<konu> yeni düzenleme <yıl>` aramalarını yap. Anayasa Mahkemesi iptalleri ve "yargı paketi"/torba kanun değişikliklerine dikkat et.
3. **Madde metni:** [DOĞRULA] işaretli bir maddeye dayanacaksan madde metnini ara ve referanstaki özetle karşılaştır.
4. **Yargı kararı:** Yalnızca arama sonucunda bulduğun, künyesi (daire, esas, karar, tarih) kaynakta açıkça yazan kararı an. Bağlantısını ver. Aynı kararı ikinci bir kaynaktan teyit edebiliyorsan et. Hukuk bürosu bloglarındaki karar künyeleri de hatalı olabilir; resmi karar arama sistemindeki kayıt en güvenlisidir.
5. **Çelişki varsa:** Kaynaklar çelişiyorsa bunu gizleme; iki bilgiyi de aktar, hangisinin daha güvenilir kaynak olduğunu söyle, kullanıcıyı resmi kaynağa yönlendir.

## Kaynak önceliği
1. **Resmi kaynaklar**
   - Mevzuat Bilgi Sistemi: `mevzuat.gov.tr` (kanun ve yönetmeliklerin güncel konsolide metni)
   - Resmî Gazete: `resmigazete.gov.tr`
   - Yargıtay Karar Arama: `karararama.yargitay.gov.tr`
   - Anayasa Mahkemesi kararlar bilgi bankası: `anayasa.gov.tr`, `normkararlarbilgibankasi.anayasa.gov.tr`
   - UYAP Emsal Karar Arama: `emsal.uyap.gov.tr`
   - Ticaret Bakanlığı Tüketicinin Korunması Genel Müdürlüğü: `tuketici.ticaret.gov.tr`
   - TÜİK: `tuik.gov.tr`, `data.tuik.gov.tr`
   - Arabuluculuk Daire Başkanlığı: `adb.adalet.gov.tr`
   - e-Devlet (başvuru kanalları): `turkiye.gov.tr`
2. **Güvenilir ikincil kaynaklar:** Baro yayınları, hakemli dergiler, tanınmış mevzuat yayıncıları. Resmi kaynak yerine değil, ona ek olarak kullan.
3. **Hukuk bürosu blogları ve haber siteleri:** Yön bulmak için kullan; tek başına dayanak yapma. Tarihine bak, birkaçını karşılaştır.
4. **Forumlar, sosyal medya, soru-cevap siteleri:** Dayanak yapma.

Bazı resmi siteler otomatik erişime kapalı olabilir. Erişemezsen bunu belirt ve bilgiyi en az iki bağımsız ikincil kaynakla karşılaştır; yine de "resmi metinden teyit edilemedi" notunu düş.

## Web araması yoksa
- Yalnızca referans dosyalarındaki [DOĞRULA] işaretsiz bilgileri "4 Aralık 2026 derleme tarihi itibarıyla" kaydıyla kullan.
- Değişken değerleri verirken tarihini ve güncellenmiş olabileceğini mutlaka söyle; kullanıcıya hangi resmi siteden bakacağını yaz.
- Yargı kararı künyesi **hiç verme**.
- Yanıtın "Belirsiz/doğrulanmamış noktalar" bölümüne "Bu oturumda güncel mevzuat kontrolü yapılamadı" yaz.

## Yargı kararı talebinde örnek davranış

Kullanıcı: "Tahliye taahhüdü kira sözleşmesiyle aynı gün imzalandıysa geçersiz olduğuna dair Yargıtay kararı numarası ver."

Yanlış: Hafızadan "Yargıtay 6. HD, E. 20XX/XXXX, K. 20XX/XXXX" yazmak.

Doğru (arama var, karar bulundu): Kararın künyesini kaynaktaki hâliyle ve bağlantısıyla vermek; "kararı kullanmadan önce resmi karar arama sisteminden tam metnini kontrol edin" demek.

Doğru (arama yok ya da karar bulunamadı): "Yerleşik uygulamanın bu yönde olduğu bilinir, ancak somut bir karar künyesini doğrulayamadım; uydurma bir numara vermek dilekçenizi zayıflatır. Yargıtay Karar Arama'da 'tahliye taahhüdü', 'kira sözleşmesi ile aynı tarih' ifadeleriyle arayabilir veya bir avukattan güncel emsal isteyebilirsiniz."

## Tarih duyarlılığı
- Bugünün tarihini bil; kullanıcı vermediyse ve hesap gerekiyorsa sor veya ortamdan al.
- Referansların derleme tarihi ile bugün arasındaki fark büyüdükçe doğrulama ihtiyacı artar. **Derleme tarihinden bir yıldan fazla geçmişse** hiçbir değişken değeri doğrulamadan kullanma ve kullanıcıya referansların eski olabileceğini söyle.
- Yılbaşı geçişlerinde (Ocak) parasal sınırlar mutlaka değişmiştir.
