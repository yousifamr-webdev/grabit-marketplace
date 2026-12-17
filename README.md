# Grabit Marketplace

Full-featured e-commerce storefront built with Next.js App Router, NextAuth, and Tailwind CSS.

![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![NextAuth](https://img.shields.io/badge/NextAuth.js-4-000000?style=flat-square)

## Features

- Product catalog, category/brand filtering, and product detail views
- Shopping cart, wishlist, and order history (`allorders`)
- Cash on delivery and online checkout flows
- Authentication with registration, login, password reset, and profile management

## Structure

```text
src/
├── api/               # REST API client functions (products, categories, brands, orders, auth)
├── app/               # Next.js App Router pages, layouts, and route handlers
├── CartActions/       # Server actions for cart CRUD
├── checkoutActions/   # Cash & online checkout server actions
├── components/ui/     # Radix-based UI primitives
├── context/           # Cart & loading React contexts
├── types/             # TypeScript domain types
└── utilities/         # Token & helper utilities
```

## Setup

```bash
npm install
npm run dev
```

Required environment variables (`.env.local`):

```env
API=
NEXT_URL=http://localhost:3000
NEXTAUTH_SECRET=
```
