# Kurulhane'nin bilinen sınırları

Kurulhane `1.5.0` itibarıyla (1.4.x'e kadar adı Synesis'ti). Her madde: ne olur, neden, ne yapabilirsin. Parantez içindeki kaynak, kararın yazılı olduğu tasarım belgesi ve bölümdür (`docs/superpowers/specs/`).

15 Aralık 2026.

## Platform ve kurulum

**Yalnız macOS.** Windows ve Linux sürümü yok. Kurulhane'nin kum havuzu, Anahtar Zinciri ve kurulum paketi macOS'a göre yazıldı. Başka bir sistemde Kurulhane'yi şimdilik çalıştıramazsın. (F11b §2, H-74; F12a §2)

**Panel yalnız koyu temada.** Mac açık temada olsa da panel koyu açılır; Ayarlar'daki "Açık" seçeneği "İkinci tur" diye kapalı. Açık tema ikinci tura kaldı (G1-b: B, 23 Kasım). (GPT testi G-15)

**Mac App Store'da yok.** Kurulhane'yi `FHO41/synesis-surum`'daki DMG ile `~/Applications`'a kurarsın. Kurulhane sağlayıcıların komut satırı araçlarını çalıştırıyor ve kendi klasörü dışında dosya yazıyor; App Store'un kum havuzu buna izin vermiyor. (F11b §2)

**Her güncelleme bütün paketi indirir.** Bir güncelleme yaklaşık 57 MB. Fark güncellemesi yok. Kurulhane yeni sürümü yalnız gösterir, kendiliğinden kurmaz; kurulum her zaman senin düğmen. (F11b §2)

**Önceki sürüme dönüş, güncellemeden önce alınan kopyayla olur.** Veritabanını geri çeviren bir göç yok. Yeni sürüm şemayı değiştirdiyse "Önceki sürüme dön" veritabanını kurulum öncesi kopyaya çevirir. O arada açılan çalışmalar o zaman gider; panel onları dönmeden önce sayar. Şema değişmediyse veri olduğu gibi kalır. (F11b §2 ve 4.5)

**Kopyası elle silinmiş bir sürüme dönüş düşer.** `1.3.6` güncelleme öncesi kopyaları sürüme göre saklar: son üç sürümün her birinden en yeni kopya kalır. Ama `~/.synesis/yedek/`'ten bir `guncelleme-` kopyasını elle silersen panel o sürüme dönüşü yine "şema değişmedi" diye sunar, ve şema değiştiyse dönüş düşer. Bu kopyaları elle silme. (Denetim D26, `1.3.6`)

**1.5.2'ye geçişte Claude'a bir kez yeniden girilir.** 1.5.2'den önce Kurulhane, `claude setup-token`'ın yazdığı jetonu Anahtar Zinciri'nde saklıyordu. Anthropic'in kuralı Claude.ai kimliğini toplamayı ve saklamayı yasakladığı için 1.5.2 jeton almıyor: Claude hesabı, `claude` aracının kendi girişiyle Kurulhane'nin `~/.synesis/claude` klasöründe açılır. Geçişten sonra Anthropic kartı "oturum yok" der; karttaki komutla bir kez girilir. Girişin yapıldığı Claude sürümü 2.1.332'de denendi; daha eski bir `claude` sürümünde girişin ayrı saklandığı denenmedi. (`docs/superpowers/specs/2026-12-16-claude-giris-1a-design.md`)

**1.4.x'ten 1.5.0'a geçiş bir kez elle kurulur.** `1.5.0` ile görünen ad Kurulhane oldu, paket de `Kurulhane.app` adını taşıyor. Kurulu 1.4.x'in güncelleyicisi zip'te `Synesis.app` beklediği için yeni sürümü reddeder ve hata gösterir; kurulu uygulamaya dokunmaz. DMG'den `Kurulhane.app`'i `~/Applications`'a sürükle, `Synesis.app`'i çöpe at. Paket kimliği ve `~/.synesis` değişmediği için veri, anahtarlar ve izinler yerinde kalır. Sonra 1.4.x'e dönersen eski ad görünür ve o sürüm sonraki güncellemeleri yine reddeder; o zaman yine elle kurarsın. (`docs/yayin/ad-degisimi-kurulhane.md`)

## Modeller ve bağlantılar

