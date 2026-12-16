# Kurulhane kullanım kılavuzu

15 Aralık 2026, Kurulhane `1.5.0` (1.4.x'e kadar adı Synesis'ti). Ekran görüntüleri 8 Aralık'ta, 1.3.1'de panelin örnek verisiyle çekildi (sağ üstte "Örnek veri"); senin ekranında kendi projelerin görünür.

## Kurulhane nedir

Kurulhane, kendi bilgisayarında çalışan bir yazılım ekibi yöneticisidir. Bir Git deposuna bir istek yazarsın ("ödeme sayfasına iade bağlantısı ekle" gibi). Birkaç yapay zekâ modeli bir kurul olarak isteği bir plana döker; sen planı onaylarsın. Sonra bir model kodu yazar, Kurulhane projenin testlerini ve kontrollerini koşar, başka bir model kodu inceler. Sonunda değişikliği görüp ana dala birleştirip birleştirmeyeceğine sen karar verirsin. Bir çalışma hiçbir şeyi uzak depoya göndermez ve yayına almaz. Yalnız iki düğme dışarıya bir şey gönderir, ikisi de mağaza kartında ve senin basmanla: **Yükle** oyunu Play'in iç test kanalına ve TestFlight'a, **Sayfaları yayımla** gizlilik ve destek sayfalarını `FHO41/oyunlar` deposuna gönderir.

![Ana sayfa: bekleyen kararlar, süren çalışmalar, Şef Kurulu ve motorun durumu](goruntu/ana-sayfa.webp)

## Gerekenler

- **Mac:** macOS 13 ya da daha yeni; Apple Silicon ya da Intel. Kurulhane yalnız macOS'ta çalışır.
- **Git:** `git --version` bir sürüm yazmalı. Yoksa Terminal'de `xcode-select --install`.
- **Claude Code:** Claude'un komut satırı aracı bilgisayarında kurulu olmalı; `claude --version` bir sürüm yazmalı. Kurulumu Claude Code'un belgelerinde anlatılıyor (docs.claude.com).
- **Claude aboneliği:** Claude Pro ya da Max. Kurulhane modelleri aboneliğinle çalıştırır. İstersen sonradan bir API anahtarı da bağlayabilirsin.
- **İsteğe bağlı, Docker Desktop:** projeleri ayrı bir kapta çalıştırmak için. Docker olmadan Kurulhane macOS'un kendi kum havuzunu kullanır.
- **Projenin kendi araçları:** Kurulhane projenin testlerini ve kontrollerini senin bilgisayarında koşar. Projen Node istiyorsa Node, Go istiyorsa Go kurulu olmalı.

## İndirme ve kurulum

1. <https://github.com/FHO41/synesis-surum/releases> sayfasında en yeni sürümü aç ve `Kurulhane-‹sürüm›.dmg`'yi indir.
2. DMG'yi aç ve Kurulhane'yi yanındaki Uygulamalar klasörüne sürükle. Mac'te yönetici olmayan (Standart) bir hesaptaysan bunun yerine kendi Uygulamalar klasörünü kullan: Terminal'de `mkdir -p ~/Applications`, sonra Kurulhane'yi Finder'da ev klasöründeki Applications'a sürükle. Ortak Uygulamalar klasörüne kopyalamak yönetici parolası ister ve oradaki Kurulhane kendini güncelleyemez.
3. Kurulhane'yi aç. Uygulama Apple tarafından onaylıdır; macOS "internetten indirildi" diye bir kez sorar, Aç de.

## İlk açılış

Kurulhane iki parçadan oluşur: pencere (panel) ve arka planda çalışan motor. Pencere açılınca motoru kendisi başlatır. Pencereyi kapatmak pencereyi gizler; çalışmaların sürer. Menü çubuğunda Kurulhane'nin K simgesi durur: menüsünün ilk satırı kaç çalışmanın sürdüğünü ve kaçının senden karar beklediğini yazar (10 saniyede bir yenilenir). Pencereyi simgenin menüsündeki **Kurulhane'yi Aç** ya da Dock'taki simge geri getirir. **Kurulhane'den Çık** (ya da ⌘Q) yalnız pencereyi kapatır, motor çalışmayı sürdürür. Motoru da durdurmak için **Motoru Durdur ve Çık**.

Kurulhane'nin bütün verisi senin bilgisayarında, `~/.synesis` klasöründe durur (ayrıntı: Verinin yeri).

## Claude hesabını bağlama

Kurulhane, bilgisayarına kurduğun `claude` aracını kendi klasöründe çalıştırır. Girişi Claude'un kendi giriş akışıyla bir kez yaparsın; Kurulhane girişini hiç görmez ve saklamaz.

1. Kurulhane'de **Bağlantılar**'a git. Anthropic kartındaki Claude hesabı "Kurulhane'nin klasöründe oturum yok" der ve tek bir komut gösterir.
2. Komutu Terminal'e yapıştırıp çalıştır. Tarayıcıda Claude hesabınla giriş yapıp izin verirsin.
3. Terminal girişin bittiğini yazınca Bağlantılar sayfasını yenile. Kart "Bağlı" der.

