# Bill-splitter

Claude Code First Project

A one-page bill splitter that runs in any web browser: iPad, Android, phone or computer.

## What it does

- **By item:** add people and items, then tap who shared each item. Shared items are split equally between the people picked.
- **Evenly:** enter one amount and split it equally between everyone.
- **Tax and tip:** tax as a percentage or a fixed amount; tip as a percentage, on the bill before or after tax. Both are shared in proportion to what each person had.
- **Exact cents:** shares are rounded to the cent, and any leftover cents go to the largest shares, so the parts always add up to the total.
- **Copy summary:** copies a short text to paste into a group chat.
- **Undo, Clear, Load example:** your bill is saved in your browser between visits.

## How to use it

Open `index.html` in a web browser. Everything is in that one file: HTML for the layout, CSS for the look, and JavaScript for the math. It needs no install and no build step.

> On iPad or iPhone, the Files app preview does not run JavaScript, so open the page through a web link instead, such as GitHub Pages (below).

## Put it online for free with GitHub Pages

1. On GitHub, open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and press **Save**.
3. After a minute, the page is live at `https://<your-username>.github.io/Bill-splitter/`, and anyone can open it without an account.

## How the math works

See `calc()` in `index.html`:

1. Each item's price is divided equally between the people who shared it.
2. Tax and tip are worked out on the subtotal, then each person pays the same fraction of them as of the food.
3. Everyone's exact share is converted to cents and rounded down; the few cents left over go to the people whose shares were rounded down the most.