**Gemini yazamaz.** Codex ChatGPT üyeliğiyle ya da anahtarla yazar (`1.1.0`); Claude, DeepSeek ve Kimi Code da yazar. Gemini kurulda, denetçide ve güvenlik denetiminde çalışır, ama yazar olamaz: Google'ın üyelik koşulları üçüncü taraf araçların üyelik girişini kullanmasına izin vermiyor, anahtarla yazar yolu da henüz denenmedi. Ölçüm, yazamayan bir modeli boş denemelerle ölçmez, "yazar desteklemiyor" diye atlar. (F3 §2 ve 8.4; B-16, `0.13.0`; 1.1 §2, H-118)

**Bir sağlayıcıda, her bağlantı türü için tek hesap.** Örneğin iki ayrı Claude aboneliğini aynı anda bağlayamazsın. İki hesap yan yana duramaz. (F4 §2)

**Abonelikle yapılan çağrıların doları gösterilmez.** Panel abonelik çağrılarını çağrı ve token sayısıyla gösterir. Ölçüm raporundaki dolar değerleri "API'de şu kadar tutardı" tahminidir, ödediğin para değil. (F11a §2, S-8)

**Moonshot platform anahtarı ve Vertex AI yok.** Kimi yalnız Kimi Code üyelik anahtarıyla bağlanır; Gemini yalnız API anahtarıyla. (F3 8.2)

## Çalışmalar

**Bir çalışma push etmez ve yayına almaz.** Bir çalışmanın sonu, senin onayınla yerel ana dala birleştirmedir. Uzak depoya gönderme ve yayın senin kendi sürecin. İki istisna çalışmanın dışında, mağaza kartında ve yalnız senin basmanla: **Yükle** (Play iç test kanalı ve TestFlight) ve **Sayfaları yayımla** (`FHO41/oyunlar`). (F6 §2; F8a §2; 1.3.2 ve 1.3.3 planları)

**Birleştirmede çakışma çözülmez.** Hedef dal çalışmanın başlangıcından sonra aynı satırlarda değiştiyse birleştirme "çakışma" diye durur ve dosyaları sayar. Çakışmayı depoda kendin çözersin. (F8a §2, H-32.3)

**Yazara anında "dur" denemez.** Canlı görünümde gönderdiğin not yazara bir sonraki adımında ulaşır. O anki komutu durdurmak için çalışmayı iptal etmen gerekir. Gönderilen not sonradan değiştirilemez. (F7.5 §2 ve 8.1.9)

**Bir çalışma başladığı ekiple kalır.** Kurulu ya da ekibi çalışma başladıktan sonra değiştirirsen o çalışma eski ekiple sürer. Bir koltuğun bağlantısı koptuysa (örneğin OpenAI oturumu kapandıysa) planı Reddet ya da çalışmayı iptal et, ekibi düzelt, yeni bir çalışma başlat. (Makine provası, 4 Aralık 2026; B-19, `0.13.3`)

**Token ve çağrı sınırı işin ortasında yalnız Claude köprüsünde keser.** Rol kartındaki görev sınırları Claude, Kimi ve DeepSeek bağlantılarında iş sürerken sayılır ve sınıra gelince iş durur. Codex ve Gemini kullanımı iş sürerken bildirmez; onların token ve çağrı sınırı iş bitince denetlenir. Bir iş sınırı bir kez geçebilir; görev o zaman durur ve o işin yaptığı değişiklik alınmaz. Süre sınırı her sağlayıcıda iş sürerken keser. (1.4.0 planı, S1)

**Rol başına "denetim gerekli" anahtarı yok.** Denetçi bir rolün görevini değil, çalışmanın bütün farkını inceler; denetimi kapatmak kanıt kuralını zayıflatırdı. Rol kartında "Test yazmak zorunlu" ve "Bağımsız denetçi zorunlu" var; denetim her çalışmada açık. (1.4.0 planı, S4)

**Kurulun ve denetçilerin canlı akışı yok.** Onların çıktısı iş bitince görünür; canlı akış yalnız yazarda. (F7.5 §2, sapma 2)

## Kod ekranı

**Geçmiş adım adım geri sarılmaz.** Kod ekranı dosyanın şimdiki hâlini ve çalışmanın başladığı commit'e göre farkını gösterir. Yazarın bir dosyayı hangi sırayla değiştirdiğini adım adım geri saramazsın: motor her yazma adımında dosyanın kopyasını tutmuyor. Adımların sırası Adımlar bölmesinde ve İzleme'de durur. (1.2 §2)

