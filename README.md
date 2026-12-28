
# 📚 Next Library

**An online library for discovering books and authors — built with Next.js 16, React 19 and MongoDB.**

Browse popular and new releases, explore authors, keep a shelf of favourites and write reviews.
Admins manage the whole catalogue from a built-in panel, with AI-generated book quotes.

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?logo=mongodb&logoColor=white)](https://mongoosejs.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Auth.js](https://img.shields.io/badge/Auth.js-NextAuth_v5-7C3AED?logo=auth0&logoColor=white)](https://authjs.dev/)
[![pnpm](https://img.shields.io/badge/pnpm-workspace-F69220?logo=pnpm&logoColor=white)](https://pnpm.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)

[Features](#-features) ·
[Tech stack](#-tech-stack) ·
[Getting started](#-getting-started) ·
[Scripts](#-scripts) ·
[Project structure](#-project-structure) ·
[Architecture](#-architecture) ·
[Testing](#-testing)

</div>

---

## ✨ Features

### For everyone

| | |
|---|---|
| 🔥 **Home page** | "Popular" (highest rated) and "New" (recently added) book carousels |
| 📖 **Book catalogue** | Search, genre filters, sorting (title, year, rating) and pagination |
| 🧾 **Book page** | Cover, description, a memorable quote, author, genres, average rating and all reader reviews |
| ✍️ **Authors** | Author directory with book counts, sorting, and author pages with biography and bibliography |
| 🌍 **Two languages** | Russian (default) and English, switchable from any page (`/ru/…`, `/en/…`) |

### For signed-in readers

| | |
|---|---|
| ❤️ **Favourites** | Add or remove books from your favourites from any card; your own shelf at `/favourites` |
| ⭐ **Reviews** | Rate a book from 1 to 5 and leave a comment (one review per book); edit or delete your reviews at `/reviews` |
| 📈 **Live ratings** | A book's rating is recalculated automatically whenever a review is added, changed or removed |

### For administrators

| | |
|---|---|
| 🛠️ **Admin panel** | Create, edit and delete **books**, **authors** and **genres** at `/admin` |
| 🖼️ **Image uploads** | Book covers and author portraits are uploaded through the panel and stored in MongoDB |
| 💬 **AI quotes** | One click in the book form asks Google Gemini for a quote from the book (several models tried in turn); the quote is saved with the book |
| 🛡️ **Safe deletes** | An author who still has books cannot be deleted |

### Under the hood

- 🔐 Credentials authentication with NextAuth v5 (JWT sessions, 7 days) and bcrypt-hashed passwords
- 🚦 Route protection in the request proxy for four access groups: guest-only auth pages, private pages, admin pages and public pages
- ⚡ Cached data with `cacheComponents`, `cacheLife` and tag-based invalidation (`updateTag`) after every change
- 🦴 Skeleton loading states, empty states and error boundaries with retry
- 📜 Virtualised lists for long collections

---

## 🧰 Tech stack

| Area | Technology |
|------|------------|
| Framework | [Next.js 16](https://nextjs.org/) (App Router, Server Components, Server Actions), [React 19](https://react.dev/) |
| Language | TypeScript 5 |
| Database | MongoDB with [Mongoose 9](https://mongoosejs.com/), run locally in Docker together with mongo-express |
| Auth | [NextAuth (Auth.js) v5](https://authjs.dev/), Credentials provider, bcrypt |
| Internationalisation | [next-intl](https://next-intl.dev/) — `ru` (default) and `en` |
| Forms & validation | [React Hook Form](https://react-hook-form.com/) + [Zod 4](https://zod.dev/) |
| UI | [Tailwind CSS 4](https://tailwindcss.com/), [Headless UI](https://headlessui.com/), [React Icons](https://react-icons.github.io/react-icons/), [Embla Carousel](https://www.embla-carousel.com/), [TanStack Virtual](https://tanstack.com/virtual), [React-Toastify](https://fkhadra.github.io/react-toastify/) |
| AI | [Google Gen AI SDK](https://ai.google.dev/) (Gemini) |
| Testing | [Jest 30](https://jestjs.io/) + [Testing Library](https://testing-library.com/) (jsdom) |
| Code quality | ESLint 9 (Next config, Prettier plugin), Prettier, EditorConfig |
| Package manager | [pnpm](https://pnpm.io/) |

---

## 🚀 Getting started

### 1. Prerequisites

- **Node.js** 20 or newer
- **pnpm** — [installation guide](https://pnpm.io/installation)
- **Docker** with Docker Compose — [get Docker](https://www.docker.com/get-started/)
- **make** — on Windows: `choco install make` (install [Chocolatey](https://chocolatey.org/install) first if you don't have it)

### 2. Configure environment variables

Create a `.env.local` file in the project root (ask your mentor for a ready-made one). It is used by both Next.js and Docker Compose.

| Variable | Purpose |
|----------|---------|
| `MONGO_INITDB_ROOT_USERNAME`, `MONGO_INITDB_ROOT_PASSWORD`, `MONGO_INITDB_DATABASE` | MongoDB container credentials and database name (also used by `mongo-init.sh` to create the app user) |
| `ME_CONFIG_MONGODB_ADMINUSERNAME`, `ME_CONFIG_MONGODB_ADMINPASSWORD`, `ME_CONFIG_MONGODB_SERVER`, `ME_CONFIG_MONGODB_URL` | mongo-express connection to MongoDB |
| `ME_CONFIG_BASICAUTH_USERNAME`, `ME_CONFIG_BASICAUTH_PASSWORD` | login for the mongo-express web UI |
| `DATABASE_URI` | MongoDB connection string used by the app (the container listens on `localhost:27017`) |
| `DATABASE_USER`, `DATABASE_PASSWORD` | database user credentials |
| `AUTH_SECRET` | secret for signing NextAuth sessions — generate one with `npx auth secret` |
| `AUTH_TRUST_HOST` | set to `true` when running behind a proxy or outside Vercel |
| `GEMINI_API_KEY` | Google Gemini API key for generating book quotes in the admin panel ([get a key](https://aistudio.google.com/apikey)) |

> ⚠️ `.env*` files are git-ignored — never commit real credentials.

### 3. Install and run

```bash
# install dependencies
pnpm install

# start MongoDB + mongo-express (run from the project root)
make up-dev

# fill the database with sample authors, genres and books
pnpm seed

# start the app in development mode
pnpm dev
```

| Service | URL |
|---------|-----|
| 📚 Next Library | <http://localhost:3000> (redirects to `/ru`) |
| 🍃 mongo-express | <http://localhost:8081> |
| 🗄️ MongoDB | `mongodb://localhost:27017` |

For a production run: `pnpm build && pnpm start`.

### 4. Create your first account

Open **Sign up**, fill in your name, e-mail and password, and choose a role: **User** for a reader account or **Admin** to unlock the admin panel. The seed script adds catalogue data only, not user accounts.

> 🎓 Choosing the role at sign-up is a learning convenience of this template. A production app would assign admin rights on the server instead.

---

## 📜 Scripts

| Command | What it does |
|---------|--------------|
| `pnpm dev` | Start the development server |
| `pnpm debug-dev-cache` | Development server with Next.js cache debugging enabled (`NEXT_PRIVATE_DEBUG_CACHE=1`) |
| `pnpm build` | Production build |
| `pnpm start` | Serve the production build |
| `pnpm lint` | Run ESLint |
| `pnpm test` | Run the Jest test suite |
| `pnpm test:watch` | Jest in watch mode |
| `pnpm seed` | Reset and seed authors, genres and 100 books (`scripts/seed_db.ts`) |

### Docker (`Makefile`)

| Command | What it does |
|---------|--------------|
| `make up-dev` | Build if needed and start MongoDB + mongo-express in the background |
| `make build-dev` | Build the images |
| `make start-dev` / `make stop-dev` | Start / stop the existing containers |
| `make down-dev` | Stop and remove the containers and network (data volumes are kept) |

---

## 🗂️ Project structure

```text
library_next_template/
├── src/
│   ├── app/
│   │   ├── [locale]/
│   │   │   ├── (auth)/                 # sign in, sign up, password recovery (parallel @image slot)
│   │   │   ├── (mainInterface)/
│   │   │   │   ├── (public)/           # home, books, book page, authors, author page
│   │   │   │   └── (dashboard)/        # favourites, reviews, admin panel
│   │   │   ├── 403/                    # access denied page
│   │   │   └── not-found.tsx
│   │   └── api/
│   │       ├── auth/[...nextauth]/     # NextAuth handlers
│   │       ├── books/[id]/image/       # serves book covers from MongoDB
│   │       └── authors/[id]/image/     # serves author portraits from MongoDB
│   ├── actions/                        # server actions: auth, AI quotes
│   ├── components/
│   │   ├── client/                     # interactive UI kit (inputs, selects, cards, modal, pagination…)
│   │   └── server/                     # header, nav menu, logo, link buttons
│   ├── models/                         # Mongoose models: Book, Author, Genre, Review, User
│   ├── providers/                      # favourites store, toasts
│   ├── i18n/                           # next-intl routing and request config
│   ├── shared/                         # constants, hooks, types, utilities
│   ├── auth.ts                         # NextAuth configuration
│   └── proxy.ts                        # locale handling + route access control
├── lib/
│   ├── modules/                        # data access + server actions per domain
│   │   ├── books/  authors/  genres/  reviews/  users/
│   └── mongoose.ts                     # cached MongoDB connection
├── messages/{en,ru}/                   # translation files
├── scripts/seed_db.ts                  # database seeding
├── __tests__/                          # Jest + Testing Library tests
├── public/                             # images and icons
├── docker-compose.dev.yaml             # MongoDB + mongo-express
├── mongo-init.sh                       # creates the app database user
└── next_library_spec.pdf               # project specification
```

---

## 🏛️ Architecture

### Access control

Every request goes through `src/proxy.ts`, which adds the locale prefix and checks the session role against four route groups:

| Group | Routes | Who can open them |
|-------|--------|-------------------|
| 🌐 Public | `/`, `/books`, `/books/[id]`, `/authors`, `/authors/[id]`, `/403` | everyone |
| 🔑 Auth | `/signIn`, `/signUp`, `/passwordRecovery` | guests only |
| 👤 Private | `/favourites`, `/reviews` | signed-in users and admins |
| 🛡️ Admin | `/admin/**` (book, author, genre forms and management lists) | admins only |

The navigation menu adapts to the role: guests see Home, Books and Authors; signed-in users also see Favourites and Reviews.

### Data model

```mermaid
erDiagram
    AUTHOR ||--o{ BOOK : writes
    BOOK }o--o{ GENRE : "tagged with"
    BOOK ||--o{ REVIEW : receives
    USER ||--o{ REVIEW : writes
    USER }o--o{ BOOK : "favourites"

    AUTHOR {
        string name
        string bio
        number birthYear
        number deathYear
        binary image
    }
    BOOK {
        string title
        string description
        number year
        number rating
        string quote
        binary image
    }
    GENRE {
        string title
    }
    REVIEW {
        number rating "1-5"
        string comment
    }
    USER {
        string name
        string email
        string role "USER or ADMIN"
    }
```

### Data flow

- **Reads** happen in Server Components through functions in `lib/modules/*` that use `cacheLife` and `cacheTag`.
- **Writes** go through Server Actions (`*.actions.ts`), validated with Zod. After each successful change they call `updateTag(...)`, so cached pages refresh immediately.
- **Images** are stored as binary data in MongoDB and served by the `/api/{books,authors}/[id]/image` route handlers with long-lived cache headers.
- **Ratings** are kept in sync by Mongoose hooks on the Review model, which re-average a book's reviews after each save or delete.

---

## 🧪 Testing

```bash
pnpm test          # run once
pnpm test:watch    # re-run on changes
```

Tests live in `__tests__/` and use Jest with jsdom and Testing Library. They currently cover the core UI components: `Button`, `Input` and `ItemCard`, including its colour variants.

---

## 🗺️ Known limitations

- 🔁 **Password recovery** has a form but no backend yet: no e-mail is sent.
- 👑 **Admin role** is chosen by the user at sign-up (see [Create your first account](#4-create-your-first-account)).
- 🤖 **AI quote generation** in the book form needs a valid `GEMINI_API_KEY`; without it, the button shows an error toast and the quote has to be typed in manually.

---

Built as a learning project for modern full-stack development with Next.js · Specification: [`next_library_spec.pdf`](./next_library_spec.pdf)

</div>
