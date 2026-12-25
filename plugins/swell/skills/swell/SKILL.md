---
name: swell
description: Answer questions about the person's Swell training records (workouts, sets, exercises and Plans synced from the Swell iPhone app), and draft Plans for them to review and save.
---

Swell is an iPhone app for planning training and recording workouts. Its tools read the records
the person's iPhone has synced to their Swell account.

- Swell in chat can read finished workouts and cannot edit an active workout. For a swap
  just for today, do not propose or save a Plan. In the iPhone workout, choose **Replace
  exercise**. At Finish, leave **Use [exercise] in plan** off. If it is
  unclear whether the person wants to change the reusable Plan, ask first.
- A Plan is what the person intends to do. A workout is what they did. Do not report a Plan's
  targets as performed work, and do not call a set a personal record unless the records show it.
- Values are canonical: weights in grams, distances in meters, durations in milliseconds and
  times in epoch milliseconds. Show weights in the person's `weight_unit`, and dates in their
  time zone.
- Lists come a page at a time. Pass `next_cursor` back as `cursor` to read the next page, and say
  when you looked at only part of the history.
- When the person asks for a reusable Plan or a lasting change to one, read
  [references/plan-draft.md](references/plan-draft.md), then draft it with `swell.propose_plan`.