**1 MiB üstü dosyada yalnız ilk 1 MiB gösterilir, en çok 2000 satır.** Tek satırlık büyük bir dosyada bu, satırın ilk 1 MiB'ıdır. Ekran dosyanın kısaltıldığını yazar. İkili dosyalar (görüntü, arşiv gibi) gösterilmez, yalnız boyutları yazar. Dosyanın tamamını görmek için çalışmayı birleştirip kendi düzenleyicinde açarsın. (1.2 §5.1, 8.1 madde 4)

**Satır notu, bırakıldığı andaki satır numarasında durur.** Yazar dosyayı sonra değiştirirse kod ekranındaki not işareti başka bir satıra düşebilir. Notun metni yazara giderken satırın o anki metnini de taşır, yazar hangi satırı kastettiğini bilir; notlar listesindeki `dosya:satır` da bırakıldığı yeri gösterir. (1.2 §5.3; canlı deneme, 6 Aralık 2026)

**Depoya commit'lenmiş sembolik bağ açılmaz.** Bitmiş çalışmanın kodu daldan okunurken bir sembolik bağ, deponun içini gösterse bile açılmaz; ekran yolun reddedildiğini yazar. Bağın gösterdiği dosyayı ağaçtan kendi yolundan açarsın. (1.2 §5.1; canlı deneme, 6 Aralık 2026)

**"VS Code'da aç" yalnız birleştirilmiş çalışmada çalışır.** Birleştirmeden önce kod Kurulhane'nin çalışma kopyasındadır; orada yaptığın bir değişiklik yazarın işine karışırdı. Düğme o zamana kadar kapalı durur ve "Birleştirince açılır" yazar. Birleştirmeden önce kodu Kod ekranında okur, satırına not bırakırsın. (1.2 §5.4, S-28)

## Kontroller ve kapılar

**Yerel kipte kontroller unix soketi açamaz (B-11).** Kontrollerin kum havuzu ağı kapatırken unix soketlerini de kapatır. `tsx` gibi soket açan araçlar bu yüzden düşer. Soketleri açmak kontrollere Docker'ın ve öteki yerel servislerin soketlerini de açardı; bu bir güvenlik kararı. Böyle bir proje için projeyi Docker kipinde çalıştır. (F12b 5.6)

**Sayfa kapısı açık ve koyu temayı ikisini de çeker (B-13).** Sayfa açık temayı bilmiyorsa iki aynı görüntü çıkar. Zararsız; yalnız fazladan bir görüntü. (F12b 5.6)

**Sayfa kapısı yalnız derleme çıktısını açar.** Sunucu isteyen sayfaların görüntüsünü çekmez; isteğe bağlı sahte API klasörüyle çalışır. Sunucu isteyen akışları projenin uçtan uca testleri sınar. (F8b §2)

**Bağımlılık hazırlığı ve denetimi yalnız npm, pnpm ve Go kilit dosyalarında.** Python, yarn ve Rust kilit dosyaları henüz yok. Bu projelerde bağımlılıkları projenin kendi kontrol komutu kurmalı. (F8b §2)

**Yetki denetimi için ayrı bir araç yok.** Yetki hatalarına güvenlik denetçisi model olarak bakar; kesin sonuç veren bir araç yok. (F8b §2, H-35.3)

## Beceriler, araçlar ve kancalar

**Beceri kaynağı herkese açık GitHub depoları ve bu Mac'teki klasörler.** Bir klasörden `SKILL.md` içe alınabilir. Gizli depolar, GitLab gibi başka barındırıcılar ve resmî bir pazar yeri yok. (F9a §2, H-41.3)

**MCP sunucularında sınırlar.** pip/uvx paketleri, tek parça ikili sunucular ve kaynaktan derlenen sunucular kurulmaz. OAuth isteyen uzak sunucular bağlanmaz. Yerel bir MCP sunucusu internete çıkamaz; internete çıkan araç uzak sunucu olarak gelmeli. (F9b1 §2, H-46.2 ve H-46.4)

