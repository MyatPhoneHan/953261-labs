# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | Myat Phone Han |
| **Nickname** | Justin |
| **Student ID** | 692115508 |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._
![My Kad Café page](screenshot.png)

## What I learned today

`fetch` needs `await` twice because the first one waits for the server's response and the second waits for the body to be read as JSON. While waiting, my page shows "Loading menu…", and if it fails, it shows a red error message instead.

## AI-use statement

I used Claude to explain the error messages and some code that i didn't know how to read
