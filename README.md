# gym-plan

A mobile workout tracker in Persian (RTL) for a 4-week, 3-day full-body program. Static HTML files with no build step and no backend.

[Month 3](https://mohammad78sd.github.io/gym-plan/) · [Month 2](https://mohammad78sd.github.io/gym-plan/month2.html) · [Month 1](https://mohammad78sd.github.io/gym-plan/month1.html)

## Pages

- **Month 3 (`index.html`, `month3.html`)** — Select a week and session A, B or C. Tap the exercise image to play a looping demonstration with Persian cues and optional slow motion. Tap a set number to check it and start resting, or tap the exercise name to check all sets. Tap again to undo. Warm-up and cardio have separate checks.
- **[First Month 3 plan](https://mohammad78sd.github.io/gym-plan/month3-v1.html)** — The previous routine and its last-set logs remain available from **سابقه**.
- **Month 2 (`month2.html`):** Mohammad's month 2 workout tracker with weight & rep logging, progressive overload hints based on month 1 logs, and exercise swaps alongside Mahdi.
- **Month 1 (`month1.html`):** The original 4-week full-body tracker for Mohammad & Mahdi with rest timer, animations, and Gist sync.

## Four weeks of full-body training

Train on three nonconsecutive days. Each session has **10 strength exercises**, plus a separate warm-up and cardio. Warm up with five minutes of easy walking and one or two lighter rehearsal sets before the first lower-body and upper-body exercises. Tap the warm-up details for two optional shoulder drills. Finish with 15–20 minutes of moderate cardio.

| Session | Exercises in order | Work sets |
| --- | --- | --- |
| A | Leg press, flat dumbbell press, supported row, seated leg curl, standing calf raise, lateral raise, hammer curl, face pull, rope pushdown, dead bug | 23 |
| B | Dumbbell Romanian deadlift, lat pulldown, incline dumbbell press, Bulgarian split squat, seated hip abduction, reverse pec deck, dumbbell curl, rope pushdown, standing calf raise, side plank | 23 |
| C | Supported row, leg press, flat dumbbell press, barbell hip thrust, lat pulldown, seated machine shoulder press, seated leg curl, lateral raise, farmer’s carry, dead bug | 24 |

Open **ثبت ست‌ها**. Enter each set's weight and reps, then select how many good repetitions you could still have done on the hardest set. Record dumbbells per hand and unilateral exercises per side. Start split squats with support and no added load if needed.

For side planks and farmer’s carries, log seconds. Use the shorter side for planks. Add five seconds to the shorter set when technique stays steady. Aim for two 30-second holds per side. Once both carries reach 40 seconds, increase each dumbbell by the smallest step and return to 20 seconds.

Start week one with about three reps in reserve. Aim for one or two in weeks two through four. At the same weight, add one rep to a lower-rep set when you have two good reps left. For example, 10/10/9 becomes 10/10/10. Increase by the smallest available step when all sets reach the top of the range with good form and at least two reps left. Start again at the bottom of the range. If tired in week four, skip one set per exercise and finish the session manually.

These targets are programming choices. [ACSM's 2026 review](https://doi.org/10.1249/MSS.0000000000003897) and the [2023 network meta-analysis](https://doi.org/10.1136/bjsports-2023-106807) support progressive, multiple-set training. [Plotkin and colleagues](https://doi.org/10.7717/peerj.14142) tested rep and load progression. The choice of seated leg curls draws on a [12-week trial](https://doi.org/10.1249/MSS.0000000000002523). A [2025 review](https://doi.org/10.1136/bmjsem-2024-002363) supports resistance training during dietary weight loss to help preserve lean mass. The routine adapts ideas from the [StrengthLog beginner machine program](https://www.strengthlog.com/beginner-machine-program/) and [Fitness Wiki beginner routine](https://thefitness.wiki/routines/r-fitness-basic-beginner-routine/).

The [movement library](demos/README.md) lists the source recordings, adaptations and licenses. The tracker loads a clip only when its demo opens.

## Workout history (Month 3)

Open **سابقه** to review any of the 12 sessions. Each entry shows its first training date and set count once started. Checking every strength set completes the session automatically. Use **پایان جلسه** to finish early and leave skipped sets unchecked. Use **ادامه تمرین** to reopen it.

The default page and `month3.html` share the same history on GitHub Pages. Keep both files identical when publishing changes. The revised routine uses `gym3v2|` storage keys so the previous `gym3|` entries stay with the exercises they describe. The tracker reads Month 2 weights for selected matching lifts without changing them.

The ten-exercise update keeps the same per-set logs. Completed seven-exercise sessions stay marked as finished, and previously logged third sets on leg curls and calf raises remain visible.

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
