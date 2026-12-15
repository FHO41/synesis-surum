# Geri dönüş yolu

Bir sürümde sorun çıkarsa dört basamak var, en hafiften en ağıra. Bir basamak işe yaramazsa bir sonrakine geç. (F12b 5.10)

Taslak, 4 Aralık 2026. Basamak 1 ve 2, 4 Aralık 12:12–12:17'de `0.13.1`'de canlıda denendi (sonuç her basamağın altında). Basamak 3 ve 4 denenmedi.

## 1. Önceki sürüme dön (Ayarlar › Sürüm ve güncelleme)

**Ne zaman:** yeni sürüm açılıyor ama bir şeyi bozuk.

1. Ayarlar › Sürüm ve güncelleme'de "‹önceki sürüm› sürümüne dön" düğmesine bas.
2. Pencere ne olacağını yazar:
   - Yeni sürüm veritabanının şemasını değiştirmediyse veri olduğu gibi kalır.
   - Değiştirdiyse veritabanı yeni sürüme geçtiğin andaki kopyaya döner. O arada açılan çalışmalar listelenir; onlar gider.
   - Bugünkü veritabanı silinmez; Yedekler'e "Dönmeden önce" olarak eklenir.
3. Kurulhane kapanır ve önceki sürümle açılır.

Önceki iki sürüm Mac'te `~/.synesis/surumler/` altında durur, indirme gerekmez. Döndüğün sürüm oradan alınır; bıraktığın sürüm saklanmaz. Yeniden ona geçmek istersen Sürüm ve güncelleme'de **Güncelle** onu yeniden indirir.

**Denendi (4 Aralık 2026):** `0.13.1`'den "`0.12.2` sürümüne dön" 12:12:56'da başladı, 12:12:57'de bitti. Şema değişmediği için veri olduğu gibi kaldı: 55 çalışma, 436 iş, 12 vaka, 21 proje, bütünlük `ok`. `surumler/`'de yalnız `0.12.1` kaldı. Ardından **Güncelle** ile `0.13.1` 12:16:15–12:16:16'da yeniden kuruldu; sayılar aynı, `surumler/`'de yine `0.12.1` ve `0.12.2`.

**Kendiliğinden geri dönüş:** Yeni sürüm kurulumdan sonra 90 saniye içinde yanıt vermezse güncelleme aracı seni beklemeden önceki sürüme ve önceki veritabanına döner. Ayarlar › Sürüm ve güncelleme'de "‹yeni› kurulamadı; ‹eski› sürümüne dönüldü" yazar. 4 Aralık 2026'da `0.13.0` kurulumunda canlıda böyle oldu: 07:33'te başlayan kurulum 07:35'te `0.12.2`'ye döndü ve veri kaybı olmadı (B-17).

## 2. Bir yedeğe dön (Ayarlar › Yedekler)

**Ne zaman:** sürüm iyi, ama Kurulhane'nin kaydı bozuldu ya da istemediğin bir değişiklik oldu.

1. Ayarlar › Yedekler'de bir yedek seç ve "Bu yedeğe dön"e bas.
2. Bugünkü veritabanı önce "Dönmeden önce" diye yedeklenir, sonra seçtiğin kopya yerine konur.

**Denendi (4 Aralık 2026):** `guncelleme-20261204-102218-0.12.2-g22.db`'ye dönüş 12:16:35'te başladı, motor 12:16:39'da yanıt verdi. Bugünkü kayıt önce `donmeden-once-20261204-121636.db` olarak saklandı. O kopyaya dönüş 12:16:45–12:16:49'da bitti. İki dönüşte de bütünlük `ok`, sayılar aynı; olaylar başlangıçtaki 4.468'e döndü, üstüne ikinci dönüşün `backup.restored` olayı eklendi. Birinci dönüşün olayı kayıtta yok: o olay, sonra geri dönülen kopyadan sonra yazılmıştı.

Bu yalnız Kurulhane'nin kaydını değiştirir: projeler, çalışmalar, olaylar, ayarlar. **Depoların değişmez:** birleştirilmiş kod depoda kalır. Bir birleştirmeyi geri almak için çalışmanın birleştirme kartındaki "Geri al"ı kullan.

## 3. Uygulama hiç açılmıyorsa: elle dönüş

**Ne zaman:** Kurulhane penceresi açılmıyor ve 1. ile 2. basamaklara ulaşamıyorsun.

Komutları Terminal'de sırayla çalıştır. `‹...›` yerlerine kendi seçtiğini yaz.

