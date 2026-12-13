# Sparta progress: weekly goal, 11 stages, in-app progress card

*   **Author:** Orel Chalfon
*   **Status:** Proposed (two review rounds applied, 2026-12-13)
*   **Date:** 2026-12-13

--------------------------------------------------------------------------------

## Overview

Sparta Gym members log their workouts in the app on their phones, between sets. Today the app records what they did (sessions, sets, total volume), but it gives no sense of progress over weeks and months, and nothing encourages a member to come back next week.

This design adds a private sense of progress built on a signal that doesn't depend on the saved target weight: **showing up**, inferred from when sets were logged.

*   **Weekly goal.** Each member has a goal of 2 or 3 workouts a week. One inline card on `/areas` shows how the week is going, and treats rest as part of training.
*   **11-stage ladder.** Credited workouts move the member through 11 stages with original Sparta names (the "Forge" set, from אבן to לב ספרטא). Each stage has an emblem whose "aura" grows more intense within the existing design system. A member who trains 3 times a week reaches the top in about 1.5–2 years.
*   **Never goes down.** The stage comes from a running total that only grows, so a stage a member reaches stays theirs, even after a break.

Everything is computed in TypeScript from the workout history already stored in Supabase. Nothing is added to the in-set tap path, and there are no new tables, migrations, RPCs or scheduled jobs. Two values live in the member's existing Supabase `user_metadata`: their goal, and the highest stage whose "new stage" card they have seen.

**In one line:** count credited workout days (qualifying, at most 1 a day and 4 a week), show the week against the member's goal, map the running total onto 11 named stages, and show it in one card when the member opens the app.

All member-facing copy is Hebrew in the plural ("אתם"). That is the gender-neutral address PRODUCT.md uses for a mixed men-and-women gym.

## The Problem

### What members lack today

*   **No reason to return next week.** History shows past sessions, but nothing ties this week to the next or shows long-term progress.
*   **No feedback on consistency.** A member can't see at a glance whether they are on track this week.

A related problem, the red "skip rest" button on the rest screen, is fixed by a separate, earlier change (see Non-Goals).

### Why the obvious fixes don't work

*   **Rewarding sets or volume** rewards tapping ״סיימתי סט״ ("I finished a set"), not training. Weight and reps in `set_logs` are copied from the saved target (`log_set` in `supabase/migrations/20261009032148_workout_sessions.sql`), so "volume" isn't what was lifted.
*   **Rewarding strength gains** has the same flaw. "Beating your best" today means "raised the saved target", which a member can inflate. Rewarding it pushes unsafe weight jumps and makes the member's own history unreliable.
*   **Daily streaks and push notifications** work by penalty and interruption.
    *   A missed day resets a streak, which punishes rest days and the gym's fixed schedule (closed Saturday, early close Friday).
    *   Push interrupts members outside the app, and needs infrastructure the app doesn't have: `public/sw.js` has no push handler.

## Goals

*   **G1: weekly progress at a glance.**
    *   On every open of `/areas` with no active workout and outside the quiet window (G6), one inline card shows credited workout days this week against the member's goal.
    *   The goal is 2 by default, and the member can change it to 3, or back, from the card.
*   **G2: long-term progress.** `/history` shows the member's current stage (number, and the Forge name once approved), its emblem, and "עוד {toNext} אימונים לשלב הבא" ("{toNext} more workouts to the next stage").
*   **G3: rewards encourage rest, not rushing.**
    *   At most 1 credited day per Israel calendar day and 4 per Sunday–Saturday week.
    *   No credit for sets, volume, speed or skipped rest.
    *   Card copy never asks for another workout, and never says "פספסתם" ("you missed") or "עוד לא" ("not yet").
*   **G4: never goes down.** The stage is computed from a cumulative count of credited days, and the rules only ever loosen (TP §2), so the stage can't drop. The one exception: a member deleting their own `set_logs` or `workout_sessions` rows through the raw API, which only affects their own private, cosmetic stage. No app code deletes workout data.
*   **G5: no surprise for existing members.** On first load, a member with past history starts at their computed stage silently (no stage-up card). Only later increases get a one-time stage-up card.
*   **G6: respects Shabbat.**
    *   No progress card from Friday 14:00 (inclusive) to Saturday 21:00 (exclusive), Israel time. Friday 14:00 is the gym's Friday closing time, per `GYM.hours` in `src/components/landing/content.ts`.
    *   A pending stage-up card waits until the window ends.
    *   No external Hebrew or sunset calendar is used.
*   **G7: no new server infrastructure and nothing new in the tap path.**
    *   No new tables, migrations, RPCs or scheduled jobs.
    *   No change to the exercise or rest screens. `log_set` is unchanged.
*   **G8: correct and checkable.** All rules are pure, deterministic TypeScript in one module, covered by an assert-based self-check script. That includes the per-session summary, Israel time-zone and week boundaries, the daily and weekly caps, the qualifying minimums, stage thresholds, silent start, the quiet window and card choice.
*   **G9: measurable effect.**
    *   **Metric:** among members with at least one set in a window, the average weekly share who have at least 2 *active days* in a week. An active day is a distinct Israel date with at least 6 `set_logs` rows.
    *   **Comparison:** the 8 full weeks after launch against the 8 full weeks before.
    *   **Method:** a fixed SQL query (`docs/designs/sparta-progress-g9.sql`, Implementation §14), run by hand in the Supabase dashboard. No new analytics or telemetry in v1.
    *   **Known limits:**
        *   The query is a simplified proxy of the credited-day rule (no machine or minute minimums, no weekly cap), applied the same way to both windows.
        *   It can't separate the feature's effect from season or new members joining.
        *   The round-1 UX fixes ship just before this feature and confound the comparison.

## Non-Goals

*   Web push notifications or any notification sent while the app is closed.
*   Leaderboards, sharing or any comparison between members. Everything is private.
*   Perks, discounts or anything with real-world value. Stages are cosmetic.
*   Points ("XP" or "נקודות") shown anywhere in the app.
*   Daily streaks, and any loss of stage or progress.
*   Credit for sets, volume, speed, rest or balance across areas.
*   Strength credit or "new record" markers, until members can log what they actually lifted (a separate future feature).
*   Jewish holiday handling beyond Shabbat (deferred).
*   New tables, migrations, RPCs, scheduled jobs or changes to `log_set`.
*   Any change to the exercise or rest screens or to `ActiveWorkoutBar`. This includes the pre-existing invisible red glow on ״סיימתי סט״ and the trophy (see Risks).
*   A settings page. The goal is changed on the card.
*   **The round-1 UX fixes**, which ship as a separate, earlier change:
    *   the rest-screen button swap;
    *   plural trophy copy ("סיימתם");
    *   the other singular-masculine strings ("סיים אימון", "בצע", the areas page meta);
    *   the factual "העליתם מ-X ל-Y ק״ג" ("you raised it from X to Y kg") trophy line.
*   New analytics, telemetry or event tracking.
*   Any card or greeting during the Friday 14:00 – Saturday 21:00 window.
*   **Notices left out on purpose:**
    *   a "workout still open" subline on `ActiveWorkoutBar`;
    *   a per-session "this day counted" line on `/history/$sessionId`;
    *   a second "start lighter" line on the returning message;
    *   a "previous workout was closed automatically" card.

## Open Questions

*   **Q1: owner sign-off (gates showing names, not launch).**
    *   The gym owner must approve the Forge names, including "לב ספרטא" for stage 11.
    *   Until then, `SHOW_STAGE_NAMES = false` in `progress.ts`, and every surface shows "שלב {stageNumber}" alone.
    *   After approval, flip that one constant (Implementation §1).