Bu giriş Kurulhane'nin `~/.synesis/claude` klasörüne aittir: senin `~/.claude` ayarlarına ve kendi Claude Code girişine dokunmaz. Komuttaki klasör yolunu değiştirmeden kullan, çünkü Claude girişi bu yolun adıyla saklar.

![Bağlantılar: Claude hesabı ve giriş komutu](goruntu/baglantilar.webp)

## İlk proje

**Projeler** › **Proje ekle** altı adımlık bir sihirbaz açar:

1. **Depo:** bilgisayarındaki bir Git deposunun klasörü. Yolu yaz ya da **Gözat** ile seç, sonra **Depoyu ekle**. Klasör en az bir commit'i olan bir Git deposu olmalı. Yeni bir depo açıyorsan Terminal'de: `git init`, bir dosya ekle, `git add .`, `git commit -m ilk`. Git "Please tell me who you are" derse yazdığı iki `git config` komutunu çalıştır ve commit'i yinele.
2. **Kurul:** planı kaç şef yazsın. Solo tek şef; Pair (önerilen) iki şef, planları ayrı yazıp birbirini eleştirir. Triad (üç şef) bu adımda henüz seçilmez ("İkinci tur" yazar); proje eklendikten sonra Şef Kurulu ekranından seçilir.
3. **Ekip:** kodu yazan model (yazar) ve farkı bağımsız inceleyen model (denetçi). Varsayılanlar hazır gelir. Yalnız Claude bağlıysa kurul ve ekip yalnız Claude modellerinden kurulur; OpenAI'ı sonradan bağlarsan GPT'yi Şef Kurulu ve Ekip ekranlarından eklersin.
4. **Otonomi ve politika:** "Plan onayı, sonra otomatik" (planı sen onaylarsın, sonra Kurulhane yazar ve sınar), "Kritik kararlarda sor" ya da "Her fazda onay". Burada korumalı yolları da yazarsın (örneğin `migrations/**`): bu yollara dokunacak bir görev yazmadan önce senden onay ister.
5. **Kontroller:** projenin test, tip denetimi ve lint komutları.
6. **Özet:** **Kaydet ve projeye git**.

![Proje ekle sihirbazının ilk adımı: depo yolu](goruntu/proje-ekle.webp)

## İlk çalışma

1. **Yeni çalışma**'ya bas, projeyi seç ve isteğini yaz. Ne istediğini ve neyin değişmemesi gerektiğini açık yaz.
2. **Çalışmayı başlat**. Şef Kurulu isteği okur, depoya bakar ve bir plan yazar: görevler, dokunulacak dosyalar, kabul ölçütleri, riskler. Bu birkaç dakika sürer.
3. **Planı onayla.** Plan hazır olunca çalışma sol menüde "senden bekleyen" olarak görünür. Planı oku; uygunsa **Onayla**. Uygun değilse **Reddet**: çalışma iptal olur; isteğini düzeltip yeni bir çalışma başlatırsın.
4. **İzle.** **İzleme** ekranında görevleri, denemeleri ve yazarın canlı kaydını görürsün. Yazara not gönderebilirsin; not bir sonraki adımında ulaşır.
5. **İncele.** Yazar bitirince kontroller koşar ve denetçi kodu inceler. **Kod İnceleme** ekranında değişen dosyaları ve bulguları görürsün.
6. **Birleştir.** Kurulhane her çalışmada projenin hafızasını da günceller: deponun içindeki `.synesis/` klasörü (mimari özeti ve kalıcı kararlar). Bu yüzden isteğin "başka dosyaya dokunma" dese de değişen dosyalarda `.synesis/architecture.md` görebilirsin. **Rapor** ekranında ne yapıldığını, kontrollerin sonucunu ve maliyeti görürsün. Uygunsa **main dalına birleştir** › **Birleştir**. Düğme, çalışma başladığında deponda açık olan dalın adını yazar; çoğu depoda bu `main`'dir. Birleştirme yalnız yereldir. Beğenmezsen birleştirmeyi aynı yerden **Geri al**.

![Planlama Odası: iki şefin planı, ortak plan ve Onayla düğmesi](goruntu/plan-onayi.webp)

![İzleme: çalışmanın aşamaları ve görev grafiği](goruntu/izleme.webp)

![Kod İnceleme: değişen dosyalar, fark ve denetçinin bulgusu](goruntu/kod-inceleme.webp)

![Rapor: ana dala birleştirme kartı](goruntu/rapor.webp)

## Kodu izlemek

Sol menüde **Kod** ya da İzleme'de **Kodu izle**, yazarın yazdığı kodu yazıldığı anda gösterir. Üstte çalışmanın görevleri durur; her biri durumunu yazar: Sırada, Yazılıyor, Bitti ya da Durdu.

