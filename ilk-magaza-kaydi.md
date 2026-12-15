# İlk mağaza kaydı

Kurulhane 1.3.3 (1.4.x'e kadar adı Synesis'ti). Her oyun için bir kez, mağaza kartındaki "İlk kayıt" listesinin altı maddesi. Kart bu altı madde işaretlenmeden **Yükle**'yi açmaz. Bir de en başta, bütün oyunlar için bir kez açılan Kurulhane anahtarları var.

Kurulhane 1.3.8'den beri: ilk kayda başlamadan önce kartta **Android'de oyna**'ya bas ve oyunu oyna. Oyun mağazaya değmiyorsa ilk kaydı hiç yapma; değiyorsa **Oynadım, mağazaya değer**'e bas. Kart bu onay olmadan da **Yükle**'yi açmaz. İlk kaydın 3. maddesinde ilk AAB'yi Play'e elle yüklediğin için oynamak o maddeden önce gelir.

Bu adımlar Play Console'da, Apple Developer'da ve App Store Connect'te elle yapılır. Kurulhane bu ekranlara girmez. Her ekranda paket adını oku: Kurulhane yalnız kendi oyunlarının paketlerine (`io.github.fho41.<oyun>`) dokunur. Hesaptaki diğer uygulamalarına hiçbir adım dokunmaz.

Ekran adları konsolların İngilizce adlarıdır. Konsol Türkçe açıksa aynı yerin çevirisini seç.

## En başta, bir kez: Kurulhane anahtarları

Kurulhane kendi anahtarlarını kullanır; başka uygulamalarının anahtarları kullanılmaz (H-142 A). Anahtar dosyaları `~/.synesis/anahtarlar` klasörüne konur: klasör 0700, dosyalar 0600. Ajanlar bu klasörü okuyamaz. Kurulhane › Ayarlar › Mağaza, her dosyanın yalnız var olup olmadığını gösterir.

### Play hizmet hesabı

1. Google Cloud Console'da, Play Console'a bağlı projede: **IAM & Admin › Service Accounts › Create service account**. Ad: `synesis-yukleme`. Projede rol verme.
2. Aynı projede **Google Play Android Developer API** açık olmalı (**APIs & Services › Library**).
3. Hizmet hesabının **Keys** sekmesi: **Add key › Create new key › JSON**. İnen dosyayı `~/.synesis/anahtarlar/play-hizmet.json` olarak koy, izni 0600 yap.
4. Play Console: **Users and permissions › Invite new users**. E-posta: hizmet hesabının adresi.
   - **Account permissions** sekmesinde hiçbir izni açma.
   - **App permissions › Add app**: yalnız Kurulhane oyunlarını seç. Diğer uygulamaların listede seçilmez. Her yeni oyunda bu listeye o oyun eklenir (madde 1).
   - Oyunun izinleri: **Release apps to testing tracks**, **Manage store presence** ve **Taslak uygulamaları düzenleme ve silme** (Türkçe arayüzdeki adı). Play mağaza izniyle politika beyanı iznini kendisi açar. Uygulama Play'de taslakken mağaza metni ve görselleri üçüncü izni ister; o izin yoksa Yükle `edits validate`'te "Error 403" ile düşer, iç test kanalı adımı ise geçer (D41). Başka izin gerekmez.

### App Store Connect API anahtarı

1. App Store Connect: **Users and Access › Integrations › App Store Connect API › Team Keys**, **+**.
2. Ad: `Synesis` (anahtarın adı eski adla kaldı). Erişim: **App Manager**.
3. `.p8` dosyası yalnız bir kez indirilir. `~/.synesis/anahtarlar/AuthKey_<kimlik>.p8` olarak koy, izni 0600 yap.
4. Anahtarın kimliğini (Key ID, 10 karakter) ve sayfanın üstündeki **Issuer ID**'yi Kurulhane › Ayarlar › Mağaza'ya yaz. Kurulhane bunları her basışta okur; yeniden başlatmak gerekmez.

### Dağıtım sertifikası

Apple Developer: **Certificates, Identifiers & Profiles › Certificates**.

- Ekipte yer varsa Kurulhane için yeni bir **Apple Distribution** sertifikası açılır. İstek dosyası (CSR) bu Mac'in Anahtar Zinciri'nden yapılır; sertifika bu Mac'in Anahtar Zinciri'ne kurulur.
- Ekibin sertifika sınırı doluysa var olan bir sertifikayı kullanmak senin kararın. Claude o an sorar.

### Oyun sayfaları deposu

Oyunların gizlilik ve destek sayfaları GitHub Pages'te, `https://fho41.github.io/oyunlar/<oyun>/` altında durur (D39).

1. GitHub'da `FHO41/oyunlar` deposunu **herkese açık** aç.
2. Deponun **Settings › Pages** bölümü: **Deploy from a branch**, dal `main`, klasör `/` (kök).
3. Depoyu bu Mac'te `~/Oyunlar/.sayfalar` klasörüne kopyala (`git clone`). Ayarlar › Mağaza'daki sayfa deposu alanı boşsa Kurulhane bu yeri kullanır.

Kartın **Sayfaları yayımla** düğmesi oyunun sayfalarını bu kopyaya yazar ve GitHub'a gönderir. Depo yoksa düğme hata verir ve Play'in gizlilik adresi girilemez.

### Destek e-postası