1. **Kurulhane'yi tamamen kapat.** Menü çubuğunda Kurulhane › "Motoru Durdur ve Çık". Menü yoksa:

   ```sh
   pkill -f 'Kurulhane.app/Contents/MacOS/Synesis'
   pkill -f 'Kurulhane.app/Contents/Helpers/synesis serve'
   ```

   Motorun durduğunu denetle. Aşağıdaki komut hiçbir şey yazmamalı:

   ```sh
   curl -s -m 2 http://127.0.0.1:4780/v1/health
   ```

2. **Bugünkü veritabanını sakla.** `elle-` ile başlayan yedekleri Kurulhane hiçbir zaman silmez.

   ```sh
   sqlite3 ~/.synesis/synesis.db ".backup $HOME/.synesis/yedek/elle-$(date +%Y%m%d-%H%M%S).db"
   ```

3. **Dönülecek kopyayı seç.** Adı ne zaman alındığını, hangi sürümde alındığını ve şemayı yazar. Örnek: `guncelleme-20261204-102218-0.12.2-g22.db` = 4 Aralık 10:22'de, `0.12.2` sürümünde, şema 22.

   ```sh
   ls -lt ~/.synesis/yedek/
   sqlite3 ~/.synesis/yedek/‹kopya›.db "pragma integrity_check"
   ```

   İkinci komut `ok` yazmalı.

4. **Kopyayı yerine koy.**

   ```sh
   cp ~/.synesis/yedek/‹kopya›.db ~/.synesis/synesis.db
   rm -f ~/.synesis/synesis.db-wal ~/.synesis/synesis.db-shm
   ```

5. **Önceki uygulamayı kur.** Mac'teki önceki sürümlere bak:

   ```sh
   ls ~/.synesis/surumler/
   ```

   Oradan birini kur:

   ```sh
   mv ~/Applications/Kurulhane.app ~/.Trash/Kurulhane-bozuk.app
   ditto ~/.synesis/surumler/Synesis-‹sürüm›.app ~/Applications/Kurulhane.app
   ```

   Orada yoksa DMG'yi indir: <https://github.com/FHO41/synesis-surum/releases>, sürüm `v‹sürüm›`, dosya `Kurulhane-‹sürüm›.dmg` (1.4.x ve öncesinde `Synesis-‹sürüm›.dmg`). DMG'yi aç ve Kurulhane'yi `~/Applications`'a sürükle.

6. **Kurulhane'yi aç.** Uygulama veritabanının kendisinden yeni bir şemayla yazıldığını görürse açılmaz ve bunu söyler. O zaman adında daha küçük ya da aynı şema (`g‹sayı›`) olan bir kopyayla 4. adımı yinele.

## 4. Kurulhane'yi tamamen kaldırma

**Ne zaman:** Kurulhane'yi bu Mac'ten bütünüyle silmek istiyorsun. Geri alınmaz. Önce Ayarlar › Dışa aktar ile verini bir zip'e al.

1. **Kapat.** Kurulhane › "Motoru Durdur ve Çık" (ya da 3. basamağın 1. adımı).
2. **Uygulamayı sil.**

   ```sh
   mv ~/Applications/Kurulhane.app ~/.Trash/
   ```

3. **Veriyi sil.** Kayıt, yedekler, çalışma klasörleri, önceki sürümler ve araçlar bu klasörde.

   ```sh
   mv ~/.synesis ~/.Trash/synesis-veri
   ```

4. **Anahtar Zinciri kayıtlarını sil.** Kurulhane sağlayıcı anahtarlarını ve jetonlarını `synesis-‹sağlayıcı›` adıyla saklar; sağlayıcılar `anthropic`, `openai`, `deepseek`, `kimi`, `google`. Uzak MCP sunucularının başlıklarını `synesis-mcp-‹id›` adıyla saklar. Önce hangi kayıtların olduğuna bak:

   ```sh
   security dump-keychain | grep -o '"svce"<blob>="synesis-[^"]*"' | sort -u
   ```

   Bu komut yalnız adları yazar, anahtarları yazmaz. Listede çıkan her ad için şu komutu, "could not be found" diyene kadar yinele:

   ```sh
   security delete-generic-password -s ‹ad›
   ```

5. **Depolardaki Kurulhane dallarını ve işaretlerini sil.** Kurulhane'yle çalıştığın her depoda:

   ```sh
   git branch --list 'synesis/*'
   git branch -D ‹dal›
   git for-each-ref --format='%(refname)' refs/synesis/ | xargs -n1 git update-ref -d
   git worktree prune
   ```

   Depodaki `.synesis/` klasörü (mimari özeti, kararlar) projenin geçmişine commit'lenmiş bilgidir; istersen kendin silersin.

6. **İndirilenler izni (isteğe bağlı).** Sistem Ayarları › Gizlilik ve Güvenlik › Dosyalar ve Klasörler'de Kurulhane satırını kapat.
