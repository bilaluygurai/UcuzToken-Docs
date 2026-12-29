<p align="center">
  <a href="https://ucuztoken.com"><img src="assets/ucuztoken.svg" width="88" height="88" alt="UcuzToken"></a>
</p>

<h1 align="center">UcuzToken Dokümantasyonu</h1>

<p align="center">
  Claude, GPT, Grok ve daha fazlasına Türkiye'den uygun fiyatlı API erişimi.<br>
  TL ile ödeme · abonelik yok · bakiye süresiz
</p>

<p align="center">
  <a href="https://ucuztoken.com/register"><b>Hesap aç</b></a> ·
  <a href="https://ucuztoken.com/rehber"><b>Kurulum rehberleri</b></a> ·
  <a href="API.md"><b>API referansı</b></a> ·
  <a href="EXAMPLES.md"><b>Kod örnekleri</b></a> ·
  <a href="README.en.md"><b>English</b></a>
</p>

---

UcuzToken, yapay zekâ modellerine tek hesaptan erişmenizi sağlayan bir API geçididir. Claude Code, Codex CLI ve Cursor gibi alıştığınız araçlarla çalışır. Claude Code ve Codex'i ücretsiz CC Switch programıyla panelden tek tıkla bağlarsınız.

**İçindekiler:** [Hızlı başlangıç](#hızlı-başlangıç) · [CC Switch ile kurulum](#cc-switch-ile-kurulum) · [Elle kurulum](#elle-kurulum) · [Rehberler](#rehberler) · [Bağlantı bilgileri](#bağlantı-bilgileri) · [Modeller ve fiyatları](#modeller-ve-fiyatları) · [Paketler](#paketler) · [Sorun giderme](#sorun-giderme) · [Sık sorulanlar](#sık-sorulan-sorular) · [Destek](#destek)

## Hızlı başlangıç

1. **Hesap açın:** [ucuztoken.com/register](https://ucuztoken.com/register), ücretsizdir.
2. **Bakiye yükleyin:** [Fiyatlar](https://ucuztoken.com/#fiyat) bölümünden paket seçip WhatsApp üzerinden TL ile ödeyin. Bakiye ortalama 10 dakikada hesabınıza geçer.
3. **Anahtar oluşturun:** Panelde **API anahtarları** sayfasını açın, **API anahtarı oluştur** deyin ve bir grup seçin. Claude için *Claude Kiro*, GPT için *Codex Pro* ile başlayabilirsiniz.
4. **Aracınızı bağlayın:** Claude Code ve Codex için aşağıdaki CC Switch adımlarını izleyin.

## CC Switch ile kurulum

[CC Switch](https://github.com/farion1231/cc-switch/releases/latest), Claude Code ve Codex gibi araçların hangi adrese ve anahtara bağlanacağını tek pencereden ayarlayan ücretsiz, açık kaynak bir masaüstü programıdır. Komut yazmanız ya da ayar dosyası düzenlemeniz gerekmez.

**1. CC Switch'i kurun.** [Resmi indirme sayfasından](https://github.com/farion1231/cc-switch/releases/latest) işletim sisteminize uygun dosyayı indirin ve programı bir kez açın.

| Sistem | Dosya |
|---|---|
| Windows 10/11 | Adı `Windows.msi` ile biten dosya |
| macOS 12 ve üstü | `macOS.dmg` dosyası veya `brew install --cask cc-switch` |
| Linux | `.deb`, `.rpm` veya `.AppImage` |

**2. Claude Code'u veya Codex'i kurun.** CC Switch'te sol alttaki **Uygulamalar** sayfasını açın, aracın yanındaki **Yükle** düğmesine basın. Zaten kuruluysa bu adımı atlayın.

**3. UcuzToken'ı ekleyin.** Panelin ana sayfasındaki **Aracınızı bağlayın** kartında aracınızı ve anahtarınızı seçip **CC Switch'e ekle** düğmesine basın. Açılan pencerede adresin `https://api.ucuztoken.com` olduğunu görün, **İçe aktar** deyin. Anahtarınız kendiliğinden dolar.

<p align="center">
  <img src="assets/panel-bagla-claude.webp" width="270" alt="Paneldeki Aracınızı bağlayın kartı ve CC Switch'e ekle düğmesi">
  &nbsp;&nbsp;
  <img src="assets/ccs-onay-claude.webp" width="400" alt="CC Switch'in içe aktarma penceresi">
</p>

**4. Kontrol edin.** Listede UcuzToken'ın yanında **Kullanımda** yazmalı. Yeni bir terminal açıp `claude` ya da `codex` yazın ve kısa bir şey sorun. İsteği panelin **Kullanım** sayfasında görürsünüz.

<p align="center"><img src="assets/ccs-liste-claude.webp" width="760" alt="CC Switch'te Claude Code sayfası: UcuzToken satırında Kullanımda yazıyor"></p>

Resmi hesabınıza dönmek için CC Switch'te onun satırındaki üçgen düğmeye basın; mevcut ayarlarınız silinmez.

> [!NOTE]
> CC Switch'i UcuzToken yapmadı, bağımsız bir programdır. Yalnızca yukarıdaki sayfadan veya resmi sitesi [ccswitch.io](https://ccswitch.io) üzerinden indirin.

## Elle kurulum

CC Switch kullanmak istemezseniz ayarı kendiniz yazabilirsiniz. Dosyalar zaten varsa önce yedeğini alın.

<details>
<summary><b>Claude Code</b></summary>

`~/.claude/settings.json` (Windows: `%USERPROFILE%\.claude\settings.json`). Dosyada başka ayarlar varsa silmeyin, yalnızca `"env"` bölümünü ekleyin:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.ucuztoken.com",
    "ANTHROPIC_AUTH_TOKEN": "sk-ANAHTARINIZ"
  }
}
```

</details>

<details>
<summary><b>Codex CLI</b></summary>

`~/.codex/config.toml` (Windows: `%USERPROFILE%\.codex\config.toml`):

```toml
model_provider = "OpenAI"
model = "gpt-6.2-sol"
model_reasoning_effort = "high"

[model_providers.OpenAI]
name = "OpenAI"
base_url = "https://api.ucuztoken.com"
wire_api = "responses"
requires_openai_auth = true
```

`~/.codex/auth.json`:

```json
{ "OPENAI_API_KEY": "sk-ANAHTARINIZ" }
```

</details>

<details>
<summary><b>Cursor (yeni adı Grok Build)</b></summary>

Cursor CC Switch'ten değil, kendi ayarlarından bağlanır. Ayarlarda **Models → API Keys** bölümünü açın:

1. **OpenAI API Key** kutusuna *Codex Pro* grubundaki anahtarınızı yapıştırın.
2. **Override OpenAI Base URL** seçeneğini açıp `https://api.ucuztoken.com/v1` yazın.
3. **Add Custom Model** ile `gpt-6.2-sol` ekleyin ve sohbette bu modeli seçin.

Burada yalnızca GPT modelleri çalışır ve Cursor'ın ücretli bir planı gerekebilir. Claude için Claude Code'u kullanın.

</details>

## Rehberler

Resimli, adım adım rehberler:

| Araç | Rehber |
|---|---|
| Claude Code (VS Code uzantısı dahil) | [ucuztoken.com/rehber/claude-code](https://ucuztoken.com/rehber/claude-code) |
| Codex CLI | [ucuztoken.com/rehber/codex-cli](https://ucuztoken.com/rehber/codex-cli) |
| Cursor | [ucuztoken.com/rehber/cursor](https://ucuztoken.com/rehber/cursor) |
| Diğer araçlar (Antigravity, Windsurf, Zed, JetBrains…) | [ucuztoken.com/rehber](https://ucuztoken.com/rehber#diger) |
| Bakiyeyi uzun kullanma | [ucuztoken.com/rehber/tasarruf](https://ucuztoken.com/rehber/tasarruf) |

Kendi uygulamanız için Python, Node.js ve curl örnekleri: [EXAMPLES.md](EXAMPLES.md)

## Bağlantı bilgileri

| Kullanım | Base URL | Kimlik doğrulama |
|---|---|---|
| Anthropic uyumlu (Claude Code, Anthropic SDK) | `https://api.ucuztoken.com` | `x-api-key: sk-...` veya `ANTHROPIC_AUTH_TOKEN` |
| OpenAI uyumlu (Cursor, OpenAI SDK, çoğu araç) | `https://api.ucuztoken.com/v1` | `Authorization: Bearer sk-...` |
| Codex CLI | `https://api.ucuztoken.com` (`wire_api = "responses"`) | `~/.codex/auth.json` |

> [!IMPORTANT]
> Claude Code ve Anthropic SDK'da adresin sonuna `/v1` eklemeyin; bu yolu kendileri ekler. OpenAI uyumlu araçlarda ise `/v1` gerekir.

Anahtarınızı kontrol etmek için (bakiye harcamaz):

```bash
curl https://api.ucuztoken.com/v1/models -H "Authorization: Bearer sk-ANAHTARINIZ"
```

Model listesi geldiyse anahtarınız hazır demektir.

## Modeller ve fiyatları

Bakiyenizden, yazdığınız (giriş) ve aldığınız (çıkış) her token için ücret düşer. Sık kullanılan modellerde **100 bin token** için bakiyenizden düşen tutar:

| Model | Model kimliği | Anahtar grubu | Giriş | Çıkış |
|---|---|---|---|---|
| Fable 5.2 | `claude-fable-5-2` | Claude Kiro | 1,04 $ | 5,20 $ |
| Opus 5.5 | `claude-opus-5-5` | Claude Kiro | 0,52 $ | 2,60 $ |
| Sonnet 5.5 | `claude-sonnet-5-5` | Claude Kiro | 0,26 $ | 1,30 $ |
| Haiku 4.5 | `claude-haiku-4-5` | Claude Kiro | 0,13 $ | 0,65 $ |
| GPT-6.2 Astra | `gpt-6.2-astra` | Codex Pro | 1,20 $ | 6,00 $ |
| GPT-6.2 Sol | `gpt-6.2-sol` | Codex Pro | 0,30 $ | 1,50 $ |
| GPT-6.1 Sol | `gpt-6.1-sol` | Codex Pro | 0,30 $ | 1,50 $ |
| Grok 4.7 | `grok-4.7` | Grok Build | 0,39 $ | 1,17 $ |
| DeepSeek V4 Pro | `deepseek-v4-pro` | Deepseek | 0,40 $ | 1,19 $ |
| GLM-5.3 | `glm-5.3` | GLM | 0,56 $ | 1,76 $ |
| MiniMax M3 | `minimax-m3` | Minimax | 0,12 $ | 0,48 $ |
| Kimi K3.1 Pro | `kimi-k3.1-pro` | Kimi Code | 0,80 $ | 4,00 $ |
| Opus 5.5 | `claude-opus-5-5` | Claude MAX Resmi Plan | 5,20 $ | 26,00 $ |

100 bin yalnızca fiyat ölçüsüdür, sınır değildir; 1 milyon token bunun 10 katıdır. Önbellekten okunan girdi çok daha ucuzdur. Çok uzun isteklerde fiyat artabilir. Fiyatlar 28 Aralık 2026 tarihlidir; bütün modeller, sınırları ve güncel fiyatlar: [ucuztoken.com/modeller](https://ucuztoken.com/modeller)

**Anahtar grubu ne demek?** Her anahtar bir gruba bağlıdır; grup, anahtarın hangi modelleri açtığını ve fiyatı belirler. Birden fazla model ailesi kullanacaksanız her biri için ayrı anahtar oluşturun, hepsi aynı bakiyeden harcar.

## Paketler

Paketler tek seferliktir, abonelik yoktur, bakiyenin süresi dolmaz:

| Paket | Fiyat | Yüklenen bakiye | İlk yüklemede hediye |
|---|---|---|---|
| Başlangıç | 250 TL | 100 $ | +10 $ |
| Bireysel | 450 TL | 200 $ | +20 $ |
| Üretici | 650 TL | 300 $ | +30 $ |
| Profesyonel | 700 TL | 400 $ | +40 $ |
| Ekip | 850 TL | 500 $ | +50 $ |
| Kurumsal | 1.700 TL | 1.000 $ | +100 $ |

**Örnek:** 100 $ bakiyeniz var. Claude Kiro grubunda Opus 5.5'e 100 bin token yazdınız (0,52 $), 100 bin token yanıt aldınız (2,60 $). Geriye 96,88 $ kalır.

Her isteğin modelini, token sayısını ve düşen tutarı panelin **Kullanım** sayfasında görürsünüz. Güncel paketler: [ucuztoken.com/#fiyat](https://ucuztoken.com/#fiyat) · [Kullanım koşulları](https://ucuztoken.com/yasal/kosullar) · [İptal ve iade](https://ucuztoken.com/yasal/iade)

## Sorun giderme

| Belirti | Olası neden | Çözüm |
|---|---|---|
| `401` | Anahtar eksik veya yanlış kopyalanmış | Anahtarı panelden yeniden kopyalayın; başında `sk-` olmalı |
| `403` ve `INSUFFICIENT_BALANCE` | Bakiye bitmiş | Bakiye yükleyin |
| `403` (diğer) | Model, anahtarınızın grubunda yok | Doğru grupla yeni bir anahtar oluşturun |
| `404` | Adres yanlış | `/v1` kuralını [bağlantı bilgilerinden](#bağlantı-bilgileri) kontrol edin |
| **CC Switch'e ekle** düğmesi bir şey yapmıyor | CC Switch kurulu değil veya tarayıcı izni reddedildi | CC Switch'i bir kez açın, sayfayı yenileyip yeniden deneyin |
| Ayarı değiştirdim ama eskisi çalışıyor | Araç eski ayarı tutuyor | Terminali veya uygulamayı tamamen kapatıp açın |

Bütün hata kodları: [API.md](API.md#hatalar)

## Sık sorulan sorular

**Kaç API anahtarı oluşturabilirim?**<br>
İstediğiniz kadar. Tüm anahtarlar aynı bakiyeyi kullanır, her anahtar bir gruba bağlıdır.

**Bakiyem ne kadar dayanır?**<br>
Kullandığınız modele ve gruba bağlıdır. Panelin ana sayfası, son günlerdeki kullanımınıza göre tahmini süreyi gösterir.

**Bakiyenin süresi dolar mı?**<br>
Hayır, bakiye süresizdir.

**Vazgeçersem ne olur?**<br>
CC Switch'te resmi hesabınıza tek tıkla dönersiniz. Ayarı elle yaptıysanız eklediğiniz satırları silmeniz yeter.

## Destek

- WhatsApp: [wa.me/905398920930](https://wa.me/905398920930)
- E-posta: ucuztoken@gmail.com
- [Satıcı bilgileri](https://ucuztoken.com/yasal/satici)
- Dokümanda hata mı gördünüz? [Katkı rehberine](CONTRIBUTING.md) bakın.

> [!WARNING]
> Destek yazarken veya hata bildirirken API anahtarınızı asla paylaşmayın.

---

<sub>UcuzToken bağımsız bir hizmettir; Anthropic, OpenAI, Google veya diğer model sağlayıcılarıyla bağlantılı değildir. © 2026 UcuzToken</sub>
