---
name: local-business-showcase
description: Yerel bir işletme (tatlıcı, kafe, kasap, butik, berber) için Doğu'nun imza tarzında tek dosyalık site yapar: kaydırmalı ürün vitrini, WhatsApp siparişi, haritalı koyu footer.
---

# Local business showcase

Doğu Emir Kaya'nın işletmelere sattığı sitelerin ortak tarzı; tatlıcı, shake bar, kasap ve berber sitelerinde oturdu. Kullanıcı "bu tarzda yap", "benim tarzımda", "X işletmesine site yap" dediğinde kullan. Dil: işletmenin dili (çoğunlukla Türkçe, yurt dışındaki işletmelerde o ülkenin dili).

## Tarzın imzası (hepsi zorunlu)

1. **Tek güçlü sahne (hero = vitrin).** Ekranı tam kaplar (100svh). Ortada ürün: kesik (arka planı silinmiş) ürün görseli; ürün yoksa eğik, yuvarlak köşeli fotoğraf kartı. Kaydırarak, oklarla, klavyeyle ve küçük yuvarlak resimlerle ürün değişir.
2. **Her ürün kendi renk dünyası.** Ürün değişince arka plan gradyanı, vurgu rengi ve butonların rengi birlikte değişir (CSS değişkenleri + GSAP ile 0.9 sn geçiş).
3. **Arkada dev kelime.** Ürünü anlatan tek kelime (HÜNKAR, FADE, KAKAO), %8–10 opaklıkta, ürün değişince yana kayarak yenilenir.
4. **Süzülen nesneler.** Ürünle ilgili 6 küçük SVG (fıstık, şerbet damlası, makas, alev…), ürünün çevresinde yüzde konumlu, yavaşça süzülür; ürün değişince saçılıp yeniden toplanır. Emoji değil, elle çizilmiş SVG.
5. **Sol: başlık bloğu.** Sayaç (01 — 06), kategori, 2 satırlık italik serif başlık (satır satır maskeli giriş), kısa açıklama, fiyat (varsa), "Sipariş ver" + "Sıradaki" butonları.
6. **Sağ: sipariş paneli (cam).** Adet/miktar, seçenekler, tahmini tutar ve **hazır yazılmış WhatsApp mesajı** (`wa.me/NUMARA?text=`). Sepet ve ödeme yok; sipariş/randevu her zaman WhatsApp'tan.
7. **Tek "vay be" anı.** Vitrinden sonraki ilk bölümde, işletmeye özgü bir kaydırma sahnesi: sayfa sabitlenir, kaydırdıkça bir şey kurulur (yufka katları, etin porsiyonlanması, kesimin adımları). Sayfada en fazla 1–2 böyle sahne.
8. **Ürün/hizmet listesi.** Eşit kart ızgarası yerine dikkat çeken bir düzen (sekmeli renkli kartlar, menü panosu ya da reels duvarı). Karta tıklayınca vitrin o ürüne geçer.
9. **Hikâye + gerçek rakamlar.** Büyük serif başlık, kısa paragraf, 3 rakam (yalnızca kaynağı olan: kuruluş yılı, Google puanı, takipçi), içi boş harflerle akan dev yazı şeridi.
10. **Koyu footer.** Solda adres, telefon (tıklayınca kopyalanır), Instagram, Google puanı ve butonlar; sağda OpenStreetMap haritası (koyu filtreli), ortasında logolu/profil fotoğraflı pin ve nabız halkası; en altta tüm genişliği kaplayan dev marka yazısı.
11. **Mobil.** Ürün üstte, metin altta; panel gizlenir, ekranın altında sabit "Sipariş ver" çubuğu çıkar; yatay kaydırma sahneleri elle kaydırılan kartlara döner.

## Akış

