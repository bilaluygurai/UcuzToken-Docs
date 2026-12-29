# API Referansı

UcuzToken, Anthropic ve OpenAI API'leriyle uyumlu uç noktalar sunar. Mevcut SDK'larınızı yalnızca adres ve anahtar değiştirerek kullanabilirsiniz. Claude Code ve Codex için kod yazmanız gerekmez: [CC Switch ile kurulum](README.md#cc-switch-ile-kurulum).

## Adresler

| Uyumluluk | Base URL |
|---|---|
| Anthropic (Messages API) | `https://api.ucuztoken.com` |
| OpenAI (Chat Completions, Responses) | `https://api.ucuztoken.com/v1` |

## Kimlik doğrulama

API anahtarınız panelde **API anahtarları** sayfasında oluşturulur ve `sk-` ile başlar. İsteklerde şu başlıklardan biriyle gönderilir:

```
x-api-key: sk-ANAHTARINIZ                # Anthropic uyumlu istekler
Authorization: Bearer sk-ANAHTARINIZ     # OpenAI uyumlu istekler (Anthropic'te de kabul edilir)
```

Her anahtar bir **gruba** bağlıdır. Grup, anahtarın erişebildiği modelleri ve bu modellerin fiyatını belirler.

## Uç noktalar

| Yöntem | Yol | Açıklama |
|---|---|---|
| `POST` | `/v1/messages` | Anthropic Messages API (Claude Code bunu kullanır) |
| `POST` | `/v1/chat/completions` | OpenAI Chat Completions (Cursor ve çoğu araç) |
| `POST` | `/v1/responses` | OpenAI Responses API (Codex CLI) |
| `GET` | `/v1/models` | Anahtarınızın erişebildiği modeller (bakiye harcamaz) |

Akış (streaming) tüm üretim uç noktalarında desteklenir: istek gövdesine `"stream": true` ekleyin.

### Örnek: Messages

```bash
curl https://api.ucuztoken.com/v1/messages \
  -H "x-api-key: sk-ANAHTARINIZ" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-5-5",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Merhaba!"}]
  }'
```

### Örnek: Chat Completions

```bash
curl https://api.ucuztoken.com/v1/chat/completions \
  -H "Authorization: Bearer sk-ANAHTARINIZ" \
  -H "content-type: application/json" \
  -d '{
    "model": "gpt-6.2-sol",
    "messages": [{"role": "user", "content": "Merhaba!"}]
  }'
```

### Örnek: Responses

```bash
curl https://api.ucuztoken.com/v1/responses \
  -H "Authorization: Bearer sk-ANAHTARINIZ" \
  -H "content-type: application/json" \
  -d '{
    "model": "gpt-6.2-sol",
    "input": "Merhaba!"
  }'
```

## Modeller

Model listesi gruplara göre değişir ve zamanla güncellenir. Anahtarınızın erişebildiği kesin liste için `GET /v1/models` isteği atın veya [ucuztoken.com/modeller](https://ucuztoken.com/modeller) sayfasına bakın. 28 Aralık 2026 itibarıyla model kimlikleri:

| Grup | Model kimlikleri |
|---|---|
| Claude Kiro | `claude-fable-5`, `claude-fable-5-1`, `claude-fable-5-2`, `claude-opus-4-7`, `claude-opus-4-8`, `claude-opus-5`, `claude-opus-5-5`, `claude-sonnet-5`, `claude-sonnet-5-5`, `claude-haiku-4-5` |
| Codex Pro | `gpt-6-astra`, `gpt-6.2-astra`, `gpt-6.3-astra`, `gpt-5.6-sol`, `gpt-6-sol`, `gpt-6.1-sol`, `gpt-6.2-sol` |
| Grok Build | `grok-4.5`, `grok-4.6`, `grok-4.7` |
| Deepseek | `deepseek-v4-pro`, `deepseek-v4.1-flash` |
| GLM | `glm-5.3`, `glm-5.3-flash` |
| Minimax | `minimax-m3` |
| Kimi Code | `kimi-k3.1-pro` |
| Claude MAX Resmi Plan | `claude-fable-5`, `claude-fable-5-1`, `claude-fable-5-2`, `claude-opus-5`, `claude-opus-5-5`, `claude-opus-5-6`, `claude-sonnet-5`, `claude-sonnet-5-5`, `claude-sonnet-5-6`, `claude-haiku-4-5`, `claude-haiku-5-5` |
| Codex Pro Resmi Plan | `gpt-6-astra`, `gpt-6.2-astra`, `gpt-6.3-astra`, `gpt-5.6-sol`, `gpt-6-sol`, `gpt-6.1-sol`, `gpt-6.2-sol` |

## Ücretlendirme

- Fiyatı model ve anahtarınızın grubu belirler; tutar istek bitince bakiyenizden düşer.
- Girdi ve çıktı tokenları ayrı fiyatlanır.
- Çok uzun isteklerde (ör. GPT'de 272 bin tokenin üstü) fiyat artar; ayrıntısı [modeller sayfasında](https://ucuztoken.com/modeller).
- Önbellekten okunan girdi tokenları normal girdiden belirgin biçimde ucuzdur; oran modele göre değişir.
- Panelin **Kullanım** sayfasında her isteğin modeli, token sayısı ve düşen tutarı görünür.

Model fiyatları ve paketler: [README.md](README.md#modeller-ve-fiyatları) · [ucuztoken.com/#fiyat](https://ucuztoken.com/#fiyat)

## Hatalar

Hatalar, kullandığınız uyumlu API'nin standart hata biçiminde döner (Anthropic veya OpenAI).

| Kod | Anlamı | Ne yapmalı? |
|---|---|---|
| `400` | İstek hatalı (eksik alan, geçersiz parametre) | İstek gövdesini kontrol edin |
| `401` | Anahtar yok veya geçersiz | Anahtarı ve başlığı kontrol edin; gerekirse yeni anahtar oluşturun |
| `403` | Anahtar bu modele veya işleme yetkili değil, ya da bakiye yetersiz | Modelin anahtarınızın grubunda olduğunu ve bakiyenizi kontrol edin |
| `404` | Yol veya model bulunamadı | Adresi ve model kimliğini kontrol edin |
| `429` | Çok fazla istek | Kısa bir süre bekleyip tekrar deneyin (üstel geri çekilme önerilir) |
| `5xx` | Geçici sunucu veya sağlayıcı hatası | Tekrar deneyin; sürerse destekle iletişime geçin |

## İyi uygulamalar

- Anahtarınızı koda gömmeyin; ortam değişkeninde tutun (ör. `UCUZTOKEN_API_KEY`). Git'e göndermeyin.
- Bir anahtar sızdıysa panelden silip yenisini oluşturun.
- Farklı projeler için ayrı anahtarlar kullanın; harcamayı panelde anahtar bazında görürsünüz.
- `429` ve `5xx` yanıtlarında üstel geri çekilmeyle (1 sn, 2 sn, 4 sn…) yeniden deneyin.

## Destek

WhatsApp: [wa.me/905398920930](https://wa.me/905398920930) · E-posta: ucuztoken@gmail.com · Rehberler: [ucuztoken.com/rehber](https://ucuztoken.com/rehber)
