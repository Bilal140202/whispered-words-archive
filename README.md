# Unsent Letters

An anonymous space to write a letter you never intend to send, and to read other people's. React + Vite frontend, Supabase for storage, shadcn/Radix components, MacOS-ish styling.

This repository and [UnsentLetters](https://github.com/Bilal140202/UnsentLetters) hold near-identical copies of the same app; this is the earlier one.

## What it does

- Write a letter with no login; it is stored in Supabase and appears in the public feed.
- Read the public letters.
- A snapshot modal for viewing a single letter.

## Run it

```bash
npm install
npm run dev
```

It expects a Supabase project: `src/integrations/supabase/client.ts` holds the project URL and the public anon key, so point those at your own project (and check the row-level security rules on the letters table) before running it in public.

## What it does not do

- No moderation, no reporting, no rate limiting: anything posted is public immediately.
- No accounts, so no way to edit or delete a letter after posting.
- No tests.
