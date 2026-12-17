# Grabit Marketplace

E-commerce storefront built with Next.js 15 App Router, NextAuth v4, React 19 Server Actions, and Tailwind CSS v4, backed by an external REST API.

![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![NextAuth](https://img.shields.io/badge/NextAuth.js-4-000000?style=flat-square)

## Architecture

- **Backend Integration**: Stateless frontend talking to an external e-commerce API configured via `process.env.API`.
  - Read operations live in `src/api/*.api.ts` (products, categories, subcategories, brands, orders, wishlist, password reset).
  - Cart and checkout mutations are implemented as Next.js Server Actions in `src/CartActions/` and `src/checkoutActions/`, reading the user's API JWT via `src/utilities/getMyToken.ts`.
- **Authentication & Route Protection (`src/auth.ts`, `src/middleware.ts`)**:
  - NextAuth `CredentialsProvider` posts email/password to `${process.env.API}/auth/signin`, decodes the returned JWT (`jwt-decode`), and stores `{ user, token, id }` in the NextAuth JWT session.
  - `src/middleware.ts` enforces:
    - Authenticated users hitting `/login` or `/register` redirect to `/`.
    - Unauthenticated users hitting `/cart`, `/profile`, `/allorders`, or `/wishlist` redirect to `/login`.
    - `/forgotpassword/resetpassword` requires a `resetVerified` cookie, otherwise redirects to `/forgotpassword`.
- **State & UI**:
  - `CartContext` and `LoadingContext` (`src/context/`) synchronize client cart badge/totals and global loading state.
  - Forms use `react-hook-form` + `zod` schemas (`src/app/schema/`) with Radix UI primitives (`src/components/ui/`) and `sonner` toasts.

## App Routes (`src/app/`)

- Public: `/`, `/products`, `/products/[id]`, `/categories`, `/categories/[id]`, `/brands`
- Auth & Recovery: `/login`, `/register`, `/forgotpassword`, `/forgotpassword/resetcode`, `/forgotpassword/resetpassword`
- Protected: `/cart`, `/wishlist`, `/profile`, `/allorders`, `/checkout/cashPayment`, `/checkout/onlinePayment`
- API Routes: `/api/auth/[...nextauth]`, `/api/verifyResetCode`

## Structure

```text
src/
├── api/               # External REST API fetchers
├── app/
│   ├── _components/   # Feature UI (Navbar, MainSlider, CategorySlider, SingleProduct, AuthShell, etc.)
│   ├── api/           # NextAuth & reset-code route handlers
│   ├── schema/        # Zod validation schemas for auth, profile, and checkout
│   └── ...            # App Router pages (products, cart, checkout, wishlist, profile, allorders)
├── CartActions/       # Server actions: add, get, update quantity, remove, clear cart
├── checkoutActions/   # Server actions: cashPayment & onlineCheckout
├── components/ui/     # Radix + CVA UI primitives
├── context/           # CartContext, LoadingContext
├── types/             # Domain & NextAuth module augmentation types
├── utilities/         # getMyToken.ts (NextAuth session token extraction)
├── auth.ts            # NextAuth configuration
└── middleware.ts      # Route protection & reset-password cookie guard
```

## Environment & Run

Create `.env.local`:

```env
API=https://your-ecommerce-api-base-url
NEXT_URL=http://localhost:3000
NEXTAUTH_SECRET=your-nextauth-secret
```

```bash
npm install
npm run dev    # Runs next dev --turbopack
npm run build  # Production build with Turbopack
npm run lint   # ESLint check
```
