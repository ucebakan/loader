# loader - ucebakan

Windows x64 için **1.3.16-public.1 önsürümü**. Güncel ikili paket [GitHub Releases](https://github.com/ucebakan/loader/releases/tag/v1.3.16-public.1) üzerinden dağıtılır.

**Fiziksel disk üzerinde canlı sürücü kabulü henüz tamamlanmadı.** Çevrimdışı testler ve salt okunur metadata kontrolü, fiziksel sürücü kurulumunun başarısı olarak sunulmaz.

## İndirme ve çalıştırma

1. `loader-ucebakan-1.3.16-public.1.zip` dosyasını indirip tamamını bir klasöre çıkarın.
2. `loader - ucebakan.exe`, `AMIDEWIN` ve `DiskSession` klasörlerini birlikte tutun. Tek EXE, tam paket değildir.
3. Loader'ı açın; Windows yönetici onayı ister. Disk işlemlerini **Disk Serial…** penceresinden yönetin.
4. Dosyaları yayımlanan `SHA256SUMS.txt` ile doğrulayabilirsiniz.

## Uyarılar ve yerel profiller

Uygulama içi onaylar Loader'ın koyu temasıyla gösterilir. Hassas işlem onaylarında varsayılan odak **Vazgeç** üzerindedir; kapatma veya Escape onay vermez. Normal açılışta ilk Disk Serial kurulumunun ardından Windows'un yeniden başlatılması gerektiğini açıklayan bilgilendirme görünür; bu pencere kurulum veya reboot başlatmaz. Dil bu sürümde değiştirilmedi.

`profiles/` altındaki TXT profillerin yanında, EXE ile aynı klasördeki geçerli Loader TXT profilleri de listelenir. Kaynak dosyalar okunurken taşınmaz veya yeniden yazılmaz; eşdeğer kopyalar tek görünür, aynı kimlikte çelişkili içerik hata verir. Yeni kayıtlar `profiles/` içine kaydedilir. Güncelleyici bu dosyaları yönetilen paket listesine almaz.

Paket masaüstündeki `LOADER-UCEBAKAN` gibi başka bir klasörde de kullanılabilir. Tam paketi ve profilleri birlikte tutun, bundan sonra o klasörün EXE'sini açın; güncelleme hedefi açılan EXE'nin bulunduğu klasördür.

## Disk Serial kapsamı

- Windows 11 x64 ve **etkin TESTSIGNING** gerekir. Kapalıysa Disk Serial penceresindeki düğme yönetici yetkisi ve ayrı onayla yalnız mevcut Windows açılış kaydında TESTSIGNING açma isteği gönderir. Normal Windows yeniden başlatması gerekir; bekleyen ayar etkin kabul edilmez. Zaten yönetici olarak çalışan Loader her tıklamada yeni UAC açmaz. Secure Boot isteği engellerse hata gösterilir; Secure Boot, HVCI ve BitLocker otomatik değiştirilmez. Başka Code Integrity politikaları yüklemeyi engelleyebilir.
- Ortak public test sertifikası ilk kurulum onayında, eksikse Windows güven depolarına eklenir. Özel imzalama anahtarı dağıtılmaz.
- Desteklenen alt küme, özgün seri alanı ve doğrulanabilir aygıt kimliği olan SATA/NVMe Windows sistem diskidir. Her depolama denetleyicisi/disk için uyumluluk garantisi yoktur.
- İlk sürücü kurulumu ve hedefe bağlama normal yeniden başlatma ister. Sonraki açılışlarda sürücü pasiftir; alternatif seri yalnız kullanıcı **Seriyi uygula** dediğinde bu oturum için etkinleşir.
- Kayıtlı kurulum varsa ilk kurulum alanı gizlenir; Loader güncellemesi tekrar sürücü kurdurmaz. Kurulum kaydı okunamıyorsa yeni kurulum engellenir. Güncelleyici değişen sürücü paketini otomatik devreye almaz.
- Değişen alan standart Windows `StorageDeviceProperty` seri cevabıdır. Disk firmware'i, ATA/NVMe Identify, GPT ve birim serisi bu işlemle değiştirilmez. Bazı üretici araçları özgün seriyi gösterebilir.
- Normal yeniden başlatmada özgün seri döner. Pasif sürücü/servis/filtre kaydı, kaldırma akışı tamamlanana kadar kalır.
- Diskin WDF suspend güç geçişinde geçici seri sunumu temizlenir, resume otomatik yeniden uygulamaz. Ekranın sönmesi tek başına böyle bir geçiş değildir. Gerçek cihazdaki S3/S0/S4 uyku kabulü bu paket için doğrulanmış değildir.
- Envanter `PrototypeOwnedResources/v1` kapsamındadır: prototipin kendi bağlantıları, servisi ve paketi denetlenir. İlgisiz private DriverDatabase metadata'sı taranmaz; yabancı filtreler korunur. Beklenmeyen kendi bağlantısında işlem durur.
- Kaldırma gerektiğinde normal yeniden başlatma sonrasında aynı pencereden sürdürülür. Geri yükleme noktası kişisel dosya yedeğinin yerini tutmaz.

## Public paket farkları

Bu paket kişisel profilleri, cihazdan toplanmış tanı geçmişini, debug sembollerini ve yerel ağ kartına özel geçmiş uyumluluk kanıtını içermez. Yerel kanıtın çıkarılması MAC yetki kapsamını genişletmez.

İmzalı sürücünün PE hata ayıklama kaydındaki derleme yolu referansı korunur; ayrı PDB dosyası paylaşılmaz. Eski, başarısız olduğu bilinen ağ sürücüsü/donanım birleşimleri public varyantta da konservatif olarak reddedilir.

AMIDEWIN 5.27.0003; EXE, iki yardımcı SYS, manifest ve özgün yardım/versiyon kanıtlarıyla dahildir. Paket doğrulaması ve cihaz uyumluluk kapıları korunur; paketin bulunması her firmware'de yazma desteği olduğu anlamına gelmez. Eksik/geçersiz AMIDEWIN paketi, firmware hedefi bulunan genel Change işlemini diğer yazıcılar başlamadan durdurur. Disk Serial bileşeni AMIDEWIN'den bağımsızdır.

## Güncellemeler

Bu sürümden itibaren Loader açılışta public GitHub yayınlarını kontrol eder. **Güncellemeler…** penceresinde onay verildiğinde tam ZIP indirilir ve yayın manifesti/SHA-256 değerleri doğrulanır. Loader kapandıktan sonra mevcut dosyaların yedeği alınarak paket değiştirilir; `profiles/` ve yerel işlem kayıtları korunur. Yeni sürümü tekrar normal EXE yolundan açın. İşlem sürücü kurmaz, seri uygulamaz, bilgisayarı yeniden başlatmaz veya güvenlik ayarlarını değiştirmez.

Önceki sürümlerde güncelleyici bulunmadığından ilk geçişte bu ZIP bir kez elle indirilmelidir. İnternet/GitHub erişimi veya kurulum klasörüne yazma izni yoksa mevcut sürüm korunur ve engel gösterilir. Yardımcı, Loader'ın ayrı bir çalışma modudur; PowerShell çalıştırma politikasını değiştirmez. Güncelleme doğrulaması GitHub HTTPS yayınına güvenir; bu işlem Microsoft kod imzası değildir. Pasif disk sürücüsü kuruluysa değişen sürücü paketi otomatik devreye alınmaz.

Normal dosya kopyalama hataları geri alınır. İşlemin zorla sonlandırılması veya elektrik kesintisinde otomatik kurtarma garantisi yoktur; yedek ve işlem günlüğü korunur, yarım işlem görülürse sonraki güncelleme durdurulur. Yönetici yetkili gerçek cihaz güncellemesi henüz canlı kabulden geçmemiştir.

## Doğrulama sınırı

Prototipin kapsam/sahiplik ve Loader/sertifika akışı için 180 çevrimdışı kontrol ile salt okunur metadata kontrolü geçmiştir. Public derleme ayrıca gömülü kişisel kimliklerin bulunmaması ve yerel kanıt kapısının devre dışı kalması açısından denetlenir. Yeni fiziksel kurulum, seri uygulama, yeniden başlatma ve kaldırma kabulü **NOT TESTED** durumundadır.