1. **Bilgi topla (uydurma yok).** İşletme adı, logo, renkler, adres + koordinat, telefon/WhatsApp, Instagram, Google puanı ve yorum sayısı, ürünler ve fiyatlar. Kaynak: işletmenin sitesi, Google Haritalar (Chrome), Instagram profili. Bulunamayan fiyat, çalışma saati ya da iddia siteye konmaz; "salondan/şubeden teyit edin" yazılır. WhatsApp numarasını Instagram "İletişim"inden veya Haritalar'dan al ve hangisini kullandığını kullanıcıya söyle.
2. **Görseller.**
   - Ürün fotoğrafı varsa arka planı sil (rembg `isnet-general-use`), WebP'ye çevir, base64 göm.
   - Yoksa Instagram/Haritalar fotoğrafları: meme yazısı olan kısımları kırp (genelde üst %65'i kullan).
   - Harita: Claude'un tarayıcısında `tile.openstreetmap.org` sayfasını açıp z=17 karolarını aynı kökenden fetch et, koordinat ortada 1600×1000 WebP üret. Footer'a "Harita © OpenStreetMap katkıcıları" yaz.
3. **Renk dünyalarını kur.** Her ürün için `bg`, `bg2`, `acc`, `deep` dört renk ve bir dev kelime. Markanın rengi en az bir dünyada görünsün.
4. **"Vay be" anını seç.** İşletmenin zanaatından çıkar: tatlıcı → katların üst üste binmesi; kasap → et kesimi; berber → beş adımlık ziyaret; kafe → fincanın dolması. Tek sahne, sabitlenmiş bölüm + kaydırmaya bağlı ilerleme.
5. **Kodla.** Tek HTML dosyası:
   - GSAP 3.12.5 (cdnjs);
   - Google Fonts: serif başlık + sans gövde (ör. Cormorant Garamond / Instrument Serif + Plus Jakarta Sans);
   - görseller base64 WebP.
   Hero CSS grid ile kurulur: `grid-template-rows: auto minmax(0,1fr) auto` (nav / ana alan / küçük resim şeridi) ve ana alan `minmax(250px,26vw) 1fr 280px`. Böylece hiçbir ekranda öğeler üst üste binmez. Panel ≤1180px'te gizlenir; ≤760px veya ≤1000px dikeyde mobil düzene geçilir.
6. **Kontrol et (yayından önce, zorunlu).** Playwright ile 9 ekran: 1280×720, 1366×768, 1536×864, 1920×1080, 1024×700, 900×820, 768×1024, 390×844, 360×640. Her birinde:
   - nav, sol blok, sahne, panel ve şerit birbirine binmiyor (yalnız sahne × süzülen nesneler normal);
   - yatay taşma yok;
   - konsol hatası yok.
   Ekran görüntülerine bakarak kontrol et. Kaydırma sahnesini baştan sona kaydırıp son kartın göründüğünü doğrula. Framer/GSAP'in kendi scroll izleyicisi yerine gerekirse `window.scrollY` dinleyen kendi değerini kullan.
7. **Yayınla ve teslim et.** Artifact olarak yayınla. İşletme henüz müşteri değilse footer'a "Tasarım önerisi: <tasarımcının adı ve iletişim bilgisi>" yaz; bilgileri kullanıcıdan al, beceriye kaydetme. Kullanıcıya iki üç cümleyle özetle; hangi bilgilerin teyitsiz kaldığını söyle.

## Yapma

- Sepet, ödeme formu, kart bilgisi.
- Uydurma fiyat, saat, yorum, "en iyi" iddiası.
- Eşit kartlardan oluşan sıkıcı ızgara; başlık üstünde küçük büyük harfli etiket kalabalığı.
- Ürün yerine stok fotoğraf (işletmenin kendi görseli yoksa önce kullanıcıya sor).
- Sayfa başına ikiden fazla sabitlenmiş kaydırma sahnesi; hareketli öğelerde `filter: blur`.
- Mesaj göndermek: siteyle birlikte işletmeye yazılacak mesaj her zaman önce kullanıcıya ekran görüntüsüyle gösterilir.