- **Dosyalar:** görevin değiştirdiği dosyalar, klasörlerine göre, eklenen ve silinen satır sayılarıyla. Yazılan dosyanın yanında bir nokta durur. **Tüm dosyalar** görevin kodundaki bütün dosyaları gösterir; birine basınca o dosya açılır.
- **Kod:** açık dosya, renkli ve salt okunur. Eklenen satırlar yeşil zeminde `+` işaretiyle durur. Silinen satırlar katlanır; "N satır silindi · göster" onları açar. Yeni dosya, silinen dosya ve taşınan dosya ağaçta "Yeni", "Silindi", "Taşındı" diye yazar.
- **Adımlar:** yazarın canlı kaydı ve not kutusu, İzleme'dekinin aynısı.

**Takip.** Ekran açılınca yazılan görevi ve dosyayı kendisi seçer ve "Yazarı takip ediyor" yazar. Yazar başka bir dosyaya geçince ekran da geçer; yeni yazılan satırlar kısa bir süre parlar. Kendin bir görev ya da dosya seçersen takip durur; **Takip et** onu yeniden başlatır.

**Satıra not.** Satır numarasına bas; Shift ile basınca aralık seçilir. Klavyeden: kodun içinde ok tuşlarıyla satıra gel, Enter'a bas. Açılan kutuya notunu yaz, **Notu gönder**. Not, satırın metniyle birlikte yazara bir sonraki adımında ulaşır ve Adımlar'daki notlarda `dosya:satır` olarak görünür; ona basınca kod o satıra gider. Yalnız yazılmakta olan bir göreve not bırakabilirsin.

**VS Code'da aç.** Dosyayı senin VS Code'unda, o satırda açar. Kod ancak birleştirince senin klasörüne geçtiği için düğme yalnız birleştirilmiş çalışmada açıktır; öncesinde yanında "Birleştirince açılır" yazar. VS Code kurulu değilse dosya Finder'da gösterilir. Bu düğme telefonda yok.

**Bitmiş çalışmalar.** Kod ekranı biten çalışmada da açılır. Kod çalışma kopyasından okunur; kopya silindiyse çalışmanın dalından. Dal da silindiyse ekran "Bu çalışmanın kodu artık yok" yazar; plan, rapor ve kayıtlar durur.

**Telefonda** üç bölme sekme olur: Dosyalar, Kod, Adımlar.

## Codex'i yazar seçmek

Kodu Claude yerine OpenAI'ın Codex'i de yazabilir (`1.1.0`). ChatGPT üyeliğin ya da bir OpenAI API anahtarın yeter.

1. **Bağlantılar** › OpenAI kartı. Üyelikle bağlanacaksan kartta yazan satırı Terminal'de çalıştır ve tarayıcıda ChatGPT girişini onayla. Terminal "Successfully logged in" deyince sayfayı yenile. Kurulhane Codex'i kendi klasöründe çalıştırır; senin `~/.codex` ayarlarına dokunmaz.
2. Kartta **Sağlık ve yetenek testi**'ni çalıştır. Test yazma adımını da dener; geçerse **Modeller** ekranında o modelin "Yazar" sütunu "kanıtlı" olur. Başka bir OpenAI modelini **Modeller**'de satırını açıp **Yetenek denemesi** ile sınarsın. Otomatik yönlendirme (Auto) yazarlığı yalnız kanıtlı modellere verir.
3. **Ekip** › **Ana geliştirici** › **Bağlantı**'da OpenAI'ı ve modeli seç, kaydet.

Codex'in okuduğu, çalıştırdığı ve değiştirdiği her şey İzleme'de Claude'unkiyle aynı biçimde görünür. Bir sınır var: Beceriler'den eklediğin, `Write` ya da `Edit` için yazılmış kancalar Codex yazarda çalışmaz, çünkü Codex dosyaları tek bir yamayla yazar ve kanca dosya yolunu alamaz. Beceriler ekranı bu satırlarda "Codex yazarda çalışmaz" yazar. `Bash` kancaları ve araçsız olaylar (`Stop`, `SessionStart`) çalışır.

## Rol sınırları ve kalite görevleri

**Ekip** ekranında her rol kartının bir **Görev sınırları** bölümü var (`1.4.0`): **Dakika**, **Token**, **Çağrı**, ücretli bir bağlantıda da **Dolar**. Sınır o rolün her görevdeki işi için geçerli; boş alan "sınırsız". Şeflerin sınırı yok. Süre en çok 240 dakika; dolar çalışma bütçesini geçemez.

Bir iş sınırına gelince durur. Görev ve çalışma bekler; İzleme'de bir kart hangi rolün hangi sınıra takıldığını, sınırı ve kullanılanı yazar. **Bu çalışma için sınırı kaldır** o görevi bu çalışmada sınırsız sürdürür; ekipteki sınır değişmez, sonraki çalışmalar yine sınırla başlar. **Durdur** çalışmayı bitirir. Claude, Kimi ve DeepSeek bağlantılarında token ve çağrı sınırı iş sürerken keser; Codex ve Gemini'de iş bitince denetlenir (Bilinen sınırlar).

Yazan rollerin kartında iki anahtar daha var:

- **Test yazmak zorunlu:** değişikliğinde bir test dosyası olmayan deneme kalır; sonraki deneme nedenini okur. Raporda bu denetim "Test zorunluluğu" satırıdır.
- **Bağımsız denetçi zorunlu:** bütün denetçiler bu rolün modelindeyse ekip kaydedilmez; en az bir denetçi başka bir modelde olmalı.

