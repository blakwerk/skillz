# Examples — scheduling end to end

Worked flows showing the contract: check → calendar → schedule → report, plus the
not-connected, draft, fix and failure paths.

---

## Example 1 — Schedule a single post

**User:** "Schedule this Instagram carousel for Tuesday at 9am."

1. `getBrandSettings`: brand found, time zone Europe/Amsterdam.
2. Checks: 6 slides at 1080x1350, caption 1,140 chars, AI label off (no AI media).
3. `getScheduledPosts`: Tuesday 9:00 is free.
4. `createScheduledPost`: Instagram `POST`, six images, auto-publish on.
5. Report: "Scheduled for Tue 8 Dec, 9:00 Amsterdam time, auto-publish on. Post id 4821…,
   planner link …"

No "confirm?" prompt: the user's request was the approval.

---

## Example 2 — Fan one reel out to three networks

**User:** "Post this reel to IG, TikTok and YouTube Shorts on Thursday."

- Confirms all three networks are connected in the brand; flags any that isn't.
- Fills `instagramData` (`REEL`), `tiktokData` (`title`, privacy), `youtubeData` (`short`,
  title, `madeForKids: false`). AI labels set because the voiceover is AI.
- One `createScheduledPost` with three providers; reports one id and the planner link.

---

## Example 3 — Due within 24 hours

**User (Monday 20:00):** "Get this out tomorrow at 9."

- Due in 13 hours → created with `draft: true`.
- Report: "Saved as a draft for Tue 9:00, because it's due within 24 hours. Open it in the
  planner to publish: …"

---

## Example 4 — Fix, don't delete

**User:** "Wednesday's caption has a typo."

- `getScheduledPosts` → finds the post and its full `info`.
- `updateScheduledPost` with the same `info`, caption corrected. Records the new id (the uuid
  stays the same).
- If the user instead says "remove Wednesday's post": don't delete. Flag it for a human with
  title, brand, date and time, auto-publish on, deadline and planner link.

---

## Example 5 — Not connected

- `getBrandSettings` fails. Return a schedule table (post · network · date/time · zone) and
  say: "Connect Metricool in Settings → Connectors and I'll schedule these." Claim nothing was
  posted.

---

## Example 6 — Partial failure

- 10 posts: 8 succeed, 2 fail (one YouTube post missing `madeForKids`, one video too large).
- Report both lists with ids and errors; fix the 2 and re-attempt only those.