Kurulhane › Ayarlar › Mağaza › **Destek e-postası**: oyunların destek sayfasında herkese görünen adres (H-143). **Kaydet**'e bas. Adres yoksa "Sayfaları yayımla" bunu ister.

## Her oyun için altı madde

Kartın sırasıyla. `<paket>` kartın en üstündeki paket adı, `<oyun>` oyunun kısa adıdır (örneğin `kelime-avi`).

### 1. Play Console'da uygulamayı oluştur

1. **All apps › Create app**.
2. Uygulama adı: oyunun `magaza/tr.json` dosyasındaki başlık. Varsayılan dil: Türkçe. **App or game**: Game. **Free or paid**: Free. Beyanları onayla.
3. Paket adı bu ekranda sorulmaz. Uygulama ilk AAB yüklenince (madde 3) `<paket>`'e bağlanır.
4. **Users and permissions**: Kurulhane'nin hizmet hesabının **App permissions** listesine bu uygulamayı ekle.

### 2. Anketleri doldur

**Policy › App content** altındaki her bölüm. Cevaplar oyunun gizlilik sayfasıyla aynıdır: oyun kişisel veri toplamaz, hesap istemez, sunucuya bir şey göndermez; reklam ve uygulama içi satın alma yoktur.

- **Privacy policy**: `https://fho41.github.io/oyunlar/<oyun>/gizlilik/`. Önce kartta **Sayfaları yayımla**'ya bas ve sayfanın açıldığını gör.
- **Ads**: reklam yok.
- **App access**: bütün işlevler kısıtlamasız.
- **Content rating**: IARC anketi.
- **Target audience and content**: hedef yaş grubu.
- **Data safety**: veri toplanmaz ve paylaşılmaz.

### 3. İlk AAB'yi iç test kanalına elle yükle

1. **Testing › Internal testing › Create new release**.
2. Play App Signing ilk yüklemede sorulur. Google'ın uygulama imzalama anahtarını kabul et. Kurulhane'nin `<oyun>.jks`'si yükleme anahtarıdır; Play yalnız ilk yükleme anahtarını tanır, bu yüzden Kurulhane onu hiç değiştirmez.
3. AAB: kartın gösterdiği dosya, `<çalışma klasörü>/magaza/<oyun>-<kod>.aab`. P4 kapısı onu imzaladı ve `gplay preflight`'tan geçirdi.
4. Sürüm notunu yaz, kaydet ve iç teste yayınla. **Testers** sekmesinde kendini bir test listesine ekle.

Sonraki **Yükle**, Play'de bu sürüm kodu varsa AAB'yi yeniden yüklemez; yalnız metinleri, görselleri ve iç test kanalını gönderir.

### 4. Apple Developer'da paket kimliği ve profil

1. **Identifiers › + › App IDs › App**. Açıklama: `Synesis <oyun>`. Bundle ID: **Explicit**, `<paket>`. Ek yetenek açma.
2. **Profiles › + › Distribution › App Store Connect**. App ID: `<paket>`. Sertifika: Kurulhane'nin Apple Distribution sertifikası.
3. Profil adı tam olarak `Synesis <oyun>` olmalı (ad değişikliğinden sonra da: Kurulhane profili bu adla bulur). Kurulhane 1.3.7'den beri Dene ve Yükle'de imzalamadan önce bu adlı etkin profili App Store Connect'ten indirir ve Xcode'un profil klasörüne kurar (D40). Profili elle indirmek gerekmez; profil yoksa kart "profil yok" der.

### 5. App Store Connect'te uygulama kaydını aç

1. **Apps › + › New App**. Platform: iOS. Ad: `magaza/tr.json`'daki başlık (App Store'da ad benzersiz olmalı; alınmışsa kısa bir ek koy). Birincil dil: Türkçe. Bundle ID: `<paket>`. SKU: `<oyun>`. **User Access**: Full Access.
2. **TestFlight › Internal Testing**: bir grup aç ve kendini ekle.

App Store'un mağaza metinleri ve görselleri bu kayıtta boş kalabilir: TestFlight için paket yeter. Kurulhane onları `magaza/` klasöründe hazırlar; herkese açık yayına geçerken elle konur.

### 6. Anahtarların şifreli kopyasını Drive'a koy

Kopyaya girenler: `~/.synesis/anahtarlar` klasörü (Play hizmet hesabı, App Store Connect anahtarı, oyunların yükleme anahtarları) ve her oyunun yükleme anahtarı parolası (Anahtar Zinciri, servis `synesis-oyun-<oyun>`, hesap `yukleme`).

Hepsi tek bir arşivde, diğer imza anahtarlarının yedeğinde kullandığın age yedek anahtarına şifrelenir ve Drive'daki anahtar klasörüne konur. Kopya hemen geri açılır ve her dosyanın aynı olduğu denetlenir. Bu adımı Claude seninle yapar. Parolanın açık hâli diske yazılmaz.

Yükleme anahtarı kaybolursa Kurulhane yenisini açmaz: P4 kapısı durur ve anahtarı bu kopyadan geri koymanı ister.

## Sonra

Altı madde işaretlenince kartta önce **Dene**'ye bas. Dene, Play'de bir düzenleme açıp hemen siler ve iOS arşivini bu Mac'te imzalar; mağazalarda hiçbir şey değişmez. Dene geçince **Yükle**'ye bas ve paket adını yaz. Hata olursa kart nedenini yazar; düzeltip yeniden basarsın.
