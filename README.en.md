<p align="center">
  <a href="https://ucuztoken.com"><img src="assets/ucuztoken.svg" width="88" height="88" alt="UcuzToken"></a>
</p>

<h1 align="center">UcuzToken Documentation</h1>

<p align="center">
  Affordable API access to Claude, GPT, Grok and more, from Türkiye.<br>
  Pay in TRY · no subscription · balance never expires
</p>

<p align="center"><a href="README.md"><b>Türkçe</b></a> · <a href="API.md"><b>API reference</b></a> · <a href="EXAMPLES.md"><b>Code samples</b></a></p>

---

UcuzToken is an API gateway that works with the tools you already use, such as Claude Code, Codex CLI and Cursor. Claude Code and Codex connect in one click through the free CC Switch app.

## Quick start

1. Sign up at [ucuztoken.com/register](https://ucuztoken.com/register).
2. Pick a package under [Pricing](https://ucuztoken.com/#fiyat) and pay in TRY over WhatsApp.
3. In the dashboard, create an API key and choose a group (for example *Claude Kiro* for Claude, *Codex Pro* for GPT).
4. Connect your tool with the steps below.

## Setup with CC Switch

[CC Switch](https://github.com/farion1231/cc-switch/releases/latest) is a free, open-source desktop app that sets which address and key Claude Code and Codex use. There are no commands to type and no config files to edit.

1. **Install CC Switch** from its [official releases page](https://github.com/farion1231/cc-switch/releases/latest) (Windows `.msi`, macOS `.dmg`, Linux `.deb`/`.rpm`/`.AppImage`) and open it once.
2. **Install Claude Code or Codex.** You can do it from the apps page in CC Switch. Skip this if you already have it.
3. **Add UcuzToken.** On the dashboard home page, find the **Aracınızı bağlayın** (connect your tool) card, choose your tool and key, and press **CC Switch'e ekle** (add to CC Switch). Check that the address is `https://api.ucuztoken.com` and confirm the import. Your key is filled in for you.
4. **Test it.** Open a new terminal, run `claude` or `codex` and ask something short.

<p align="center"><img src="assets/ccs-liste-claude.webp" width="760" alt="CC Switch showing UcuzToken as the active Claude Code provider (Turkish interface)"></p>

CC Switch is an independent project, not made by UcuzToken. Cursor connects from its own model settings instead and works with GPT models only: [Cursor guide](https://ucuztoken.com/rehber/cursor) (Turkish).

To check a key without using any balance:

```bash
curl https://api.ucuztoken.com/v1/models -H "Authorization: Bearer sk-YOUR-KEY"
```

## Connection

| Use | Base URL | Auth |
|---|---|---|
| Anthropic-compatible (Claude Code, Anthropic SDK) | `https://api.ucuztoken.com` | `x-api-key: sk-...` |
| OpenAI-compatible (Cursor, OpenAI SDK) | `https://api.ucuztoken.com/v1` | `Authorization: Bearer sk-...` |
| Codex CLI | `https://api.ucuztoken.com` (`wire_api = "responses"`) | `~/.codex/auth.json` |

Do not add `/v1` for Claude Code or the Anthropic SDK; they add it themselves.

## Pricing

What is deducted from your balance per **100K tokens** for popular models:

| Model | Model ID | Key group | Input | Output |
|---|---|---|---|---|
| Fable 5.2 | `claude-fable-5-2` | Claude Kiro | $1.04 | $5.20 |
| Opus 5.5 | `claude-opus-5-5` | Claude Kiro | $0.52 | $2.60 |
| Sonnet 5.5 | `claude-sonnet-5-5` | Claude Kiro | $0.26 | $1.30 |
| Haiku 4.5 | `claude-haiku-4-5` | Claude Kiro | $0.13 | $0.65 |
| GPT-6.2 Astra | `gpt-6.2-astra` | Codex Pro | $1.20 | $6.00 |
| GPT-6.2 Sol | `gpt-6.2-sol` | Codex Pro | $0.30 | $1.50 |
| GPT-6.1 Sol | `gpt-6.1-sol` | Codex Pro | $0.30 | $1.50 |
| Grok 4.7 | `grok-4.7` | Grok Build | $0.39 | $1.17 |
| DeepSeek V4 Pro | `deepseek-v4-pro` | Deepseek | $0.40 | $1.19 |
| GLM-5.3 | `glm-5.3` | GLM | $0.56 | $1.76 |
| MiniMax M3 | `minimax-m3` | Minimax | $0.12 | $0.48 |
| Kimi K3.1 Pro | `kimi-k3.1-pro` | Kimi Code | $0.80 | $4.00 |
| Opus 5.5 | `claude-opus-5-5` | Claude MAX Resmi Plan | $5.20 | $26.00 |

100K is only the unit used for prices, not a limit. Cached input costs much less, and very long requests can cost more. Prices as of 28 December 2026. Every key belongs to one group, and all keys share the same balance. All models and current prices: [ucuztoken.com/modeller](https://ucuztoken.com/modeller) (Turkish). Packages: [ucuztoken.com/#fiyat](https://ucuztoken.com/#fiyat)

## Support

WhatsApp: [wa.me/905398920930](https://wa.me/905398920930) · Email: ucuztoken@gmail.com · Setup guides (Turkish): [ucuztoken.com/rehber](https://ucuztoken.com/rehber)

Never share your API key when asking for help.

---

<sub>UcuzToken is an independent service and is not affiliated with Anthropic, OpenAI, Google or any other model provider. © 2026 UcuzToken</sub>
