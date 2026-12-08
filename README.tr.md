# MCP4Unreal Desteği

Bu, MCP4Unreal için resmi herkese açık destek deposudur.

**Diller:** [English](README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [简体中文](README.zh-Hans.md)

Desteklenen: Windows x64 üzerinde Unreal Engine 5.8 için MCP4Unreal 1.0.1, yalnızca düzenleyici. Diğer motor sürümleri, diğer platformlar ve paketlenmiş oyunlar desteklenmez.

## Belgeler

Bu depo kılavuzları barındırmaz. Belgeler eklentinin içinde, `Docs` klasöründe gelir: `Engine\Plugins\Marketplace\<MCP4Unreal>\Docs` (Fab) / `<Project>\Plugins\MCP4Unreal\Docs`.

- `INSTALLATION.md`: gereksinimler, eklentinin kurulması ve etkinleştirilmesi, düzenleyici uç noktası, STDIO köprüsü, kurulumun doğrulanması, yükseltme ve kaldırma.
- `QUICK_START.md`: ilk çağrılarınız: sağlık denetimi, araçları ve aktörleri listeleme, bir değişikliği önizleme ve bir demo iş akışını çalıştırma.
- `CLIENT_SETUP.md`: bir MCP istemcisini Streamable HTTP veya STDIO ile bağlama, kimlik doğrulama belirteci, istemci şablonları, doğrulama ve yaygın bağlantı hataları.
- `COMPATIBILITY.md`: desteklenen motor ve platform, kapsanan aktarımlar ve istemciler ile isteğe bağlı modüllere ilişkin notlar.
- `LIMITATIONS.md`: 1.0.1 sürümünün neleri kapsamadığı ve her araç alanının kapsamı.
- `SECURITY.md`: eklentinin güvenlik kılavuzu: kimlik doğrulama belirteci, yalnızca loopback varsayılanı, hız sınırları, Python çalıştırma, onay kapıları ve destek raporlarının gizliliği.
- `TROUBLESHOOTING.md`: yaygın belirtiler, nedenleri ve çözümleri ile bir destek paketinin nasıl dışa aktarılacağı.
- `EXAMPLES.md`: eklentiyle birlikte gelen araçları kullanan ayrıntılı örnekler.

## Sorun bildirmeden önce

1. MCP4Unreal ve Unreal Engine sürümlerini doğrulayın.
2. Mevcut sorunları arayın ve sorunu mümkün olan en az adımla yeniden üretin.
3. [Hata bildirimi](../../issues/new?template=bug_report.yml&language=T%C3%BCrk%C3%A7e) veya [özellik isteği](../../issues/new?template=feature_request.yml&language=T%C3%BCrk%C3%A7e) formunu kullanın.
4. Türkçe yazabilirsiniz; İngilizce çeviri gerekmez.

Unreal Editor’da **GitHub sorununu aç** eylemi (Düzenleyici Tercihleri içinde MCP4Unreal altında, MCP sağlığı hızlı işlemlerinde ve çökmeden sonra gösterilen iletişim kutusunda) onayınızdan sonra hata bildirimi formunu tarayıcınızda açar. Dili, MCP4Unreal sürümünü, Unreal Engine sürümünü, Windows sürümünü ve bir özeti önceden doldurur. Bu alanları kontrol edin ve geri kalanını ekleyin. Hiçbir şey otomatik olarak gönderilmez.

## Eklenecek bilgiler

- MCP4Unreal sürümü ile Unreal Engine sürümü veya derlemesi.
- Windows sürümü, kullandığınız MCP istemcisi ve bağlantı biçimi (Streamable HTTP veya STDIO).
- Biliyorsanız aracın tam adı.
- Açık yeniden üretme adımları, beklenen sonuç ve gerçekleşen sonuç.
- Başarısız bir çağrının `possibly_applied` bildirip bildirmediği.
- Araç yanıtındaki hata kodu ve hata iletisi ile gönderdiğiniz istek parametreleri (önce belirteçleri, özel yolları ve özel adları kaldırın).
- Yanıtın `truncated` veya bir ret içerip içermediği.
- Yalnızca gerektiğinde kısa ve hassas bilgilerden arındırılmış bir günlük bölümü.
- İsteğe bağlı: temizlenmiş yerel bir destek paketi. MCP istemcinizde `diagnostics.preview_support_bundle` komutunu çalıştırıp sonucu inceleyin, ardından `diagnostics.export_support_bundle {"confirm_mutation": true}` komutunu çalıştırın. Zip dosyası projenizdeki `Saved/MCP4Unreal/SupportBundles` klasörüne yazılır. İncelediğiniz bir paketi eklerseniz `bundle_id` değerini belirtin.

## Verilerinizi koruyun

Kimlik doğrulama belirteçlerini, özel istemleri, yayımlanmamış proje bilgilerini, kimlik bilgilerini, özel uç noktaları, mutlak yolları, minidump dosyalarını veya incelenmemiş destek paketlerini yayımlamayın. MCP4Unreal otomatik olarak GitHub sorunu oluşturmamalı veya paket yüklememelidir. Göndermeden önce önceden doldurulmuş metni ve ekleri inceleyin.

Güvenlik açıkları için herkese açık sorun açmak yerine [SECURITY.md](SECURITY.md) belgesini izleyin.