**Kancalar yalnız yazarda ve yalnız komut türünde.** `prompt`, `agent` ve `http` kancaları "desteklenmiyor" diye gösterilir. Çalışma ağacına yazmaya çalışan bir kanca (biçimlendirici gibi) reddedilir. Yalnız beş olay bağlanır: `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`. `Write`, `Edit` ya da `NotebookEdit` için yazılmış kancalar Codex yazarda çalışmaz: Codex dosyaları tek bir yamayla yazar ve yama kancaya dosya yolu vermez. Beceriler ekranı bu satırlarda "Codex yazarda çalışmaz" yazar. (F9b2 §2, H-51.1–H-51.3; 1.1 §5.2)

## Tasarım ve şablonlar

**Design Studio'da tablet boyutu ve web dışı platform yok.** Yönler web sayfası olarak gösterilir. Şablonu GitHub'dan ya da klasörden içe aktarmak ve şablon düzenleyen bir ekran da yok. (F10b §2, H-62.2–H-62.4)

## Ölçüm

**İstatistiksel anlamlılık hesaplanmaz.** Ölçüm ve A/B ekranları ölçüm sayısını gösterir ve az ölçümde uyarır, güven aralığı hesaplamaz. Az vakalı bir sonucu eğilim olarak oku. (F10a §2; F12a §2)

**Ölçüm modelleri geçme oranıyla ayıramadı.** 17 gerçek vakada (iki ölçüm, 3 ve 4 Aralık 2026) Claude Sonnet 5.5, Opus 5.5 ve Haiku 5.5 her vakayı ilk denemede geçti. Modeller yalnız denetçinin büyük bulgularında ayrıştı. Yönlendiricinin ağırlıkları bu yüzden başlangıç değerinde kaldı; bugünkü ağırlıklar bu 17 vakanın hepsinde en ucuzunu, Haiku'yu seçti. Daha zor vakalar geldikçe ölçüm yeniden koşturulabilir. (F12b 5.5, H-105 A; `docs/olcum/olcum-2026-12-04-hepsi.md`)

**Şefler ve denetçi A/B ile ölçülmez.** Ölçüm yalnız yazar modellerini karşılaştırır; denetçi sabittir. (F10a §2, H-57.3; F12a §2, S-10)

**Çeviri hattı yalnız JSON yerelleştirme dosyalarını tanır.** `.strings`, `.arb`, `.po` ve Android XML henüz yok. (F5 8.2; F12a §2, S-11)

## Ajanlar ve araştırma hattı

**Tek hat var: oyun araştırması.** Yeni ajan ekleyebilir ve düzenleyebilirsin, ama kendi hattını kuramazsın; akışları sürükle-bırak düzenleyen bir ekran yok. Bir araştırma bitmeden ikincisi başlamaz. (1.3 §5.12; H-133)

**Zaman yalnız Kurulhane açıkken işler.** Kurulhane kapalıyken geçen pazartesi kaybolmaz: açılınca o araştırma bir kez yapılır. Birkaç pazartesi kaçtıysa da tek araştırma yapılır. (1.3 §2, §5.1 ve kabul ölçütü 7)

**Sayılar yalnız ücretsiz kaynaklardan gelir.** Araştırmacı App Store listelerini ve sayfalarını, AppBrain'i ve Google Play'i okur. Ücretli pazar verisi (gelir ve indirme tahmini satan servisler) yok. Kaynağı gösterilemeyen sayıyı motor siler ve "kaynak yok" yazar; bu yüzden bazı kartlarda gelir ya da indirme sayısı boş kalır. (1.3 §8 karar 4; `docs/yayin/v13-kaynaklar.md`)

**İnternet listesi yalnız Claude ve Codex bağlantısında çalışır.** Başka bir sağlayıcıya bağlı ajana adres verilemez; motor kaydı reddeder ve panel nedenini yazar. (1.3 §3 ve §5.1)

## Oyun yapımı

**Eski oyunlar mağaza fazı olmadan biter.** `1.3.3`'ten önce başlamış bir oyun başladığı şablonla (`oyun-yapim` 1.0.0) biter; Mağaza paketi fazı yoktur ve Hat'taki satırı "Bitti; mağaza sonra" yazar. Yeni oyunlar `oyun-yapim` 1.1.0 ile açılır. (1.3.2 planı, Görev B6; H-148 B)

