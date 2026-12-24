# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | Myat Phone Han |
| **Nickname** | Justin |
| **Student ID** | 692115508 |
| **Section** | 701 |

## How to run

```bash
cd lab05
npm install      # once, after git clone: downloads Express and EJS into node_modules
npm test         # Tasks 1–6
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My pages

| Address | Template | Data it gets |
|---|---|---|
| `/` | `home.ejs` | `title`, `shop` |
| `/menu` | `menu.ejs` | `title`, `items` (all 9 items) |
| `/menu?category=drink` | `menu.ejs` | `title`, `items` (only that category) |
| `/menu/:id` (e.g. `/menu/F01`) | `item.ejs` | `title`, `item` |
| `/about` | `about.ejs` | `title`, `shop` |
| any other address, or an unknown item id (status 404) | `404.ejs` | `title` |

## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](screenshot.png)

## What I learned today

`<% %>` runs code such as loop or if, `<%= %>` shows a value on the page, and `<%- %>` is used to include partials. Partials let us write the header and footer once and use them on every page, so a change only has to be made in one place.

## AI-use statement

I used Claude for debugging and explantion for the instructions on task 6