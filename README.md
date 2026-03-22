# cxyml-demo

A server-side rendered blog built with [Cxy](https://cxy-lang.org) and the
[cxyml](https://github.com/cxy-lang/cxyml) plugin. Demonstrates compile-time
HTML templating, SQLite-backed posts, and a fully async HTTP server — all from
the Cxy standard library.

## What it does

- **Home page** — lists all posts from a SQLite database in a responsive grid
- **Post page** — renders the full article with a reading-optimised layout
- **New post** — a form that submits JSON and inserts a new row into the database
- **About page** — explains the stack and how cxyml works
- **Static files** — the stylesheet is streamed off disk via `SendFile` (zero copy)

## How it works

Templates are written in `.cxyml` files or as inline triple-quoted strings inside
`render()` methods. The `cxyml` compiler plugin transforms them into direct
`os <<` stream writes at compile time — there is no runtime template engine and
no allocations per request.

```
GET /           → queries SQLite → HomePage.render(&resp.body())
GET /post/:slug → queries SQLite → PostPage.render(&resp.body())
GET /posts/new  → NewPostPage.render(&resp.body())
POST /posts     → json.parse[NewPostRequest] → db.addPost() → 302 redirect
GET /about      → AboutPage.render(&resp.body())
GET /style.css  → SendFile("static/style.css")
```

## Project structure

```
cxyml-demo/
├── src/
│   ├── main.cxy               # HTTP server and route wiring
│   ├── models.cxy             # Post and NewPostRequest structs
│   ├── db.cxy                 # BlogDb class (schema, seed data, queries)
│   ├── components/
│   │   ├── navbar.cxy         # Sticky glass-effect navigation bar
│   │   └── post_card.cxy      # Post preview card
│   └── pages/
│       ├── home_page.cxy/ml   # Post grid with empty-state guard
│       ├── post_page.cxy/ml   # Full article reading view
│       ├── new_post_page.cxy  # New post form (submits JSON via fetch)
│       ├── about_page.cxy     # About this demo
│       └── not_found_page.cxy # 404 page
└── static/
    └── style.css              # Served via SendFile — no string copy
```

## Getting started

### 1. Install dependencies

```bash
cxy package install
```

This fetches the `cxyml` plugin package and places it under `.cxy/packages/`.

### 2. Start the server

```bash
cxy package run start
```

This builds the project and starts the blog on **http://localhost:8080**.

> **Note:** run the command from the project root so the server can find
> `static/style.css` and `blog.db` at their relative paths.

### 3. Open the app

| URL                          | What you see              |
| ---------------------------- | ------------------------- |
| http://localhost:8080/       | Post listing (home)       |
| http://localhost:8080/post/… | Individual post           |
| http://localhost:8080/posts/new | New post form          |
| http://localhost:8080/about  | About this demo           |

The database (`blog.db`) is created automatically on first run and seeded with
four sample posts. Subsequent restarts reuse the existing database.

## Tech stack

| Concern       | Solution                          |
| ------------- | --------------------------------- |
| Language      | [Cxy](https://cxy-lang.org)       |
| Templates     | cxyml plugin (compile-time SSR)   |
| HTTP server   | `stdlib/http.cxy`                 |
| Database      | SQLite via `stdlib/sqlite.cxy`    |
| JSON parsing  | `stdlib/json.cxy`                 |
| Static files  | `SendFile` (kernel-level copy)    |