**`preflight` yalnız mağaza kapısında.** `derleme`, `oyun-deneme`, `tasma` ve `lisans` (ve varlık listesinin `varliklar` denetimi) her denemede ve her faz sonunda çalışır; `varliklar` Yapım fazının sonundan başlayarak listedeki dosyaların oyunda olduğuna da bakar. Google Play'in `preflight` denetimi imzalı AAB'ye bakar; imzalı AAB yalnız Mağaza paketi fazının kapısında yapıldığı için `preflight` de yalnız orada çalışır. (1.3.2 planı, Görev B5; H-147 A)

**Kenney kütüphanesi sabit 11 paket.** Üretim şefi CC0 görsel ve sesi yalnız uygulamayla gelen kütüphaneden alır; başka paket istersen yeni bir Kurulhane sürümü gerekir. Kütüphanede sprite sheet, vektör ve örnek resimler yok; 1-bit paketi yalnız karo sayfası olarak gelir. Docker kum havuzundaki bir oyun kütüphaneyi göremez (yazarın komutları kapta çalışır). kenney.nl otomatik indirmeyi reddettiği için Kurulhane oraya hiç gitmez. (1.3.1 planı, Görev 18; H-141 A)

**Görseller yalnız OceanAPI'den.** Azure kredisi 17 Kasım 2026'da bitti; `1.3.1` Azure'u kullanmaz. OceanAPI reddederse araç bunu söyler ve Üretim şefi CC0 yedeği kullanır. Azure kredisi yenilenince eklenir. Kurulhane günde en çok 20 görsel ister; ses hiç üretilmez. (1.3.1 planı, şartnameden fark 1; H-135 A)

**Üretilmiş görseli lisans kaydından tanır.** `varliklar` denetimi, üretilecek bir görselin yolundaki dosyanın gerçekten üretildiğini `LISANSLAR.json`'daki `uretildi:` kaydından anlar; bu kaydı görsel aracı yazar. Yazar `LISANSLAR.json`'u da düzenleyebildiği için, görselin yoluna konmuş bir yedeği "üretildi" diye kaydederse denetim bunu yakalamaz; yalnız inceleme yakalar. (1.3.2 planı, Görev A1)

**Taşma denetimi Chrome'un yazı tipiyle ölçer.** Bölünmüş kelime denetimi oyunu görünmez Chrome'da açar ve satırları oradaki yazı tipiyle okur. Yalnız Android'in yazı tipinde bölünen bir kelime (APK'da "Soun/d on") görünmez. 1.3.1 ile açılmış oyunlar satırları ölçmez; onlarda bu denetim yalnız kutuya ve ekrana bakar. (1.3.2 planı, Görev A7)

**Taşma denetimi oyunun söylediği kutuya bakar.** Denetim her yazıyı, oyunun `window.__olcum` ile bildirdiği kutuya göre ölçer; kutunun ekranda neyin içine çizildiğini göremez. Oyun bir yazıya kartından geniş bir kutu verirse yazı kutuya sığar ama karttan taşar; bunu yalnız inceleme yakalar. Denetim deneme dizisinin her `durum` ve `foto` adımındaki ekranı ve son ekranı ölçer; adımlar arasında geçilen ekranlara bakmaz. (1.3.3 B11 denemesi, bulgu 6; H-153 A)

**Aynı anda tek oyun yapılır.** Bir oyun yapımda ya da denetimdeyken yeni seçim sırada bekler. Senden karar bekleyen (görsel harcaması, faz onayı) ya da duran bir oyun sırayı tutmaz; sıradaki oyun açılır. (1.3 §5.2)

**Android ve iOS derlemesi yalnız faz sonunda.** Yerel derleme web derlemesinden uzun sürüyor (ölçüm: Android ilk derleme 56 sn, sonrakiler 5 sn; iOS simülatör 11 sn) ve ilk Android derlemesi yaklaşık 1 GB Gradle önbelleği indiriyor. Bu yüzden her denemeden sonra yalnız web derlemesi ve `cap sync` çalışır; Android ve iOS derlemesi her faz kapısında çalışır. Bir denemenin Android'i bozduğu, faz sonuna kadar görünmez. (1.3.1 planı, "My calls"; `docs/yayin/v131-arac-zinciri.md`)

