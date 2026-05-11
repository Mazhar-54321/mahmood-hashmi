# Day 1 — What is Payload CMS and Why It Exists

## What is a CMS?

CMS stands for **Content Management System**.

It's a tool that lets you manage the content of a website — like blog posts, product listings, user profiles — without writing raw database queries every time.

Think of it like this:

- Your **database** is a warehouse full of boxes.
- A **CMS** is the manager who organizes those boxes, labels them, and gives you a nice desk to work from.

---

## What is Payload CMS?

Payload is a **headless CMS** built with **Node.js** and **TypeScript**.

Let's break that down:

### "Headless"

A traditional CMS (like WordPress) gives you both:

1. A backend to manage content
2. A frontend to display it (themes, templates)

A **headless** CMS gives you only the backend. It stores and serves your content via an **API**. You build your own frontend — in any framework you want (like Next.js).

### "Built with Node.js + TypeScript"

Payload runs on JavaScript on the server side. The config is written in TypeScript, which means you get autocomplete and type safety when setting it up.

---

## Why Does Payload Exist?

Most headless CMS options fall into two buckets:

| Type                    | Example            | Problem                                                |
| ----------------------- | ------------------ | ------------------------------------------------------ |
| Hosted/SaaS             | Contentful, Sanity | You don't own your data. Monthly cost. Vendor lock-in. |
| Self-hosted but complex | Strapi             | Heavy, slow, feels bloated                             |

Payload was built to solve this:

- **Self-hosted** — your server, your database, your data
- **Code-first** — you define everything in TypeScript config, not a GUI
- **Next.js native** — from Payload v3, it runs _inside_ your Next.js app. No separate server needed.
- **Lightweight and fast** — no unnecessary bloat

---

## The Big Idea

In Payload v3 (the current version), your project looks like this:
