# Oyun v23.1 — Kareden Filmi Bil düzeltmeleri

- **Yanlış tahmin artık turdan kilitlemiyor.** Oyuncu 1,5 sn bekleyip yeni kareyle tekrar deneyebilir (tur başına en fazla 12 yanlış). Piksel oyunu da aynı kodu kullandığı için düzeldi.
- **Türkçe ve kısa adlar kabul edilir:** "Başlangıç", "Kara Şövalye", "Yüzüklerin Efendisi", "Dune 2" gibi. Küçük yazım hataları ve "filmi" eki tolerans görür; devam filmleri rakamla ayrılır ("Dune" ≠ "Dune 2").
- **TMDB eşleştirmesi düzeltildi:** G.O.R.A. gibi noktalı adlar artık bulunur; yazısız kareler öne alınır, başlık yazılı kareler yalnızca eksik kalırsa kullanılır (cevabı ele vermesin diye).
- **Başarısız filmler 10 dk önbelleğe alınır;** tur başına 6 film denenir, oyun kare bulamayıp boş turlara düşmez.
- **Katalogdaki yinelenenler** (Finding Nemo, Up, 7. Koğuştaki Mucize) Zootopia, Encanto ve Recep İvedik ile değiştirildi.
- **Günün Kareden Filmi** artık oda ayarlarından bağımsız; aynı gün herkes aynı filmi alır.
- Ekranda "Sıradaki kare: N sn" sayacı, yanlış tahmin geri bildirimi ve Enter ile gönderme eklendi.

## Film karelerinin çalışması için TMDB anahtarı gerekir

Anahtar olmadan yalnızca Wikimedia Commons ve Openverse denenir; bunlarda çoğu filmin kareleri bulunmaz ve oyun turları atlanır.

1. https://www.themoviedb.org/settings/api adresinden ücretsiz API anahtarı al.
2. Render → Environment → `TMDB_API_KEY` olarak ekle (v3 anahtarı veya v4 okuma jetonu çalışır).
3. Kontrol: `/media-status` içinde `tmdbConfigured: true` görünmeli. `/film-check` adresi tüm kataloğu tarar, `/film-stats` sonucu gösterir (`failed` listesi kare bulunamayan filmleri verir).

# Oyun v23 — Oyun, paket ve günlük mod güncellemesi

Bu sürüm, v22 üzerine şu güncellemeleri ekler:

- **Nakarattan Şarkıyı Bil:** Şarkı önizlemesinden sırasıyla 0,1 / 0,1 / 0,5 / 0,5 / 1 / 1 / 2 / 2 saniyelik sekiz kısa kesit oynatılır. Erken aşamada doğru bilen daha fazla puan alır. Kullanılan Apple/iTunes ve Deezer önizlemeleri her zaman kesin nakarat zaman damgası sağlamadığından kesitler mevcut önizleme içinden seçilir.
- **Son 3 saniye uyarısı:** Süre son üç saniyeye girdiğinde sayaç ve ilerleme çubuğu animasyonlu uyarı verir.
- **Hazır paketler:** Ofis, Aile, Futbol gecesi, YKS kampı ve 90'lar nostaljisi tek dokunuşla karma oyun seti olarak seçilebilir.
- **Ödül unvanları:** En Hızlı Parmak, En Nadir Cevap Ustası ve Yalancı Kral gibi unvanlar sonuç ekranında gösterilir.
- **Türk kültürü oyunları:** Atasözü / Deyim Tamamla, Replikten Diziyi / Filmi Bul ve Plaka ve Şehir Bilmecesi eklendi.
- **Günlük tek kişilik modlar:** Günün Wordle'ı cihazda günlük ilerlemeyi saklar; Günün Kareden Filmi aynı gün tüm oyuncular için aynı filmi seçer ve tek kişilik oda açar.
- Önceki oyunlar ve avatar sistemi korunmuştur.

## Çalıştırma

```bash
npm install
npm start
```

Node.js 18+ gerekir. Render için `PORT` ortam değişkeni kullanılır.

## Test

```bash
npm test
```

Testler oyun mantığı, puanlama, medya kaynakları, yeni v23 özellik kontrolleri, içerik doğrulaması ve Socket.IO sunucu smoke testlerini kapsar.


## v24 güncellemesi
- Zaman sayacının son 5 saniyesine, doğru/yanlış yanıtlara, tur başlangıcına ve sonuç ekranına Web Audio tabanlı efektler eklendi.
- You Quiz: tur başına rastgele kral, 70 soru havuzu, oyuncu cevapları ve kralın beğeni değerlendirmesi.
- Meme Bilme: 60 tur, meme görselleri ve Taksim Dayı görseli dahil.
- Gerçek Değerini Tahmin Et: 60 içerik (ünlü yaşları, yaklaşık kira, otomobil ve makyaj ürün fiyatları). Fiyatlar yaklaşık oyun referanslarıdır.
- Ünlü Yüzü Birleştir tek portre görünümü için sol/sağ yüz yarılarını yumuşak geçişle birleştirir.
- Hangisi Daha Büyük mevcut görsel karşılaştırma ve kaydırıcı yapısı korunarak stil iyileştirmesi aldı.
