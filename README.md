# Spotter

A daily workout coach that works alongside [Hevy](https://hevy.com). Keep logging your workouts in Hevy. Spotter reads your log, tells you what went well and what to fix, and plans your next workout.

- **Pick a workout:** chest, arms, legs, shoulders, back, push, pull, back/bi, full body, or full body without legs. Each gives you exercises, sets, reps and weights from your own history
- **Or let it pick:** it finds the pattern in your recent workouts (a muscle split, push/pull, full body, or named routines like A, B, C, D) and gives you what comes next
- **Post-workout debrief:** tap any workout in History for a trainer-style talk through it: the best moment, what your sets say about effort and rest, how it fits your week, recovery, and your homework
- **Scorecard and muscle count:** progress, hard sets, amount of work and pace, plus what each muscle got today and over 7 days
- **Lift by lift:** every set explained, exact sets and reps for next time, and a form cue
- **Fitness profile:** tap the circle at the top for what's going right, what your weigh-ins mean in plain words, and one thing to focus on. Your numbers are a tap away: weight, body fat, goal, best lifts and joints. Add a weigh-in by hand if Hevy doesn't have it
- **Body weight goal:** set a weight and date to get your weekly pace, monthly checkpoints and an estimate of body fat at your goal
- **Old injuries:** tell it about a knee, shoulder, back or elbow. It leaves out the riskiest lifts, adds prep, and gives joint notes on the rest. A knee that gives out puts leg work on hold until you're cleared
- **Check-in:** log how it felt, sleep, energy and anything that hurt. Pain takes the weight down next time
- **Muscle balance:** counts helper muscles at half a set (triceps on bench, biceps on rows) and shows which parts of each muscle get your sets (upper chest, mid back, lower back, rear delts and so on) and mixes in an exercise for what's missing
- **Learns your habits:** favors the exercises you do most lately, remembers swaps you choose to keep, and picks up exercises outside its own list once you've done them twice
- **Warm-ups:** suggests a weight and reps to warm up with, in the app and in the notes it saves to Hevy
- **Swap anything:** tap Swap to search every exercise for that muscle, filter by equipment, or add your own. Live sync brings in Hevy's full library and your custom exercises
- **4-week program:** the same lifts each week with rising effort, an easy fourth week, then a review that swaps out lifts that didn't move
- **Monday meeting:** a review of last week plus targets for this one, tracked as you train
- **Lift progress:** a chart for every lift, plus an alert next to any exercise that has stalled or is slipping, with a way to fix it
- **Recommendations for next time:** a specific target for each exercise, like two more reps or five more pounds, and whether you hit it
- **Adjusts** for how you feel, your goal, your time and your equipment (tap **Change** above the workout)
- **Personal:** your name, coaching style, weekly target, a goal lift, how much of each muscle group you want, how each workout felt, and exercises you never want to see
- **Weight and strength:** charts the body weight you keep in Hevy and compares it with whether your lifts are going up

The menu at the bottom has four tabs: **Today**, **History**, **Progress** and **Settings**.

Your log stays on your phone. There is no server, account or tracking. Spotter isn't made by Hevy, and it isn't medical advice.

## Turn on the website (once)

1. Open this repo on github.com and go to **Settings > Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Choose **main** and **/ (root)**, then tap **Save**.
4. After a minute or two, the app is at `https://alutz108.github.io/spotter/`.

## Put it on your iPhone

1. Open the link in Safari.
2. Tap **Share**, then **Add to Home Screen**.
3. Open Spotter from the home screen **before** adding your log. The home screen app and Safari keep separate data.

## Add your Hevy log

| | Hevy file | Live sync |
|---|---|---|
| Hevy plan | Free or Pro | Pro only |
| Updating | Export and import again after you train | Automatic when you open the app |
| Save plans into Hevy | No, use **Copy as text** | Yes |

**Hevy file:** in Hevy, go to Profile > Settings > Export & Import Data > Export Data > Export Workouts. Save the file, then tap **Choose Hevy file** in Spotter.

For your weight trend, add your **Export Measurements** file the same way. Live sync brings it in by itself. Hevy can read your body weight from Apple Health if you allow it.

**Live sync:** create a key at [hevy.com/settings?developer](https://hevy.com/settings?developer) and paste it into Spotter. Never put your key in this repo: the repo is public.

Live sync has only been tested against a simulated Hevy server. If it says it couldn't reach Hevy while you're online, Hevy may not accept calls from web pages. The file import still works.

## Backup

**Settings > Backup** saves your goals, settings and check-ins, plus your log if you import files. It never includes your Hevy key.

## How it decides

- **Pick for me:** looks at your workouts since your last break of more than three weeks, works out which pattern you're following, and picks what comes next. On a split, that's usually the muscle you've gone longest without, or the one you normally do after your last workout.
- **Weights:** estimated from your best recent sets. If you hit the top of the rep range, the weight goes up. After more than 21 days away from an exercise, it drops the weight and does two sets.
- **Up or down:** compares your best set with the last time you did that exercise, using estimated one-rep max. Up is more than 2.5% better; down is more than 5% worse.
- **Research:** the main rules and their sources are listed in the app under **Settings > Why Spotter says this**. Weight jumps, stall rules and resets are coaching judgment.
- **Stalled or slipping:** stalled means no new best in the last 3 sessions. Slipping means down two sessions in a row. Coming back from a long gap doesn't count as either.

## Files

| File | What it does |
|---|---|
| `index.html` | The whole app. No build step. The exercise list is `CAT`, and rep ranges are in `GOAL`. |
| `manifest.json`, icons | Home screen install |
| `sw.js` | Opens the app with no signal |