## Ajanlar ve araştırma hattı

`1.3.0` ile Kurulhane'ye ajanlar geldi. Ajan, kendi işi, modeli, talimatı ve izinleri olan bir çalışandır. İlk hat oyun stüdyosu hattıdır: Araştırmacı ajan yurt dışında tutmuş küçük mobil oyunları bulur, sen birini seçersin.

**Ajanlar.** Sol menüde **Ajanlar** dört hazır ajanı listeler: Araştırmacı, Üretim şefi, Denetçi ve Mağaza hazırlayıcı. Araştırmacı fikir bulur; `1.3.1` ile Üretim şefi oyunu yazar, Denetçi denetler. `1.3.3` ile Mağaza hazırlayıcı oyunun mağaza metinlerini ve vitrin sahnesini yazar (bkz. Mağaza). Bir ajana basınca düzenleyici açılır:

- **Ad ve iş tanımı:** ajanın adı ve birkaç cümlelik işi. İş tanımı Hat ekranındaki kartta görünür.
- **Bağlantı ve model:** ajanın hangi hesapla, hangi modelle çalışacağı. Bağlantı seçmezsen ajan projenin yazar koltuğunda çalışır.
- **Talimat:** ajanın her işinin başına eklenen metin, en çok 8000 karakter.
- **Araçlar ve beceriler:** ajan yalnız burada açtığın MCP araçlarını ve becerileri kullanır. Listeye Beceriler ekranında onayladıkların gelir.
- **İnternet:** ajanın gidebileceği adresler. Listede olmayan her adres kapalıdır; liste boşsa ajan internete hiç çıkmaz. Bir adrese bekleme verirsen (örneğin AppBrain için 2000 ms) ajan o adrese iki bağlantı arasında en az o kadar bekler. İnternet listesi yalnız Claude ve Codex bağlantısında çalışır.
- **Harcama:** çalışma başına OceanAPI ve Azure kredisi üst sınırı. Boş bırakırsan o kredi harcanmaz. Kredi yalnız senin onayınla harcanır (bkz. Oyun yapımı).
- **Zaman:** yok, haftalık ya da günlük, saatiyle. Araştırmacı her pazartesi 09:00'da başlar. Zaman yalnız Kurulhane açıkken işler.

**Kapat** ajanı durdurur: zamanı işlemez, hatta başlatılamaz. **Aç** onu geri açar. **Kopyala** ajanın bir kopyasından yeni bir ajan açar; **Yeni ajan** boş bir ajan açar. Hazır bir ajanı **Varsayılana dön** ile Kurulhane'nin verdiği hâle döndürürsün; talimat, model, izinler ve zaman geri döner, düğme bir kez daha "Evet, ilk hâline dön" ister.

**Hat.** Sol menüde **Hat**, oyun stüdyosu hattını gösterir:

- **Seni bekleyenler:** senden karar bekleyen işler: fikir seçimi, denemeleri tükenen bir çalışma, bir oyunun görsel harcaması ve açılamayan bir oyun projesi. Denemeleri tükenen çalışmada "İzleme'de aç" nedeni gösterir; oradan bir deneme daha verir ya da durdurursun.
- **Hattaki işler:** her araştırma ve her oyun bir satır. Satır aşamasını, ajanı ve son durumu yazar. Satırı açınca kim neyi ne zaman yaptı, sırayla görünür.
- **Ajanlar:** hattaki ajanlar, çalışıyor ya da boşta, ve sıradaki işin saati.

Pazartesiyi beklemek istemezsen **Şimdi araştır**'a bas. Bir araştırma sürerken düğme kapalıdır ve nedenini yazar. Kurulhane kapalıyken bir pazartesi geçtiyse açılınca o araştırma bir kez yapılır; sonra zaman bir sonraki pazartesiye geçer.

**Araştırma.** Araştırmacı App Store listelerini ve sayfalarını, AppBrain'i ve Google Play'i okur. En çok 10 fikir yazar. Kanıtlı fikirler önce gelir: bunların yurt dışında tutmuş bir örnek oyunu vardır. Türetilmiş fikirler sonra gelir. Rapor `~/Oyunlar/arastirma` deposunda, o günün klasöründe durur: `fikirler.json` ve `rapor.md`. Motor raporu okurken her sayının kaynağına bakar; kaynağı olmayan sayıyı siler ve yerine "kaynak yok" yazar. Rapor üç denemede okunur hâle gelmezse çalışma durur ve nedenini İzleme'de yazar.

**Fikirler.** Hat'ta **Fikirleri gör** ya da İzleme'deki bekleme kartı, Fikirler ekranını açar. Her kartta örnek oyun, sayıları ve her sayının kaynağı, Türkçe ve Android sürümünün olup olmadığı, neden tuttuğu, Türkiye'deki boşluk, bizim sürümümüz ve kaç günlük iş olduğu yazar.