**Açılış denetimi için Android emülatörü, bir Android sistem imajı ve Xcode'un iOS simülatörü gerekir.** `derleme` denetimi her oyunu faz sonunda iPhone simülatöründe ve Android emülatöründe açar (`1.3.8`). Android Studio'nun emülatörü, `system-images` altında bir arm64 imajı ya da Xcode'da bir iOS çalışma zamanı yoksa denetim düşer ve neyin eksik olduğunu yazar; sessizce geçmez. Emülatörün ilk açılışı 1-3 dakika sürer. Kurulhane kendi simülatörlerini ve emülatörünü kendi klasöründe (`~/.synesis/cache/sim`, `~/.synesis/cache/avd`) açar; seninkilere dokunmaz. (1.3.8 planı, Görev 2)

**iPhone simülatörü kum havuzunun dışında çalışır.** Simülatördeki uygulama Mac'te koruma alanı olmadan koşar. Bu yüzden Kurulhane oyunu açmadan önce oyunun iOS kodunu (`ios/` altındaki Swift ve C dosyaları, `Package.swift`'in paket satırları) şablonunkiyle karşılaştırır; fark varsa açmaz ve denetim düşer. Oyunun kendi kodu `src/` altında kalır. Simülatöre kurulan kopyada oyunun sayfası sıkı bir içerik güvenliği kuralıyla (CSP) açılır: ağ çağrısı, form ve gömülü sayfa kapalı. Kalan risk: oyun bir bağlantıya giderek (sayfa değiştirme) dışarıya bir istek atabilir. Android emülatörünün ağı ise oyun kurulmadan kapatılır ve kapalı olduğu denetlenir. (1.3.8 planı, Global Constraints)

**`1.3.8`'den önce yapılan oyunlar iPhone'da açılmaz.** Eski şablonun iOS kodu sahne düzenini (UIScene) kullanmıyor; iOS 27 SDK'sıyla derlenince uygulama açılır açılmaz kapanır. Böyle bir oyun yeniden paketlenirse açılış denetimi "açılışta kapandı" der ve oyun mağaza adımına geçmez. Kurulhane eski oyunun iOS dosyalarını kendiliğinden yenilemez. (1.3.8 planı, Görev 1)

**Oyunlar klasörünü değiştirmek eski oyunları taşımaz.** Ayarlar'daki Oyunlar klasörü yalnız bundan sonra açılacak oyunların yeridir. Eski oyunlar eski yerinde kalır ve Kurulhane onları orada çalıştırmayı sürdürür. Araştırma deposu da taşınmaz: bir sonraki araştırma yeni klasörde yeni bir `arastirma` deposu açar; eski raporlar eski depoda kalır ve Fikirler ekranında açılmayı sürdürür. Bir oyunu taşımak istersen klasörü kendin taşır, projeyi Kurulhane'de yeniden eklersin. (1.3 §5.3)

**Oyunun klasörü ev klasöründe olmalı.** Oyunlar klasörü ev klasörünün içinde, Kurulhane'nin kendi klasörünün (`~/.synesis`) dışında olmalı; oraya giden bir kısayol da reddedilir. Dış diske oyun açılmaz. (1.3.1 planı, Görev 12)

## Mağaza

**Yalnız iç test kanalı ve TestFlight.** "Yükle" oyunu Google Play'in iç test kanalına ve App Store Connect'e gönderir. Kapalı ya da açık test, üretim, kademeli yayın, fiyat ve uygulama içi satış Kurulhane'de yok; onları Play Console'da ve App Store Connect'te kendin yaparsın. (1.3.2 planı, Global Constraints)

**App Store'un mağaza metni ve görselleri yüklenmez.** Kurulhane iki dilde metni ve App Store boyutundaki ekran görüntülerini hazırlar (`magaza/`), ama App Store Connect'e yalnız paket gider; TestFlight için paket yeter. Herkese açık App Store yayınında metinleri ve görselleri App Store Connect'te elle koyarsın. Play'in metinleri ve görselleri ise yüklemeyle birlikte gider. (1.3.2 planı, tasarımdan sapma 6)

**Yüklemeden önce oyunu sen oynarsın; yalnız Android'de.** Mağaza kartı oyunu Android emülatörü penceresinde açar ("Android'de oyna"); "Oynadım, mağazaya değer" basılmadan Yükle açılmaz ve yeni bir yapım onayı sıfırlar. iPhone'da oynatılmaz: simülatör kum havuzunun dışında çalıştığı için Kurulhane onu yalnız denetim için, birkaç saniye açar; iPhone'dan kartta yalnız açılış görüntüsü var. Emülatörün dili İngilizce, oyun da İngilizce açılır; Türkçe metinler oyun denemesinde ayrıca denetlenir. Pencereyi kapatınca emülatör kapanır. (1.3.8 planı, Görev 3)

