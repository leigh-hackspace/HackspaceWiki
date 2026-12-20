# Space LLMs

We run our own models, on our own GPUs, and you can point anything that speaks the OpenAI API at them. No sign-up, no per-token bill, and no separate key to remember: **the API key is the space's WiFi password** — the same one you use to join the network. If you have never joined it, ask anyone at the space: it is handed out in person and it is not printed here.

Everything is routed by one endpoint, [`https://llm.leighhack.org/`](https://llm.leighhack.org/), which is also a page listing every model we have, its context window and the card it runs on — all read from the engines themselves, so the list is never out of date. The page needs no key; using the models does.

## The one-liner

[OpenCode](https://opencode.ai) with the space's [model-autodetect plugin](https://github.com/cjdell/opencode-model-autodetect) — it registers every model the endpoint advertises, with its real context window, so there is nothing to edit when a model is swapped or given more memory:

```sh
curl -fsSL https://raw.githubusercontent.com/cjdell/opencode-model-autodetect/main/install.sh \
  | bash -s -- add https://llm.leighhack.org/v1 lhs-space --api-key 'your-wifi-password'
```

Restart OpenCode and the models are in the picker as `lhs-space/<model>`. That is the whole setup: the plugin asks the endpoint what it serves and re-asks every minute, so a model added on a box appears in your picker without you touching a config file.

Windows, in one line:

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/cjdell/opencode-model-autodetect/main/install.ps1))) add https://llm.leighhack.org/v1 lhs-space -ApiKey 'your-wifi-password'
```

## Or point anything else at it

The endpoint speaks the plain OpenAI wire format, so any client that takes a base URL works. It needs three things:

| | |
| --- | --- |
| Base URL | `https://llm.leighhack.org/v1` |
| API key | the space's WiFi password — ask at the space if you do not know it |
| Model | one of the names on [the page](https://llm.leighhack.org/) — e.g. `services2/qwen3.8-flash-next-q2_0` |

The `model` string is `<box>/<model>`, because one model runs on two boxes and you pick which card answers. Asking with a bare name is refused, listing what to type instead.

```sh
curl https://llm.leighhack.org/v1/chat/completions \
  -H "Authorization: Bearer your-wifi-password" \
  -H "Content-Type: application/json" \
  -d '{"model": "services2/qwen3.8-flash-next-q2_0", "messages": [{"role": "user", "content": "hello"}]}'
```

`GET /v1/models` with the same header answers the menu as JSON — every model, its context window, and whether it is loaded right now.

## What is on it

One model, two cards, 262k context on both:

| Model name | On | Good for |
| ---------- | -- | -------- |
| `services2/qwen3.8-flash-next-q2_0` | services2, RTX 3060 | Qwen3.8-Flash-Next, the full 180B model at 2-bit. The card cannot hold every expert, so some sit on the NVMe. |
| `services3/qwen3.8-flash-next-q2_0` | services3, GTX 1080 Ti | The same model, all experts in RAM, on an older and slower card. |

The list moves: a model that answers today may be loading tomorrow, and the page says which. The names above are what is declared today, and `GET /v1/models` is the live version of this table — the page and the endpoint are the authority, not this page. Older models we used to run (the coder pack, Inkling 2 Mini, the 125B on aibox, the CPU-only Qwen4 on services4) are off the menu: asking for one gives a `404` that lists the two names above.

## Which box, and why you choose

There is no load balancer and no automatic failover, deliberately. Each box holds one model, so a request goes to the box you named. The router queues a few requests per box and refuses the rest rather than making everyone wait, and a failure names the one box it happened on instead of quietly moving you to another.

The `<box>/` prefix is still load-bearing, because one model runs on two cards. A bare `qwen3.8-flash-next-q2_0` is refused with both names in the message. Pick the 3060 (`services2`) for speed; pick `services3` if the other box is busy or down.

## Inference on the LAN

Inside the network there is also `strata-services2.int.leighhack.org` and `strata-services3.int.leighhack.org` — the two engines the router uses, reached directly, where the front door injects the key so a local client does not need one. Those names answer on the space's own networks and the [tailnet](vpn.md) only; `llm.leighhack.org` is the public half, and it does need the key. `whisper.int.leighhack.org` is speech-to-text over a WebSocket.

!!! info "The key is the WiFi password"
    Same secret, two uses: changing the WiFi password changes the API key, so a leaked API key list is a leaked wireless passphrase and vice versa. If you think either has been exposed, tell [infra](../membership/useful_contacts.md#tech-infrastructure) — and the value is deliberately not written on this wiki, so keep it that way.

## If it is not working

| What you see | What it means |
| ------------ | ------------- |
| `401` | The key is missing or wrong — check the spelling of the WiFi password |
| `404` naming the menu | That model name is not offered; copy one from the page exactly, `<box>/` prefix and all |
| `502` naming one box | That box is down or unreachable; it will not fail over to another one |
| `429` | Too many requests waiting on that box — try again, or another card |
| `504` about a load | The model was being loaded and took too long; ask again, it is warm now |
| A model in the list but slow the first time | It was not resident. The first request pays for the load; the ones after it are fast |

The plugin shows *no models* rather than an error when a server answers but refuses — that is a missing key, not a down server.

## Who runs it

The router, the cards and the inventory are `llm-hub` in [infrastructure-nix-flake](https://github.com/leigh-hackspace/infrastructure-nix-flake); its design notes and measurements live in `docs/llm-hub.md` there. Something wrong, missing, or slow? Ping [infra](../membership/useful_contacts.md#tech-infrastructure).
