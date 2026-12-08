# The hook checkpoint (reviewed mode)

The one place the batch waits for the user. It runs after the Critic's hook pass and before any
script, voiceover, video or design, so a rewrite costs nothing in production. Skipped entirely
when the user asked for a **fully automated** batch.

## The card: four lines, nothing else

One card per piece, numbered, in one message. Brevity is the point: no reasoning, no scores, no
mechanism names, no caption.

```
3 · Reel · Tue 9:00
Idea:    Portfolios get views, not replies
Hook:    "Brands open it. Then nothing."
Payoff:  Best sample first, niche in line 1, email visible
Visual:  Inbox refreshing, zero new mail
```

- **Idea** — one sentence or a fragment.
- **Hook** — the on-screen text hook (the caption's first line isn't shown).
- **Payoff** — the specific thing the viewer walks away with, in one line.
- **Visual** — the visual hook: frame one of a reel, or the cover of a carousel or image.
- Same four lines for every format. With twins on, add a second `Hook:` and `Visual:` pair
  labeled `Twin`.
- Open questions for the user (if any) go in a short list under the cards, each with the best
  guess already made.

## Reading the reply

The user answers "good" or "weak" per card, in any compact form ("1 good, 2 weak, rest good",
"all good but 4"). They don't give reasons, and none are asked for.

- **good** → the piece continues to script and production.
- **weak** → rewritten, then shown again as a new card (only the rewritten cards are sent):
  - 1st weak: a new hook and visual on a different mechanism and angle, same idea and payoff,
    through `hook-writer`'s fail tests and the Critic again.
  - 2nd weak: a sharper payoff and a new hook.
  - 3rd weak: swap in a different idea from the week's shortlist, and say so on the card.
- A card with no verdict yet is not approved. If the reply is ambiguous for a card, ask about
  that card only.

**No pass, no ship.** A piece is produced and scheduled only after a "good". There is no
cutoff: the batch waits. If a slot's date passes while a piece waits, drop that piece from
the slot and say so; never ship it unapproved.

## The hook bank

Append every verdict to the hook bank in project memory (`hook-writer` reads it before
writing): date, good/weak, the hook, the idea. Record only what the user said; never add a
reason they didn't give. `hook-writer`'s `references/scoring.md` has the format.

## After the checkpoint

- Record each piece's verdict and number of rounds in `posts.json` (`review`).
- Never change an approved hook later in the run. If the script pass or Compliance needs a
  different hook, send that piece back through the checkpoint.