**İlk kayıt her oyunda elle yapılır.** Play'de uygulamayı oluşturmak, anketler ve ilk AAB; Apple'da paket kimliği, profil ve App Store Connect kaydı; anahtarların Drive kopyası. Bu altı madde işaretlenmeden "Yükle" açılmaz. Rehber: `docs/yayin/ilk-magaza-kaydi.md`. (1.3.2 planı, Görev B7)

**Yalnız iPhone.** Oyunlar iPad'i hedeflemez. iPad açık kalsaydı App Store Connect 13 inç iPad görüntüleri de isterdi. (1.3.2 planı, tasarımdan sapma 3)

**"Dene" ve "Yükle" sürerken Play Console'da o oyunu değiştirme.** Play bir uygulamada aynı anda tek açık düzenlemeye izin verir. "Dene" bir düzenleme açıp hemen siler; "Yükle" tek düzenlemede gönderir ve bir adım düşerse düzenlemeyi siler. (1.3.2 planı, Görev B7)

**Bir yükleme en çok 30 dakika.** Daha uzun süren "Dene" ya da "Yükle" durur ve kart nedenini yazar. Play'e giden bir AAB ikinci basışta yeniden yüklenmez. (1.3.2 planı, Görev B7)

**Sayfalar için destek e-postası ve `FHO41/oyunlar` deposu gerekir.** "Sayfaları yayımla", Ayarlar'da destek e-postası yoksa çalışmaz. Gizlilik ve destek sayfaları `FHO41/oyunlar` deposuna gider; depo ilk mağaza kaydında senin sözünle açılır. (1.3.2 planı, Görev B8; H-143)

## Veri

**Saklama süresi yok.** Kayıtlar, çalışma klasörleri ve olaylar birikir; Kurulhane kendiliğinden temizlemez. Ayarlar › Yer aç, senin düğmenle önbelleği ve 30 günden önce biten çalışmaların klasörlerini siler. Planlar ve veritabanı satırları kalır; o çalışmaların dökümleri, kontrol çıktıları ve kanıt görüntüleri artık açılmaz. Ne kadar yer tuttuğunu Yer aç ve Dışa aktar'ın tahmini gösterir. (F11a §2, S2; F12b §2; 1.1 §5.6, S-24)

**Kaldırılan projenin görev metinleri olay günlüğünde kalır.** Projeyi kaldırınca çalışma klasörleri, çalışma ağaçları, ekip, beceri izinleri ve ölçüm vakaları silinir; olay günlüğü yalnız eklenir ve silinemez, bu yüzden çalışmaların istek metinleri ve kararlar olayların içinde durur. Kayıtlar ekranı bu olayları "kaldırılmış proje: <ad>" etiketiyle gösterir. Kaldırmadan önce alınan yedek Yedekler'de durur. (1.1 §5.5, S-19; H-116)

**Dışa aktarılanı geri yükleyen bir düğme yok.** Zip'teki `synesis.db`, yedeklerle aynı biçimde. Onu `~/.synesis/yedek/`'e koyup Ayarlar › Yedekler'de "Bu yedeğe dön"le açabilirsin. (F12b §2)

**`1.3.6`'dan önce alınan tek proje dışa aktarması geri yüklenmeyebilir.** O zip'teki veritabanında başka projelere işaret eden sahipsiz satırlar kalmış olabilir. Yabancı anahtar denetimi yapan bir göç böyle bir kopyada durur. `1.3.6` ve sonrasında alınan tek proje dışa aktarması bu satırları bırakmaz; bütün veritabanının dışa aktarması ve otomatik yedekler bundan etkilenmez. (Denetim D22, `1.3.6`)

**İlk dışa aktarmada ya da ilk hata raporunda macOS İndirilenler izni ister (B-17).** "Kurulhane, İndirilenler klasörünüzdeki dosyalara erişmek istiyor" sorusuna İzin Ver de. Reddedersen dışa aktarma "İndirilenler'e yazılamadı" diye kırmızı biter. İzni sonradan Sistem Ayarları › Gizlilik ve Güvenlik › Dosyalar ve Klasörler'den açabilirsin. Soru cevaplanana kadar dışa aktarma "yazılıyor"da bekler; "Vazgeç" de ancak soru cevaplanınca sonuçlanır. Hata raporu da İndirilenler'e yazar (`synesis-hata-‹tarih›.zip`); izin ikisi için aynıdır. Kurulhane İndirilenler'e yalnız dışa aktarma ve hata raporu yazarken dokunur, açılırken hiç dokunmaz. (F12b 5.2; B-17, `0.13.1`)