- **Bunu yap:** o fikri seçer. Açılan kutuya isteğe bağlı bir not yazabilirsin (en çok 2000 karakter).
- **Hiçbiri:** hiçbir fikri seçmez. Notun bir sonraki araştırmaya yön verir, örneğin "kart ya da tahta oyunu bak".

Seçimden sonra rapor araştırma deposuna birleşir ve çalışma biter. Notun bir sonraki araştırmanın isteminde görünür. Seçtiğin fikirden Kurulhane oyun projesini kendisi açar; Fikirler ekranı oyunun sırada mı, açıldı mı olduğunu yazar ve **Oyunu aç** ile oyunun çalışmasına gidersin.

## Oyun yapımı

`1.3.1` ile Fikirler'de seçtiğin fikir oynanabilir, denetlenmiş bir oyuna dönüşür. Oyunu Üretim şefi yazar, Denetçi denetler; motor her adımda oyunu kendisi derler ve oynatır.

**Proje kendiliğinden açılır.** Seçimden sonra Kurulhane Oyunlar klasöründe oyuna kısa bir adla bir klasör açar (örneğin `~/Oyunlar/renk-kavanozu`; ad alınmışsa `-2`, `-3`), içine Phaser 3 ve Capacitor 7 başlangıç kodunu yazar, ilk commit'i atar, projeyi kaydeder ve oyun yapımı çalışmasını başlatır. Oyun denemesinin görünmez tarayıcısı henüz indirilmemişse önce onu indirir (105 MB, bir kez). Klasörde senin bir dosyan varsa oraya yazmaz; proje açılamazsa iş Hat'ta "Seni bekleyenler"e düşer, nedeni yazar ve **Yeniden dene** ile tekrar denersin.

**Aynı anda tek oyun yapılır.** Bir oyun yapımda ya da denetimdeyken yeni seçim sıraya girer; Hat'ta "Sırada 1" yazar. Sıradaki oyun, önceki oyun bitince ya da senden bir karar beklemeye başlayınca açılır.

**Oyunlar klasörü.** Ayarlar'da **Oyunlar klasörü** yeni oyunların açılacağı yeri gösterir (varsayılan `~/Oyunlar`). **Klasör seç** ile değiştirir, **Varsayılana dön** ile geri alırsın. Klasör ev klasörünün içinde olmalı ve Kurulhane'nin kendi klasöründe olmamalı; Kurulhane'nin klasörüne giden bir kısayol da reddedilir. Klasörü değiştirmek eski oyunları taşımaz; onlar yerinde kalır.

**Üç aşama.** Oyun yapımı çalışması üç fazdan geçer:

1. **Oyun belgesi:** Üretim şefi oyunun kurallarını, ekranlarını ve varlık listesini yazar (`docs/oyun.md`, `docs/varliklar.json`, `tests/deneme.json`). Görselleri ve sesleri önce Kurulhane'yle gelen Kenney CC0 kütüphanesinden seçer (11 paket, uygulamanın içinde; internetten indirilmez); üretilmesi gerekenleri listeler.
2. **Yapım:** Üretim şefi oyunu başlangıç kodunun üstünde oynanabilir hâle getirir: kurallar, ekranlar, varlıklar, ses, kayıt ve iki dil.
3. **Denetim:** Denetçi oyunu oyun belgesine göre denetler; eksikleri Üretim şefine geri yollar.

`1.3.3` ile dördüncü bir faz gelir: **Mağaza paketi** (bkz. Mağaza). Hat'taki satır dört parçalı bir çizgiyle nerede olduğunu gösterir (örneğin "2/4 · Yapım"). Mağazaya yüklenen oyun "4/4 · Bitti; mağazada" olarak durur. `1.3.3`'ten önce başlamış bir oyun başladığı şablonla, mağaza fazı olmadan biter; satırı "3/4 · Bitti; mağaza sonra" yazar.

**Kenney kütüphanesi.** Kurulhane, Kenney'nin 11 CC0 paketini (kart, zar, taş, harf karosu, bulmaca, arayüz, oyun ikonları, 1-bit karolar, arayüz ve kumarhane sesleri, kısa müzik parçaları; toplam 3.416 dosya, 22 MB) uygulamanın içinde taşır. Üretim şefi dosyaları oradan oyuna kopyalar ve her dosyayı lisansıyla `public/varliklar/LISANSLAR.json`'a yazar. kenney.nl otomatik indirmeyi reddettiği için paketler Kenney'nin kendi OpenGameArt yüklemelerinden alınır; kütüphanenin `katalog.json` dosyası her dosyanın paketini, sha256'sını ve lisansını yazar.

**Görsel harcaması senin onayınla.** Üretilecek görsel varsa oyun belgesinden sonra çalışma durur ve harcama kartı açılır: "3 görsel, OceanAPI, bugün kalan 17". Kart Hat'ta "Seni bekleyenler"de ve oyunun İzleme ekranında görünür. **Görseller** listesinde her görselin istemi ve CC0 yedeği yazar.

