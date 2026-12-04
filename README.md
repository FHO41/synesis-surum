# Synesis kullanım kılavuzu

5 Aralık 2026, Synesis `1.0.0`. Ekran görüntüleri panelin örnek verisiyle çekildi (sağ üstte "Örnek veri"); senin ekranında kendi projelerin görünür.

## Synesis nedir

Synesis, kendi bilgisayarında çalışan bir yazılım ekibi yöneticisidir. Bir Git deposuna bir istek yazarsın ("ödeme sayfasına iade bağlantısı ekle" gibi). Birkaç yapay zekâ modeli bir kurul olarak isteği bir plana döker; sen planı onaylarsın. Sonra bir model kodu yazar, Synesis projenin testlerini ve kontrollerini koşar, başka bir model kodu inceler. Sonunda değişikliği görüp ana dala birleştirip birleştirmeyeceğine sen karar verirsin. Synesis hiçbir şeyi uzak depoya göndermez, hiçbir şeyi yayına almaz.

![Ana sayfa: bekleyen kararlar, süren çalışmalar, Şef Kurulu ve motorun durumu](goruntu/ana-sayfa.webp)

## Gerekenler

- **Mac:** macOS 13 ya da daha yeni; Apple Silicon ya da Intel. Synesis yalnız macOS'ta çalışır.
- **Git:** `git --version` bir sürüm yazmalı. Yoksa Terminal'de `xcode-select --install`.
- **Claude Code:** Claude'un komut satırı aracı bilgisayarında kurulu olmalı; `claude --version` bir sürüm yazmalı. Kurulumu Claude Code'un belgelerinde anlatılıyor (docs.claude.com).
- **Claude aboneliği:** Claude Pro ya da Max. Synesis modelleri aboneliğinle çalıştırır. İstersen sonradan bir API anahtarı da bağlayabilirsin.
- **İsteğe bağlı, Docker Desktop:** projeleri ayrı bir kapta çalıştırmak için. Docker olmadan Synesis macOS'un kendi kum havuzunu kullanır.
- **Projenin kendi araçları:** Synesis projenin testlerini ve kontrollerini senin bilgisayarında koşar. Projen Node istiyorsa Node, Go istiyorsa Go kurulu olmalı.

## İndirme ve kurulum

1. <https://github.com/FHO41/synesis-surum/releases> sayfasında en yeni sürümü aç ve `Synesis-‹sürüm›.dmg`'yi indir.
2. DMG'yi aç ve Synesis'i yanındaki Uygulamalar klasörüne sürükle. Mac'te yönetici olmayan (Standart) bir hesaptaysan bunun yerine kendi Uygulamalar klasörünü kullan: Terminal'de `mkdir -p ~/Applications`, sonra Synesis'i Finder'da ev klasöründeki Applications'a sürükle. Ortak Uygulamalar klasörüne kopyalamak yönetici parolası ister ve oradaki Synesis kendini güncelleyemez.
3. Synesis'i aç. Uygulama Apple tarafından onaylıdır; macOS "internetten indirildi" diye bir kez sorar, Aç de.

## İlk açılış

Synesis iki parçadan oluşur: pencere (panel) ve arka planda çalışan motor. Pencere açılınca motoru kendisi başlatır. Pencereyi kapatmak motoru durdurmaz; çalışmaların sürer. Motoru da durdurmak için menü çubuğunda Synesis › "Motoru Durdur ve Çık".

Synesis'in bütün verisi senin bilgisayarında, `~/.synesis` klasöründe durur (ayrıntı: Verinin yeri).

## Claude hesabını bağlama

1. Terminal'de `claude setup-token` komutunu çalıştır. Tarayıcıda Claude hesabınla giriş yapıp izin verirsin.
2. Terminal `sk-ant-oat01-` ile başlayan bir satır yazar. Bu satırı kopyala.
3. Synesis'te **Bağlantılar**'a git. Anthropic kartında **Abonelik jetonu** alanına satırı yapıştır ve **Jetonu kaydet**'e bas.

Jeton bir yıl geçerlidir ve macOS'un Anahtar Zinciri'nde saklanır. Ekranda, kayıtlarda ve dosyalarda hiçbir zaman açık görünmez. Synesis Claude'u bu jetonla kendi klasöründe çalıştırır; senin `~/.claude` ayarlarına dokunmaz.

