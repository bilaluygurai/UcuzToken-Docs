# Kod Örnekleri

Bu sayfa kendi uygulamasını yazanlar içindir. UcuzToken resmi Anthropic ve OpenAI SDK'larıyla çalışır; yalnızca adresi ve anahtarı değiştirmeniz yeterlidir.

> Claude Code veya Codex mi bağlayacaksınız? Kod gerekmez: [CC Switch ile kurulum](README.md#cc-switch-ile-kurulum)

Örneklerde anahtar `UCUZTOKEN_API_KEY` ortam değişkeninden okunur:

```bash
# macOS / Linux
export UCUZTOKEN_API_KEY="sk-ANAHTARINIZ"
```

```powershell
# Windows PowerShell
$env:UCUZTOKEN_API_KEY="sk-ANAHTARINIZ"
```

> Model kimliklerini anahtarınızın grubuna göre seçin. Kesin liste için `GET https://api.ucuztoken.com/v1/models` veya panel. Ayrıntılar: [API.md](API.md#modeller)

## İçindekiler

- [Python: Anthropic SDK (Claude)](#python-anthropic-sdk-claude)
- [Python: OpenAI SDK (GPT ve diğerleri)](#python-openai-sdk-gpt-ve-diğerleri)
- [Node.js: Anthropic SDK](#nodejs-anthropic-sdk)
- [Node.js: OpenAI SDK](#nodejs-openai-sdk)
- [curl](#curl)
- [Hata yönetimi ve yeniden deneme](#hata-yönetimi-ve-yeniden-deneme)

---

## Python: Anthropic SDK (Claude)

```bash
pip install anthropic
```

```python
import os
import anthropic

client = anthropic.Anthropic(
    api_key=os.environ["UCUZTOKEN_API_KEY"],
    base_url="https://api.ucuztoken.com",  # sonuna /v1 eklemeyin
)

message = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Merhaba Claude!"}],
)
print(message.content[0].text)
```

Akış (streaming):

```python
with client.messages.stream(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Kısa bir hikâye yaz."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

## Python: OpenAI SDK (GPT ve diğerleri)

```bash
pip install openai
```

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["UCUZTOKEN_API_KEY"],
    base_url="https://api.ucuztoken.com/v1",
)

# Chat Completions
completion = client.chat.completions.create(
    model="gpt-6.2-sol",
    messages=[{"role": "user", "content": "Merhaba!"}],
)
print(completion.choices[0].message.content)

# Responses API
response = client.responses.create(
    model="gpt-6.2-sol",
    input="Merhaba!",
)
print(response.output_text)
```

Akış (streaming):

```python
stream = client.chat.completions.create(
    model="gpt-6.2-sol",
    messages=[{"role": "user", "content": "Bir şiir yaz."}],
    stream=True,
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

> OpenAI uyumlu uç nokta Claude modelleriyle de çalışır: Claude grubundaki bir anahtarla `model="claude-sonnet-5-5"` kullanabilirsiniz.

## Node.js: Anthropic SDK

```bash
npm install @anthropic-ai/sdk
```

```javascript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({
  apiKey: process.env.UCUZTOKEN_API_KEY,
  baseURL: "https://api.ucuztoken.com", // sonuna /v1 eklemeyin
});

const message = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Merhaba Claude!" }],
});
console.log(message.content[0].text);
```

## Node.js: OpenAI SDK

```bash
npm install openai
```

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.UCUZTOKEN_API_KEY,
  baseURL: "https://api.ucuztoken.com/v1",
});

const completion = await client.chat.completions.create({
  model: "gpt-6.2-sol",
  messages: [{ role: "user", content: "Merhaba!" }],
});
console.log(completion.choices[0].message.content);
```

## curl

Anahtarı ve erişilebilen modelleri kontrol etme (bakiye harcamaz):

```bash
curl https://api.ucuztoken.com/v1/models \
  -H "Authorization: Bearer $UCUZTOKEN_API_KEY"
```

Claude (Messages API):

```bash
curl https://api.ucuztoken.com/v1/messages \
  -H "x-api-key: $UCUZTOKEN_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model": "claude-sonnet-5-5", "max_tokens": 256, "messages": [{"role": "user", "content": "Merhaba!"}]}'
```

GPT (Chat Completions):

```bash
curl https://api.ucuztoken.com/v1/chat/completions \
  -H "Authorization: Bearer $UCUZTOKEN_API_KEY" \
  -H "content-type: application/json" \
  -d '{"model": "gpt-6.2-sol", "messages": [{"role": "user", "content": "Merhaba!"}]}'
```

## Hata yönetimi ve yeniden deneme

Resmi SDK'lar `429` ve `5xx` yanıtlarında otomatik olarak birkaç kez yeniden dener. Sayıyı ayarlamak için:

```python
client = anthropic.Anthropic(
    api_key=os.environ["UCUZTOKEN_API_KEY"],
    base_url="https://api.ucuztoken.com",
    max_retries=4,
)
```

Bakiye bittiğinde API `403` ve `INSUFFICIENT_BALANCE` kodu döner; bu durumda yeniden denemek işe yaramaz, bakiye yüklemeniz gerekir:

```python
try:
    message = client.messages.create(
        model="claude-sonnet-5-5",
        max_tokens=256,
        messages=[{"role": "user", "content": "Merhaba!"}],
    )
except anthropic.PermissionDeniedError as e:
    print("Bakiye yetersiz veya bu modele erişim yok:", e)
except anthropic.AuthenticationError:
    print("API anahtarı geçersiz.")
```

---

Araç kurulumları (Claude Code, Codex CLI, Cursor): [README.md](README.md#cc-switch-ile-kurulum) · [ucuztoken.com/rehber](https://ucuztoken.com/rehber)
