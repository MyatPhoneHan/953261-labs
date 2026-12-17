# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | Myat Phone Han |
| **Nickname** | Justin |
| **Student ID** | 692115508 |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/hello` | 200, a hello message |
| `GET /api/shop` | 200, the shop |
| `GET /api/menu` | 200, all 9 items |
| `GET /api/menu?category=drink` | 200, only the items in that category |
| `GET /api/menu/:id` | 200, one item · 404 `{ error }` if the id is unknown |
| `POST /api/orders` | 201, the new order · 400 `{ error }` for an unknown item or a bad qty |
| `GET /api/orders` | 200, an array of all orders |
| `DELETE /api/orders/:id` | 204, no body · 404 `{ error }` if the order is unknown |
| any other `/api` address | 404 `{ error: "No route METHOD /path" }` |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

400 means the request is bad. 404 means the thing you asked for doesn't exist. The orders disappear after a restart because the order is only stored in the javascript array which resets when app.js restarts.

## AI-use statement

Used Claude to explain how to write some code in app.js and used it to clearly show me the API requests and answers i need to check