![Bağlantılar: Claude hesabı ve abonelik jetonu alanı](goruntu/baglantilar.webp)

## İlk proje

**Projeler** › **Proje ekle** altı adımlık bir sihirbaz açar:

1. **Depo:** bilgisayarındaki bir Git deposunun klasörü. Yolu yaz ya da **Gözat** ile seç, sonra **Depoyu ekle**. Klasör en az bir commit'i olan bir Git deposu olmalı. Yeni bir depo açıyorsan Terminal'de: `git init`, bir dosya ekle, `git add .`, `git commit -m ilk`. Git "Please tell me who you are" derse yazdığı iki `git config` komutunu çalıştır ve commit'i yinele.
2. **Kurul:** planı kaç şef yazsın. Solo tek şef; Pair (önerilen) iki şef, planları ayrı yazıp birbirini eleştirir; Triad üç şef.
3. **Ekip:** kodu yazan model (yazar) ve farkı bağımsız inceleyen model (denetçi). Varsayılanlar hazır gelir. Yalnız Claude bağlıysa kurul ve ekip yalnız Claude modellerinden kurulur; OpenAI'ı sonradan bağlarsan GPT'yi Şef Kurulu ve Ekip ekranlarından eklersin.
4. **Otonomi ve politika:** "Plan onayı, sonra otomatik" (planı sen onaylarsın, sonra Synesis yazar ve sınar), "Kritik kararlarda sor" ya da "Her fazda onay". Burada korumalı yolları da yazarsın (örneğin `migrations/**`): bu yollara dokunacak bir görev yazmadan önce senden onay ister.
5. **Kontroller:** projenin test, tip denetimi ve lint komutları.
6. **Özet:** **Kaydet ve projeye git**.

![Proje ekle sihirbazının ilk adımı: depo yolu](goruntu/proje-ekle.webp)

## İlk çalışma

1. **Yeni çalışma**'ya bas, projeyi seç ve isteğini yaz. Ne istediğini ve neyin değişmemesi gerektiğini açık yaz.
2. **Çalışmayı başlat**. Şef Kurulu isteği okur, depoya bakar ve bir plan yazar: görevler, dokunulacak dosyalar, kabul ölçütleri, riskler. Bu birkaç dakika sürer.
3. **Planı onayla.** Plan hazır olunca çalışma sol menüde "senden bekleyen" olarak görünür. Planı oku; uygunsa **Onayla**. Uygun değilse **Reddet**: çalışma iptal olur; isteğini düzeltip yeni bir çalışma başlatırsın.
4. **İzle.** **İzleme** ekranında görevleri, denemeleri ve yazarın canlı kaydını görürsün. Yazara not gönderebilirsin; not bir sonraki adımında ulaşır.
5. **İncele.** Yazar bitirince kontroller koşar ve denetçi kodu inceler. **Kod İnceleme** ekranında değişen dosyaları ve bulguları görürsün.
6. **Birleştir.** Synesis her çalışmada projenin hafızasını da günceller: deponun içindeki `.synesis/` klasörü (mimari özeti ve kalıcı kararlar). Bu yüzden isteğin "başka dosyaya dokunma" dese de değişen dosyalarda `.synesis/architecture.md` görebilirsin. **Rapor** ekranında ne yapıldığını, kontrollerin sonucunu ve maliyeti görürsün. Uygunsa **Ana dala birleştir** › **Birleştir**. Birleştirme yalnız yereldir. Beğenmezsen birleştirmeyi aynı yerden **Geri al**.

![Planlama Odası: iki şefin planı, ortak plan ve Onayla düğmesi](goruntu/plan-onayi.webp)

![İzleme: çalışmanın aşamaları ve görev grafiği](goruntu/izleme.webp)

![Kod İnceleme: değişen dosyalar, fark ve denetçinin bulgusu](goruntu/kod-inceleme.webp)

![Rapor: ana dala birleştirme kartı](goruntu/rapor.webp)

## Güncelleme ve önceki sürüme dönme

