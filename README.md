# Abode – Grocery List

A one-page grocery checklist for our home. Tick what you need, add quantities and hit **Submit**. The list is then emailed so it can be picked up on the way home or ordered online.

**Live page:** https://shaunak7567.github.io/Abode/

## Features
- **69 items in 11 categories:** Vegetables & Herbs, Dairy, Grains/Flours/Rawa, Dals, Upvas, Spices & Masalas, Bread & Bakery, Snacks, Indian Chinese & Sauces, Frozen, and Pooja & Household.
- **Each item's name in Hindi, Marathi and English**, in that order, e.g. *Gehun ka Atta · Kanik · Whole wheat flour*.
- **Where to buy, for the US and India:** each category lists shops to pick it up from and apps to order it on.
  - US: Patel Brothers / Indian stores, Costco, Trader Joe's · Weee!, Instacart, Amazon
  - India: kirana / D-Mart / bhaji mandai · Blinkit, Zepto, Instamart, BigBasket
- **Search** in any of the three languages.
- **Optional quantity** for each ticked item.
- **"Something else?"** box for one-off items.
- **Remembers selections** on the device (localStorage) until you tap **Clear**.
- **Send the list three ways:**
  - **Submit:** emails the list through [FormSubmit](https://formsubmit.co), no account needed.
  - **Email app:** opens your mail app with the list filled in.
  - **WhatsApp:** shares the list in a chat.

## Email setup (one time)
The first Submit from a new site address makes FormSubmit send an **Activate Form** email to the receiving inbox. Click it once (check Spam/Promotions) and every Submit after that is delivered. You can then swap the address in `EMAIL_TO` for the random alias FormSubmit gives you, so the email address isn't visible in the page source.

## Editing the list
Everything is in `index.html`:
- **Items:** the `ITEMS` array, one line per item as `["category", "Hindi", "Marathi", "English"]`.
- **Categories and shops:** the `CATEGORIES` array (`usBuy`, `usOrder`, `inBuy`, `inOrder`).
- **Recipient:** the `EMAIL_TO` constant.

## Hosting
A single static `index.html` served by GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/root`). Upload a new `index.html` to update the live page. Changes show up in a minute or two.
