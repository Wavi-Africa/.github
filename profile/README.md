<div align="center">
  <img src="https://raw.githubusercontent.com/Wavi-Africa/.github/main/profile/wavi-icon.png" alt="Wavi Africa" width="80" />

  <h1>Wavi Africa</h1>

  <p>
    <strong>Communication infrastructure for African businesses.</strong><br/>
    SMS, Email and WhatsApp - one API, one dashboard, one wallet.
  </p>

  <p>
    <a href="https://waviafrica.com">Website</a>
    &nbsp;&middot;&nbsp;
    <a href="https://waviafrica.com/docs">Docs</a>
    &nbsp;&middot;&nbsp;
    <a href="https://waviafrica.com/blog">Blog</a>
    &nbsp;&middot;&nbsp;
    <a href="https://app.waviafrica.com">Dashboard</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/SMS-Live-22c55e?style=flat-square&labelColor=0a0a0a" alt="SMS Live" />
    <img src="https://img.shields.io/badge/Email-Live-22c55e?style=flat-square&labelColor=0a0a0a" alt="Email Live" />
    <img src="https://img.shields.io/badge/WhatsApp-Coming%20Soon-f97316?style=flat-square&labelColor=0a0a0a" alt="WhatsApp Soon" />
  </p>
</div>

---

## What we build

Wavi is the platform African developers and businesses use to reach their customers. Not a US platform with African SKUs - built here, for here.

| Product | Status | What it does |
|---|---|---|
| **SMS** | Live | Direct carrier routes, OTP-grade latency, delivery receipts, sender ID registration |
| **Email** | Live | Managed SMTP, DKIM + SPF + DMARC, transactional and marketing, webhooks |
| **OTP** | Live | One endpoint, channel picked automatically - SMS today, WhatsApp when it's ready |
| **WhatsApp** | Coming soon | Official Business API, two-way conversations, media messages |

## Repositories

| Repo | Description |
|---|---|
| [marketing](https://github.com/Wavi-Africa/marketing) | waviafrica.com - SvelteKit + Tailwind public marketing site |
| [api](https://github.com/Wavi-Africa/api) | api.waviafrica.com - Python FastAPI unified messaging API |
| [dashboard](https://github.com/Wavi-Africa/dashboard) | app.waviafrica.com - SvelteKit customer dashboard |
| [docs](https://github.com/Wavi-Africa/docs) | waviafrica.com/docs - Astro Starlight developer documentation |

## Quick start

```bash
# Send your first SMS
curl https://api.waviafrica.com/v1/sms \
  -H "Authorization: Bearer wavi_live_..." \
  -H "Content-Type: application/json" \
  -d '{"to":"+256700000000","from":"WAVI","text":"Hello from Wavi"}'
```

Full docs at [waviafrica.com/docs](https://waviafrica.com/docs).

## Get access

We provision accounts manually for now. [Talk to us](https://waviafrica.com/contact) with your use case and volume and we'll get you set up.

---

<div align="center">
  <sub>Built with care in Africa.</sub>
</div>
