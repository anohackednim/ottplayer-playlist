# OttPlayer playlist

OttPlayer'a şu herkese açık M3U adresini ekleyin:

`https://raw.githubusercontent.com/anohackednim/ottplayer-playlist/main/playlist.m3u`

Telefondan yayınları yönetmek için web panelini açın:

`https://anohackednim.github.io/ottplayer-playlist/`

Panel ilk kez açılmıyorsa GitHub deposunda **Settings → Pages → Build and deployment** bölümünden kaynağı **Deploy from a branch**, dalı `main` ve klasörü `/(root)` seçip **Save**'e basın. GitHub Pages yayını birkaç dakika sürebilir.

## Paneli kullanma

- **Yayın ekle:** Ad, kategori ve yayın URL'sini gir. Sağlayıcının `.m3u8` HLS adresleri de M3U listesine yayın olarak eklenebilir.
- **Düzenle / sırala / sil:** Yayın kartındaki kontrolleri kullan.
- **M3U içe aktar / indir:** Elindeki listeyi düzenle veya güncel listeyi `playlist.m3u` olarak indir.
- **GitHub'a kaydet:** Fine-grained bir personal access token oluştur; yalnızca bu depoya erişim ve **Contents: Read and write** izni ver. Token'ı paneldeki alana gir. İstersen başarılı kayıttan sonra **Bu cihazda token'ı hatırla** seçeneğini işaretle; token bu tarayıcının yerel depolamasında tutulur ve paneli yeniden açınca otomatik yüklenir. Bu seçeneği yalnızca güvendiğin kişisel cihazda kullan; aynı bölümden kayıtlı token'ı silebilirsin.
- Token hata verirse **Repository access → Only select repositories → ottplayer-playlist** ve **Repository permissions → Contents → Read and write** ayarlarını kontrol et. **Public repositories** yalnızca okuma izni verir. Token kullanmadan kayıt için paneldeki **Token olmadan GitHub'da aç** düğmesi M3U'yu kopyalar ve dosya düzenleme ekranını açar; içeriği yapıştırıp GitHub'da commit et.

Token oluşturmak için [GitHub personal access token ayarlarını](https://github.com/settings/personal-access-tokens/new) aç ve depo erişimini yalnızca `anohackednim/ottplayer-playlist` ile sınırla. GitHub sunuyorsa **No expiration** seçeneği token'ın son kullanma tarihini kaldırır; token'ı istediğin zaman iptal edebilirsin. Token'ı kimseyle paylaşma. Herkese açık depoya parola, token veya kişiye özel yayın URL'si ekleme.

HLS için `.m3u8` URL'sini yayın adresi olarak gir; OttPlayer bu adresi playlist üzerinden alır. M3U yalnızca yayın adreslerini listeler. Yayının açılması adresin erişilebilir olmasına ve OttPlayer uygulaması, cihazı ve sağlayıcının codec/protokol desteğine bağlıdır. OttPlayer'da playlist'i yeniledikten sonra GitHub önbelleği nedeniyle değişikliklerin görünmesi birkaç dakika sürebilir.

## Film / Dizi Ara + Akış Doğrulama (SS IPTV / Samsung Orsay)

1. Üstteki **🔍 Film / Dizi Ara** düğmesine bas, TMDB API anahtarını bir kez gir (yalnızca bu tarayıcıda saklanır, depoya yazılmaz).
2. İçeriği ara, **＋ Seç & Yayın Bağla**'ya bas: Türkçe ad, yıl, kategori ve poster forma otomatik gelir.
3. TV'de oynayan doğrudan **.m3u8 (H.264 + AAC)** veya **.mp4** adresini yapıştır, **⚡ Akışı Doğrula & Önizle**'ye bas. Panel manifesti okur, codec/şifreleme/gizli .gif segment sorunlarını işaretler ve tarayıcıda oynatmayı dener.
4. **Playlist'e Ekle** → **GitHub'a Yayınla**. SS IPTV'de External Playlist olarak şu adresi ekle: `https://anohackednim.github.io/ottplayer-playlist/playlist.m3u`

Not: Panel video linki üretmez/çözmez; sen yetkili olduğun, TV'de zaten çalışan doğrudan adresi girersin. Referer/IP korumalı, HEVC, DRM veya .gif gizlemeli linkler Orsay'da açılmaz; panel bunları uyarır.