- **Onayla:** o görseller OceanAPI ile üretilir. Onay yalnız o liste için geçerlidir; Kurulhane günde en çok 20 görsel ister, başarısız istekler de sayılır.
- **Reddet:** hiçbir görsel üretilmez, CC0 yedekleri kullanılır. Yedeği olmayan bir görsel varsa oyun durur; düğme bunu söyler ve bir kez daha "Evet, reddet" ister.

**Motorun denetimleri.** Ajanın "oldu" demesi kanıt sayılmaz. Motor her denemeden sonra ve her faz sonunda şu denetimleri kendisi çalıştırır:

- **varliklar:** varlık listesi kurallarına uyuyor mu; Yapım fazının sonundan başlayarak listedeki her dosya da oyunda mı (üretilecek bir görselin yerinde CC0 yedeği de olabilir).
- **derleme:** web derlemesi ve `cap sync` her denemeden sonra; Android ve iOS derlemesi her faz sonunda.
- **oyun-deneme:** oyun görünmez bir tarayıcıda açılır (dikey 390×844 ya da yatay 844×390): 5 saniyede yüklenmeli, konsolda hata olmamalı, ekran boş olmamalı ve `tests/deneme.json`'daki adımlar beklenen yere varmalı.
- **tasma:** her yazı kendi kutusuna sığıyor mu.
- **lisans:** `public/varliklar` altındaki her dosyanın `LISANSLAR.json`'da kaydı var mı.

Faz sonundaki bir denetim kalırsa bulgular Üretim şefine geri gider ve düzeltir; bu en çok 3 kez olur. Üçüncü turda da kalırsa çalışma durur ve İzleme'de nedenini yazar.

**Paketler.** Oyun bitince web paketi, Android hata ayıklama paketi (APK) ve iOS simülatör uygulaması, oynatma ekran görüntüleriyle birlikte çalışmanın klasörüne kopyalanır. Hat'taki satırda **Paketleri göster** o klasörü Finder'da açar. Mağaza paketleri ayrıca yapılır ve yalnız senin düğmenle gider (bkz. Mağaza).

## Mağaza

`1.3.3` ile Kurulhane bitmiş oyunu Google Play'in iç test kanalına ve App Store Connect'e (TestFlight) yükleyebilir. Yükleme yalnız senin **Yükle** düğmenle olur. Herkese açık yayın, fiyat ve mağaza incelemesi Kurulhane'de değil, mağazaların kendi ekranlarında, senin kararınla yapılır.

**Mağaza paketi fazı.** Denetimden sonra oyun dördüncü faza geçer. Mağaza hazırlayıcı Türkçe ve İngilizce mağaza metinlerini (`magaza/tr.json`, `magaza/en.json`) ve oyunun kendi varlıklarıyla çizen bir vitrin sahnesi yazar (`src/sahneler/Vitrin.ts`). Fazın kapısında motor iki denetim yapar:

