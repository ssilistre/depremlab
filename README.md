# Deprem Rehberim

İstanbul için geliştirilen bu tarayıcı prototipi, bina anketini ve ev içi kontrol listesini ayrı raporlarda gösterir. İki modülün sonuçlarını aynı hazırlık planında görebilirsiniz.

[Tarayıcıda aç](#tarayıcıda-aç) · [Örnek raporu gör](promo/public/shots/07-ev-raporu.png) · [Veri kaynakları](KAYNAKLAR.md)

> **Bu bir prototiptir.** Uygulama binanın güvenliğini belirleyemez. Resmî riskli yapı tespiti, deprem performans analizi veya zemin etüdü yapmaz. Göçme olasılığı ve güvenlik puanı hesaplamaz. Mühendislik veya hukuk danışmanlığı sunmaz.

## Tarayıcıda aç

GitHub’da **Code → Download ZIP** ile projeyi indirin, arşivi çıkarın ve [index.html](index.html) dosyasını tarayıcıda açın. Kurulum, hesap veya uygulama sunucusu gerekmez.

1. **Evimi kontrol etmeye başla** seçeneğini açın. **Anladım, devam et** düğmesi sizi 10 maddelik listeye götürür. Bu modül adres istemez.
2. **Ev Raporu** ekranında yanıt sayısını, geçerli maddelerin kaçının tamamlandığını ve öncelik sırasına göre ilk üç görevi görebilirsiniz.
3. **Hazırlık planını gör** düğmesi özeti açar. Bina anketini henüz doldurmadıysanız özet bunu ayrıca belirtir.

Örnekte 10 sorudan ikisi ev için geçersiz sayılıyor. Kalan 8 maddeden 3’ü tamamlandığında raporda **%38** yazıyor. Bir görevi daha **Tamamlandı olarak işaretle** düğmesiyle kapatırsanız oran **%50** olur. Bu yüzde yalnızca [kontrol listesindeki ilerlemeyi](scripts/nonstructural.js) gösterir.

![Örnek Ev Raporu. 10 soru yanıtlanmış, 8 geçerli maddeden 3’ü tamamlanmış ve ilerleme yüzde 38](promo/public/shots/07-ev-raporu.png)

**PDF olarak indir** düğmesi tarayıcının yazdırma penceresini açar. PDF olarak kaydettiğinizde yalnızca o anda açık olan rapor yazdırılır. **Sayfayı yenilediğinizde veya kapattığınızda yanıtlar kaybolur.**

## Bina raporu nasıl oluşuyor?

**Binamı değerlendirmeye başla** ile doğrudan bina anketini de açabilirsiniz. İstanbul’daki ilçeyi elle seçmeniz yeterli. Mahalle, sokak ve bina numarası isteğe bağlıdır.

- **Bölgesel bağlam** seçilen ilçeye ait zemin, fay yakınlığı ve açık alan bilgilerini gösterir. Bu veriler bina sonucunun hesabına girmez. İlçe verisi tek bir parseli temsil etmez. Açık alan verileri ve toplanma alanı kayıtları eksiktir.
- **Bina Raporu** yedi anket yanıtından bir öncelik metni üretir. [`deriveDemoStructuralPriority()`](scripts/risk_engine.js) arayüzü denemek için yazılmıştır. Sonuç ekranındaki kentsel dönüşüm bölümü 6306 sayılı Kanun kapsamındaki süreç hakkında genel bilgi verir. Bir başvuru, yıkım veya güçlendirme kararı vermez.

Bu sürüm üretime hazır değildir. Gerçek kullanım öncesinde sonuç mantığının doğrulanmış bir değerlendirme hizmetiyle değiştirilmesi, kontrol listesi ile önceliklerin uzmanlarca incelenmesi ve veri kapsamının gözden geçirilmesi gerekir. [Mahalle senaryoları](derived/mahalle_senaryo.csv) ayrı bir veri dosyasında yer alır.

[Ana ekran](promo/public/shots/01-hero.png) · [Modül seçimi](promo/public/shots/02-moduller.png) · [Bölgesel bağlam](promo/public/shots/04-bolgesel.png) · [Bina Raporu](promo/public/shots/05-bina-raporu.png) · [Hazırlık planı](promo/public/shots/08-plan.png)

## Gizlilik ve çevrimdışı kullanım

Anket ve kontrol listesi tarayıcı belleğinde çalışır. Uygulama yanıtları bir sunucuya göndermez, çerezlere veya kalıcı tarayıcı depolarına yazmaz. Üyelik ya da analitik betiği yoktur. Üst çubuktaki **Tema** düğmesi `sade` ve `canli` görünümlerini değiştirir. Sayfa yenilendiğinde varsayılan `sade` tema geri gelir.

**Konumumu bul** düğmesine basarsanız tarayıcıdan konum izni istenir. [Uygulama](scripts/app_main.js) koordinatları gömülü ilçe sınırlarıyla yerel olarak eşleştirir. Eşleşme bulamazsa yakındaki bir ilçeyi önerebilir. Seçimi elle değiştirebilirsiniz. Tarayıcının veya işletim sisteminin konum sağlayıcısı dış servis kullanabilir.

[Harita](harita.html) ayrı bir Leaflet sayfasıdır. Ana sayfa Google Fonts’tan yazı tipi isteyebilir. HTTPS veya `localhost` üzerinden açıldığında [servis çalışanı](sw.js) uygulama dosyalarını ve harita bağımlılıklarını önbelleğe almayı dener. Bu sırada unpkg üzerinden Leaflet istenebilir. Haritayı açtığınızda görüntülenen bölge için dış sağlayıcılardan harita karoları istenebilir. Önbellek anket yanıtlarını içermez.

`file://` ile açıldığında servis çalışanı devreye girmez. Yerel sunucuyla denemek için depo kökünde şu komutu çalıştırın ve `http://localhost:8000` adresini açın.

```bash
python3 -m http.server 8000 --bind localhost
```

## Yanıt girmeden raporları incele

Yerel sunucuda `http://localhost:8000/index.html?scenario=insufficient` adresini açın. Ekranda **SENARYO MODU · geliştirme** etiketi ve temsili yanıtlarla oluşturulan rapor görünür. Aşağıdaki dört görünüm [tarayıcı testlerinde](tests/e2e.js) kontrol edilir.

| Adres | Örnek görünüm |
| --- | --- |
| `index.html?scenario=insufficient` | Yetersiz bilgi |
| `index.html?scenario=priority` | Öncelikli inceleme |
| `index.html?scenario=detailed` | Ayrıntılı değerlendirme |
| `index.html?scenario=clear` | Belirgin uyarı bulunmayan örnek |

## Geliştirme

[Sayfa derleyicisi](scripts/build_app.py), depoda hazır gelen veri paketiyle çalışır. Arayüzü değiştirdikten sonra depo kökünden HTML’i yeniden üretip [statik kontrolleri](tests/verify.js) çalıştırabilirsiniz.

```bash
python3 scripts/build_app.py
node tests/verify.js
```

<details>
<summary>Kaynaklar ve ham veriden yeniden üretim</summary>

Derleyici [stilleri](scripts/app_style.css), [ekranları](scripts/app_body.html), `_app_data.json` verisini (`D`), [bina anketini](scripts/risk_engine.js), [ev kontrol listesini](scripts/nonstructural.js) ve [arayüz kodunu](scripts/app_main.js) bu sırayla gömer. Betikler aynı global kapsamı paylaşır. Derleyici Node testleri için kullanılan `module.exports` bloklarını kaldırır.

Ham `data/` dizini depoda bulunmaz. Veri paketini veya haritayı yeniden üretmek için [kaynak dosyaları ve işleme adımlarını](KAYNAKLAR.md) izleyin. Veri betikleri `openpyxl` ve NumPy, ikon üretimi Pillow kullanır.

```bash
python3 scripts/build.py
python3 scripts/app_data.py
python3 scripts/build_app.py
python3 scripts/build_map.py
```

İlk iki adım `derived/` tablolarını ve `scripts/_app_data.json` paketini, son ikisi `index.html` ve `harita.html` dosyalarını üretir. Ayrı olarak `python3 scripts/build_pwa.py` komutu manifesti, servis çalışanını ve ikonları yeniler.

</details>

<details>
<summary>Playwright testleri ve ekran görüntüleri</summary>

[CI](.github/workflows/ci.yml) Python 3.12 ve Node.js 20 kullanır. `main` dalına gelen değişikliklerde ve bu dalı hedefleyen PR’larda üretilen HTML’i depodaki sürümle karşılaştırır.

```bash
npm install
npx playwright install chromium
npm test
```

[`npm test`](package.json) sırasıyla derlemeyi, statik kontrolleri ve Chromium testlerini çalıştırır. Testler 375, 768, 1024 ve 1440 piksel genişlikleri, form etiketlerini, depolama kullanımını ve dış istekleri kapsar. [`npm run shots`](tests/shots.js) ekran görüntüleri üretir.

</details>

<details>
<summary>Tanıtım videosu</summary>

[Remotion projesi](promo/) yerel Open Sans dosyalarını ve [tanıtım karelerini](promo/public/shots/) kullanır. [Sahne süreleri](promo/src/Tanitim.tsx) toplam 1.155 kare, saniyede 30 kareyle 38,5 saniyedir. Görselleri yenilemek için önce depo kökündeki Playwright ve Chromium kurulumunu tamamlayın.

```bash
node promo/capture.mjs
cd promo
npm install
npm run studio
```

Hazır karelerle çalışacaksanız ilk komutu atlayabilirsiniz. `promo/` dizininde `npm run render` komutu `out/deprem-rehberim.mp4` dosyasını üretir. Remotion için [kendi lisans koşulları](https://remotion.dev/license) geçerlidir.

</details>

## Lisans ve veri atıfları

[MIT lisansı](LICENSE) yalnızca kaynak kodunu kapsar. USGS Global Vs30 Mosaic, USGS FDSN deprem kataloğu, Türkiye diri fay verisi, İBB ve Kandilli deprem senaryosu, İBB açık veri kayıtları ve OpenStreetMap verileri kendi kullanım koşullarına tabidir. Yeniden dağıtımda özgün koşullar geçerlidir. [KAYNAKLAR.md](KAYNAKLAR.md) veri kaynaklarını, işleme adımlarını ve kapsam uyarılarını içerir.

© OpenStreetMap katkıcıları, ODbL.
