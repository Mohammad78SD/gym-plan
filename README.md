# gym-plan

A mobile workout tracker in Persian (RTL) for a 4-week, 3-day full-body program. Static HTML files with no build step and no backend.

[Month 3](https://mohammad78sd.github.io/gym-plan/) · [Month 2](https://mohammad78sd.github.io/gym-plan/month2.html) · [Month 1](https://mohammad78sd.github.io/gym-plan/month1.html)

## Pages

- **Month 3 (`index.html`, `month3.html`)** — Select a week and session A, B or C. Tap a set number to check it and start resting, or tap the exercise name to check all sets. Tap again to undo. Log the last set's weight and reps or seconds. Warm-up and cardio have separate checks.
- **Month 2 (`month2.html`):** Mohammad's month 2 workout tracker with weight & rep logging, progressive overload hints based on month 1 logs, and exercise swaps alongside Mahdi.
- **Month 1 (`month1.html`):** The original 4-week full-body tracker for Mohammad & Mahdi with rest timer, animations, and Gist sync.

## Workout history (Month 3)

Open **سابقه** to review any of the 12 sessions. Each entry shows its first training date and set count once started. Checking every strength set completes the session automatically. Use **پایان جلسه** to finish early and leave skipped sets unchecked. Use **ادامه تمرین** to reopen it.

The default page and `month3.html` share the same history on GitHub Pages. Keep both files identical when publishing changes. Month 3 reads previous weights for matching exercises without changing older logs.

## Features (Month 1)

- **Choose who and when:** person (محمد / مهدی), week (1–4) and day (A / B / C), plus an info tab
- **Exercise cards:** sets, reps, rest, notes and a looping SVG animation of each movement
- **Logging:** tap a set to mark it done, which starts a rest timer that vibrates when time is up; log weight and reps for each exercise, with "last time" shown
- **Weekly progression:** RIR targets each week, with an extra set in week 3
- **Body log:** weekly weight and waist
- **Backup:** export the log as JSON, copy it as text, or import it again
- **Optional sync:** auto-saves to a private GitHub Gist, one file per person, using a gist-only token stored on the device

## Data

Logs stay in the current browser's `localStorage`. Clearing site data removes them. Only Month 1 supports optional Gist sync.

## Setup on a phone

1. Open the live link and use **Add to Home Screen**.
2. Pick a week and day. The page remembers the last session you opened.
3. For Month 1 only, pick your name at the top. To enable sync, open **اطلاعات → ذخیره‌ی خودکار در GitHub** and paste a fine-grained token with only **Gists: Read and write**.
