# OttPlayer playlist

Ayrı sunucu veya GitHub Pages gerekmez. OttPlayer'a aşağıdaki herkese açık M3U adresini ekleyin:

`https://raw.githubusercontent.com/anohackednim/ottplayer-playlist/main/playlist.m3u`

## Telefondan düzenleme

GitHub uygulamasında veya tarayıcıda depoyu açın, `playlist.m3u` dosyasına girip kalem simgesiyle düzenleyin ve değişikliği kaydedin (commit). Ardından OttPlayer'da playlist'i yenileyin. GitHub önbelleği nedeniyle güncellemenin görünmesi birkaç dakika sürebilir.

Playlist'e henüz yayın eklenmedi; şu anda yalnızca geçerli boş M3U başlığı bulunuyor. Yayın eklemek için dosyaya şu iki satırı, kanal başına birer kez, girin:

```m3u
#EXTINF:-1 tvg-name="Kanal Adı" group-title="Canlı",Kanal Adı
https://ornek-yayin-adresi/stream.m3u8
```

`.m3u8` HLS yayın adresleri M3U playlist'inde kullanılabilir. Yayının OttPlayer'ın cihazından erişilebilir ve oynatılabilir olması gerekir.

**Gizlilik:** Bu depo ve playlist herkese açıktır. Şifre, token içeren veya kişiye özel yayın URL'lerini buraya koymayın.
