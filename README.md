# Elysian Royale Hotel Booking

A production-ready luxury hotel booking website built with Next.js 15, Tailwind CSS, Framer Motion, Supabase-ready configuration, and Razorpay order creation.

## Features

- Responsive dark blue and gold luxury design
- Home, room listing, room detail, booking, confirmation, and admin pages
- Date selection and availability API
- Validated online booking form
- Razorpay payment order route with demo fallback
- Booking, room, and customer management dashboards
- SEO metadata and Open Graph configuration
- Loading states and smooth Framer Motion sections

## Setup

```bash
npm install
npm run dev
```

Copy `.env.example` to `.env.local` and add Supabase and Razorpay keys when you want live integrations.

Without Razorpay keys, `/api/razorpay/order` returns a demo order so the booking flow works locally.

## Supabase

Run `supabase/schema.sql` in your Supabase SQL editor to create `rooms`, `bookings`, and `customers` tables with row-level security policies. The app ships with demo data for local previews and is ready to replace those reads with Supabase queries using `lib/supabase.ts`.
