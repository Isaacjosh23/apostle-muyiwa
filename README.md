# Tribute Website & Letter Moderation Platform

A tribute website honouring a church leader. Visitors browse a photo gallery and videos and write personal tribute letters. Every letter goes into a **moderation queue**, and an admin approves it before it appears publicly.

**Live site:** [apostle-muyiwa.vercel.app](https://apostle-muyiwa.vercel.app)

---

## Features

### Public site
- An animated intro (a rose sketch that blooms), a hero carousel, and featured photos and videos.
- **Gallery** with category tabs and a full-screen lightbox, plus a **video** page with a modal player.
- **Tribute letters**: a form built with React Hook Form and validated with **Zod**, with friendly inline error messages.
- Approved letters can be browsed, sorted and opened in a reading modal.
- Smooth motion with Framer Motion, a responsive layout and a mobile navigation menu.

### Admin dashboard (protected)
- Supabase Auth login, with middleware protecting all admin routes.
- **Moderation queue**: review each letter in detail and set it to *pending*, *approved* or *declined*.
- Status badges, and a dashboard that refreshes automatically as new letters arrive.
- Admin API routes check the session and only accept valid status values.

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router, API routes), React 19, TypeScript |
| Forms & validation | React Hook Form, Zod |
| Animation | Framer Motion |
| Styling | Tailwind CSS v4 |
| Backend | Supabase (PostgreSQL, Auth) |
| Hosting | Vercel |

## Project structure

```
src/app/                      # home, gallery, videos, letters, admin
src/app/api/letters/          # public letter submission
src/app/api/admin/letters/    # admin list + approve / decline (PATCH)
src/components/letters/       # letter form, list, sort/filter, modal
src/components/admin/         # queue table, detail modal, status badges, auto-refresher
src/lib/validation/           # Zod schemas
```

## Running it locally

```bash
git clone https://github.com/Isaacjosh23/apostle-muyiwa.git
cd apostle-muyiwa
npm install
```

Create a `.env.local` file:

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

```bash
npm run dev   # http://localhost:3000
```

---

Built by **Ebhamen Joshua Isaac** · [GitHub](https://github.com/Isaacjosh23) · [LinkedIn](https://www.linkedin.com/in/joshua-ebhamen-4904aa344)
