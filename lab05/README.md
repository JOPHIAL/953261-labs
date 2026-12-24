# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | KYAW SU YEE YWAL |
| **Nickname** | JOPHIAL |
| **Student ID** | 692115504 |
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
|/|home.ejs|title,shop|
|/menu|menu.ejs|title,items|
|/menu/:id|item.ejs|title,item|
|/about|about.ejs|title,shop|
| `/` | `home.ejs` | `title`, `shop` |
| _add one row for each of your routes_ | | |

## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between `<% %>`, `<%= %>` and `<%- %>`? Why do we use partials?_
<% %> doensn't allow antyhing to show up anything on the page while <%= %> allows it and it is safe while <%- %> is not safe and we only use it for include.
we use partials because it is efficient for the changes we want to make to be changed in all the linked places instead of manually changing all of them one by one. 

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_

I used gemini for checking errors and explanaing concepts. 
