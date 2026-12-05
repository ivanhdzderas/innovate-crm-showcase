# Innovate CRM

**WhatsApp CRM for small businesses.** Every WhatsApp conversation is saved under its customer, and the owner keeps using the WhatsApp Business app on the phone. On top of the chats sit prospect control, a product catalog with stock, and sales follow-up.

> This repository is a showcase. The source code is private because Innovate sells the product.
> *Escaparate del producto. El código es privado.*

![Inbox](screenshots/02-chats.png)

## The problem

Small businesses (real estate agents, local shops, workshops) sell through WhatsApp from one phone. Conversations get lost, nobody knows who to follow up with, and the official API usually means giving up the phone app or paying an intermediary.

## What it does

### WhatsApp inbox, without losing the phone
- Connects to the **WhatsApp Cloud API** through a signed webhook. Every call is checked with `X-Hub-Signature-256` and stored raw, so nothing is lost even if processing fails.
- **Coexistence** support: replies typed in the phone app arrive as `smb_message_echoes` and are saved too, so the CRM holds the whole conversation.
- Imports past chats (`history`) and contact names from the phone's address book (`smb_app_state_sync`) during onboarding.
- Saves photos, audio, video and documents locally, because Meta keeps media for only about 30 days.
- Tracks delivery and read receipts, and ignores events Meta sends twice (messages are deduplicated by `wamid`).
- Replies from the CRM within WhatsApp's 24-hour customer-service window.
- One install serves **several businesses and numbers**, each with its own color.

### Prospect control
![Prospects](screenshots/03-prospectos.png)
- A stage funnel: new → interested → quoted → customer → lost.
- Prospects can come from WhatsApp or be added by hand (phone call, referral, walk-in). Phone numbers are normalized, so a hand-added prospect automatically gets their later WhatsApp messages.

### Product catalog with stock
![Catalog](screenshots/04-productos.png)
- Price, photo, description and optional stock per product: one unit for a house, real stock for retail, or no stock control for services.
- The sale flow is **interest → reserved (deposit) → sold**. A reservation holds stock, and a sale subtracts it, inside a database transaction with row locking so two sellers can't sell the last unit twice.
- When a product **sells out**, it is blocked from new offers, and every other interested prospect gets a one-click WhatsApp message offering an alternative.

![Sold out product](screenshots/05-producto-agotado.png)

### Follow-up
![Follow-up](screenshots/06-seguimiento.png)
- Call or meeting notes per contact, with an optional next appointment. The end time fills itself: +30 min for a call, +60 for a meeting.
- A report of **days without follow-up** (0–7, 8–30, 31–90, 90+), upcoming and overdue appointments, and CSV export.

### Mobile first
<img src="screenshots/07-movil.png" width="300" alt="Mobile view">

## Tech

| | |
|---|---|
| Backend | PHP 8.3, CodeIgniter 4 |
| Database | MySQL 8 (migrations, foreign keys, transactions with `SELECT … FOR UPDATE`) |
| Integrations | Meta WhatsApp Cloud API (webhooks, Graph API messages and media) |
| Frontend | Server-rendered views, vanilla JS (live inbox polling, AJAX send), hand-written responsive CSS |
| Security | HMAC webhook signatures, CSRF protection, login throttling, tokens never shown back in the UI |
| Hosting | Runs on low-cost shared cPanel hosting |

## Status

Being rolled out for my own businesses first, then offered to other small businesses through **Innovate**.

---

## Author

**Ivan Hernandez** · Full-stack developer (PHP, .NET, JavaScript)  
[GitHub](https://github.com/ivanhdzderas) · Source code available to recruiters on request.
