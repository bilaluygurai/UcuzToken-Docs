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

UcuzToken is an API gateway that works with the tools you already use, such as Claude Code, Codex CLI and Cursor. You only change the address and the key.

## Quick start

1. Sign up at [ucuztoken.com/register](https://ucuztoken.com/register).
2. Pick a package under [Pricing](https://ucuztoken.com/#fiyat) and pay in TRY over WhatsApp.
3. In the dashboard, create an API key and choose a group (for example *Claude Kiro* for Claude, *Codex Pro* for GPT).
4. Check the key. This request does not use any balance:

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

Each request is charged at the model's **API list price × your key's group multiplier**.

| Group | Provider | Multiplier |
|---|---|---|
| Claude Kiro | Anthropic | 1.3x |
| Codex Pro | OpenAI | 1.5x |
| Grok Build | xAI | 1.95x |
| Deepseek | DeepSeek | 3x |
| GLM | Zhipu | 4x |
| Minimax | MiniMax | 4x |
| Kimi Code | Moonshot AI | 4x |
| Claude MAX Resmi Plan | Anthropic | 13x |

Every key belongs to one group, and all keys share the same balance. All models and prices per 1M tokens: [ucuztoken.com/modeller](https://ucuztoken.com/modeller) (Turkish). Current packages: [ucuztoken.com/#fiyat](https://ucuztoken.com/#fiyat)

## Support

WhatsApp: [wa.me/905398920930](https://wa.me/905398920930) · Email: ucuztoken@gmail.com · Setup guides (Turkish): [ucuztoken.com/rehber](https://ucuztoken.com/rehber)

Never share your API key when asking for help.

---

<sub>UcuzToken is an independent service and is not affiliated with Anthropic, OpenAI, Google or any other model provider. © 2026 UcuzToken</sub>