- **magaza:** paket kimliğini (`io.github.fho41.<oyun>`, Ayarlar'daki önekle) ve sürümü yazar, mağaza görsellerini vitrin sahnesinden ve oyunun kendisinden çeker, metinlerin harf sınırlarına ve görsellerin boyutuna bakar. Geçince bunları tek bir commit'le oyuna yazar: "synesis: mağaza paketi 1.0.N". Sürüm her çalışmada bir kez artar.
- **preflight:** Android paketini (AAB) sandbox'ta imzasız derler ve sandbox'ın dışında oyunun yükleme anahtarıyla imzalar. Ardından Google Play'in `preflight` denetimini koşturur ve imzasız iOS arşivini yapar. Paketler çalışmanın `magaza` klasörüne gider.

Oyun yalnız iPhone içindir. Android'de hedef SDK 36'dır; daha eski bir oyun bu fazda 36'ya yükseltilir.

**Mağaza kartı.** Paket hazır olunca oyun durur ve Hat'ta "Seni bekleyenler"e "Mağazaya yüklemeni bekliyor" diye düşer; aynı kart oyunun İzleme ekranında, mağaza kapısında da görünür. Kartın üstünde paket adı, sürümü ve şu cümle yazar: "Bu adım yalnız <paket> paketine dokunur; diğer uygulamaların etkilenmez." Kartta sırayla şunlar var:

- **İlk kayıt:** her oyun için bir kez, mağazalarda elle yapılan altı madde (Play'de uygulamayı oluşturmak, anketler, ilk AAB'yi elle yüklemek; Apple'da paket kimliği ve profil, App Store Connect kaydı; anahtarların Drive'a şifreli kopyası). Yaptığın maddeyi işaretlersin; işaret geri alınmaz. Adım adım rehber: [ilk-magaza-kaydi.md](ilk-magaza-kaydi.md).
- **Dene:** paketleri mağazaları değiştirmeden denetler. Play tarafında `preflight` koşar, sonra Play'de bir düzenleme açılıp hemen silinir: anahtarın o paketi açabildiği böyle görülür. iOS tarafında arşiv bu Mac'te imzalanıp IPA'ya çevrilir. Sonuç kartta "Deneme geçti" ya da "Deneme geçmedi" olarak, iki mağazanın satırıyla yazar.
- **Yükle:** Dene aynı paket üzerinde geçmeden, ilk kayıttaki her madde işaretlenmeden ve sen oyunu Android emülatöründe oynayıp **Oynadım, mağazaya değer** demeden açılmaz; yeni bir yapım bu onayı sıfırlar. Basınca bir kutu açılır; paket adını elle yazarsın ve "Evet, yükle" ancak o zaman açılır. Play'e tek bir düzenleme gider: AAB, iki dilde metinler, görseller ve iç test kanalı. Bir adım düşerse düzenleme silinir ve Play'de hiçbir şey değişmez. iOS ancak Play'den sonra gider. İki mağazadan birinin anahtarı yoksa hiçbir şey gönderilmez. Bir yükleme 30 dakikayı bulabilir.
- **Anahtarlar:** Play hizmet hesabı, App Store Connect anahtarı ve oyunun yükleme anahtarı için "kayıtlı" ya da "yok". İçerikleri hiç gösterilmez.
- **Gizlilik ve destek sayfaları:** **Sayfaları yayımla** oyunun gizlilik ve destek sayfalarını `FHO41/oyunlar` deposuna gönderir (`https://fho41.github.io/oyunlar/<oyun>/`). Play gizlilik adresini ister.

Yükleme geçince çalışma biter ve birleşir. Geçmezse kart "Yükleme olmadı" yazar, nedenini gösterir ve oyun beklemeye devam eder; düzeltip yeniden basabilirsin. Play'e zaten giden bir AAB ikinci basışta yeniden yüklenmez. Bir yapım bir kez yüklenir. Kartın ve günlüğün hiçbir metninde anahtar, anahtarın yolu, anahtar kimliği ya da yayıncı kimliği görünmez; yerlerinde ‹anahtar› yazar.

**Anahtarlar.** Mağaza anahtarları `~/.synesis/anahtarlar` klasöründe durur (klasör 0700, dosyalar 0600). Ajanlar bu klasörü okuyamaz.

- `play-hizmet.json`: Play Console'da yalnız Kurulhane oyunlarına yetkili hizmet hesabı.
- `AuthKey_<kimlik>.p8`: App Store Connect'te "Synesis" adlı, App Manager yetkili API anahtarı (anahtarın adı eski adla kaldı).
- `<oyun>.jks`: her oyunun yükleme anahtarı. Kurulhane onu oyunun ilk mağaza paketinde kendisi açar. Parolası Anahtar Zinciri'nde `synesis-oyun-<oyun>` adıyla durur. Anahtar hiçbir zaman değiştirilmez: Play yalnız ilk anahtarı tanır. Kaybolursa Drive'daki şifreli kopyadan geri konur.

**Ayarlar, Mağaza.** Ayarlar'daki **Mağaza** bölümünde altı alan var: paket öneki (varsayılan `io.github.fho41`), Apple ekibi (varsayılan `6B2HW2UHY6`), App Store Connect anahtar kimliği ve yayıncı kimliği, destek e-postası (oyunların destek sayfasında herkese görünür) ve sayfa deposu (`FHO41/oyunlar`'ın bu Mac'teki kopyası). Boş bırakılan alan varsayılanına döner. App Store bilgileri her basışta okunur; değiştirdiğinde Kurulhane'yi yeniden başlatman gerekmez. Bölüm anahtar dosyalarının yalnız var olup olmadığını gösterir.

## Güncelleme ve önceki sürüme dönme

Kurulhane yeni bir sürüm çıktığında sol menüde **Yeni** gösterir. **Ayarlar** › **Sürüm ve güncelleme**'de notları okur ve **Güncelle**'ye basarsın. Kurulhane bir dakikadan kısa sürede kapanıp yeni sürümle açılır; önce veritabanının kopyasını alır. Yeni sürüm 90 saniye içinde açılmazsa kendiliğinden önceki sürüme döner.

Yeni sürümde bir sorun görürsen aynı yerde "‹önceki sürüm› sürümüne dön" düğmesi var. Ayrıntı ve uygulama hiç açılmazsa ne yapılacağı: [geri-donus.md](geri-donus.md).

![Ayarlar › Sürüm ve güncelleme](goruntu/surum.webp)

## Yedekler, otomatik yedek, dışa aktarma

**Yedekler** (Ayarlar › Yedekler): Kurulhane her güncellemeden ve her veritabanı değişikliğinden önce kaydının bir kopyasını alır. Bir kopyaya **Bu yedeğe dön** ile dönebilirsin. Bu yalnız Kurulhane'nin kaydını değiştirir; depoların değişmez.

**Otomatik yedek** (aynı panel): Kapalı, Günde bir (varsayılan) ya da Her çalışmadan önce. Günlük kopyaların en yeni 7'si, çalışma öncesi kopyaların en yeni 10'u kalır. Bir kopya alınamazsa panelde kırmızı görünür, nedeniyle; çalışma yine başlar.

**Dışa aktar** (Ayarlar › Dışa aktar): bütün verin ya da tek bir proje, İndirilenler klasörüne tek bir zip olarak. İçinde veritabanının denetlenmiş bir kopyası, çalışma klasörleri, beceriler, `BENIOKU.txt` ve `manifest.json` var. Jetonlar ve modellerin oturum dosyaları hiçbir zaman girmez; metin dosyalarında anahtara benzeyen her şey maskelenir. İlk dışa aktarmada macOS İndirilenler'e erişim için izin ister: İzin Ver.

![Ayarlar › Yedekler ve otomatik yedek](goruntu/yedekler.webp)

![Ayarlar › Dışa aktar, tek proje seçili](goruntu/disa-aktar.webp)

## Proje kaldırmak

**Projeler**'de projenin satırındaki **Kaldır** bir onay penceresi açar. Pencere neyin silineceğini sayılarıyla yazar: çalışmalar ve klasörleri, çalışma ağaçları, ekip ayarı, beceri izinleri, ölçüm vakaları. Neyin kalacağını da yazar: depo klasörün ve içindeki `synesis/…` dalları, olay günlüğü (görev metinleri olayların içinde kalır) ve kaldırmadan önce alınan yedek. Kırmızı **Projeyi kaldır** düğmesi, projenin adını tam yazınca açılır.

- Projenin bitmemiş bir çalışması varsa (sürüyor, duraklatılmış ya da senden onay bekliyor) kaldırma kapalıdır; pencere o çalışmaya bağlantı verir. Önce onu durdur ya da bitmesini bekle.
- Kurulhane silmeden önce veritabanının bir kopyasını alır (Yedekler'de `kaldirmadan-once-…`). Kopya alınamazsa hiçbir şey silinmez ve pencere nedenini yazar.
- Harcama ve modellerin başarı sayıları bu projenin işleri olmadan yeniden hesaplanır. Kayıtlar'da projenin eski satırları "kaldırılmış proje: ‹ad›" olarak kalır.
- Aynı depoyu sonra yeniden proje olarak ekleyebilirsin; yeni bir proje olarak başlar.

## Yer açmak

**Ayarlar** › **Yer aç** iki şeyi ayrı ayrı siler:

- **Önbellek:** yazarların paket ve derleme önbellekleri. Bir sonraki çalışma gerekenleri yeniden indirir.
- **Eski çalışma klasörleri:** 30 günden önce biten çalışmaların `~/.synesis/runs/` altındaki dosyaları ve kalmış çalışma ağaçları. Planlar kalır; bu çalışmaların Rapor ve İzleme ekranları açılır ve üstlerinde "Dosyalar yer açmak için silindi" yazar. Sağlayıcı dökümleri, kontrol çıktıları, kanıt görüntüleri ve canlı adımlar artık açılmaz. Veritabanındaki satırlar ve olaylar kalır.

Her satır boyutunu yazar. Bir çalışma sürerken iki düğme de kapalıdır. Veritabanı değişmediği için yedek alınmaz. Yedekler, beceriler, araçlar, sürümler ve model hesaplarının oturumları bu panelin dışındadır.

## Verinin yeri

| Ne | Nerede |
|---|---|
| Kurulhane'nin kaydı (projeler, çalışmalar, olaylar, ayarlar) | `~/.synesis/synesis.db` |
| Yedekler | `~/.synesis/yedek/` |
| Çalışma klasörleri (günlükler, çıktılar) | `~/.synesis/runs/` |
| Önceki iki sürüm | `~/.synesis/surumler/` |
| Motor günlüğü | `~/.synesis/engine.log` |
| Anahtarlar ve jetonlar | macOS Anahtar Zinciri, `synesis-` ile başlayan kayıtlar |
| Çalışmaların dalları | Her depoda `synesis/run-‹kimlik›` dalları ve `refs/synesis/` işaretleri |
| Projenin hafızası | Her deponun içinde `.synesis/`: mimari özeti (`architecture.md`), kalıcı kararlar (`decisions/`), kodlama kuralları |

Kurulhane kendiliğinden veri silmez ve saklama süresi uygulamaz; kayıtlar birikir. Yer gerekince: Yer açmak.

## Kurulhane'yi kaldırma

Önce Dışa aktar ile verini bir zip'e al. Sonra [geri-donus.md](geri-donus.md)'nin 4. basamağını izle: uygulama, `~/.synesis`, Anahtar Zinciri kayıtları ve depolardaki Kurulhane dalları.

## Sorun olunca: hata raporu

**Kayıtlar** › **Hata raporu hazırla**. Bir çalışma seçersin ya da seçmezsin. Rapor sürüm bilgisini, motor günlüğünün son 2.000 satırını, çalışmanın olaylarını, işlerini (istem ve cevaplar olmadan) ve kapı sonuçlarını taşır. Anahtarlar her zaman maskelenir; istersen dosya yollarını, adresleri ve proje adını da maskeleyebilirsin. Dosya `~/Downloads/synesis-hata-‹tarih›.zip` olarak yazılır. Onu sorunu bildirdiğin yere ekle.

Bilinen sınırlar: [bilinen-sinirlar.md](bilinen-sinirlar.md).

## Lisans

Kurulhane özel önizlemedir. © 2026 FHO41. Tüm hakları saklıdır. Kaynak kodu açık değildir. Kullanım sözleşmesi hazırlanıyor.
