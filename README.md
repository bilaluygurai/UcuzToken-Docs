# UcuzToken Dokümantasyonu

[![Website](https://img.shields.io/badge/site-ucuztoken.com-2563EB)](https://ucuztoken.com)
[![Rehberler](https://img.shields.io/badge/rehberler-ucuztoken.com%2Frehber-2563EB)](https://ucuztoken.com/rehber)

**Claude, GPT, Gemini ve daha fazlasına Türkiye'den tek API anahtarıyla, resmi fiyatın çok altında erişim.**
TL ile ödeme, abonelik yok, bakiye süresiz.

[Türkçe](#türkçe) · [English](#english)

---

## Türkçe

### UcuzToken nedir?

UcuzToken, yapay zekâ modellerine tek bir API anahtarıyla erişmenizi sağlayan bir API geçididir. Claude Code, Codex CLI, Cursor ve VS Code gibi alıştığınız araçlarla çalışır; kodunuzda sadece adresi ve anahtarı değiştirmeniz yeterlidir.

- **Tek anahtar, çok model:** Claude, GPT, Grok, DeepSeek, GLM ve Gemini.
- **Kullandığın kadar öde:** Bakiye yüklersiniz, her istek bakiyeden düşer. Abonelik yok, bakiye süresiz.
- **TL ile ödeme ve Türkçe destek.**
- **Şeffaf kullanım:** Panelde her isteğin modelini, token sayısını ve düşen tutarı görürsünüz.

### Hızlı başlangıç

1. [ucuztoken.com](https://ucuztoken.com/register) üzerinden ücretsiz hesap açın.
2. [Fiyatlar](https://ucuztoken.com/#fiyat) bölümünden paket seçip WhatsApp üzerinden TL ile ödeyin. Bakiye ortalama 10 dakikada hesabınıza geçer.
3. Panelde **API Anahtarları → Anahtar oluştur** deyin ve bir grup seçin (ör. Claude için *Claude Kiro*, GPT için *Codex Pro*).
4. Anahtarınızı aracınıza veya kodunuza girin.

### Bağlantı bilgileri

| Kullanım | Base URL | Kimlik doğrulama |
|---|---|---|
| Anthropic uyumlu (Claude Code, Anthropic SDK) | `https://api.ucuztoken.com` | `x-api-key: sk-...` veya `ANTHROPIC_AUTH_TOKEN` |
| OpenAI uyumlu (Cursor, OpenAI SDK, çoğu araç) | `https://api.ucuztoken.com/v1` | `Authorization: Bearer sk-...` |
| Codex CLI | `https://api.ucuztoken.com` (`wire_api = "responses"`) | `~/.codex/auth.json` |

> Anthropic SDK ve Claude Code adresin sonuna `/v1` eklememenizi ister; `/v1/messages` yolunu kendileri ekler.

Anahtarınızı test etmek için (bakiye harcamaz):

```bash
curl https://api.ucuztoken.com/v1/models -H "Authorization: Bearer sk-ANAHTARINIZ"
```

### Araç rehberleri

Adım adım, Windows / macOS / Linux için:

| Araç | Rehber |
|---|---|
| Claude Code (VS Code uzantısı dahil) | [ucuztoken.com/rehber/claude-code](https://ucuztoken.com/rehber/claude-code) |
| Codex CLI | [ucuztoken.com/rehber/codex-cli](https://ucuztoken.com/rehber/codex-cli) |
| Cursor | [ucuztoken.com/rehber/cursor](https://ucuztoken.com/rehber/cursor) |
| Diğer araçlar (Antigravity, Windsurf, Zed, JetBrains…) | [ucuztoken.com/rehber](https://ucuztoken.com/rehber#diger) |
| Maliyeti düşürme | [ucuztoken.com/rehber/tasarruf](https://ucuztoken.com/rehber/tasarruf) |

Kısa örnek, Claude Code için `~/.claude/settings.json` (Windows: `%USERPROFILE%\.claude\settings.json`):

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.ucuztoken.com",
    "ANTHROPIC_AUTH_TOKEN": "sk-ANAHTARINIZ",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  }
}
```

### Kod örnekleri

Python, Node.js ve curl örnekleri: **[EXAMPLES.md](EXAMPLES.md)**
Uç noktalar, modeller ve hata kodları: **[API.md](API.md)**

### Fiyatlandırma

Bakiye paketleri tek seferliktir:

| Paket | Fiyat | Bakiye |
|---|---|---|
| Başlangıç | 250 TL | 100 $ |
| Bireysel | 450 TL | 200 $ |
| Üretici | 650 TL | 300 $ |
| Profesyonel | 700 TL | 400 $ |
| Ekip | 850 TL | 500 $ |
| Kurumsal | 1.700 TL | 1000 $ |

Her istek, modelin **resmi API fiyatı × anahtarınızın grup katsayısı** kadar bakiyeden düşer. Önbellekten okunan tokenlar yarı fiyatınadır.

| Grup | Sağlayıcı | Katsayı |
|---|---|---|
| Claude Kiro | Anthropic | 1,3x |
| Codex Pro | OpenAI | 1,5x |
| Grok Build | xAI | 1,95x |
| Deepseek | DeepSeek | 3x |
| GLM | Zhipu | 3x |
| Gemini | Google | 4,9x |
| Claude MAX Tam Güç | Anthropic | 13x |

Güncel paketler, katsayılar ve kampanyalar için: [ucuztoken.com/#fiyat](https://ucuztoken.com/#fiyat)

### Sık sorulan sorular

**Kaç API anahtarı oluşturabilirim?**
İstediğiniz kadar. Tüm anahtarlar aynı bakiyeyi kullanır; her anahtar bir gruba bağlıdır.

**Bakiyem ne kadar dayanır?**
Kullandığınız modele ve gruba bağlıdır. Panelin ana sayfası son 7 günlük kullanımınıza göre tahmini gün sayısını gösterir.

**Ödemeden sonra bakiye ne zaman yüklenir?**
Ortalama 10 dakika içinde.

**Bakiyenin süresi dolar mı?**
Hayır, bakiye süresizdir.

### Destek

- Site: [ucuztoken.com](https://ucuztoken.com)
- WhatsApp: [wa.me/905398920930](https://wa.me/905398920930)
- E-posta: ucuztoken@gmail.com

---

## English

UcuzToken is an API gateway that gives you access to Claude, GPT, Gemini and more with a single API key, well below official prices. Pay once in TRY, no subscription, balance never expires.

**Quick start:** sign up at [ucuztoken.com](https://ucuztoken.com/register), top up your balance, create an API key in the dashboard (each key belongs to a group), then point your tool at UcuzToken.

| Use | Base URL | Auth |
|---|---|---|
| Anthropic-compatible (Claude Code, Anthropic SDK) | `https://api.ucuztoken.com` | `x-api-key: sk-...` |
| OpenAI-compatible (Cursor, OpenAI SDK) | `https://api.ucuztoken.com/v1` | `Authorization: Bearer sk-...` |

Each request is charged at the model's **official API price × your key's group multiplier**; cached input tokens are billed at half price. Setup guides (Turkish): [ucuztoken.com/rehber](https://ucuztoken.com/rehber). Code samples: [EXAMPLES.md](EXAMPLES.md). API reference: [API.md](API.md).

---

UcuzToken is an independent service and is not affiliated with Anthropic, OpenAI or Google.

© 2026 UcuzToken
