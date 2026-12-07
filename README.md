# М'ЯСЯ Telegram bot: a feature tour

Українською: [README.uk.md](README.uk.md)

The Telegram bot of [М'ЯСЯ](https://myasya.com.ua), a Ukrainian wholesale supplier of South American
beef. One bot does two jobs: it is a **shop** for restaurants and butchers, and it is the **workbench**
of the team that packs and ships their orders.

This repository is a showcase only. The store's source code is private and belongs to the business;
nothing here contains customer or order data. The pictures below are the bot's real screens, drawn by
the server with sample numbers.

Try it: [@agrovektoruabot](https://t.me/agrovektoruabot)

<img src="screens/home-morning.jpg" width="640" alt="Home screen banner: Good morning greeting with the mascot">

## Principles

* **One cart, two channels.** The chat is matched to the customer by Telegram ID, the same ID used to
  sign in on the website, so the cart is shared: add on the site, check out in the bot, or the other way
  round. Checkout in the bot goes through the same order pipeline as the site, with the same receipt.
* **Navigation edits in place.** Catalog, sections, cart and price list replace the current message
  instead of sending a new one under it, so five taps don't turn the chat into a wall of menus. A new
  message is sent only for an event: a product card, "added to cart", a receipt.
* **Every screen has a live banner.** Each screen opens with a picture rendered on the server: an
  illustration, the logo, a title and a live line with real numbers (items in the cart and the total,
  how many positions in a section and the lowest price per kg, the date of today's price list). The URL
  fully describes the picture, so Telegram caches it forever and a new number means a new URL.
* **All copy lives in one file**, so tone and wording stay consistent across hundreds of messages.

## For customers

<p>
<img src="screens/catalog.jpg" width="320" alt="Catalog banner: 10 positions">
<img src="screens/premium.jpg" width="320" alt="Steaks section banner: 4 positions from 545 UAH/kg">
</p>

* **Greeting by time of day.** The home banner says good morning, good afternoon, good evening or
  "have a good weekend" (Kyiv time), each with its own colour and glow.
* **Catalog by section**: steaks, offal, trim for production, with a live line "N positions, from X/kg".
* **Product cards as price tags.** A card is one picture with the photo, name, price per kg for each
  brand, minimum batch and the date of the price.
* **Search by plain words.** Type "ribeye" or "something for burgers" and the bot finds matching cuts.
* **Pick the weight**: quick buttons from the minimum batch, − / +, or type any weight.
* **"Tell me when it's back"** on positions that are out of stock.
* **Price list** for today in one message.
* **Inline mode.** Type `@agrovektoruabot ribeye` in any chat to drop a product card there, for
  example to send it to a chef or a colleague. There is also a "Send to a colleague" button.
* **Cart and checkout in chat**: change weights, remove lines, choose delivery (Nova Poshta,
  Delivery Group or pickup), enter a Nova Poshta branch, share the phone number with one tap.
* **Repeat last order** in one tap.
* **My orders** with a live order card that changes its banner as the order moves: accepted,
  confirmed, packed, on the way, done.
* **Account**: cart and orders in one place, a link to the full account on the website, and sign-in to
  the website through the bot.
* **Write to us.** Messages go to a real person; the manager answers from the admin panel and the reply
  arrives in the same chat.
* **Reviews after delivery.** The bot asks for a rating; 4 and 5 stars are published automatically,
  1 to 3 go to a person first. A review can include a photo.
* **Gentle reminders**: a cart left for a day gets one reminder, only in the daytime, never for people
  who switched promotions off. Promotions can be turned off with one button.

<p>
<img src="screens/card-ribeye.jpg" width="320" alt="Product card: ribeye, price per kg, minimum batch, price date">
<img src="screens/cart.jpg" width="320" alt="Cart banner: 3 positions, 8,740 UAH">
</p>
<p>
<img src="screens/order-shipped.jpg" width="320" alt="Order card banner: on the way">
<img src="screens/orders.jpg" width="320" alt="My orders banner: 5 orders, the last one on the way">
</p>
<p>
<img src="screens/price.jpg" width="320" alt="Price list banner for 7 December">
<img src="screens/delivery.jpg" width="320" alt="Delivery and payment banner with carrier logos">
</p>
<p>
<img src="screens/contact.jpg" width="320" alt="Write to us banner: a person from М'ЯСЯ answers">
<img src="screens/home-evening.jpg" width="320" alt="Home banner in the evening">
</p>

## For the team

Staff use the same bot. They see an extra "Work" button that opens a work menu: new orders,
shipments, debts, requests and their own notification settings.

<p>
<img src="screens/staff-order.jpg" width="320" alt="Staff order banner: packed, paid, progress bar of stages">
<img src="screens/staff-board.jpg" width="320" alt="Board: new orders, to ship, awaiting payment, unanswered requests">
</p>

* **A new order arrives as a card with buttons**: accept, packed, shipped, paid in full, paid and close.
  The banner shows the current stage as a progress bar, the sum and whether it is paid.
* **Payment is separate from fulfilment**, so a shipped order can still wait for money and the
  "debts" list stays honest.
* **Requests from the website** come with a "🙋 I'll take it" button, so two managers never call the
  same customer. A request can be turned into an order.
* **The board ("What's on now")**: new orders, orders to ship, money awaited and unanswered requests,
  as four tiles on one picture.
* **Reminders** when something stalls: a new order nobody accepted, an order not packed in time,
  an unpaid order, a request without an answer, a callback someone asked for.
* **Morning summary** for every team member, with what is waiting for them today.
* **Team invites through the bot**: an owner creates an invite, the person taps "Start" and gets
  full or limited access. Holiday mode ("Pause…") mutes a person's notifications until they return.
* **Who doesn't get messages.** The bot can't write first to someone who never pressed "Start" or
  blocked it; the admin panel shows these people so they don't silently miss new orders.
* **Sign in to the admin panel** with a confirmation button in the bot.
* **Chats analytics**: the admin panel shows the funnel (opened, looked, added to cart, ordered),
  what people search for and where carts are abandoned. Team members' own taps are excluded, so tests
  don't look like demand.
* **Attack mode switch.** The owner can turn on the hosting provider's attack protection from the phone,
  without opening its dashboard. For everyone else the command doesn't exist.

<p>
<img src="screens/staff-inquiry.jpg" width="320" alt="New request banner">
<img src="screens/staff-remind.jpg" width="320" alt="Reminder banner: not packed yet">
</p>
<p>
<img src="screens/staff-team.jpg" width="320" alt="Invite banner: you are invited to the team">
<img src="screens/home-weekend.jpg" width="320" alt="Home banner at the weekend">
</p>

## How it's built

* Next.js on Vercel; the bot is a webhook route, with `message`, `callback_query`, `inline_query`
  and `chosen_inline_result` updates.
* PostgreSQL (Prisma) for customers, carts and orders: the same tables the website uses.
* Redis for short-lived chat state (which product messages to clean up, whether the bot is waiting for a
  weight or an address), with a TTL measured in minutes.
* Banners are drawn by `next/og` (Satori) and converted to JPEG with `sharp`, at 1280×640.
* An event log records what was opened, added and searched (never message text) for analytics.

## Open-source pieces

Parts that don't carry business data are published separately:

* [ua-domain-expiry](https://github.com/matiua/ua-domain-expiry): expiry dates of `.ua` domains from
  whois.ua, nameserver health checks and Telegram reminders.

Built by [matiua](https://github.com/matiua), the developer of the site and the bot.