**Dışa aktarma tahmini üst sınırdır.** Tahmin bütün veritabanının ve dosyaların sıkıştırılmamış boyutunu sayar. Tek proje dışa aktarmasında zip çok daha küçük çıkar. Örnek: tahmin 8,8 MB, zip 2,3 MB. (F12b 5.2)

**Araç kopyaları dışa aktarmaya girmez.** Çalışma klasörlerindeki `bin/` ve `lbin/` yalnız araçların kopyalarını taşır (çalışma başına 12–13 MB) ve yeniden üretilebilir. `manifest.json` bunları "girmeyenler"de nedeniyle yazar. Jeton ve sağlayıcıların oturum klasörleri (`claude/`, `codex/`, `bridge/`) hiçbir derinlikte girmez. (F12b 8.2, S-17)

## Yük

**Beş eşzamanlı çalışmadan fazlası ölçülmedi.** Yük testi senaryolu bir sağlayıcıyla, gerçek model süreleri olmadan koştu. Ölçülenler: 5 çalışma aynı anda; 60 saniyede 50.000 olay; 1,1 MB'lık bir inceleme farkı; 4 MB'lık bir günlük. En yüksek bellek 56 MB oldu; bütün hedefler tuttu. Daha fazla eşzamanlı çalışma sağlayıcının hız sınırına ve Mac'in çekirdek sayısına bağlı; denenmedi. (F12a 5.5; `docs/olcum/yuk-2026-12-02.md`)

## Motorun API'si

**OpenAPI belgesi yanıtları tiplemez.** `docs/api/openapi.json` istek gövdelerini, yol ve sorgu parametrelerini, jetonu, hata sözleşmesini, `Idempotency-Key`'i ve 429 yanıtını tipler; yanıt gövdeleri şimdilik "herhangi bir JSON" diye geçer. (1.4.0 planı, S2)

**Tarayıcıdan motoru yalnız kendi paneli çağırır.** `Origin` başlığı taşıyan bir `/v1` isteği motorun kendi adresinden (`http://127.0.0.1:4780` ya da `http://localhost:4780`) gelmiyorsa `403 forbidden_origin` alır; başka bir web sayfası motoru çağıramaz. `curl` ve betikler `Origin` göndermez, etkilenmez. İki `Authorization` başlığı taşıyan istek reddedilir; bir yol desteklemediği yöntemle sorulursa `405` ve `Allow` döner. (1.4.1, GPT testi G-5, G-6, G-8)

**Motor saniyede 30 istekle sınırlı.** Bir anda 120 istek geçer, sonra saniyede 30. Fazlası `429 rate_limited` ve `Retry-After: 1` alır; panel bunu "Panel çok sık istek gönderdi" diye yazar. Olay akışları ve panelin dosyaları sayılmaz. Paneli ve uygulamayı bu sınır etkilemez; sınır kendi betiğinle motoru döngüde çağırırsan devreye girer. (1.4.0 planı, S5)

## Belge

**Kullanım belgesi yalnız Türkçe.** Panel Türkçe ve İngilizce. (F12b §2, S-16)

**Kılavuz yeni bir macOS hesabında bir insanla baştan sona denenmedi.** İndirmeden ilk birleştirmeye kadar olan yol üç kez makineyle denendi (GitHub'daki DMG, boş veri, panel kılavuzun sözcükleriyle sürüldü); son ikisi `0.13.3` ve `1.1.1`'de varsayılanlarla geçti. Makinenin göremediği yerler: macOS'un "internetten indirildi" sorusu, Standart hesapta yönetici parolası, yeni hesapta Claude Code'un kurulumu ve Claude'a giriş (`claude auth login`). Bunlarda takılırsan kılavuzun bağlandığı Apple ve Claude Code belgelerine bak; bulduğun eksik bir sonraki sürümde düzeltilir. (F12b 5.11, H-109 C, H-112 A; makine provası `1.1.1`, 6 Aralık 2026)
