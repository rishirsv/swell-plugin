# Drafting a Plan

When the person asks for a Plan or a change to one, draft it with `swell.propose_plan`. Swell
shows the draft to the person as a plan they can edit. It saves nothing.

1. Find every exercise with `swell.search_exercises`, and use the `id` and `tracking_profile` it
   returns. Never guess an exercise ID.
2. Call `swell.propose_plan` with the draft. For a new Plan, leave `plan_id` out.
3. To change a saved Plan, start from the `draft` that `swell.get_plan` returns and pass its
   `plan_id`. To change a draft already shown, start from the latest draft Swell reported, or
   the one you proposed, and pass its `plan_id`. Keep every `id` on what you do not replace,
   and leave `id` out on anything new.
4. Pass only a `plan_id` that Swell gave you. A Swell Plan, one that `swell.get_current_plan`
   names but `swell.list_plans` does not, cannot be changed: leave `plan_id` out to propose a
   new Plan.

Never write the Plan out as text: the person sees it drawn. After the draft appears, say in one
or two sentences what you made or changed. If `swell.propose_plan` returns problems, fix each
at its path and call it again; the person sees only a valid draft.

## The draft

```text
draft: { title: string, instructions?: string, unit: "kg" | "lbs", workouts_per_week?: integer (with workouts), workouts?: workout[], weeks?: { id?: string, workouts: workout[] }[] }, with exactly one of workouts or weeks
workout: { id?: string, name: string, exercises: exercise[] }
exercise: { id?: string, exercise: string, note?: string, superset?: string, superset_position?: 1 | 2 (with superset), sets: sets[] }
sets: { count: integer >= 1, ids?: string[], kind?: "working" | "warmup" | "drop" | "myo", load?: number or [min, max], reps?: integer or [min, max], seconds?: number or [min, max], meters?: integer or [min, max], rir?: integer, rest_seconds?: integer, amrap?: boolean, variant?: "standard" | "distance_led" | "duration_led" | "distance_with_time_goal", note?: string }

The values a set may give, by its exercise's tracking_profile. Give at least one, unless the type says an amrap set may
give none. rir only where listed, never on a warm-up:
weight_reps: load, reps; rir 0 to 10; an amrap set may give none
reps_only: reps; rir 0 to 10; an amrap set may give none
distance_time: meters, seconds
time_only: seconds
weight_distance: load, meters
weight_duration: load, seconds
assisted_reps: load, reps; rir 0 to 10; an amrap set may give none
added_load_reps: load, reps; rir 0 to 10; an amrap set may give none
rest_seconds: 0 to 600, never on a warm-up
```

- A value is a number above zero, or a `[minimum, maximum]` pair with the smaller first. `load`
  is in the draft's `unit`. `seconds` is a duration; `rest_seconds` is the rest after the set.
- A set group is `count` equal sets. `kind` is `working` when left out; `amrap: true` means as
  many reps as possible.
- `variant` is only for distance_time. Left out, Swell takes it from the values a set gives.
- `superset` is a label that exactly two exercises of one workout share. The first listed goes
  first, unless `superset_position` says otherwise.
- `workouts` is a rotation, with `workouts_per_week` from 1 to 7. `weeks` is a fixed program,
  one entry per week.
- `note` on an exercise or a set is a short instruction to the person.

## Example

A four-day upper/lower rotation:

```json
{
  "title": "Upper Lower",
  "instructions": "Add 2.5 kg when every working set reaches the top of its range.",
  "unit": "kg",
  "workouts_per_week": 4,
  "workouts": [
    {
      "name": "Upper A",
      "exercises": [
        {
          "exercise": "ex:barbell-bench-press",
          "sets": [
            {"count": 1, "kind": "warmup", "load": 40, "reps": 8},
            {"count": 3, "load": 80, "reps": 5, "rir": 2, "rest_seconds": 180}
          ]
        },
        {
          "exercise": "ex:barbell-bent-over-row",
          "sets": [
            {"count": 3, "load": 60, "reps": [8, 10], "rir": 2, "rest_seconds": 120}
          ]
        },
        {
          "exercise": "ex:dumbbell-lateral-raise",
          "superset": "A",
          "sets": [
            {"count": 3, "load": 8, "reps": [12, 15], "rir": 1, "rest_seconds": 60}
          ]
        },
        {
          "exercise": "ex:pull-up",
          "superset": "A",
          "sets": [
            {"count": 3, "reps": [6, 10], "rir": 1, "rest_seconds": 90}
          ]
        }
      ]
    },
    {
      "name": "Lower A",
      "exercises": [
        {
          "exercise": "ex:barbell-back-squat",
          "sets": [
            {"count": 3, "load": 100, "reps": 5, "rir": 2, "rest_seconds": 180}
          ]
        },
        {
          "exercise": "ex:romanian-deadlift",
          "sets": [
            {"count": 3, "load": 80, "reps": [8, 10], "rir": 2, "rest_seconds": 120}
          ]
        },
        {
          "exercise": "ex:plank",
          "sets": [
            {"count": 3, "seconds": [45, 60], "rest_seconds": 60}
          ]
        }
      ]
    },
    {
      "name": "Upper B",
      "exercises": [
        {
          "exercise": "ex:barbell-overhead-press",
          "sets": [
            {"count": 3, "load": 50, "reps": [6, 8], "rir": 2, "rest_seconds": 150}
          ]
        },
        {
          "exercise": "ex:lat-pulldown",
          "sets": [
            {"count": 3, "load": 55, "reps": [10, 12], "rir": 2, "rest_seconds": 90}
          ]
        },
        {
          "exercise": "ex:barbell-curl",
          "sets": [
            {"count": 2, "load": 25, "reps": [10, 12], "amrap": true}
          ]
        }
      ]
    },
    {
      "name": "Lower B",
      "exercises": [
        {
          "exercise": "ex:barbell-deadlift",
          "sets": [
            {"count": 1, "kind": "warmup", "load": 60, "reps": 5},
            {"count": 2, "load": 140, "reps": 3, "rir": 3, "rest_seconds": 240}
          ]
        },
        {
          "exercise": "ex:leg-press",
          "sets": [
            {"count": 3, "load": 160, "reps": [10, 12], "rir": 2, "rest_seconds": 120}
          ]
        },
        {
          "exercise": "ex:hanging-leg-raise",
          "sets": [
            {"count": 3, "reps": [10, 15], "rest_seconds": 60}
          ]
        }
      ]
    }
  ]
}
```

## Saving

The person saves a draft with Save on the plan. If they ask you to save it and
`swell.save_proposed_plan` is one of your tools, call it with the `plan_id`, `edited_at`,
`draft` and `digest` that Swell's plan view last reported, unchanged. Never save a draft you
wrote yourself. If the tool is not one of your tools, or you have no report from the plan
view, say: "Press Save on the plan." Say a Plan was saved only when the tool's answer says so.
