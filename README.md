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

UcuzToken, yapay zekâ modellerine tek hesaptan erişmenizi sağlayan bir API geçididir. Claude Code, Codex CLI ve Cursor gibi alıştığınız araçlarla çalışır; yalnızca adresi ve anahtarı değiştirirsiniz.

**İçindekiler:** [Hızlı başlangıç](#hızlı-başlangıç) · [Bağlantı bilgileri](#bağlantı-bilgileri) · [Araç kurulumu](#araç-kurulumu) · [Gruplar ve modeller](#gruplar-ve-modeller) · [Fiyatlandırma](#fiyatlandırma) · [Sorun giderme](#sorun-giderme) · [Sık sorulanlar](#sık-sorulan-sorular) · [Destek](#destek)

## Hızlı başlangıç

1. **Hesap açın:** [ucuztoken.com/register](https://ucuztoken.com/register), ücretsizdir.
2. **Bakiye yükleyin:** [Fiyatlar](https://ucuztoken.com/#fiyat) bölümünden paket seçip WhatsApp üzerinden TL ile ödeyin. Bakiye ortalama 10 dakikada hesabınıza geçer.
3. **Anahtar oluşturun:** Panelde **API Anahtarları → Anahtar oluştur** deyin ve bir grup seçin. Claude için *Claude Kiro*, GPT için *Codex Pro* ile başlayabilirsiniz.
4. **Deneyin:** Aşağıdaki istek anahtarınızı kontrol eder ve bakiye harcamaz.

```bash
curl https://api.ucuztoken.com/v1/models -H "Authorization: Bearer sk-ANAHTARINIZ"
```

Model listesi geldiyse anahtarınız hazır demektir.

## Bağlantı bilgileri

| Kullanım | Base URL | Kimlik doğrulama |
|---|---|---|
| Anthropic uyumlu (Claude Code, Anthropic SDK) | `https://api.ucuztoken.com` | `x-api-key: sk-...` veya `ANTHROPIC_AUTH_TOKEN` |
| OpenAI uyumlu (Cursor, OpenAI SDK, çoğu araç) | `https://api.ucuztoken.com/v1` | `Authorization: Bearer sk-...` |
| Codex CLI | `https://api.ucuztoken.com` (`wire_api = "responses"`) | `~/.codex/auth.json` |

> [!IMPORTANT]
> Claude Code ve Anthropic SDK'da adresin sonuna `/v1` eklemeyin; bu yolu kendileri ekler. OpenAI uyumlu araçlarda ise `/v1` gerekir.

## Araç kurulumu

Windows, macOS ve Linux için adım adım rehberler:

| Araç | Rehber |
|---|---|
| Claude Code (VS Code uzantısı dahil) | [ucuztoken.com/rehber/claude-code](https://ucuztoken.com/rehber/claude-code) |
| Codex CLI | [ucuztoken.com/rehber/codex-cli](https://ucuztoken.com/rehber/codex-cli) |
| Cursor | [ucuztoken.com/rehber/cursor](https://ucuztoken.com/rehber/cursor) |
| Diğer araçlar (Antigravity, Windsurf, Zed, JetBrains…) | [ucuztoken.com/rehber](https://ucuztoken.com/rehber#diger) |
| Bakiyeyi uzun kullanma | [ucuztoken.com/rehber/tasarruf](https://ucuztoken.com/rehber/tasarruf) |

Claude Code için kısa yol, `~/.claude/settings.json` (Windows: `%USERPROFILE%\.claude\settings.json`):

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.ucuztoken.com",
    "ANTHROPIC_AUTH_TOKEN": "sk-ANAHTARINIZ",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  }
}
```

Kendi uygulamanız için Python, Node.js ve curl örnekleri: [EXAMPLES.md](EXAMPLES.md)

## Gruplar ve modeller

Her anahtar bir gruba bağlıdır. Grup, anahtarın hangi modelleri açtığını ve bakiyenizin ne hızda düştüğünü belirler. Birden fazla model ailesi kullanacaksanız her biri için ayrı anahtar oluşturun; hepsi aynı bakiyeden harcar.

| Grup | Sağlayıcı | Modeller | Katsayı |
|---|---|---|---|
| Claude Kiro | Anthropic | Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5 | 1,3x |
| Codex Pro | OpenAI | GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Sol, GPT-6 Astra | 1,5x |
| Grok Build | xAI | Grok 4.7, 4.6, 4.5, Grok Build 0.1 | 1,95x |
| Deepseek | DeepSeek | DeepSeek V4 Pro | 3x |
| GLM | Zhipu | GLM-5.3, GLM-5.3 Flash | 4x |
| Minimax | MiniMax | MiniMax M3 | 4x |
| Kimi Code | Moonshot AI | Kimi K3.1 Pro | 4x |
| Claude MAX Resmi Plan | Anthropic | Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5 | 13x |

Modeller zamanla güncellenir. Tüm modeller ve 1 milyon token fiyatları: [ucuztoken.com/modeller](https://ucuztoken.com/modeller). Anahtarınızın açtığı kesin liste için `GET /v1/models` isteği atın.

## Fiyatlandırma

Paketler tek seferliktir, abonelik yoktur:

| Paket | Fiyat | Yüklenen bakiye | Claude Kiro ile yaklaşık kullanım |
|---|---|---|---|
| Başlangıç | 250 TL | 100 $ | 77 $ |
| Bireysel | 450 TL | 200 $ | 154 $ |
| Üretici | 650 TL | 300 $ | 231 $ |
| Profesyonel | 700 TL | 400 $ | 308 $ |
| Ekip | 850 TL | 500 $ | 385 $ |
| Kurumsal | 1.700 TL | 1000 $ | 769 $ |

Her istek, modelin **API liste fiyatı × grup katsayısı** kadar bakiyeden düşer. Örneğin liste fiyatı 1 $ tutan bir istek Claude Kiro grubunda bakiyenizden 1,30 $ düşürür. Önbellekten okunan girdi tokenları normal girdiden belirgin biçimde ucuzdur; oran modele göre değişir.

Her isteğin modelini, token sayısını ve düşen tutarı panelin **Kullanım** sayfasında görürsünüz. Güncel paketler ve katsayılar: [ucuztoken.com/#fiyat](https://ucuztoken.com/#fiyat)

## Sorun giderme

| Belirti | Olası neden | Çözüm |
|---|---|---|
| `401` | Anahtar eksik veya yanlış kopyalanmış | Anahtarı panelden yeniden kopyalayın; başında `sk-` olmalı |
| `403` ve `INSUFFICIENT_BALANCE` | Bakiye bitmiş | Bakiye yükleyin |
| `403` (diğer) | Model, anahtarınızın grubunda yok | Doğru grupla yeni bir anahtar oluşturun |
| `404` | Adres yanlış | `/v1` kuralını [bağlantı bilgilerinden](#bağlantı-bilgileri) kontrol edin |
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
Aracınızdaki adresi ve anahtarı silmeniz yeter, eski ayarınıza dönersiniz.

## Destek

- WhatsApp: [wa.me/905398920930](https://wa.me/905398920930)
- E-posta: ucuztoken@gmail.com
- Dokümanda hata mı gördünüz? [Katkı rehberine](CONTRIBUTING.md) bakın.

> [!WARNING]
> Destek yazarken veya hata bildirirken API anahtarınızı asla paylaşmayın.

---

<sub>UcuzToken bağımsız bir hizmettir; Anthropic, OpenAI, Google veya diğer model sağlayıcılarıyla bağlantılı değildir. © 2026 UcuzToken</sub>
