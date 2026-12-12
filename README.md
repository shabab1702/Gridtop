# Gridtop

Gridtop is a game top-up storefront built with plain HTML, CSS, and JavaScript. Pick a game, enter your player ID, confirm the account name, choose an amount, pay, and track the order. Prices are shown in Bangladeshi taka (৳).

> **Demo project.** No real payment, account lookup, or delivery takes place. See [Demo behavior](#demo-behavior).

## Features

- **Game catalog** with 8 items: Free Fire, PUBG Mobile, Mobile Legends, Genshin Impact, Call of Duty Mobile, Valorant, Steam Wallet, and Google Play Gift Card
- **Search and filters** by name or currency, and by category (Mobile games, PC games, Gift cards)
- **Account check before paying:** enter your ID, check the account name, and confirm it is yours before the order can be placed
- **Per-game ID validation** with hints (for example, Mobile Legends asks for a User ID and Zone ID, Genshin Impact asks for a UID and server, Valorant asks for a Riot ID like `Name#TAG`)
- **Amount picker** with a "Best value" badge and a live order summary showing the total in taka
- **Payment methods:** bKash, Nagad, Rocket, and Visa / Mastercard
- **Order tracking:** every order gets a code (like `GT123456`) and a status timeline. Look it up on the My orders page
- **Gift cards** ask for an email address instead of a player ID
- **Responsive design** with a mobile menu, dark theme, and reduced-motion support

## Getting started

No build step, no dependencies, no install.

1. Download or clone this repository.
2. Open `index.html` in your browser.

An internet connection is only needed for the Google Fonts (Inter and Sora). The site still works without them, using system fonts.

## Project structure

```
Gridtop/
├── index.html   # Page structure and home sections
├── style.css    # All styling and responsive rules
└── script.js    # Game data, checkout, order tracking, routing
```

## How it works

- **Single page, hash routing.** Views switch with the URL hash (`#games`, `#game-free-fire`, `#order-GT123456`, `#orders`), so no server is needed.
- **Game data** lives in the `GAMES` array at the top of `script.js`. Each game defines its ID fields, validation rules, amounts, prices, and delivery time.
- **Orders** are saved in your browser's `localStorage` (the 20 most recent), so they only appear on the device and browser where they were placed.

### Adding a game

Add a new object to the `GAMES` array in `script.js`:

```js
{ id: "my-game", name: "My Game", cat: "mobile", cur: "Coins", h: 120, ini: "MG", eta: "1-5 min", tag: "New", best: 1,
  fields: [{ id: "uid", label: "Player ID", ph: "e.g. 12345678", re: /^\d{8}$/, hint: "8 digits.", err: "Enter an 8 digit ID." }],
  pk: [[100, 90], [500, 430]] }
```

`pk` is a list of `[amount, price in taka]` pairs, `h` sets the card color, and `cat` is `mobile`, `pc`, or `cards`.

## Demo behavior

- Account names shown during the account check are **generated from the ID you type**. A live store would fetch the real name from the game or a top-up provider.
- Order status progress is **simulated** with a timer.
- **No payment is processed** and no credit is sent.
- Game names belong to their respective owners.

## Built with

- HTML5
- CSS3 (custom properties, grid, flexbox)
- Vanilla JavaScript (no frameworks or libraries)
- Google Fonts: Inter and Sora
