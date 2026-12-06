# Cards of Alexandria — Workshop

One browser tool for the whole Cards pipeline, on desktop and phone:

**Sources → Facts → Decks → Marketing**, plus a **Desk** for tasks and brainstorms.

It reads and writes live to the **Cards Supabase database**, the same one the
fact autopilot (gather → grade → load) fills. Nothing is stored only in the browser.

| Section | What you do there |
|---|---|
| **Home** | Pipeline counts, what's coming up (scheduled posts, due tasks, launches), focus decks, best-performing content |
| **Sources** | Books, courses, podcasts: wishlist → acquired → queued → mining → mined. Each shows how many facts it produced and how many reached a deck |
| **Facts** | Search and filter all facts (status, deck, source, tag, QR, fact-check). Bulk-assign to decks, tag, set status. Full-screen workspace with Save & next for writing the front and back of each card |
| **Decks** | Every deck with progress toward its target, launch stage (not started → in production → pre-launch → launched), launch date, price, shop link. **Request writing** queues all of a deck's Candidate cards for Claude to write (see [WRITING_QUEUE.md](WRITING_QUEUE.md)) |
| **Marketing** | Board (idea → draft → scheduled → published), calendar, and insights by channel, format and deck. Each piece can promote several decks and feature specific facts, and stores its caption or email copy and its results (impressions, engagement, clicks, sales, revenue, ad spend) |
| **Desk** | Tasks with due dates, and brainstorm notes per deck |

It installs to your home screen as an app and is hosted free on GitHub Pages.

---

## Signing in

Open the site and sign in with your Supabase account (email + password).
If you don't know the password, use **Forgot or never set a password?** to get a reset link.

Only accounts listed in the `workshop_members` table can read or change anything.
The page itself is public, but without a member sign-in it shows no data.

### One-time Supabase setting for email links

Sign-in links and password-reset links send you back to the site, so Supabase must allow its address:

1. Supabase dashboard → **Authentication → URL Configuration**.
2. Under **Redirect URLs**, add your site address, for example
   `https://macaronibella.github.io/cards-mobile/`.
3. While you're there, check **Authentication → Sign In / Providers** and turn **off** "Allow new users to sign up".
   (The database already refuses anyone who isn't a member, but there's no reason to allow sign-ups.)

Password sign-in works without step 2.

### Giving someone else access

Have them sign up or invite them from the Supabase dashboard (**Authentication → Users → Invite**), then run:

```sql
insert into public.workshop_members (user_id)
select id from auth.users where email = 'their@email.com';
```

---

## How the data is organised

Existing tables (`facts`, `decks`, `tags`, `fact_tags`, `fact_decks`) are unchanged in shape. The Workshop added:

| Table / column | Holds |
|---|---|
| `sources` | One row per book/course/podcast. Backfilled from the facts' book titles |
| `facts.source_id` | Link from each fact to its source. A trigger fills it for every new fact the autopilot loads, creating the source if needed and marking it *mined* |
| `facts.needs_fact_check` | The "Needs a fact-check" flag |
| `decks.stage`, `launch_date`, `category`, `genres`, `price`, `product_url`, `notes` | Launch tracking |
| `marketing_items` | Every post, email and ad: channel, format, stage, copy, decks promoted, facts featured, dates, results (`metrics` JSON) |
| `workshop_tasks`, `workshop_notes` | Desk |
| `app_settings` | The card writing guide |
| `writing_requests` | The card writing queue: one row per deck request, with the facts requested and the ones drafted so far |
| `workshop_members` | Who may use the Workshop |

Server functions used by the page: `workshop_overview()`, `search_facts(p)`, `save_fact(p)`,
`facts_bulk(ids, action, value)`, `delete_fact(id)`, `delete_deck(id)`, `request_deck_writing(deck, note)`, `cancel_writing_request(id)`.
The writing queue is worked with `writing_queue()`, `submit_card_draft(request, fact, front, back)` and `finish_writing_request(id, note)`.
All run with the signed-in user's permissions, so the member check applies to them too.

---

## Hosting (GitHub Pages)

Repo → **Settings → Pages** → Source **Deploy from a branch**, branch **main**, folder **/ (root)**.
The site is at `https://<user>.github.io/cards-mobile/`.

**Add to home screen**: iPhone Safari → Share → *Add to Home Screen*; Android Chrome → ⋮ → *Install app*.

**Updating**: push to `main`. Pages are fetched from the network first, so the next open shows the new version.
If something looks stale, bump `CACHE` in `sw.js`.

---

## Older Google Sheets app

The previous phone app, which talked to the master Google Sheet through Apps Script,
is kept at `sheets.html` in case you still need it. It is not connected to Supabase.
