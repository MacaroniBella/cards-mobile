# Card writing queue

On a deck's **Facts** tab, **Request writing** puts every Candidate card in that deck into the
writing queue (optionally with a note for the writer). Nothing is written until the queue is
worked. A Claude session with the **Cards Supabase** connector does that, using the steps below.
You can run it by hand ("work the card writing queue") or as a scheduled task.

## What a request holds

Table `writing_requests`: one row per request, per deck.

| Column | Meaning |
|---|---|
| `status` | `queued` → `in_progress` → `done`, or `cancelled` (only while still queued) |
| `fact_ids` | The Candidate cards in the deck when the request was made (already-queued ones are skipped) |
| `drafted_ids` | The cards that have been written so far |
| `note` | The requester's note for the writer |
| `result_note` | What the writer reports back (shown on the deck page) |

## Instructions for the Claude session that works the queue

1. Run `select writing_queue();`. It returns:
   - `guide`: the house style guide ("Cards — Q&A Writing Style Guide"), stored as the Workshop's writing guide (`app_settings.writing_guide`, edited in the app under Facts → Writing guide). If it is empty, stop and say so. Don't write cards without it.
   - `requests`: each open request, oldest first. Each has its deck (title, subtitle, description), the requester's `note`, and the `facts` still to write. Every fact has its text, source, tags, notes, key figures and date period.
2. For each fact, write a **front** (the question or prompt side) and a **back** (the answer side). Follow the guide exactly, and the request's `note` where it adds to the guide.
   - Judge the sensitivity tier for each fact on its own, as the guide says, not by the deck's theme.
   - End the back with a "Scan…" call to action only when the fact's `qr_page` is true. Otherwise, the back is just the answer.
   - Use only what the fact says. Don't add claims.
   - Keep the cards in one deck distinct from one another.
3. Save each card as soon as it is written:
   `select submit_card_draft('<request id>', '<fact id>', '<front>', '<back>');`
   This sets the fact's front and back and moves it from Candidate to **Draft**. It returns `false`, and changes nothing, if someone changed the card's status in the meantime. Escape single quotes in SQL by doubling them.
4. Skip a fact rather than force a card from it if it is too thin, unclear or doubtful. Note why.
5. When a request's facts are all done or skipped, close it:
   `select finish_writing_request('<request id>', '<short note: e.g. 2 skipped: F123 too thin, F456 duplicate of F455>');`
6. Report per deck: how many were drafted, which were skipped and why.

A request left `in_progress` (for example, if a run stopped midway) shows up again in
`writing_queue()` with only its unwritten facts, so the next run picks it up where it stopped.