*   **Q2: metadata merge (informational, doesn't block).** Does GoTrue `updateUser({ data })` merge top-level keys or replace them? The design reads, spreads and writes, so it is safe either way.

## Critical User Journeys (CUJs)

### CUJ 1: Member checks the week before training

*   **Given**:
    *   a signed-in member with goal 3 and 1 credited day this week;
    *   no active session;
    *   Sunday–Thursday, or Friday before 14:00.
*   **When**: they open the app on `/areas`, on any open that day.
*   **Then**:
    *   The card slot shows a skeleton while loading, then "1 מתוך 3 אימונים השבוע" ("1 of 3 workouts this week"), a 3-segment ring filling counter-clockwise from the top, and the "שינוי" ("change") control.
    *   The slot's height is reserved from the first render, so the area grid doesn't move when the card's data arrives, and never waits for it.

### CUJ 2: Member finishes a workout and moves up a stage

*   **Given**: a member one credited day below the next stage threshold.
*   **When**: they finish a qualifying day (through the finish button or the 4-hour idle close), then later open `/areas` with no active workout, outside the quiet window.
*   **Then**:
    *   The stage-up card shows the stage-4 emblem with the large ember glow, "עליתם לשלב 4: גחלת" ("You moved up to stage 4: ember"; "עליתם לשלב 4" while names are off) and "15 אימונים עד כה" ("15 workouts so far").
    *   `celebrated_stage_id` in `user_metadata` is set to `ember`, keeping the existing metadata (including `full_name`).
    *   The card stays for the rest of that page view. On a later navigation, once the write has landed, the week card shows instead.
    *   If `/history` opens first, it shows stage 4 and no card. The card waits for `/areas`.

### CUJ 3: Existing member opens the app for the first time after launch

*   **Given**: a member whose past history computes to stage 7, with no `celebrated_stage_id` stored.
*   **When**: they open `/areas` with no active workout (at any time, including the quiet window), or `/history`.
*   **Then**:
    *   No stage-up card appears.
    *   `celebrated_stage_id` is set to `iron` (stage 7).
    *   `/history` shows "שלב 7 · ברזל" ("שלב 7" while names are off).

### CUJ 4: Member who trains every day

*   **Given**: goal 3, and qualifying days Sunday through Friday, with two sessions on Monday.
*   **When**: the week's credit is computed.
*   **Then**:
    *   4 days are credited. Monday's second session adds nothing, and Thursday and Friday earn nothing.
    *   From Tuesday on, the card reads "יעד השבוע הושג · גם מנוחה בונה כוח" ("This week's goal is met · rest builds strength too").

### CUJ 5: Member returns after a month away

*   **Given**: a member at stage 5 whose last credited day was 4 weeks ago.
*   **When**: they open `/areas`.
*   **Then**:
    *   The card reads "טוב לראות אתכם שוב. השלב שלכם נשמר" ("Good to see you again. Your stage was kept."), on every open until their next credited day. It never mentions how long they were away.
    *   `/history` still shows stage 5.

### CUJ 6: Friday afternoon and Shabbat

*   **Given**: any member, from Friday 14:00 to Saturday 20:59, Israel time.
*   **When**: they open `/areas`.
*   **Then**:
    *   No card is shown, not even a greeting, and no space is reserved.
    *   A pending stage-up card stays pending, and `celebrated_stage_id` is not raised. A silent start may still be written.
    *   `/history` still shows the correct stage.
    *   On the first open of `/areas` at or after Saturday 21:00, the stage-up card appears.

## Technical Plan (Architecture)

### Shape of the change

There are four layers. Data flows upward, from Supabase to the UI. The only write goes from the UI back to `user_metadata`.

```text
 Supabase (unchanged)                 Server (TanStack Start)            Browser
 ───────────────────                  ───────────────────────            ───────────────────────────────
 workout_sessions ──┐
                    ├─ RLS-scoped ──▶ listProgressSessions()  ──JSON──▶  useQuery ["sessions","progress","summary"]
 set_logs ──────────┘   select        (GET server fn, paged;              │
                                       summarizeSession() per             ▼
                                       session)                           computeProgress(summaries,       ◀── user_metadata
                                                                            { now, goal, celebratedStageId })   (weekly_goal,
                                                                           │  pure, in src/lib/progress.ts       celebrated_stage_id)
                                                                           ▼                                      ▲
                                                               ┌───────────┴────────────┐                         │
                                                               ▼                        ▼                         │
                                                     /areas: ProgressCard      /history: StageSummary             │
                                                     (stage-up or week card)   (stage, emblem, N to next)         │
                                                               │                                                  │
                                                               └── stage-up card shown, or silent start ──────────┘
                                                                   writeProgressMeta({ celebrated_stage_id })
                                                                   (read current metadata, spread, write)
```

*   **Data:** existing tables only. No migration.
*   **Server:** one new read-only server function next to the existing ones in `src/lib/workout.functions.ts`. It fetches rows and calls the pure `summarizeSession` on each session.
*   **Rules:** one pure TypeScript module, `src/lib/progress.ts`, with no React, Supabase or `Date.now()` inside. It holds every rule:
    *   the per-session summary and machine key;
    *   scoring, stages and the quiet window;
    *   card choice;
    *   the "only raise the celebrated stage" comparison;
    *   the stage label.

    The self-check can therefore test all of it.
*   **UI:** two new components (the card on `/areas`, the stage summary on `/history`), one emblem component, and one hook that joins the query, the user metadata and the rules.

### TP §1. Data source: `listProgressSessions`

A new GET `createServerFn` with `requireSupabaseAuth` middleware, built the same way as `listSessions`.

*   **Query:** `workout_sessions` with embedded `set_logs(exercise_id, exercise_name, area, completed_at)`, ordered by `started_at, id`. RLS already limits rows to the signed-in member.
*   **Paging:** by sessions, `PAGE_SIZE = 25` per request, looping until a short page comes back. `set_logs` is never paged directly. About 300 sessions is about 12 server-to-Supabase calls per fetch. A larger page size is a Future Improvement.
*   **Summary:** each session's rows go through the pure `summarizeSession(id, logs)` in `progress.ts`, which returns one summary, or `null` for a session with no sets:

    ```text
    ProgressSession {
      id: string
      firstSetAt: ISO string     // earliest set completed_at
      lastSetAt: ISO string      // latest set completed_at
      sets: number               // count of set_logs rows
      machineKeys: string[]      // distinct exercise_id ?? `${area}:${exercise_name}`
    }
    ```

    *   The machine key is the same formula as `groupByExercise` in `src/lib/workout.format.ts`, so a deleted exercise (null `exercise_id`) still counts as one machine.
    *   The keys are sent, not just a count, because qualifying is judged per day and needs distinct machines across that day's sessions.
*   **Payload:** two years of history is about 300 sessions and 6,000 sets. That comes to about 100 KB of summaries uncompressed, against several hundred KB of raw rows.
*   **Status is ignored.** Active, completed and idle-closed sessions are all summarised. Duration comes from the first set to the last, never from `completed_at`. So the finish button (`completed_at = now()`) and the 4-hour idle close (`completed_at` = the last set) score the same, and a late finish tap can't pad a session.
*   **Known limit:** a full recompute on every fetch. The code carries the comment `shortcut: full history fetched and summarised per request; upgrade to a closed-week checkpoint or a SQL aggregate if responses get slow`.

### TP §2. Rules: `src/lib/progress.ts` (pure)

**Time.** All times are converted to Israel local time with `Intl.DateTimeFormat` (`timeZone: "Asia/Jerusalem"`) via `formatToParts`. Week maths uses `Date.UTC` and `getUTCDay()` on the Israel calendar date, so daylight-saving changes can't shift a day or a week. Neither the server's time zone nor the device's affects the result. `today` always means `israelDay(now)`.

| Piece | Rule |
|---|---|
| `summarizeSession(id, logs)` | `null` if `logs` is empty. Otherwise the min and max `completed_at`, the count, and the distinct machine keys |
| `israelDay(iso)` | `"YYYY-MM-DD"` of the Israel calendar date |
| `weekKey(day)` | the Sunday that starts that day's week, `"YYYY-MM-DD"` |
| `daysBetween(a, b)` | `b - a` in whole days |
| Day of a session | `israelDay(firstSetAt)`. A session that crosses midnight belongs to the day it started |
| `qualifyingDay(sessionsOfDay)` | Sums the day's sessions. Total sets `>= MIN_SETS` (6); distinct machine keys across the day `>= MIN_MACHINES` (2); the sum of each session's `lastSetAt - firstSetAt` `>= MIN_MINUTES` (5). Summing per-session spans, rather than measuring the day's first set to its last, stops a morning set and an evening set from counting as a 12-hour workout |
| Why 5 minutes | The smallest default workout (2 machines × 3 sets, 45 s rest, no rest after a finished round) spans about 7 minutes from the first set to the last. 5 leaves room for members who skip some rest |
| `creditedDays(sessions)` | Groups sessions by Israel day and keeps the days that qualify, so each day earns at most one credit. Then allows **at most 4 per week** (`WEEKLY_CAP`), keeping each week's first 4 qualifying days in date order |
| `computedIndex` | `stageIndexForCount(total)`: the index of the last stage whose `threshold <= total` |
| Stage | `STAGES[computedIndex]`. There is no floor and no `max()` |
| `next`, `toNext`, `inStageFraction` | `next = STAGES[computedIndex + 1] ?? null`. `toNext = next ? next.threshold - total : 0`. `inStageFraction = next ? (total - stage.threshold) / (next.threshold - stage.threshold) : 1` |
| Week status | `credited` = credited days in the current week. `goal` = 3 only if `weekly_goal === 3`, else 2 (`DEFAULT_GOAL`). `creditedToday` = today is a credited day. `lastCreditedDay` = the latest credited day, or `null` |
| `inQuietWindow(now)` | true from Friday 14:00 (inclusive) to Saturday 21:00 (exclusive), Israel time |
| `celebratedIndex` | `stageIndexOf(celebrated_stage_id)`: -1 if missing or unknown |
| `needsSilentStart` | `celebratedIndex === -1` |
| `stageUp` | `!needsSilentStart && computedIndex > celebratedIndex` |
| `shouldRaiseCelebrated(stored, candidate)` | true only if `candidate` is above `stored` (an unknown `stored` counts as -1). Used by the metadata writer |
| `stageLabel(id)`, `stageUpLine(id)` | With `SHOW_STAGE_NAMES`: "שלב {stageNumber} · {nameHe}" and "עליתם לשלב {stageNumber}: {nameHe}". Without it: "שלב {stageNumber}" and "עליתם לשלב {stageNumber}" |

**Stages** (`STAGES`, in order). The `id` is stable and never changes when a name or threshold does.

| # | id | threshold | nameHe | English | band | heat |
|---|---|---|---|---|---|---|
| 1 | stone | 0 | אבן | stone | stone | 0 |
| 2 | ore | 3 | עפרה | ore | stone | 0 |
| 3 | spark | 8 | ניצוץ | spark | iron | 1 |
| 4 | ember | 15 | גחלת | ember | iron | 2 |
| 5 | flame | 25 | להבה | flame | iron | 3 |
| 6 | ingot | 40 | מטיל | ingot | steel | 1 |
| 7 | iron | 60 | ברזל | iron | steel | 2 |
| 8 | steel | 90 | פלדה | steel | steel | 3 |
| 9 | wall | 130 | חומה | wall | forged | 1 |
| 10 | citadel | 180 | מצודה | citadel | forged | 2 |
| 11 | heart | 250 | לב ספרטא | heart of Sparta | forged | 3 |

At 3 credited days a week, stage 2 comes in the first week, stage 4 after about 5 weeks, and stage 11 after about 83 weeks.

**Rule policy.** Rules only ever loosen: thresholds and minimums may go down, never up. This is what makes G4 hold. If a rule ever has to tighten, it applies only to sessions after a cutoff date written in code.

### TP §3. Member settings: `user_metadata`

*   **Keys.** Both sit next to the existing `full_name`, in the same snake_case.
    *   `weekly_goal`: 2 or 3.
    *   `celebrated_stage_id`: the highest stage whose stage-up card the member has seen, or the silent-start stage.
*   **Read:** from the `_authenticated` route context (`useRouteContext({ from: "/_authenticated" })`). Its `beforeLoad` calls `supabase.auth.getUser()` on navigation, so the value comes fresh from the server.
*   **Write: `writeProgressMeta(patch)`.**
    1. Call `supabase.auth.getUser()`.
    2. If the patch sets `celebrated_stage_id` and `shouldRaiseCelebrated(stored, patch.celebrated_stage_id)` is false, stop.
    3. Call `supabase.auth.updateUser({ data: { ...user.user_metadata, ...patch } })`.

    *   Spreading keeps `full_name` and any future keys, whether GoTrue merges or replaces.
    *   A write never lowers the celebrated stage it read.
    *   Two devices writing at the same moment can still leave the lower value. The worst case is that the stage-up card shows once more.
*   **When `celebrated_stage_id` is written:**
    *   *Silent start:* when the data is ready and `needsSilentStart` is true, write the computed stage and show no card. This happens on `/areas` with no active workout (including the quiet window), or on `/history`, whichever loads first.
    *   *New stage:* after the stage-up card has rendered on `/areas`, write the computed stage. The written value is **not** fed back into the current page, so the card stays until a later navigation brings the fresh metadata.
*   **When `weekly_goal` is written:** when the member uses "שינוי" on a week card and picks 2 or 3. The new goal shows right away from a local override, and it never affects the ladder. Until a member picks, the goal is 2 and nothing is written.
*   **Failure:**
    *   A failed `celebrated_stage_id` write is retried on the next open, which shows the stage-up card again.
    *   After a failed `weekly_goal` write, the old goal returns once the card remounts after the next navigation, and the member picks again.

### TP §4. Which card `/areas` shows

The slot in `areas.index.tsx` that renders `ActiveWorkoutBar` becomes: "`ActiveWorkoutBar` if a session is active, otherwise `ProgressCard`". `ProgressCard` hides itself during the quiet window (TP §5).

The card is chosen from current state on every render, by the pure `pickCard(progress, { now, hasActiveSession })`. It keeps no "already shown" state, so every open of `/areas` shows the same card for the same data.

| Kind | Condition | Copy (Hebrew / English) |
|---|---|---|
| none | active session, or `inQuietWindow(now)` | (no card, no reserved space) |
| stage-up | `stageUp` | emblem with large glow + `stageUpLine(id)` + "{total} אימונים עד כה" / "You moved up to stage {stageNumber}: {name}" + "{total} workouts so far" |
| week, returning | `lastCreditedDay !== null`, `daysBetween(lastCreditedDay, today) >= 14`, and `credited === 0` | "טוב לראות אתכם שוב. השלב שלכם נשמר" / "Good to see you again. Your stage was kept." |
| week, goal met | `credited >= goal` | "יעד השבוע הושג · גם מנוחה בונה כוח" / "This week's goal is met · rest builds strength too" |
| week, trained today | `creditedToday` | "{credited} מתוך {goal} השבוע · מנוחה היא חלק מהאימון" / "{credited} of {goal} this week · rest is part of training" |
| week, tally | otherwise | "{credited} מתוך {goal} אימונים השבוע" (when credited is 0: "שבוע חדש · יעד: {goal} אימונים") / "{credited} of {goal} workouts this week" ("New week · goal: {goal} workouts") |

Rows are checked top to bottom; the first match wins.

*   **Every week card** shows the week ring and the "שינוי" control. "שינוי" swaps itself for an inline [2] [3] choice in the same row, with no dialog. Picking one writes `weekly_goal` and closes the choice.
*   **Accepted cost:** a returning member sees the returning line on every open until their next credited day.
*   **Copy rules:**
    *   plural verbs and noun phrases only;
    *   no "פספסתם" or "עוד לא";
    *   in the rendered UI, every number goes in `<bdi>` with `tabular-nums`;
    *   "אימון אחד" for a count of 1, as `ActiveWorkoutBar` does;
    *   about 32 characters per line.

### TP §5. UI surfaces

*   **`ProgressCard` (`/areas`).**
    *   **Placement.** Inline in the existing slot, never a fixed overlay, so it doesn't collide with the fixed install prompt (`InstallPrompt`).
    *   **What it renders.** It uses one `now` per render, the same value passed to `pickCard`.
        *   During the quiet window: nothing.
        *   While loading: a fixed `h-28` (112px) box with `mb-5` and a skeleton. The space is held, so the area grid never waits and doesn't move when the data arrives.
        *   On error: nothing. The skeleton box goes away, which is the only case where the grid moves.
        *   When ready: the chosen card, in the same `h-28 mb-5` box.
    *   **Surface.** A neutral `bg-card` surface with a hairline border, and no accent fill (unlike `ActiveWorkoutBar`'s `bg-primary/10`).
        *   Red appears only as progress (the filled ring segments use `primary`), which DESIGN.md's One Red Rule allows ("the next action, progress, or 'you are here'").
        *   The one glow exception is the stage-up card's emblem.
    *   **Layout:** one row, `px-4`, items centred.
        *   The 72px emblem (stage-up card) or the 56px week ring (week card) sits at the inline start.
        *   Two text lines sit in the middle (`min-w-0`, each line truncates).
        *   The "שינוי" button sits at the inline end. In the open state, the [2] [3] buttons replace it in the same row.
        *   The card is not `overflow-hidden`, so the stage-up glow can spread past its edge.
    *   **Week ring.** 56px, stroke width 6, and `goal` segments with 6° gaps. Segments start at 12 o'clock and run counter-clockwise (the RTL reading direction). `min(credited, goal)` segments are filled with `primary`; the rest are `muted`.
    *   **Motion.** It fades in with the same `animate-in fade-in` utility the area tiles use, which the global reduced-motion rule already turns off.
    *   **Buttons.** "שינוי" is `Button variant="ghost" size="touch"`. The [2] [3] choices are `Button variant="outline" size="icon-touch"` with `aria-pressed`.
    *   **Screen readers.** The card keeps an empty `role="status"` region mounted, and fills its text once the card is known.
*   **`StageSummary` (`/history`, before the empty state and the session list).**
    *   It shows:
        *   the `md` emblem, with no large glow (the stage 9–11 halo still shows);
        *   `stageLabel(id)`;
        *   an in-stage progress bar;
        *   "עוד {toNext} אימונים לשלב הבא" ("עוד אימון אחד לשלב הבא" when `toNext` is 1);
        *   the help line "שלב שהשגתם נשאר שלכם, גם אחרי הפסקה" ("a stage you reached stays yours, even after a break").
    *   The bar is the existing `ui/progress.tsx` mirrored with `rtl:-scale-x-100`, because that component fills from the physical left.
    *   At stage 11 the "to next" line is replaced by "{total} אימונים עד כה". With empty history it shows stage 1 and "עוד 3 אימונים לשלב הבא".
    *   It has `mb-5` above the list.
*   **`StageEmblem({ stageId, size, celebrate })`.**
    *   One parameterised SVG component, final for all 11 stages. No hand-drawn artwork.
    *   **Medallion.** A near-black disc (Tailwind `bg-neutral-950`, as the auth panel uses) with a `ring-1 ring-white/10` edge, the same in light and dark themes. DESIGN.md gains a named exception for it.
    *   **Sizes:** `sm` is 40px, `md` is 72px.
    *   **Ring.** 11 arcs; stages 1..N are filled, the current stage included. Filled arcs are `neutral-400` while `heat` is 0 (stages 1–2), and ember from stage 3. Unfilled arcs are `neutral-800`.
    *   **Inner mark.** A round core whose material comes from `band`. Ember layers are added by `heat`, cumulatively: heat n draws every layer up to n. Exact values are in Implementation §8.
    *   **Glow.** Written as an arbitrary Tailwind shadow with explicit lengths, because the theme's `shadow-xl` and `shadow-md` ignore a shadow colour (see Risks).
        *   `celebrate` (the stage-up card only): the Red glow's lengths in ember at 30%.
        *   Stages 9–11, when not celebrating: a small ember halo.
        *   No other glow.
    *   **Accessibility.** `role="img"`; the `aria-label` is `stageLabel(stageId)`. The aura is never named.
*   **Not touched:** the exercise and rest screens, `log_set`, `ActiveWorkoutBar`, the dock.

### TP §6. Query and refresh

*   **`progressSessionsQO`** in `src/lib/workout.queries.ts`.
    *   Key `["sessions", "progress", "summary"]`, with three parts so it can't collide with `sessionQO(id)`'s `["sessions", id]`.
    *   `staleTime: 5 * 60_000`.
*   **The key must start with `"sessions"`.**
    *   `ActiveWorkoutBar.finish` invalidates every `["sessions", …]` key, so progress refreshes when a workout finishes, with no new code.
    *   Set logging on the exercise route invalidates only `["session", "active"]`, so a single set never triggers a rescan.
*   **Idle-closed sessions** are picked up on the next fetch after the stale time. Status is ignored (TP §1), so they need no special handling.
*   **Where it mounts:** the hook mounts only inside `ProgressCard` (on `/areas` with no active session) and inside `StageSummary` (on `/history`). Never in the `_authenticated` layout or the exercise route.

### TP §7. Checking the rules

*   **Self-check script:** `src/lib/progress.check.ts`, using `node:assert/strict`, run by a new `check:progress` script with `node --experimental-strip-types`.
    *   It requires Node 22.6 or later. Netlify builds on Node 22.
    *   No new dependency.
*   **Constraints this imposes on `progress.ts` and `progress.check.ts`, the two files Node runs:**
    *   relative imports with `.ts` extensions;
    *   every type exported;
    *   every type-only import written as `import type`. Node's type stripping fails on unmarked type imports, and typecheck won't catch that, because `verbatimModuleSyntax` is false;
    *   no enums or namespaces.
*   **Fixtures** use literal UTC instants, never built with the Intl code under test.
*   **Cases** (expected values given where an instant is listed):
    *   **Israel day and week:**
        *   `2026-12-12T21:30:00Z` (Sat 23:30) → day `2026-12-12`, week `2026-12-06`.
        *   `2026-12-12T22:30:00Z` (Sun 00:30) → day `2026-12-13`, week `2026-12-13`.
        *   A session crossing midnight belongs to its start day.
    *   **DST start** (Fri 2026-03-27 02:00):
        *   `2026-03-26T22:30:00Z` → day `2026-03-27`, week `2026-03-22`.
        *   `2026-03-27T00:30:00Z` → day `2026-03-27`.
        *   `2026-03-27T21:30:00Z` → day `2026-03-28` (00:30 at +3; a wrong +2 offset would give `2026-03-27`).
    *   **DST end** (Sun 2026-10-25 02:00):
        *   `2026-10-24T21:30:00Z` → day `2026-10-25`, week `2026-10-25`.
        *   `2026-10-24T23:30:00Z` → day `2026-10-25` (01:30 at +2).
    *   **Quiet window** (December, +2):
        *   `2026-12-11T11:59:00Z` → false
        *   `2026-12-11T12:00:00Z` → true
        *   `2026-12-12T18:59:00Z` → true
        *   `2026-12-12T19:00:00Z` → false
    *   **`summarizeSession`:**
        *   empty logs → `null`;
        *   a row with `exercise_id: null` counts as one machine under the key `area:exercise_name`;
        *   the same rows score the same whatever the session's status or `completed_at`, since the summary never sees them. This covers both "late finish vs idle close" and "an active session counts".
    *   **Qualifying and caps:**
        *   2 machines × 3 sets over about 7 minutes qualifies;
        *   a 5:00 span qualifies, a 4:59 span fails;
        *   5 sets fail and 6 pass; 1 machine fails and 2 pass;
        *   two short sessions on one day pass only when summed;
        *   a morning set plus an evening set fail on minutes;
        *   two qualifying sessions on one day count once;
        *   the 5th qualifying day in a week earns nothing.
    *   **Stages:**
        *   each threshold, and one below it;
        *   empty history → stage 1 with `toNext` 3;
        *   250 or more → stage 11 with `toNext` 0 and `inStageFraction` 1.
    *   **Celebrated stage:**
        *   missing or unknown → `needsSilentStart`, and no stage-up;
        *   computed above celebrated → `stageUp`;
        *   `shouldRaiseCelebrated` refuses equal or lower values.
    *   **Week:**
        *   `weekly_goal` missing, `"3"` or `4` → goal 2; `3` → goal 3;
        *   returning: 13 days → no, 14 days → yes, `lastCreditedDay` null → no.
    *   **Card choice:** every row of the TP §4 table, including stage-up winning over returning.
    *   **Labels:** `stageLabel` and `stageUpLine` with `SHOW_STAGE_NAMES` both on and off.

## Risks & Mitigations

| Risk | Effect | Mitigation |
|---|---|---|
| Progress query fails or is slow | No card or stage summary. On failure the skeleton box collapses, which moves the grid | The rest of `/areas` and `/history` works as today. Slow loads show the skeleton in reserved space, so there is no shift |
| Full-history recompute grows with tenure | More server-to-Supabase calls and a bigger payload each year | 5-minute stale time; refresh on finish only. The `shortcut:` comment names the upgrade |
| Metadata write fails | The stage-up card shows again, or the goal reverts | A floor write is retried on the next open; a goal write is picked again (TP §3) |
| Members can edit their own metadata and history (RLS `FOR ALL`) | A member can change their own goal, celebrated stage or stage | Private and cosmetic, so it only affects them. An unknown `celebrated_stage_id` falls back to silent start |
| A rule change re-levels members | Stages could jump | Rules only loosen (TP §2); stage ids are stable |
| Wrong device clock | The quiet window or "today" is off | Days and weeks come from server timestamps via `Intl`; only `now` uses the device |
| Owner hasn't signed off on the names | Names can't be shown | `SHOW_STAGE_NAMES = false` shows "שלב N" until approval (Q1) |
| G9 measurement is confounded | The effect can't be isolated | State the confounders; use the same proxy query for both windows |
| The large glow widens a DESIGN.md rule | Design drift | An explicit DESIGN.md amendment (Implementation §12), limited to the stage-up card's emblem |
| **Pre-existing bug:** `shadow-xl shadow-primary/30` on ״סיימתי סט״ and the trophy renders a black shadow, because `--shadow-xl` in `src/styles.css` `@theme inline` has no length tokens for Tailwind to recolour | DESIGN.md's documented Red glow isn't visible today | Out of scope for this PR (G7). Record it for a separate small fix that uses the same arbitrary-shadow approach as Implementation §8 |

## Alternatives Considered

Each Reason for Rejection gives the deciding trade-off. "Rejected by author" means the author made the call, during brainstorming, drafting or review.

### What earns progress

#### Alternative A: Points per set or per volume

*   **Pros**: Easy to compute; every tap feels rewarded.
*   **Cons**:
    *   Rewards tapping ״סיימתי סט״, not training.
    *   Logged weight and reps are copied from the saved target, so "volume" isn't what was lifted.
    *   Encourages rushing and skipping rest.
*   **Reason for Rejection**: Rejected by author: it pays for the behaviour the feature must not encourage, which is rushing.

#### Alternative B: Strength points from the saved target ("new record")

*   **Pros**: Rewards progressive overload.
*   **Cons**: A member can raise the target, tap once and lower it again. That pushes unsafe weight jumps and makes the member's history unreliable.
*   **Reason for Rejection**: Rejected by author: it can't be trusted until members log what they actually lifted per set, so it is deferred.

#### Alternative C: A points ladder ("נקודות") with goal and balance bonuses

*   **Pros**: Room to reward balance now and strength later.
*   **Cons**:
    *   More constants to tune.
    *   A goal bonus can't be recomputed from history once the goal changes, and picking 2 would beat picking 3.
    *   A future strength source would shift everyone's pace.
*   **Reason for Rejection**: Rejected by author: counting credited days is fair whatever goal a member picks, and it is cumulative, so "never goes down" comes for free.

#### Alternative D: Weekly cap of 3, or no weekly cap

*   **Pros**: A cap of 3 matches the highest goal. No cap is simpler.
*   **Cons**:
    *   With no cap, training every day reaches stage 11 in under a year and rewards skipping rest.
    *   A cap of 3 gives nothing to members who train a fourth time on purpose.
*   **Reason for Rejection**: Rejected by author: a cap of 4 still stops daily training from racing the ladder, while crediting a deliberate fourth session.

#### Alternative E: Daily streak

*   **Pros**: Strong daily pull, familiar from other apps.
*   **Cons**: A missed day resets the count, which punishes rest days and the gym's Friday early close and Saturday closure.
*   **Reason for Rejection**: Rejected by author: a weekly goal keeps the "come back next week" pull without penalising rest or the schedule.

#### Alternative F: Judge qualifying per session

*   **Pros**: Simpler rule; no summing across sessions.
*   **Cons**: An accidental "סיים אימון" ("finish workout") mid-workout splits one real workout into two halves, which may each fall below the minimums, so the member gets no credit.
*   **Reason for Rejection**: Rejected by author: judging per day survives an accidental finish. The cost is that a morning fragment and an evening fragment can combine, which is capped at one credit per day anyway.

#### Alternative G: A never-decrease floor shown as max(computed, floor)

*   **Pros**: Protects the shown stage even if a member deletes their own history through the API.
*   **Cons**:
    *   No app code can lower the computed stage, so the floor guards an event the app can't produce.
    *   It adds max/clamp branches, an undefined "next stage" at stage 11, override reconciliation and repair rules for unknown values.
*   **Reason for Rejection**: Rejected by author after review: the cumulative count already never goes down, so the stored key became a "last celebrated" marker only.

### Reminders and social features

#### Alternative H: Web push notifications

*   **Pros**: Reaches members who don't open the app.
*   **Cons**:
    *   `public/sw.js` has no push handler.
    *   iOS web push needs the app added to the home screen (iOS 16.4+).
    *   It needs device subscriptions, signing keys and a scheduled server job.
    *   It interrupts members outside the app.
*   **Reason for Rejection**: Rejected by author for now: the in-app card covers members who open the app, with no new server infrastructure.

#### Alternative I: Leaderboard or shared progress

*   **Pros**: Social motivation.
*   **Cons**:
    *   Privacy concerns in a mixed men-and-women gym.
    *   PRODUCT.md forbids made-up social proof.
    *   Members can edit their own history, so rankings couldn't be trusted.
*   **Reason for Rejection**: Rejected by author: rankings built on member-editable data would be both untrustworthy and a privacy risk.

#### Alternative J: Gym-owner perks tied to stages

*   **Pros**: Real-world value makes stages matter more.
*   **Cons**: Needs owner sign-off, and makes cheating worth something.
*   **Reason for Rejection**: Rejected by author for now: with real value attached, member-editable data would become a fraud surface.

### Names and look

#### Alternative K: Dragon Ball tier names (Base Form … Ultra Ego)

*   **Pros**: An escalation ladder that fans already know.
*   **Cons**:
    *   The names are owned by Toei and Shueisha, a takedown risk for a commercial app.
    *   Martial, male-coded characters fit a broad mixed gym poorly.
    *   It doesn't match the Sparta brand.
*   **Reason for Rejection**: Rejected by author: original names keep the escalation feeling without the legal or audience risk.

#### Alternative L: The Climb and Local-stones name sets

*   **Pros**: Climb is the most neutral set. Local stones ties to the gym's town, Avnei Hefetz.
*   **Cons**: Climb loses the forge feel. Local stones has no natural red, so the ember heat steps feel bolted on.
*   **Reason for Rejection**: Rejected by author: the Forge set lines up with the material and heat channels of the emblem.

#### Alternative M: A different colour per stage

*   **Pros**: Each stage is instantly recognisable.
*   **Cons**: Breaks DESIGN.md's One Red Rule (one accent hue), and would need 11 colour designs.
*   **Reason for Rejection**: Rejected by author: escalation through material and ember intensity stays inside the existing tokens.

#### Alternative N: The word "דרגה" (rank) instead of "שלב" (stage)

*   **Pros**: A stronger sense of status and escalation.
*   **Cons**: Military and job-rank connotations; the copy would also have to switch to feminine agreement.
*   **Reason for Rejection**: Rejected by author: "שלב" avoids the martial framing that the audience decision ruled out.

#### Alternative O: Even thresholds (0, 6, 15, 27 … 250)

*   **Pros**: Steadier steps, with smaller late gaps.
*   **Cons**: The first stage-up takes about 2 weeks.
*   **Reason for Rejection**: Rejected by author: quick-start thresholds give new members a win in the first week.

#### Alternative P: End the quiet window at Saturday 23:59

*   **Pros**: Whole-day rule; simplest to state.
*   **Cons**: Keeps the card hidden through Saturday evening, hours after Shabbat ends.
*   **Reason for Rejection**: Rejected by author: 21:00 covers the latest summer havdalah while ending the quiet window sooner.

#### Alternative Q: Theme-adaptive emblem (no medallion)

*   **Pros**: No DESIGN.md exception for an always-dark element.
*   **Cons**: Ember on a light surface loses contrast, so neighbouring heat steps become hard to tell apart in light mode.
*   **Reason for Rejection**: Rejected by author: a medallion that looks the same in both themes keeps the heat steps readable.

#### Alternative R: No glow on the stage-up card

*   **Pros**: Leaves DESIGN.md's glow rules unchanged.
*   **Cons**: The stage-up, the feature's one "transformation" moment, looks like any other card.
*   **Reason for Rejection**: Rejected by author: the moment is worth one explicit, documented exception, and it never competes with ״סיימתי סט״, which lives on another screen.

### Storage and computation

#### Alternative S: Store a points total or stage in a new table

*   **Pros**: One read, no recompute.
*   **Cons**: Needs a migration. Members can already edit history, so a stored total isn't more trustworthy, and it can drift from history.
*   **Reason for Rejection**: Rejected by author: computing from history can't drift. Only the celebrated stage is stored, in existing metadata.

#### Alternative T: Goal and celebrated stage in localStorage only

*   **Pros**: No Supabase write at all.
*   **Cons**: Resets on a new phone or browser, and on a shared phone the members get mixed up unless every key is per user.
*   **Reason for Rejection**: Rejected by author: `user_metadata` follows the member across devices at no infrastructure cost.

#### Alternative U: Scoring in a server function

*   **Pros**: One place computes; less data sent to the browser.
*   **Cons**:
    *   The quiet window and "today" depend on the device's `now`.
    *   The celebrated-stage write happens in the browser after the card renders.
    *   Server-side scoring would need both passed in, plus an extra auth call for fresh metadata.
*   **Reason for Rejection**: Rejected by author: the browser already has `now`, the fresh metadata and the write. The server only summarises.

#### Alternative V: Server returns per-day summaries

*   **Pros**: Smaller payload, one row per training day.
*   **Cons**: Puts the Israel-day rule on the server, away from the caps, stages and quiet window, so the self-check couldn't cover all of it.
*   **Reason for Rejection**: Rejected by author: per-session summaries keep every rule in one tested module, for about 100 KB over two years.

#### Alternative W: Reuse `listSessions` for progress

*   **Pros**: No new server function.
*   **Cons**: Every set column for every session would travel to the browser, and the browser would page 20 at a time over the network.
*   **Reason for Rejection**: Rejected by author: the new function makes its calls server-to-Supabase and sends only summaries, so the browser makes one request with a far smaller payload.

### Card behaviour

#### Alternative X: Cards that show once per day, with "already shown" state

*   **Pros**: Fewer repeated messages.
*   **Cons**:
    *   Repeat opens rotated through different cards.
    *   The week ring and the goal control disappeared after the first open.
    *   It needed per-user localStorage state.
*   **Reason for Rejection**: Rejected by author after review: an inline, neutral card needs no throttling, and showing it on every open delivers "at a glance".

#### Alternative Y: A "one more workout" card gated on open gym days

*   **Pros**: A direct nudge near the goal.
*   **Cons**:
    *   Needs a second, hand-kept copy of the gym hours.
    *   Needs reachability logic that could hide a pending stage-up after Saturday 21:00.
*   **Reason for Rejection**: Rejected by author after review: the week ring already shows how close the goal is, without asking for a workout.

#### Alternative Z: Accept the layout shift when the card appears

*   **Pros**: No empty space reserved.
*   **Cons**: The card arrives after the paged fetch, well after the tiles' entrance animation, so the grid jumps under the member's thumb.
*   **Reason for Rejection**: Rejected by author after review: the card now shows on every open outside the quiet window, so reserving its height costs nothing extra.

#### Alternative AA: A banner system (queue, rotation, stacked banners)

*   **Pros**: Room for several messages.
*   **Cons**: Message fatigue on a screen used at a glance between sets. A fixed banner would also collide with the install prompt.
*   **Reason for Rejection**: Rejected by author: one inline card answers the one question that matters on `/areas`: how the week is going.

#### Alternative AB: Greeting or summary card on Friday afternoon or Shabbat

*   **Pros**: A warm "שבת שלום" ("Shabbat shalom"). A member who met the goal sees it before the week closes.
*   **Cons**: Any card in the window breaks "no card on Shabbat", and the window starts at 14:00, leaving no pre-Shabbat time.
*   **Reason for Rejection**: Rejected by author: one simple window with no card is easier to trust than a greeting exception.

#### Alternative AC: A Hebrew calendar or sunset library

*   **Pros**: Exact candle-lighting and havdalah times; holidays included.
*   **Cons**: A new dependency or a hand-kept table, for an in-app card the member opened themselves.
*   **Reason for Rejection**: Rejected by author: a fixed window from the gym's Friday closing time to after the latest havdalah covers the whole year with no dependency.

#### Alternative AD: Intro card for existing members

*   **Pros**: Explains why a member starts at a high stage.
*   **Cons**: One more card on launch day for every existing member.
*   **Reason for Rejection**: Rejected by author: a silent start avoids a launch-day wall of cards. The stage on `/history` speaks for itself.

### Scope

#### Alternative AE: Ship the round-1 UX fixes in this PR

*   **Pros**: One change instead of two.
*   **Cons**: Mixes small, independent copy and emphasis fixes into a larger feature PR, which makes review and rollback harder.
*   **Reason for Rejection**: Rejected by author: small fixes ship faster and roll back alone.

#### Alternative AF: Phase the ladder after the weekly card

*   **Pros**: Ships the lower-risk half first, and grounds the stage thresholds in G9 data.
*   **Cons**: Members wait for the long-term "transformation" feeling. Two PRs.
*   **Reason for Rejection**: Rejected by author: the ladder is the long-term hook and ships with the card.

#### Alternative AG: Add analytics to measure the effect

*   **Pros**: Direct evidence of whether members train more.
*   **Cons**: New infrastructure and a privacy decision.
*   **Reason for Rejection**: Rejected by author for v1: a fixed proxy query gives a before/after signal without new infrastructure.

#### Alternative AH: Fix the existing ״סיימתי סט״ glow in this PR

*   **Pros**: DESIGN.md's documented Red glow would render on the exercise screen too.
*   **Cons**: Adds the exercise route to this PR, against G7's "no change to the exercise screen".
*   **Reason for Rejection**: Rejected by author: it is a separate, pre-existing bug with a small fix of its own (see Risks).

## Non-Functional Requirements

*   **Privacy:** progress is computed only from the member's own rows (RLS on `workout_sessions` / `set_logs`). `weekly_goal` and `celebrated_stage_id` sit in the member's own `user_metadata`. Nothing is shown to other members or sent anywhere new.
*   **Data safety:** the feature never writes to `workout_sessions`, `set_logs` or `exercises`, so it can't lose or change a logged workout (PRODUCT.md Principle 1, "Never lose a workout"). The only write is to `user_metadata`, always as read → spread → write.
*   **Performance:**
    *   One paged query on `/areas` and `/history`, with a 5-minute stale time: about 100 KB of summaries for two years of history.
    *   Scoring is a linear pass over that list, once per render. That is cheap at about 300 sessions.
    *   The card's height is reserved while loading, so the grid neither waits nor shifts.
*   **Accessibility:**
    *   44px touch targets. Numbers in `<bdi>` with `tabular-nums`. Fill directions follow RTL.
    *   Reduced motion shows final states without animation.
    *   The card text sits in a live status region, and the emblem's `aria-label` names the stage.
*   **Rollout and rollback:**
    *   No migration, so rollback means reverting the PR.
    *   Leftover `weekly_goal` and `celebrated_stage_id` metadata keys do no harm.
    *   Stage names stay hidden until the owner approves them (Q1).

## Additional Resources

*   [PRODUCT.md](../../PRODUCT.md): product principles, users, brand voice, terminology.
*   [DESIGN.md](../../DESIGN.md): the One Red Rule, the Glow Is Earned Rule, Shadow Vocabulary, ember tokens, components.
*   [The workout_sessions migration](../../supabase/migrations/20261009032148_workout_sessions.sql): `workout_sessions`, `set_logs`, `log_set`, the idle close.

## Future Improvements

*   **Larger page size:** check whether the hosted PostgREST `max-rows` counts embedded `set_logs` rows. If it counts only top-level rows, raise `PAGE_SIZE` from 25 to 200.
*   **Strength track:** once members can log actual weight and reps per set, add a separate strength track or badge, off the stage ladder.
*   **Jewish holidays:** quiet days from the Hebrew calendar via `Intl` (`-u-ca-hebrew`), with closure days confirmed by the owner. Hold celebrations on memorial and fast days.
*   **Balance as information:** "השבוע עבדתם על חזה וגב" ("This week you worked on chest and back") on the card, never as credit.
*   **Faster progress data:** a closed-week checkpoint or a SQL aggregate if the full recompute gets slow.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

One PR. The round-1 UX fixes are a separate, earlier PR and aren't part of this list. "TP §N" refers to the Technical Plan above; "Implementation §N" refers to the numbered files below.

### Phases

Each phase must pass its check before the next starts.

| Phase | Files | Done when |
|---|---|---|
| 1. Rules | Implementation §1 `progress.ts`, §2 `progress.check.ts`, §11 `package.json` | `pnpm run typecheck` passes, and `pnpm run check:progress` prints `progress checks passed` |
| 2. Data | Implementation §3 `workout.functions.ts`, §4 `workout.queries.ts` | `pnpm run typecheck` passes |
| 3. UI pieces | Implementation §5 hook, §6 card, §7 summary, §8 emblem | `pnpm run typecheck` passes; ESLint shows no new errors in these files |
| 4. Wiring | Implementation §9 `areas.index.tsx`, §10 `history.index.tsx` | `pnpm run build` passes; manual steps 1–7 pass |
| 5. Docs and metric | Implementation §12 `DESIGN.md`, §13 `PRODUCT.md`, §14 G9 query | Reviewed in the PR |

### Target Files to Create/Modify

#### Implementation §1. `src/lib/progress.ts` (Create)

*   **Type / Scope**: Pure TypeScript module holding every rule (constraints in TP §7).
    *   No React, Supabase or `Date.now()`.
    *   Relative imports with `.ts` extensions.
    *   Every type exported; `import type` for type-only imports.
    *   No enums or namespaces.
    *   ASCII operators only.
*   **Why**: one tested place for every rule (G8).
*   **Proposed Changes**:
    *   **Types** (all exported):
        ```ts
        export type LogRow = { exercise_id: string | null; exercise_name: string; area: string; completed_at: string }
        export type ProgressSession = { id: string; firstSetAt: string; lastSetAt: string; sets: number; machineKeys: string[] }
        export type StageId = "stone" | "ore" | "spark" | "ember" | "flame" | "ingot" | "iron" | "steel" | "wall" | "citadel" | "heart"
        export type Stage = { id: StageId; threshold: number; nameHe: string; nameEn: string; band: "stone" | "iron" | "steel" | "forged"; heat: 0 | 1 | 2 | 3 }
        export type WeekStatus = { credited: number; goal: 2 | 3; creditedToday: boolean }
        export type ProgressState = { total: number; stageId: StageId; stageNumber: number; nextStageId: StageId | null;
                                      toNext: number; inStageFraction: number; week: WeekStatus; lastCreditedDay: string | null;
                                      needsSilentStart: boolean; stageUp: boolean }
        export type WeekLine = "returning" | "goalMet" | "trainedToday" | "tally"
        export type CardChoice = { kind: "stageUp" } | { kind: "week"; line: WeekLine } | null
        ```
    *   **Constants** (exported):
        *   `MIN_SETS = 6`, `MIN_MACHINES = 2`, and `MIN_MINUTES = 5`, with the "why 5" comment from TP §2.
        *   `WEEKLY_CAP = 4`, `DEFAULT_GOAL = 2`, `RETURNING_AFTER_DAYS = 14`, `TZ = "Asia/Jerusalem"`.
        *   `SHOW_STAGE_NAMES = false`, with the comment `// flip to true after the gym owner approves the Forge names (Q1)`.
        *   `STAGES`, exactly as the table in TP §2.
        *   A comment with the rule policy (TP §2).
    *   **Functions** (exported; `now: Date` is passed in wherever time matters). The rules themselves are in TP §2 and the card table in TP §4.
        *   `summarizeSession(id: string, logs: LogRow[]): ProgressSession | null`. Its machine key comes with the comment `// same key as groupByExercise in workout.format.ts`.
        *   `israelParts(date)` returns `{ y, m, d, weekday, hour, minute }`, where `weekday` is a number from 0 (Sunday) to 6.
            *   It uses one cached `Intl.DateTimeFormat("en-CA", { timeZone: TZ, hourCycle: "h23", year: "numeric", month: "2-digit", day: "2-digit", weekday: "short", hour: "2-digit", minute: "2-digit" })` and `formatToParts`.
            *   The `weekday` short name is mapped to its number.
        *   `israelDay(value: string | Date): string`.
        *   `weekKey(day: string): string`, via `Date.UTC(y, m - 1, d)` and `getUTCDay()`.
        *   `daysBetween(a: string, b: string): number`, which returns `b - a` in days.
        *   `qualifyingDay(sessionsOfDay: ProgressSession[]): boolean`.
        *   `creditedDays(sessions: ProgressSession[]): string[]`.
        *   `stageIndexForCount(n: number): number`.
        *   `stageIndexOf(id: unknown): number`, which returns -1 when the id is missing or unknown.
        *   `shouldRaiseCelebrated(stored: unknown, candidate: StageId): boolean`.
        *   `inQuietWindow(now: Date): boolean`, covering Friday 14:00 (inclusive) to Saturday 21:00 (exclusive).
        *   `normalizeGoal(v: unknown): 2 | 3`.
        *   `stageLabel(id: StageId): string` and `stageUpLine(id: StageId): string`, per TP §2. Both respect `SHOW_STAGE_NAMES`.
        *   `computeProgress(sessions: ProgressSession[], opts: { now: Date; goal: 2 | 3; celebratedStageId: unknown }): ProgressState`, following the rows of TP §2.
        *   `pickCard(progress: ProgressState, opts: { now: Date; hasActiveSession: boolean }): CardChoice`, following the TP §4 table top to bottom.

#### Implementation §2. `src/lib/progress.check.ts` (Create)

*   **Type / Scope**: The rule self-check, run with Node 22.6 or later. No test runner and no new dependency.
*   **Why**: G8.
*   **Proposed Changes**:
    *   `/// <reference types="node" />`. It is needed because `tsconfig.json` limits `types` to `vite/client`; `@types/node` is already a dev dependency.
    *   `import assert from "node:assert/strict"`, plus value imports and `import type` imports from `"./progress.ts"`.
    *   A fixture builder, `session(firstSetAtUtc, lastSetAtUtc, sets, machineKeys)`, plus raw `LogRow[]` arrays for the `summarizeSession` cases. Every timestamp is a literal UTC ISO string.
    *   One `assert` block for each case in TP §7, using the instants and expected values listed there where given.
    *   It prints `progress checks passed` on success. Any failure throws and exits non-zero.

#### Implementation §3. `src/lib/workout.functions.ts` (Modify)

*   **Type / Scope**: TanStack Start server functions.
*   **Why**: the slim, paged history source (TP §1).
*   **Proposed Changes**: add `listProgressSessions`.
    *   It is `createServerFn({ method: "GET" }).middleware([requireSupabaseAuth]).handler(...)` and returns `ProgressSession[]`.
    *   Imports: `import { summarizeSession } from "./progress"` and `import type { ProgressSession, LogRow } from "./progress"`. Vite resolves the path without an extension.
    *   **Paging:** a loop with `const PAGE_SIZE = 25` and an `offset` that starts at 0:

        ```ts
        const { data, error } = await context.supabase
          .from("workout_sessions")
          .select("id, started_at, set_logs(exercise_id, exercise_name, area, completed_at)")
          .order("started_at")
          .order("id")
          .range(offset, offset + PAGE_SIZE - 1);
        ```

        Stop when a page has fewer than `PAGE_SIZE` rows.
    *   **Rows:** cast with `as unknown as { id: string; set_logs: LogRow[] }[]`, as `listSessions` does.
    *   **Summaries:** map each row through `summarizeSession(row.id, row.set_logs)` and drop the nulls.
    *   **Errors:** throw `new Error(error.message)`, as the other functions do.
    *   **Comment:** `shortcut: full history fetched and summarised per request; upgrade to a closed-week checkpoint or a SQL aggregate if responses get slow`.

#### Implementation §4. `src/lib/workout.queries.ts` (Modify)

*   **Type / Scope**: TanStack Query options.
*   **Why**: one cached progress query that refreshes on finish but not on each set (TP §6).
*   **Proposed Changes**:
    *   Add `listProgressSessions` to the existing import from `./workout.functions`.
    *   Add `progressSessionsQO = queryOptions({ queryKey: ["sessions", "progress", "summary"], queryFn: () => listProgressSessions(), staleTime: 5 * 60_000 })`.
    *   Add the comment `// Starts with "sessions" so ActiveWorkoutBar.finish refreshes it; set logging invalidates only ["session","active"]. Three parts so it can't collide with sessionQO(id).`

#### Implementation §5. `src/hooks/use-progress.ts` (Create)

*   **Type / Scope**: React hook plus the metadata writer, next to the existing `src/hooks/use-mobile.tsx`.
*   **Why**: joins the query, the route context's user and the pure rules in one place, for both pages.
*   **Proposed Changes**:
    *   **Imports:** `supabase` from `@/integrations/supabase/client`, `progressSessionsQO` from `@/lib/workout.queries`, and the rules from `@/lib/progress`.
    *   **`useProgress()`:**
        *   `const query = useQuery(progressSessionsQO)`, non-suspense.
        *   `const { user } = useRouteContext({ from: "/_authenticated" })`.
        *   `const [goalOverride, setGoalOverride] = useState<2 | 3 | null>(null)`. Only the goal is overridden locally.
        *   `const now = new Date()` on every render, with no memo.
        *   `goal = goalOverride ?? normalizeGoal(user.user_metadata.weekly_goal)`.
        *   Return type:

            ```ts
            { status: "loading" } | { status: "error" } | { status: "ready"; progress: ProgressState; now: Date; setGoal: (g: 2 | 3) => void; commitStage: (id: StageId) => void }
            ```

        *   Status is `"ready"` when `query.data !== undefined`, even if a background refetch failed, so the card doesn't collapse mid-view. It is `"error"` only when there is no data and `query.isError`. Otherwise it is `"loading"`.
        *   When ready: `progress = computeProgress(query.data, { now, goal, celebratedStageId: user.user_metadata.celebrated_stage_id })`.
    *   **Silent start:**
        *   A `useEffect` with dependencies `[status, progress?.needsSilentStart, progress?.stageId]`.
        *   A `useRef` flag makes it run at most once per mount: the first time status is ready and `needsSilentStart` is true.
        *   It calls `commitStage(progress.stageId)`.
    *   **`setGoal(g)`:** `setGoalOverride(g)`, then `writeProgressMeta({ weekly_goal: g })`. Failures are ignored (TP §3).
    *   **`commitStage(id)`:** `writeProgressMeta({ celebrated_stage_id: id })`. Nothing local changes.
    *   **`writeProgressMeta(patch)`:**
        1. `const { data } = await supabase.auth.getUser()`.
        2. If `patch.celebrated_stage_id` is set and `!shouldRaiseCelebrated(data.user.user_metadata.celebrated_stage_id, patch.celebrated_stage_id)`, return.
        3. `await supabase.auth.updateUser({ data: { ...data.user.user_metadata, ...patch } })`.
        4. Errors are caught and ignored.

#### Implementation §6. `src/components/progress/progress-card.tsx` (Create)

*   **Type / Scope**: React component for the `/areas` slot.
*   **Why**: G1, G3, G5 and G6.
*   **Proposed Changes**: `ProgressCard()` calls `useProgress()` and renders as TP §5 describes.
    *   **What it renders.** `now` is `p.now` when ready, else `new Date()`.
        *   `inQuietWindow(now)` → `null`.
        *   `status === "error"` → `null`.
        *   `status === "loading"` → `<div className="mb-5 h-28"><Skeleton className="h-full rounded-2xl bg-muted" /></div>`.
        *   `status === "ready"` → `card = pickCard(p.progress, { now, hasActiveSession: false })`. The quiet window has already been handled, so `card` isn't null here.
    *   **Box:** `mb-5 flex h-28 items-center gap-3 rounded-2xl border border-border bg-card px-4`, not `overflow-hidden`. The content gets `animate-in fade-in`.
    *   **Stage-up card:**
        *   Start: `<StageEmblem stageId={p.progress.stageId} size="md" celebrate />`.
        *   Middle: `stageUpLine(stageId)`, then "{total} אימונים עד כה".
        *   End: nothing.
        *   A `useEffect` with dependencies `[card?.kind, p.progress?.stageId]` and a `useRef` flag calls `p.commitStage(p.progress.stageId)` once per mount, after the first paint of a stage-up card.
    *   **Week card:**
        *   Start: the 56px SVG week ring (TP §5).
        *   Middle: the line for `card.line` from the TP §4 table. The `tally` line's second text line is empty.
        *   End:
            *   closed: "שינוי" as `Button variant="ghost" size="touch"`;
            *   open: two `Button variant="outline" size="icon-touch"` labelled 2 and 3, with `aria-pressed` on the current goal. Picking one calls `p.setGoal` and closes.
    *   **Numbers:** `<bdi className="tabular-nums">`.
    *   **Screen readers:** `<p role="status" className="sr-only">` is rendered from the first render, empty while loading, then filled with the card's text.

#### Implementation §7. `src/components/progress/stage-summary.tsx` (Create)

*   **Type / Scope**: React component for the top of `/history`.
*   **Why**: G2 and G4.
*   **Proposed Changes**: `StageSummary()` calls `useProgress()`, which also runs silent start if `/history` loads first. It renders `null` unless ready.
    *   `mb-5 flex items-center gap-4` row.
    *   `<StageEmblem stageId={…} size="md" />` (no `celebrate`).
    *   Text column:
        *   `stageLabel(stageId)`;
        *   `<Progress value={inStageFraction * 100} className="rtl:-scale-x-100" />` from `@/components/ui/progress`;
        *   "עוד {toNext} אימונים לשלב הבא" ("עוד אימון אחד לשלב הבא" when 1), or "{total} אימונים עד כה" at stage 11;
        *   the help line "שלב שהשגתם נשאר שלכם, גם אחרי הפסקה".

#### Implementation §8. `src/components/progress/stage-emblem.tsx` (Create)

*   **Type / Scope**: React SVG component.
*   **Why**: the escalating aura within DESIGN.md.
*   **Proposed Changes**: `StageEmblem({ stageId, size = "sm", celebrate = false }: { stageId: StageId; size?: "sm" | "md"; celebrate?: boolean })`.
    *   **Wrapper:** `<span>`, `grid place-items-center rounded-full bg-neutral-950 ring-1 ring-white/10`, with `size-10` (sm, 40px) or `size-18` (md, 72px).
    *   **Glow:** arbitrary shadows with explicit lengths, so the colour applies. Plain `shadow-xl` and `shadow-md` resolve to theme variables that Tailwind can't recolour.
        *   `celebrate`: `shadow-[0_20px_25px_-5px_var(--tw-shadow-color),0_8px_10px_-6px_var(--tw-shadow-color)] shadow-ember/30`.
        *   Otherwise, stages 9–11: `shadow-[0_4px_6px_-1px_var(--tw-shadow-color),0_2px_4px_-2px_var(--tw-shadow-color)] shadow-ember/30`.
        *   Otherwise: no shadow.
    *   **SVG:** `viewBox="0 0 100 100"`, filling the wrapper.
        *   All colours are Tailwind utility classes with full literal names (`fill-*`, `stroke-*`), as the rest timer does. No `var(--color-*)` and no hex. Tailwind only generates classes it finds written out in full in the source.
    *   **Ring:**
        *   11 arcs, radius 44, `strokeWidth` 6, with a 3° gap between arcs. They start at 12 o'clock and run counter-clockwise.
        *   Filled arcs (1..stageNumber): `stroke-neutral-400` when `heat` is 0, `stroke-ember` otherwise.
        *   Unfilled arcs: `stroke-neutral-800`.
    *   **Core:** a circle of radius 30.

        | band | core | edge |
        |---|---|---|
        | stone | `fill-neutral-700` | none |
        | iron | `fill-neutral-600` | 1.5 `stroke-neutral-300` arc on the upper half only |
        | steel | `fill-neutral-400` | 1.5 `stroke-neutral-100` full circle |
        | forged | `fill-neutral-200` | 1.5 `stroke-white` full circle, plus an inner ring of radius 22 in `stroke-neutral-900` |
    *   **Heat**, cumulative: heat n draws every layer up to n.
        1. A 3px `stroke-ember-deep` ring on the core edge.
        2. A radial gradient overlay on the core, from ember at 40% opacity in the centre to transparent at the edge. The gradient's `<defs>` id comes from React `useId()`.
        3. An inner disc of radius 14, `fill-ember`.
    *   **Accessibility:** `role="img"` and `aria-label={stageLabel(stageId)}`.

#### Implementation §9. `src/routes/_authenticated/areas.index.tsx` (Modify)

*   **Type / Scope**: Route component.
*   **Why**: put the card in the existing top slot (TP §4).
*   **Proposed Changes**:
    *   Add `import { ProgressCard } from "@/components/progress/progress-card"`.
    *   Replace `{session && <ActiveWorkoutBar session={session} />}` with `{session ? <ActiveWorkoutBar session={session} /> : <ProgressCard />}`.
    *   The loader is unchanged, so the grid never waits for the progress query.

#### Implementation §10. `src/routes/_authenticated/history.index.tsx` (Modify)

*   **Type / Scope**: Route component.
*   **Why**: show the stage on `/history` (G2).
*   **Proposed Changes**:
    *   Add `import { StageSummary } from "@/components/progress/stage-summary"`.
    *   Render `<StageSummary />` as the first child of `<main>`, before the existing empty-state / list ternary.
    *   The loader is unchanged.

#### Implementation §11. `package.json` (Modify)

*   **Type / Scope**: Scripts.
*   **Why**: run the rule self-check (G8).
*   **Proposed Changes**:
    *   Add `"check:progress": "node --experimental-strip-types src/lib/progress.check.ts"`.
    *   Add `"engines": { "node": ">=22.6" }` (optional; `netlify.toml` already pins Node 22).
    *   No dependency changes.

#### Implementation §12. `DESIGN.md` (Modify)

*   **Type / Scope**: Design-system documentation.
    *   Prose sections only.
    *   The frontmatter `components:` schema is skipped on purpose, as with the existing Rest Timer.
*   **Why**: the medallion and the stage-up glow widen existing rules. Without written exceptions, later reviews would flag them.
*   **Proposed Changes**:
    *   **Colors → Primary → Ember Red:** add the stage medallion to the list of always-dark uses of `--ember`.
    *   **Elevation & Depth → Shadow Vocabulary → Red glow:** after `the "סיימתי סט" button and the completion trophy only`, add: `; an ember variant of the same lengths (ember at 30%) glows under the stage-up card's emblem. Write it as an arbitrary shadow with explicit lengths, since the theme's shadow-xl ignores a shadow colour.`
    *   **Elevation & Depth → Named Rules → The Glow Is Earned Rule:** add: "Exception: the stage-up card on `/areas` gives the large glow to the stage emblem. That card has no other action competing for it."
    *   **Don'ts:** amend the rule against an always-dark theme on app screens with "except the stage medallion (see Components)".
    *   **Components:** add two `###` sections.
        *   **"Stage Medallion (exception)":** always-dark in both themes, 11-arc ring, band and cumulative heat layers, the large ember glow only on the stage-up card, and a small halo on stages 9–11.
        *   **"Progress Card":** inline in the `ActiveWorkoutBar` slot, fixed height while loading or shown, a neutral surface, red only as progress, hidden in the Friday 14:00 – Saturday 21:00 window, never on the exercise or rest screens.

#### Implementation §13. `PRODUCT.md` (Modify)

*   **Type / Scope**: Product documentation.
*   **Why**: keep "Live today" and the terminology accurate after launch.
*   **Proposed Changes**:
    *   Append to the "Live today" list: "a weekly workout goal (2 or 3) and 11 private progress stages (שלב), shown on the areas and history screens."
    *   Append to the "Terminology" list: "שלב: a progress stage. Credited workout days (at most one a day, four a week) move members up, and stages never go down."

#### Implementation §14. `docs/designs/sparta-progress-g9.sql` (Create)

*   **Type / Scope**: A read-only SQL query, run by hand in the Supabase dashboard SQL editor. It is not run by the app.
*   **Why**: G9 needs a fixed, repeatable measurement.
*   **Proposed Changes**: save this query.

    ```sql
    -- G9 proxy: average weekly share of members with >= 2 active days.
    -- Active day = distinct Israel date with >= 6 set_logs. Weeks start on Sunday.
    -- d0 and d1 are PLACEHOLDERS: Sundays, exactly 8 weeks apart.
    --   Window 1: d1 = first Sunday on or after launch, d0 = d1 - 56.
    --   Window 2: d0 = first Sunday on or after launch, d1 = d0 + 56.
    with params as (
      select date '2027-01-03' as d0, date '2027-02-28' as d1
    ),
    bounds as (
      select d0, d1,
             d0::timestamp at time zone 'Asia/Jerusalem' as t0,
             d1::timestamp at time zone 'Asia/Jerusalem' as t1
      from params
    ),
    members as (
      select distinct l.user_id
      from set_logs l, bounds b
      where l.completed_at >= b.t0 and l.completed_at < b.t1
    ),
    active_days as (
      select l.user_id, (l.completed_at at time zone 'Asia/Jerusalem')::date as d
      from set_logs l, bounds b
      where l.completed_at >= b.t0 and l.completed_at < b.t1
      group by 1, 2
      having count(*) >= 6
    ),
    weekly as (
      select user_id, d - extract(dow from d)::int as week_start, count(*) as days
      from active_days
      group by 1, 2
    ),
    weeks as (
      select gs::date as week_start
      from bounds b, generate_series(b.d0::timestamp, (b.d1 - 1)::timestamp, interval '7 days') as gs
    ),
    per_week as (
      select w.week_start,
             count(k.user_id) filter (where k.days >= 2)::numeric
               / nullif((select count(*) from members), 0) as share
      from weeks w
      left join weekly k on k.week_start = w.week_start
      group by w.week_start
    )
    select round(avg(share), 3) as avg_weekly_share, count(*) as weeks
    from per_week;
    ```

    *   It returns one row: the 8-week average share, plus the week count, which must be 8.
    *   Weeks with no qualifying member count as 0, not as missing.

### Verification Plan

*   **Compilation/Build**: `pnpm run typecheck` and `pnpm run build`.
*   **Rule self-check**: `pnpm run check:progress` passes every case in TP §7 and prints `progress checks passed`.
*   **Static Analysis & Linting**:
    *   Record the current `pnpm run lint` output first; the generated Supabase files may already fail Prettier.
    *   Then run `pnpm exec prettier --write` and `pnpm exec eslint` on the files this PR touches only. Don't run the repo-wide `pnpm run format`, which rewrites generated and unrelated files.
    *   There must be no new ESLint errors in those files.
*   **Test Coverage Requirement**: every case in TP §7 has at least one assert. There is no coverage tool, so this is checked by reading `progress.check.ts`.
*   **E2E/Integration** (manual, `pnpm dev` on a phone or a narrow viewport, outside the Friday 14:00 – Saturday 21:00 window unless the step says otherwise; gated by Phase 4):
    1. **Silent start.** In the Supabase dashboard, remove `celebrated_stage_id` from the test user's metadata. Open `/areas` with no active workout. Pass: there is no stage-up card, and the dashboard then shows `celebrated_stage_id` set with `full_name` unchanged.
    2. **Stage-up.**
        *   Log a qualifying day (at least 6 sets on at least 2 machines, over at least 5 minutes) and finish. Open `/areas`.
        *   If a threshold was crossed, pass: the stage-up card shows with the glowing emblem. Wait until the dashboard shows the new `celebrated_stage_id`, then navigate away and back. Pass: the week card shows.
        *   Otherwise, pass: the week card shows "{credited} מתוך {goal} השבוע · מנוחה היא חלק מהאימון", or the goal-met line if the goal is now reached.
    3. **Goal change.** With the goal at 2, reload `/areas` twice. Pass: the same week card both times. Then use "שינוי" and pick 3. Pass: the ring shows 3 segments, the dashboard shows `weekly_goal = 3`, and `full_name` is unchanged.
    4. **Active workout.** Start a workout. Pass:
        *   `ActiveWorkoutBar` replaces the card;
        *   the exercise and rest screens are unchanged;
        *   the area grid doesn't move when the card's data arrives.
    5. **Quiet window** (optional; the self-check is the authority). Set the device to Israel time and the clock to Friday 15:00, then reload `/areas`. Pass: no card and no reserved space. At Saturday 21:05, reload. Pass: the card is back.
    6. **Themes, motion and glow.** Pass:
        *   in light and dark themes, the medallion looks the same;
        *   in devtools, the stage-up emblem's computed `box-shadow` contains a red `rgba` value;
        *   with reduced motion on, there is no fade.
    7. **Screen readers.** With TalkBack and with VoiceOver. Pass: the card text is announced, and the emblem reads `stageLabel`. If the card isn't announced, fix the status region before merge.
*   **After launch (G9)**: after the 8th full week after launch ends, run `docs/designs/sparta-progress-g9.sql` once for each window, using the placeholder instructions in its header. Compare the two `avg_weekly_share` values.

--------------------------------------------------------------------------------

*Drafted with EGM*
