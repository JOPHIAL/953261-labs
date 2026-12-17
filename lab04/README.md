# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** |Kyaw Su Yee Ywal|
| **Nickname** | Jophial |
| **Student ID** | 692115504 |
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
| --- | --- |
| `GET /api/hello` | 200, greeting message |
| `GET /api/shop` | 200, the shop object |
| `GET /api/menu` | 200, all 9 menu items |
| `GET /api/menu?category=drink` | 200, menu items in that category |
| `GET /api/menu/:id` | 200, one menu item (404 if not found) |
| `POST /api/orders` | 201, the saved order (400 if bad `itemId` or `qty`) |
| `GET /api/orders` | 200, all saved orders |
| `DELETE /api/orders/:id` | 204, no body (404 if order id not found) |
| Any other `/api/...` | 404, `{ error: "No route <method> <url>" }` |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between 400 and 404? Why are your orders gone after a restart?_
404 is for things that cannot be found cause its a wrong address while 400 is for invalid things cause its a bad address.  


## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
Gemini for understanding the lecture and understanding the code 