Synesis yeni bir sürüm çıktığında sol menüde **Yeni** gösterir. **Ayarlar** › **Sürüm ve güncelleme**'de notları okur ve **Güncelle**'ye basarsın. Synesis bir dakikadan kısa sürede kapanıp yeni sürümle açılır; önce veritabanının kopyasını alır. Yeni sürüm 90 saniye içinde açılmazsa kendiliğinden önceki sürüme döner.

Yeni sürümde bir sorun görürsen aynı yerde "‹önceki sürüm› sürümüne dön" düğmesi var. Ayrıntı ve uygulama hiç açılmazsa ne yapılacağı: [geri-donus.md](geri-donus.md).

![Ayarlar › Sürüm ve güncelleme](goruntu/surum.webp)

## Yedekler, otomatik yedek, dışa aktarma

**Yedekler** (Ayarlar › Yedekler): Synesis her güncellemeden ve her veritabanı değişikliğinden önce kaydının bir kopyasını alır. Bir kopyaya **Bu yedeğe dön** ile dönebilirsin. Bu yalnız Synesis'in kaydını değiştirir; depoların değişmez.

**Otomatik yedek** (aynı panel): Kapalı, Günde bir (varsayılan) ya da Her çalışmadan önce. Günlük kopyaların en yeni 7'si, çalışma öncesi kopyaların en yeni 10'u kalır. Bir kopya alınamazsa panelde kırmızı görünür, nedeniyle; çalışma yine başlar.

**Dışa aktar** (Ayarlar › Dışa aktar): bütün verin ya da tek bir proje, İndirilenler klasörüne tek bir zip olarak. İçinde veritabanının denetlenmiş bir kopyası, çalışma klasörleri, beceriler, `BENIOKU.txt` ve `manifest.json` var. Jetonlar ve modellerin oturum dosyaları hiçbir zaman girmez; metin dosyalarında anahtara benzeyen her şey maskelenir. İlk dışa aktarmada macOS İndirilenler'e erişim için izin ister: İzin Ver.

![Ayarlar › Yedekler ve otomatik yedek](goruntu/yedekler.webp)

![Ayarlar › Dışa aktar, tek proje seçili](goruntu/disa-aktar.webp)

## Verinin yeri

| Ne | Nerede |
|---|---|
| Synesis'in kaydı (projeler, çalışmalar, olaylar, ayarlar) | `~/.synesis/synesis.db` |
| Yedekler | `~/.synesis/yedek/` |
| Çalışma klasörleri (günlükler, çıktılar) | `~/.synesis/runs/` |
| Önceki iki sürüm | `~/.synesis/surumler/` |
| Motor günlüğü | `~/.synesis/engine.log` |
| Anahtarlar ve jetonlar | macOS Anahtar Zinciri, `synesis-` ile başlayan kayıtlar |
| Çalışmaların dalları | Her depoda `synesis/run-‹kimlik›` dalları ve `refs/synesis/` işaretleri |
| Projenin hafızası | Her deponun içinde `.synesis/`: mimari özeti (`architecture.md`), kalıcı kararlar (`decisions/`), kodlama kuralları |

Synesis veri silmez ve saklama süresi uygulamaz; kayıtlar birikir.

## Synesis'i kaldırma

Önce Dışa aktar ile verini bir zip'e al. Sonra [geri-donus.md](geri-donus.md)'nin 4. basamağını izle: uygulama, `~/.synesis`, Anahtar Zinciri kayıtları ve depolardaki Synesis dalları.

## Sorun olunca: hata raporu

**Kayıtlar** › **Hata raporu hazırla**. Bir çalışma seçersin ya da seçmezsin. Rapor sürüm bilgisini, motor günlüğünün son 2.000 satırını, çalışmanın olaylarını, işlerini (istem ve cevaplar olmadan) ve kapı sonuçlarını taşır. Anahtarlar her zaman maskelenir; istersen dosya yollarını, adresleri ve proje adını da maskeleyebilirsin. Dosya `~/Downloads/synesis-hata-‹tarih›.zip` olarak yazılır. Onu sorunu bildirdiğin yere ekle.

Bilinen sınırlar: [bilinen-sinirlar.md](bilinen-sinirlar.md).
