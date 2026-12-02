# OttPlayer playlist

Bu depo GitHub Pages üzerinden `playlist.m3u` dosyasını yayınlar; ayrı bir sunucu gerekmez.

## Kullanım

1. `playlist.m3u` adresini OttPlayer'a playlist olarak ekleyin.
2. Telefondan GitHub'da `playlist.m3u` dosyasını açın, kalem simgesiyle düzenleyip commit edin.
3. OttPlayer'da playlist'i yenileyin. GitHub Pages güncellemesi kısa bir süre alabilir.

Playlist'e henüz yayın eklenmedi. Bir kayıt şu yapıda olmalıdır:

```m3u
#EXTINF:-1 tvg-name="Kanal Adı" group-title="Canlı",Kanal Adı
https://ornek-yayin-adresi/stream.m3u8
```

`.m3u8` HLS yayın adresleri M3U playlist'inde kullanılabilir. Yayının OttPlayer'ın cihazından erişilebilir ve oynatılabilir olması gerekir.

**Gizlilik:** Bu depo ve playlist herkese açıktır. Şifre, token içeren veya kişiye özel yayın URL'lerini buraya koymayın.
