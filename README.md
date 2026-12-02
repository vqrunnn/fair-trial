# Fair Trial

**Is it working, or is it too early?** A 90-day companion for Be Bodywise hair customers.

Built by Nadimpalli V L N Raju for the Mosaic Fellowship Builder Challenge (Part 2). Concept prototype, not an official Be Bodywise app.

## The problem (from Part 1)

I spoke to 10 Be Bodywise customers. In hair, 3 of 4 couldn't tell whether their product was working, 2 struggled to use it consistently, and 2 started doubting whether to buy again. Hair products take about 12 weeks, but customers have no timeline, no help staying consistent and no way to see slow progress. So "not working" and "not used enough" look the same, and the doubt arrives right at the reorder.

## What the app does

| Customer problem | Feature |
|---|---|
| Nobody says how long results take | Week-by-week story cards: what's normal at each stage |
| Daily use slips and they lose track | One-tap logging, a weekly rhythm, Google Calendar reminders, a catch-up plan after missed days, and breaks (travel, illness) that pause the clock |
| Slow change is invisible in the mirror | Photo check-ins (Day 1, 30, 60, 90) with a before/after slider |
| Doubt lands at the reorder | An honest verdict: too early, not used enough, or working |

A fair trial = 84 days of use, the product used on at least 70% of those days, and check-ins to compare (one at the start, one after Day 60). The verdict screen shows this as a checklist, so the customer sees exactly why she has or hasn't completed a fair trial. Break days don't count for or against her, and her verdict date moves later. The verdict sometimes says "talk to a dermatologist before buying more", because trust drives repeat purchase more than a pushy reorder prompt.

## Tested with customers

I showed the app to 3 of the hair customers I interviewed. All three liked it, especially the tracking. Two asked for help planning around their hair-wash routine, so wash days are now part of the routine: a cue for applying the product and for consistent progress photos.

## Try it

Open the app and tap **See a sample trial**. You'll meet a customer on Day 52 whose routine slipped in the quiet phase. Drag the day slider to 90 and watch the verdict change.

## Tech

One self-contained `index.html` (HTML, CSS, vanilla JavaScript). No backend: entries and photos stay in the browser's local storage. Built with Claude (Anthropic).

General guidance, not medical advice. Always follow the directions on the pack.
