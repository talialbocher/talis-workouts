# Fitness Program Summary — Context for Claude Code

## User Profile

- **Age:** 43, Female
- **Height:** 5'6" | **Weight:** 128 lbs
- **Diet:** Pescatarian, intuitive eating
- **Fitness level:** Beginner
- **Job:** Desk / sedentary
- **Goal:** General fitness / "best version of myself" — 3-month timeline
- **Equipment:** 8 lb and 12 lb dumbbell sets, minimal other equipment (resistance band available)
- **Constraints:** 20-minute sessions, 5 days/week, home workouts

## Program Structure (Weekly Template)

| Day | Focus | Notes |
|---|---|---|
| Monday | Lower body strength | Supersets A + B, standalone calf raise |
| Tuesday | Low-impact cardio | Brisk walk/cycling or dance/swim, 20 min |
| Wednesday | Upper body + core | Supersets, includes tricep/underarm work (added week 12) |
| Thursday | Mobility + recovery | No structured warm-up; hip/spine/hamstring stretches |
| Friday | Full body strength | Supersets, cardio finisher |
| Saturday | Rest | Optional gentle walk |
| Sunday | Rest | Meal prep day |

## File Deliverables

39 interactive React (.jsx) artifacts were created: `week_one_workout.jsx` through `week_thirty_nine_workout.jsx` (the gentle week 29 and week 30 generated earlier were deleted; the current week 29 is the one described below).

⚠️ **Prescribed ≠ performed — but assume performed.** Weeks 19, 20, 21 and 22 were all generated and pushed but **never trained** (see weeks 21 and 23). **As of 2026-09-18 the standing rule is to assume an unreported week was trained** (preference #9). **Week 25 was confirmed trained on 2026-09-24** — the user reported a specific failure on its Wednesday (the overhead press's third round), which is direct evidence the session happened. That makes weeks 23 and 25 confirmed and week 24 assumed. Keep recording which weeks were *confirmed* versus *assumed*: this file is still a record of what was written, not of what was done, and a reported miss is what corrects a ramp.

**Each file includes:**
- SVG stick-figure illustrations demonstrating correct form per exercise
- YouTube tutorial search links per exercise AND per warm-up movement
- Superset grouping shown via color-coded pill labels (Superset A/B/C)
- Interactive checkboxes to mark exercises complete (fade illustration when done)
- Day-tab navigation (Mon–Sun)
- Calorie estimate and total time displayed per session
- Cooldown section per day

## Standing User Preferences (Critical — Apply to All Future Sessions)

1. **Units:** Celsius and kilometers (not Fahrenheit/miles)
2. **Equipment:** Only 8 lb and 12 lb dumbbells — do not assume access to other weights
3. **Sets:** Capped at **3 sets maximum** per exercise — user cannot reliably complete 4 sets
4. **Session length:** Must stay close to **20–25 minutes total**, including warm-up and cooldown stretching
5. **Banned "too easy" exercises (replaced permanently):**
   - ~~March in place~~ → **High knees**
   - ~~Step touch~~ → **Low-impact skaters**
6. **Push-up/plank targets:** Should reflect what the user can actually complete (dropping to knees mid-set is valid pacing, not failure) — do not set aspirational-only numbers
7. **Hamstring care:** Recurring sensitivity — avoid stacking too much hip-hinge volume (RDL + lunges + hip thrust) in back-to-back sessions without adequate stretching in cooldowns. The standing hamstring stretch belongs in the **Monday, Tuesday, Thursday, and Friday** cooldowns/sessions — Friday (RDL day) especially. Hold **30 sec each leg** in cooldowns; in the Thursday mobility session do **2 × 45 sec each leg**. ⚠️ Weeks 13–14 drifted: the Thursday stretch was dropped in the reset and Friday's cooldown lost it too — restore both in week 15.
8. **Tempo/technique over raw weight increases:** When 12 lb was too heavy for overhead press and bicep curl, the fix was tempo training (4-count up/4-count down) and alternating-arm curls at 8 lb — NOT simply forcing the heavier weight
9. **Assume last week was trained when generating a new week** (set 2026-09-18): if no report has arrived about whether the previous week's sessions were actually done, treat them as done and ramp off them — do not hold, and do not wait for confirmation before generating. Only an explicit report of a missed week rolls a ramp back. Two things this preference does **not** change: (a) keep asking the one-line "did you get last week's sessions in?" question and record the answer; (b) soreness and injury history are a separate gate — assuming a week was trained never means assuming it felt fine, so items held for an explicit felt-fine report (currently lateral lunge and sumo squat, per the old adductor strain) stay held. To keep a wrong assumption cheap, ramp small: **at most one round bump per week**, with reps stepping toward a known-good ceiling rather than past it.
10. **Never superset two pressing movements together** (set 2026-09-24, from a week 25 report): knee push-up, overhead press, close-grip push-up, Arnold press and overhead tricep extension all run on the same shoulders and triceps. Pairing two of them back to back means the second one has no recovery, and the third round is where it shows — which is exactly how week 25's Wednesday failed ("too tired after the push-ups"). Pair each press with a **pull or a core movement** instead, and put the press that carries a tempo prescription **first in the session**, while fresh. The same caution applies to stacking two adductor movements (lateral lunge, sumo squat) or two hip-hinge movements (RDL, hip thrust, reverse lunge) in one superset.

## Chronological Program Evolution (Weeks 1–13)

### Week 1
Foundational exercises introduced: bodyweight squat, glute bridge, reverse lunge, wall push-up, bent-over row, overhead press, dead bug, plank, cat-cow, hip flexor stretch, RDL, sumo squat.

### Week 2
Progressive variations added: single-leg glute bridge, lunge with knee drive, lateral band walk, incline push-up, lateral raise, 90/90 hip stretch, resistance band pull-apart.

### Week 3
New variations: goblet squat (8 lb), lateral lunge, knee push-up, bicep curl (8 lb), pigeon pose.

### Week 4
Weight increases: goblet squat to 12 lb, first attempts at full push-ups, overhead press to 12 lb, plank with shoulder taps introduced.

### Week 5 (Month 2 begins)
Volume increase to 4 sets on key lifts. New exercises: hip thrust (12 lb, replacing glute bridge), renegade row, Arnold press.

### Weeks 6–7: Vacation Interruption & Return
- User took a vacation week with **no structured training**, but did **daily hiking**.
- Week 6 was rebuilt as a **return-to-training week**: reduced to 3 sets, lighter upper body weights (8 lb), shorter finishers (90 sec), extra hamstring/hip mobility given hiking-specific tightness.
- Week 7 rebuilt back toward week 5 intensity (~95% of peak).

### Week 8
User reported inability to complete Wednesday's session at 12 lb (overhead press, bicep curl). **Fix:** kept these at 8 lb but added **tempo training** (4-count tempo) and switched to **alternating bicep curls** — increasing difficulty via technique, not load. Step touch replaced with low-impact skaters (user feedback: too easy).

### Week 9
User could not consistently complete 4 sets. **Program permanently capped at 3 sets.** March in place replaced with high knees (user feedback: too easy) across all warm-ups.

### Week 10
User reported hamstring tightness after Sunday makeup session (RDL-heavy) + Monday (lunges/hip thrust) back-to-back. **Fix:** held hamstring-loading exercise reps steady (no increase), added standing hamstring stretch to Monday, Tuesday, Thursday, and Friday cooldowns/sessions.

### Week 11
Retro feedback: Monday couldn't complete 3rd round of reverse lunge/lateral lunge superset; Wednesday plank shoulder-taps too hard as last exercise, only did 1 round.
**Fixes:**
- Monday Superset B (lunges) officially reduced to **2 rounds** (matching actual completion)
- Wednesday plank reverted from shoulder-taps to **regular plank hold**, reduced to 3×35 sec, made standalone (not supersetted)
- Bent-over row, dead bug, and plank all separated into standalone straight sets rather than triple-supersetted

### Week 12
User requested: (1) integrate underarm/tricep work, (2) keep sessions under 25 min including stretching, (3) accommodate incomplete push-ups/plank from Wednesday.
**Fixes:**
- Added **overhead tricep extension** and **tricep kickback** (Wednesday), **close-grip push-up** (Friday)
- To fit under 25 min: bent-over row and dead bug reduced to 2 sets on Wednesday, Friday finisher shortened to 90 sec
- Push-up/plank reframed: knee push-ups explicitly validated as not a fallback; plank reduced to 2×25 sec (from 3×35 sec)

### Week 13 (Major Reset)
Retro feedback: Monday and Wednesday both running ~30 min (over budget). Monday Superset A barely completable at 3 rounds; calf raise only 1 round done. Wednesday: bent-over row skipped entirely due to time; dead bug and plank only 1 round each.
**Fixes (Reset phase):**
- Monday: Superset A cut to 2 rounds, lateral lunge removed, calf raise cut to 1 round, Superset B eliminated (reverse lunge made standalone)
- Wednesday: Bent-over row removed entirely; all other exercises cut to 2 rounds; dead bug/plank cut to 1 round
- Friday: Arnold press removed; all exercises cut to 2 rounds

**Fixes (Restoration phase, same week — user found reset too easy):**
- User requested: raise difficulty back toward ~100 cal, keep lower reps but restore **3 rounds** on Monday
- Applied same "3 rounds, lower reps" logic to Wednesday and Friday for consistency
- User then flagged Monday still felt too easy with only one superset → **Superset B reinstated** (reverse lunge + lateral lunge back to 3×12), calf raise remains standalone at 2 rounds
- Bent-over row and Arnold press remain removed for now (time budget), to be reintroduced once the current version feels sustainable

### Week 14 (Injury substitutions + small upper-body progression)

Built directly from the real week-13 file (all weeks 1–13 `.jsx` are now in the repo). Rep/time/hold counts are shown on every exercise (they always were, via the `sets` field — this week just carries that forward from the real week-13 baseline). Actioned the open leg-strain thread with two substitutions.

**Changes vs. week 13:**
- **Lateral lunge removed** (open adductor/inner-thigh strain) → **stationary split squat (8 lb), 3 × 10/leg** in Monday Superset B. Sagittal plane, no sideways load on the injured adductor.
- **Sumo squat removed** (wide stance loads the same inner-thigh muscles) → **narrow-stance goblet squat (12 lb), 3 × 16** in Friday Superset B. Flagged for user confirmation.
- Small upper-body nudges (as week 13's Sunday note anticipated): Wed knee push-up 10→11, overhead press 14→15, alt bicep curl 14→15, plank 25→28 sec. Lower body held at week-13 loads given the strain.
- Bent-over row and Arnold press **remain removed** (time budget); reintroduce once the strain resolves.
- Standing preferences held: max 3 sets, 8/12 lb only, ~22–25 min, high knees warm-ups, tempo (8 lb press/curl), hamstring care (RDL Fri kept apart from Mon lunges; hamstring stretch in cooldowns).

**Week 14 rep scheme:**

| Day | Exercise | Group | Sets × reps |
|---|---|---|---|
| Mon | Goblet squat – 12 lb | Superset A | 3 × 15 |
| Mon | Hip thrust – 12 lb | Superset A | 3 × 15 |
| Mon | Reverse lunge – 8 lb | Superset B | 3 × 12 / leg |
| Mon | Split squat – 8 lb — *replaces lateral lunge* | Superset B | 3 × 10 / leg |
| Mon | Calf raise (single leg) | Standalone | 2 × 15 / side |
| Mon | High knees (finisher) | Finisher | 60 sec |
| Tue | Brisk walk / cycling (or dance / swim) | — | 20 min |
| Wed | Knee push-up (→ full) | Superset A | 3 × 11 |
| Wed | Overhead press – 8 lb (tempo) | Superset A | 3 × 15 |
| Wed | Alternating bicep curl – 8 lb | Superset B | 3 × 15 / arm |
| Wed | Overhead tricep extension – 8 lb | Superset B | 3 × 12 |
| Wed | Band pull-apart | Standalone | 2 × 15 |
| Wed | Dead bug | Standalone | 2 × 16 / side |
| Wed | Plank hold | Standalone | 2 × 28 sec |
| Thu | Standing hamstring stretch | Mobility | 2 × 45 sec / leg |
| Thu | Cat-cow | Mobility | 2 × 10 slow reps |
| Thu | Pigeon pose | Mobility | 2 × 60 sec / side |
| Thu | 90/90 hip stretch | Mobility | 2 × 45 sec / side |
| Thu | Overhead tricep stretch | Mobility | 1 × 30 sec / arm |
| Thu | Supine spinal twist | Mobility | 2 × 45 sec / side |
| Thu | Legs-up-the-wall | Mobility | 1 × 4 min |
| Fri | Romanian deadlift – 12 lb | Superset A | 3 × 14 |
| Fri | Close-grip push-up (or knee) | Superset A | 3 × 10 |
| Fri | Goblet squat – 12 lb (narrow) — *replaces sumo squat* | Superset B | 3 × 16 |
| Fri | Pallof press (resistance band) | Superset B | 3 × 14 / side |
| Fri | High knees (finisher) | Finisher | 60 sec |

Delivered as `week_fourteen_workout.jsx`, matching the real weeks' structure (SvgWrap/Gnd/Hd/Ln figures, ILLUS/VIDEO/WARMUP_VIDEO maps, day tabs, superset pills, checkboxes, per-exercise `sets` count).

**Week 14 revision (July 2026)** — applied review findings 1–3 to the file:
- **Band pull-apart 2 × 15** added to Wednesday (standalone, ~90 sec) so the week has at least one pulling movement while bent-over/renegade row are out.
- **Standing hamstring stretch reinstated**: Thursday mobility (2 × 45 sec/leg, as in weeks 10–12) and Friday cooldown (30 sec/leg — RDL day).
- **Finishers restored at half length (60 sec)** on Monday and Friday, using **high knees instead of skaters** while the adductor strain heals (skaters are a lateral push). Skaters return when the strain resolves. This makes the ~95–105 cal label honest again.

> Confirm with the user: (1) is the strain healed enough to keep lateral lunge / sumo squat, or hold the substitutions; (2) the split squat and narrow goblet squat substitutions.

### Week 15 (Return to full volume)

User confirmed the adductor strain was **fully healed** and asked to bring back both removed exercises. Built from the revised week-14 file.

**Changes vs. week 14:**
- **Lateral lunge returns** (3 × 12/side, replacing the split squat) — at week 13's rep count, not week 10's 14, to ease back into lateral load.
- **Sumo squat returns** (3 × 16, replacing the narrow-stance goblet squat) on Friday.
- **Bent-over row returns** (2 × 15, Wednesday, supersetted with dead bug) — reintroduced at 2 rounds, not 3. The band pull-apart moves up into the Wednesday warm-up now that a real horizontal pull is back.
- **Arnold press returns** (2 × 12, Friday, supersetted with sumo squat). **Paid for by dropping Pallof press to 2 rounds** — the time budget did not otherwise absorb both returning exercises.
- **Skater finishers replace high knees** on Monday and Friday (60 sec) now the lateral push is safe again.
- **Review finding #4 applied — lower-body progression via technique, not rep-creep:** goblet squat holds at 3 × 15 but gains a **3-sec bottom pause**; hip thrust top squeeze goes 2 sec → 3 sec. Wednesday's press and curl **hold at 15 reps** to make room for the row.
- Small progressions: knee push-up 11 → 12, plank 28 → 30 sec.

> ⚠️ **Time-budget risk:** week 15 is the fullest Wednesday and Friday since week 12. Both were explicitly trimmed elsewhere to compensate, but this is the exact pattern that caused the week 13 blowout. The Sunday note asks the user to report whether Wed/Fri stayed under 25 min. **If over budget, cut rounds — do not drop the pull again.**

### Week 16 (Holding pattern + technique progression)

No retro feedback had come in yet on whether week 15's fuller Wednesday and Friday (row and Arnold press both back) stayed under the 25-minute budget, or on how the returning lateral lunge/sumo squat felt the day after. Rather than guess, week 16 holds those volumes steady and applies the one open item that didn't depend on that feedback.

**Changes vs. week 15:**
- **Goblet squat progresses to 1.5-rep style** (finding #4, next step after the 3-sec pause): 3 × 12 reps, each rep = full depth → halfway up → back down → full stand. Reps drop from 15 to 12 since each rep takes ~1.5x as long, so time under tension still increases without adding session length. Hip thrust holds at its week-15 3-sec squeeze — only one lower-body lift progresses at a time.
- **Everything else holds at week 15's volume**: lateral lunge (3×12/side), sumo squat (3×16), bent-over row (2×15), Arnold press (2×12), Pallof press (2×14/side). Sunday's note asks for the three data points needed to unlock the next moves — row/Pallof to 3 rounds if Wed/Fri fit under budget, lateral lunge/sumo squat progression if the inner thigh held up, and how the new goblet squat progression felt.

### Week 17 (Third week holding pattern)

No retro feedback arrived on any of the three questions week 16 asked — Wednesday/Friday time budget with the row and Arnold press back, whether lateral lunge/sumo squat felt fine through their second week back, or how the new 1.5-rep goblet squat landed. Rather than guess at any of them, week 17 holds every gated number at week 15/16's level for a third straight week; only the narrative notes were updated to reflect the elapsed time (e.g. "third week," "two clean weeks with nothing reported wrong").

**Changes vs. week 16:** none numerically. `week_16_workout.jsx` and `week_17_workout.jsx` are byte-identical except for note text.

**New rule for week 18:** if the same three questions still go unanswered, treat two consecutive clean weeks with no negative report as sufficient signal to make one small, low-risk move rather than holding a fourth week — most likely bent-over row to 3 rounds (pulling work is the highest program-review priority, and a rep bump on an already-tolerated exercise is lower-risk than bumping a previously-injured lift). Lateral lunge/sumo squat and hip thrust remain "wait for an explicit felt-fine report" items given the injury history.

### Week 18 (Fallback rule applied — bent-over row to 3 rounds)

No feedback arrived on any of the three open questions for a fourth straight week (Wed/Fri time budget, lateral lunge/sumo squat feel, 1.5-rep goblet squat). Per the week-17 fallback rule, week 18 makes the one designated low-risk move rather than holding a fourth time.

**Changes vs. week 17:**
- **Bent-over row moves to 3 rounds** (3 × 15, up from 2 × 15) — the only numeric change in the file. Chosen per the fallback rule: pulling work is the highest program-review priority, and a rep bump on an already-tolerated exercise is lower-risk than bumping a previously-injured lift.
- **Everything else holds at week 15/16/17's level**: goblet squat (3×12, 1.5-rep style), hip thrust (3×15, 3-sec squeeze), lateral lunge (3×12/side), sumo squat (3×16), knee push-up/press/curl (week 15 volumes), Arnold press (2×12), Pallof press (2×14/side). These remain "wait for an explicit felt-fine report" items given the injury history — the fallback rule only authorized moving the row.
- Narrative notes updated throughout (third week → fourth week where applicable) to reflect the elapsed time; Wednesday and Sunday notes explain the fallback move.

`week_eighteen_workout.jsx` reviewed against `week_seventeen_workout.jsx`: confirmed the row's `sets` field is the only exercise-level value that changed, all other exercises byte-identical, standing preferences (3-set cap, 8/12 lb only, hamstring stretch placement) intact.

### Week 19 (Second clean week on the row's bump — everything else holds)

No feedback arrived on any of the open questions for a fifth straight week (lateral lunge/sumo squat feel, 1.5-rep goblet squat) or on the Wednesday time budget since the row moved to 3 rounds in week 18. Week 19 makes no numeric change — it's the second consecutive clean week (no budget complaint) on the row's own bump, mirroring the same two-clean-weeks bar that authorized that bump in the first place.

**Changes vs. week 18:** none numerically. `week_18_workout.jsx` and `week_19_workout.jsx` are identical except note text, which now reflects: goblet squat / hip thrust / lateral lunge / sumo squat all one week further into their holding pattern (fourth/fifth week depending on when each returned), and the bent-over row's 3-round bump completing its second clean week with Pallof press queued to follow it to 3 rounds next week if the budget check stays clean.

**New rule for week 20:** if week 19 also passes without a Wednesday budget complaint, move Pallof press to 3 rounds (2 → 3) — that's the second half of the original row/Pallof reintroduction and completes the same two-clean-week bar already used for the row. Lateral lunge/sumo squat and goblet squat/hip thrust remain "wait for an explicit felt-fine or landed-well report" items given the injury history — no fallback rule authorizes a move there yet, however many weeks pass.

`week_nineteen_workout.jsx` reviewed against `week_eighteen_workout.jsx`: confirmed every exercise's `sets` field is byte-identical, only note text changed, standing preferences (3-set cap, 8/12 lb only, hamstring stretch placement) intact.

### Week 20 (Pallof press to 3 rounds — row/Pallof reintroduction complete)

No feedback arrived on any of the open questions for a sixth straight week (lateral lunge/sumo squat feel, 1.5-rep goblet squat) or on the Wednesday time budget. Per the week-19 rule, the row's 3-round bump has now passed two clean weeks (18, 19) with no budget complaint, so week 20 makes the one authorized move: Pallof press follows the row to 3 rounds.

**Changes vs. week 19:**
- **Pallof press moves to 3 rounds** (3 × 14/side, up from 2 × 14/side) — the only numeric change in the file. This completes the row/Pallof reintroduction under the same two-clean-week bar already used for the row in week 18.
- **Everything else holds at week 15/16/17/18/19's level**: goblet squat (3×12, 1.5-rep style, fifth week), hip thrust (3×15, 3-sec squeeze, sixth week), lateral lunge (3×12/side, sixth week back), sumo squat (3×16, sixth week back), bent-over row (3×15, third clean week), knee push-up/press/curl (week 15 volumes), Arnold press (2×12). These remain "wait for an explicit felt-fine or landed-well report" items given the injury history — no fallback rule authorizes a move there yet.
- Narrative notes updated throughout (fifth week → sixth week where applicable) to reflect the elapsed time; Wednesday and Friday notes explain the Pallof move, and now warn that a future budget overage should roll back Pallof first, not the row.

`week_twenty_workout.jsx` reviewed against `week_nineteen_workout.jsx`: confirmed the Pallof press `sets` field is the only exercise-level value that changed, all other exercises byte-identical, standing preferences (3-set cap, 8/12 lb only, hamstring stretch placement) intact.

### Week 21 (Return week after two weeks travelling — Brazil)

User reported no structured training for **two weeks** while travelling in Brazil. Activity during the trip: **heavy walking daily, some swimming**. No pain or injury reported. This is the second travel interruption in the program (week 6 was the first, after a hiking vacation), and week 21 follows the same shape: cut volume, re-groove patterns, rebuild over the following one to two weeks.

**Critical bookkeeping — weeks 19 and 20 were never trained.** Both files were generated on schedule and both described their predecessors' bumps as having passed "clean weeks." Those weeks were *unworked*, not clean, so the signal they were supposed to provide does not exist:
- **Bent-over row** at 3 rounds has exactly **one** real week of training (week 18), not three.
- **Pallof press** at 3 rounds (introduced week 20) was **never trained at all**.
Both were rolled back to 2 rounds in week 21 to re-earn the bump on real data. This is the risk the `derive-state-from-the-ledger` habit does not cover: the repo records what was *prescribed*, not what was *performed*.

**What the trip did and did not maintain** — this drove every per-exercise decision:

| Preserved by walking / swimming | Not trained at all on the trip |
|---|---|
| Aerobic base (Tuesday cardio uncut) | Loaded pressing (push-up, overhead press, close-grip) |
| Calves, quads, general leg endurance | Lateral / frontal-plane load (lateral lunge, sumo squat, skaters) |
| Glutes (partially — walking) | Anti-rotation and anti-extension core (Pallof, plank, dead bug) |
| Pulling, partially (swimming) | Eccentric hamstring work (RDL) — walking is not hiking descents |

**Changes vs. week 20:**
- **Volume cut roughly 20–25% across all three strength days**, weights held at 8/12 lb throughout. Two weeks off costs coordination and work capacity, not much strength, and the 12 lb ceiling means dropping load is not a useful lever anyway (contrast week 6, which dropped goblet squat to 8 lb when 12 lb was still new).
- **Rounds cut to 2** on the four movements the trip did nothing for and that carry injury or novelty risk: **lateral lunge** (2 × 10/side), **sumo squat** (2 × 12) — both adductor work, same tissue as the old strain; **bent-over row** (2 × 12) and **Pallof press** (2 × 12/side) — both rolled back per the bookkeeping note above. **Overhead tricep extension** also dropped to 2 × 10 for the Wednesday time budget.
- **1.5-rep goblet squat parked for one week** — plain 3 × 12 @ 12 lb. High time-under-tension technique work is the wrong first session back; the 1.5-rep style returns in week 22, which also gives the still-unanswered "how did it feel" question a fresh chance.
- **Finishers shortened 60 → 45 sec** on Monday and Friday, mirroring week 6's precedent.
- **Thursday rebuilt around the trip, not the training week:** added **calf + soleus wall stretch** (2 × 45 sec/leg) and **kneeling hip flexor stretch** (2 × 45 sec/side) — walking loads the calves and shortens the hip flexors, and long flights compound both. Paid for by **90/90 hip stretch sitting out one week**, pigeon trimmed 60 → 45 sec/side, and supine spinal twist trimmed to 1 round. Legs-up-the-wall raised 4 → 5 min. Standing hamstring stretch untouched (preference #7). Still ~20 min. Two new SVG illustrations and video links were authored for the new stretches.
- **Tuesday cardio is the only session not cut** — 20 min at normal effort. It is the one quality the trip actively maintained; swimming flagged as the preferred option since the user has been doing it and it is the only choice there that also loads the shoulders and lats.
- **Calorie and time labels corrected to `~75-85 cal` and `~18-22 min total`** (from `~95-105 cal` / `~22-25 min`), per program review finding #3 — do not leave a reduced session wearing the old labels.

**Week 21 rep scheme (vs. week 20):**

| Day | Exercise | Week 20 | Week 21 |
|---|---|---|---|
| Mon | Goblet squat – 12 lb | 3 × 12 (1.5-rep) | 3 × 12 (straight) |
| Mon | Hip thrust – 12 lb | 3 × 15 | 3 × 12 |
| Mon | Reverse lunge – 8 lb | 3 × 12/leg | 3 × 10/leg |
| Mon | Lateral lunge – 8 lb | 3 × 12/side | **2** × 10/side |
| Mon | Calf raise (single leg) | 2 × 15/side | 2 × 12/side |
| Mon | Low-impact skaters | 60 sec | 45 sec |
| Wed | Knee push-up | 3 × 12 | 3 × 9 |
| Wed | Overhead press – 8 lb (tempo) | 3 × 15 | 3 × 11 |
| Wed | Alternating bicep curl – 8 lb | 3 × 15/arm | 3 × 11/arm |
| Wed | Overhead tricep extension – 8 lb | 3 × 12 | **2** × 10 |
| Wed | Bent-over row – 12 lb | 3 × 15 | **2** × 12 |
| Wed | Dead bug | 2 × 16/side | 2 × 12/side |
| Wed | Plank hold | 2 × 30 sec | 2 × 20 sec |
| Fri | Romanian deadlift – 12 lb | 3 × 14 | 3 × 10 |
| Fri | Close-grip push-up | 3 × 10 | 3 × 7 |
| Fri | Sumo squat – 12 lb | 3 × 16 | **2** × 12 |
| Fri | Arnold press – 8 lb | 2 × 12 | 2 × 9 |
| Fri | Pallof press (band) | 3 × 14/side | **2** × 12/side |
| Fri | Low-impact skaters | 60 sec | 45 sec |

**Ramp plan for weeks 22–23:** week 22 moves back toward week 20's numbers — restore lateral lunge, bent-over row and Pallof press to 3 rounds, bring back the 1.5-rep goblet squat, finishers to 60 sec, 90/90 hip stretch back in — provided week 21 passed without complaint. Week 23 lands the reps fully. Do **not** compress this into a single week; week 7 needed a full week at ~95% before returning to peak.

### Week 22 (Ramp — restore what week 21 pre-authorized)

No feedback had arrived on how week 21 (the return week) actually felt by the time week 22 was due. Rather than guess, week 22 executes exactly the ramp plan week 21 wrote for itself — the plan named specific items to restore rather than leaving the whole week open, so it went ahead on schedule.

**Changes vs. week 21:**
- **Lateral lunge, bent-over row, and Pallof press all return to 3 rounds** — the three items the week-21 plan named explicitly for this week's restore. Lateral lunge because it's the movement behind the old strain and the plan called it out by name; row and Pallof because they complete the same reintroduction that started (and was undone by the untrained weeks 19–20) earlier in the program.
- **1.5-rep goblet squat returns**, reps unchanged at 12 — this is a technique restore, not a load or rep change. How it actually feels is still unanswered, now nine weeks running.
- **Every other strength number steps roughly halfway back toward week 20's level**: hip thrust 12→14 reps, reverse lunge 10→11, calf raise 12→14/side, knee push-up 9→11, overhead press 11→14, bicep curl 11→14, dead bug 12→14/side, plank 20→25 sec, RDL 10→12, close-grip push-up 7→9, Arnold press 9→11. Week 23 is set to land all of these fully if week 22 goes cleanly.
- **Sumo squat and overhead tricep extension deliberately hold at 2 rounds for one more week.** Sumo squat carries the same adductor-strain reasoning as lateral lunge but wasn't named in the week-21 plan, so it waits for week 23 rather than assuming the same green light. Overhead tricep extension holds to keep Wednesday's time budget in check now that the row's third round is back — it's the one to trim further if Wednesday runs long, not the row.
- **Finishers back to 60 sec** (Monday, Friday), matching week 20.
- **Thursday mobility reverts to the standard seven-stretch routine.** The two stretches added for the trip (calf + soleus wall stretch, kneeling hip flexor stretch) step back out now that travel is two weeks behind; 90/90 hip stretch returns, pigeon pose and supine spinal twist return to their full week-20 durations (60 sec/side and 2 rounds respectively), and legs-up-the-wall returns to 4 min from the travel week's 5.
- **Calorie/time labels updated to `~85-95 cal` / `~20-23 min total`** — halfway between week 21's deload labels and week 20's peak labels, matching the halfway rep ramp.

`week_22_workout.jsx` built directly from `week_21_workout.jsx`'s own pre-written ramp plan; reviewed against `week_20_workout.jsx` and `week_21_workout.jsx` to confirm every restored number matches one of those two files' values and no exercise was added or dropped beyond the two Thursday stretches named above.

### Week 23 (Return week after three weeks with no training)

User reported **no workouts for three weeks** (reported 2026-09-06). This supersedes the week-22 ramp plan entirely.

**Bookkeeping — weeks 21 and 22 were also never trained.** Week 21 was written as the return week from the Brazil trip and week 22 as its ramp, but neither was performed. Combined with the already-recorded weeks 19–20, **the last actually-trained week was week 18**. Consequences carried into week 23:
- **Bent-over row** at 3 rounds still has exactly **one** real week of training (week 18). Prescribed at 3 rounds again in week 22; never trained. Back to 2 rounds.
- **Pallof press** at 3 rounds has now been prescribed twice (weeks 20 and 22) and trained **zero** times. Back to 2 rounds.
- **Lateral lunge** at 3 rounds was restored in week 22 and never trained. Back to 2 rounds.
- **Week 22's halfway ramp numbers are not a baseline** — nothing was performed at them. Week 23 does not build on them.

**Why not week 21's numbers exactly.** Week 21 was the closest precedent (a return week), but its situation was more favourable in two ways: the break was two weeks, not three, and it contained daily heavy walking plus swimming. This break had no reported activity at all. So week 23 sits one step below week 21 throughout, and makes one structural change week 21 did not:
- **Tuesday cardio is eased in** (20 min at conversational effort). Week 21 deliberately left cardio uncut because walking and swimming had preserved the aerobic base. That reasoning does not transfer to a break with no activity — this is the one place week 23 departs from the week 21 template rather than just scaling it.
- **Calf raise cut further** (2 × 10/side vs week 21's 2 × 12) for the same reason: week 21's calves had two weeks of walking behind them; these did not.
- **Thursday rebuilt for sitting, not travelling.** The kneeling hip flexor stretch **stays in** — three weeks of desk work without training shortens hip flexors as effectively as long flights did. The **calf + soleus wall stretch steps out** (no walking load this time) and **90/90 hip stretch takes its slot back**. Eight items, still ~20 min, standing hamstring stretch untouched (preference #7).
- **1.5-rep goblet squat parked again** — technique work under load is the wrong ask for a first session back. Now unanswered for ten weeks running.
- **Finishers 45 sec**, calorie/time labels `~70-80 cal` / `~18-22 min` (below week 21's `~75-85`), per finding #3.

**Week 23 rep scheme (vs. week 21, the previous return week):**

| Day | Exercise | Week 21 | Week 23 |
|---|---|---|---|
| Mon | Goblet squat – 12 lb | 3 × 12 | 3 × 10 |
| Mon | Hip thrust – 12 lb | 3 × 12 | 3 × 10 |
| Mon | Reverse lunge – 8 lb | 3 × 10/leg | 3 × 8/leg |
| Mon | Lateral lunge – 8 lb | 2 × 10/side | 2 × 8/side |
| Mon | Calf raise (single leg) | 2 × 12/side | 2 × 10/side |
| Tue | Cardio | 20 min, normal effort | 20 min, **conversational effort** |
| Wed | Knee push-up | 3 × 9 | 3 × 8 |
| Wed | Overhead press – 8 lb (tempo) | 3 × 11 | 3 × 10 |
| Wed | Alternating bicep curl – 8 lb | 3 × 11/arm | 3 × 10/arm |
| Wed | Overhead tricep extension – 8 lb | 2 × 10 | 2 × 9 |
| Wed | Bent-over row – 12 lb | 2 × 12 | 2 × 10 |
| Wed | Dead bug | 2 × 12/side | 2 × 10/side |
| Wed | Plank hold | 2 × 20 sec | 2 × 18 sec |
| Fri | Romanian deadlift – 12 lb | 3 × 10 | 3 × 9 |
| Fri | Close-grip push-up | 3 × 7 | 3 × 6 |
| Fri | Sumo squat – 12 lb | 2 × 12 | 2 × 10 |
| Fri | Arnold press – 8 lb | 2 × 9 | 2 × 8 |
| Fri | Pallof press (band) | 2 × 12/side | 2 × 10/side |

**Ramp plan for weeks 24–25:** do **not** repeat the weeks 21→22 mistake of ramping on an unconfirmed week. Week 24 should only step up **if week 23 was actually trained** — confirm that first. If confirmed clean, week 24 moves back toward week 21's numbers (not week 20's), restores 60-sec finishers, and brings the 1.5-rep goblet squat back. Lateral lunge, sumo squat, row and Pallof stay at 2 rounds until a trained week is confirmed. Week 25 lands week 20's numbers at the earliest.

### Week 24 (Ramp — regenerated after week 23 was confirmed trained)

**✅ Week 23 was confirmed trained** by the user on 2026-09-12. This is the **first confirmed trained week since week 18** and it breaks the run of unworked weeks (19–22).

Week 24 was originally generated on 2026-09-11 as a **hold week**, correctly, because the confirmation had not arrived yet — the ramp-only-on-confirmed-weeks rule did its job. On confirmation the file was **regenerated in place** as the ramp it was always meant to be. Week 24 had not been trained at the time it was rewritten (generated Fri 9/11, rewritten Sat 9/12, week beginning Mon 9/14), so no record of performed work was lost. This is a deliberate, user-requested exception to the "never rewrite an existing `docs/weeks/*.jsx`" rule, which exists to protect the record of *completed* weeks.

**Progression policy applied — one clean week earns a rep ramp, not four round bumps.** Week 23 was a deliberately conservative return week, and a single confirmed week is thin evidence. So reps step up to week 21's return-week levels across the board, and exactly **one** round bump is spent:

- **Bent-over row → 3 rounds (3 × 12).** Chosen because pulling work is the highest-priority program-review finding (#1), the row is the only real pull in the week, and it is the lowest-risk of the four movements sitting at 2 rounds. Rounds restored before reps — 12 reps matches week 21 rather than chasing week 18's 15.
- **Lateral lunge, sumo squat and Pallof press stay at 2 rounds**, gaining reps only. Lateral lunge and sumo squat are adductor work with the old-strain history and *still* no explicit felt-fine report; Pallof's third round has now been prescribed three times (weeks 20, 22, 24-original) and trained zero times, so it queues behind the row rather than beside it.
- **1.5-rep goblet squat returns at 10 reps, not 12** — the technique is the progression, so reps deliberately hold. Single variable.
- **Finishers back to 60 sec**; Tuesday cardio back to normal effort from week 23's conversational easing.
- **Thursday reverts to the standard seven stretches.** The kneeling hip flexor stretch hands its slot back now that training has resumed; pigeon returns to 60 sec and the spinal twist to 2 rounds.
- **Labels raised to `~80-90 cal` / `~20-23 min`** to match the larger session, per finding #3.

**Week 24 rep scheme (vs. week 23):**

| Day | Exercise | Week 23 | Week 24 |
|---|---|---|---|
| Mon | Goblet squat – 12 lb | 3 × 10 straight | 3 × 10 **1.5-rep** |
| Mon | Hip thrust – 12 lb | 3 × 10 | 3 × 12 |
| Mon | Reverse lunge – 8 lb | 3 × 8/leg | 3 × 10/leg |
| Mon | Lateral lunge – 8 lb | 2 × 8/side | 2 × 10/side |
| Mon | Calf raise (single leg) | 2 × 10/side | 2 × 12/side |
| Mon/Fri | Skaters finisher | 45 sec | 60 sec |
| Tue | Cardio | 20 min conversational | 20 min normal effort |
| Wed | Knee push-up | 3 × 8 | 3 × 9 |
| Wed | Overhead press – 8 lb (tempo) | 3 × 10 | 3 × 11 |
| Wed | Alternating bicep curl – 8 lb | 3 × 10/arm | 3 × 11/arm |
| Wed | Overhead tricep extension – 8 lb | 2 × 9 | 2 × 10 |
| Wed | Bent-over row – 12 lb | 2 × 10 | **3** × 12 |
| Wed | Dead bug | 2 × 10/side | 2 × 12/side |
| Wed | Plank hold | 2 × 18 sec | 2 × 20 sec |
| Fri | Romanian deadlift – 12 lb | 3 × 9 | 3 × 10 |
| Fri | Close-grip push-up | 3 × 6 | 3 × 7 |
| Fri | Sumo squat – 12 lb | 2 × 10 | 2 × 12 |
| Fri | Arnold press – 8 lb | 2 × 8 | 2 × 9 |
| Fri | Pallof press (band) | 2 × 10/side | 2 × 12/side |

**Rule for week 25:** confirm week 24 was trained before ramping again — same check, every week. If confirmed clean, week 25 moves **lateral lunge, sumo squat and Pallof press to 3 rounds** and lands reps at week 20's levels. If anything reported sore, tight, or one-sided — especially inner thigh — hold instead. If unconfirmed, repeat week 24.

### Week 25 (Ramp — regenerated under the new assume-trained default)

Week 25 was first generated on 2026-09-18 as a **hold**, because no report had arrived on whether week 24 was trained and the program's rule at the time was hold-on-silence. Later the same day the user changed that rule: **assume the previous week was trained unless told otherwise**, and apply it to week 25 as well. The file was therefore **regenerated in place as a ramp**, the same hold-then-regenerate move used for week 24 — and legitimate for the same reason: week 25 begins Mon 2026-09-21, so nothing performed was overwritten.

**What the new default does and does not license.** It licenses ramping off week 24 without confirmation. It does **not** license assuming a week felt *fine* — soreness and injury history are a separate gate. So week 25 ramps in the smallest shape that still counts as a ramp:

- **One round bump: Pallof press to 3 rounds (3 x 12/side).** It is anti-rotation core work rather than loaded adductor work, making it the lowest-risk of the three movements sitting at 2 rounds, and week 24 already spent its bump on the row. Reps held at 12 (week 20 had 14) — rounds restored before reps.
- **Lateral lunge and sumo squat gain reps but hold at 2 rounds.** Both are adductor work on the same tissue as the old strain, and the explicit felt-fine report that gates their third round has still never arrived. The trained-or-not question is not that gate.
- **Bent-over row: 3 x 12 → 3 x 13.** Its third round has one real week behind it (week 24, assumed) and this is the second, so reps step by one rather than chasing week 18's 15.
- **Overhead tricep extension holds at 2 rounds** and gains the smallest rep step (10 → 11) — it stays the designated trim if Wednesday runs long.
- **Every other rep steps most of the way back toward week 20's levels**, none exceeding them. 1.5-rep goblet squat 10 → 11; hip thrust 12 → 14; reverse lunge 10 → 11; calf raise 12 → 14/side; knee push-up 9 → 11; overhead press 11 → 13; bicep curl 11 → 13; dead bug 12 → 14/side; plank 20 → 25 sec; RDL 10 → 12; close-grip push-up 7 → 9; Arnold press 9 → 11.
- **Finishers stay at 60 sec and Tuesday cardio at normal effort** — both already at full length; a ramp week has nothing to add there.
- **Thursday unchanged** — the standard seven stretches. Mobility does not ramp with the strength days.
- **Labels raised to `~85-95 cal` / `~21-24 min total`**, matching week 22's ramp labels, per finding #3.

**Week 25 rep scheme (vs. week 24), with week 20 as the ceiling:**

| Day | Exercise | Week 24 | Week 25 | Week 20 ceiling |
|---|---|---|---|---|
| Mon | Goblet squat – 12 lb (1.5-rep) | 3 x 10 | 3 x 11 | 3 x 12 |
| Mon | Hip thrust – 12 lb | 3 x 12 | 3 x 14 | 3 x 15 |
| Mon | Reverse lunge – 8 lb | 3 x 10/leg | 3 x 11/leg | 3 x 12/leg |
| Mon | Lateral lunge – 8 lb | 2 x 10/side | 2 x 12/side | **3** x 12/side |
| Mon | Calf raise (single leg) | 2 x 12/side | 2 x 14/side | 2 x 15/side |
| Mon/Fri | Skaters finisher | 60 sec | 60 sec | 60 sec |
| Wed | Knee push-up | 3 x 9 | 3 x 11 | 3 x 12 |
| Wed | Overhead press – 8 lb (tempo) | 3 x 11 | 3 x 13 | 3 x 15 |
| Wed | Alternating bicep curl – 8 lb | 3 x 11/arm | 3 x 13/arm | 3 x 15/arm |
| Wed | Overhead tricep extension – 8 lb | 2 x 10 | 2 x 11 | 3 x 12 |
| Wed | Bent-over row – 12 lb | 3 x 12 | 3 x 13 | 3 x 15 |
| Wed | Dead bug | 2 x 12/side | 2 x 14/side | 2 x 16/side |
| Wed | Plank hold | 2 x 20 sec | 2 x 25 sec | 2 x 30 sec |
| Fri | Romanian deadlift – 12 lb | 3 x 10 | 3 x 12 | 3 x 14 |
| Fri | Close-grip push-up | 3 x 7 | 3 x 9 | 3 x 10 |
| Fri | Sumo squat – 12 lb | 2 x 12 | 2 x 14 | **3** x 16 |
| Fri | Arnold press – 8 lb | 2 x 9 | 2 x 11 | 2 x 12 |
| Fri | Pallof press (band) | 2 x 12/side | **3** x 12/side | 3 x 14/side |

`week_25_workout.jsx` verified against `week_24_workout.jsx`: exercise list identical in order and content, every `sets` change is one of the rows above, nothing exceeds week 20's value, the 3-set cap and the 8/12 lb equipment limit both hold, and the file parses.

**Rule for week 26:** assume week 25 was trained and ramp again — one round bump at most, reps landing at week 20's levels. **Lateral lunge and sumo squat still hold at 2 rounds** until the inner-thigh felt-fine report arrives; that gate is not satisfied by silence. If a missed week or any soreness is reported, week 26 holds or drops back instead.

### Week 26 (Wednesday restructured on real feedback; everything else lands at week 20)

**✅ Week 25 was confirmed trained** — on 2026-09-24 the user reported that on **Wednesday the third round of overhead press failed: "I was too tired after the push-ups."** This is the first specific in-session report in the program's recent history, and it is worth more than a yes/no confirmation because it names a cause.

**Diagnosis: a structural problem, not a strength problem.** Wednesday's Superset A paired **knee push-up** with **overhead press**. Both are pressing movements driven by the same shoulders and triceps, done back to back with no recovery between them, three rounds deep, with the press carrying a 4-count-up/4-count-down tempo. The third round was always going to be the one that broke. Week 25 also raised both of them in the same week (push-up 9 → 11, press 11 → 13), which loaded the same tissue twice.

**Fix — Wednesday's supersets are rebuilt so no two pressing movements are adjacent:**

| | Week 25 | Week 26 |
|---|---|---|
| Superset A | Knee push-up + **Overhead press** | **Overhead press** + Bent-over row |
| Superset B | Bicep curl + Tricep extension | Knee push-up + Dead bug |
| Superset C | Bent-over row + Dead bug | Bicep curl + Tricep extension |
| Standalone | Plank | Plank |

- **Overhead press moves to first in the session and pairs with the bent-over row.** Fresh rather than fourth, and paired with a *pull*, so the pressing muscles rest for a full round between sets instead of working through it.
- **Knee push-up moves to Superset B with the dead bug** — a core movement behind it, same rest logic. Push-ups were not the problem and were not reduced.
- **Overhead press holds at 3 x 13 rather than dropping.** The slot change is the intervention; changing slot and reps together would leave it unknown which one helped. The file tells the user that if the third round is still a grind, the fix is fewer reps with the tempo intact — never faster reps.
- **Knee push-up holds at 3 x 11** rather than landing at week 20's 12. Wednesday received a fatigue report; it is not the day to add volume.

**No round bump anywhere in week 26.** The normal ramp would have spent one. It is deliberately skipped: the week already carries a structural change to Wednesday plus a rep ramp on every other day, and adding a round on top of a fatigue report is how the program has overshot before. Reps land at **week 20's levels** — the top of the range this program has actually run — and nothing exceeds them.

**Week 26 rep scheme (vs. week 25), with week 20 as the ceiling:**

| Day | Exercise | Week 25 | Week 26 | Week 20 |
|---|---|---|---|---|
| Mon | Goblet squat – 12 lb (1.5-rep) | 3 x 11 | 3 x 12 | 3 x 12 |
| Mon | Hip thrust – 12 lb | 3 x 14 | 3 x 15 | 3 x 15 |
| Mon | Reverse lunge – 8 lb | 3 x 11/leg | 3 x 12/leg | 3 x 12/leg |
| Mon | Lateral lunge – 8 lb | 2 x 12/side | 2 x 12/side (hold) | **3** x 12/side |
| Mon | Calf raise (single leg) | 2 x 14/side | 2 x 15/side | 2 x 15/side |
| Mon/Fri | Skaters finisher | 60 sec | 60 sec | 60 sec |
| Wed | Overhead press – 8 lb (tempo) | 3 x 13 | 3 x 13 (**moved to 1st**) | 3 x 15 |
| Wed | Bent-over row – 12 lb | 3 x 13 | 3 x 14 | 3 x 15 |
| Wed | Knee push-up | 3 x 11 | 3 x 11 (hold) | 3 x 12 |
| Wed | Dead bug | 2 x 14/side | 2 x 16/side | 2 x 16/side |
| Wed | Alternating bicep curl – 8 lb | 3 x 13/arm | 3 x 14/arm | 3 x 15/arm |
| Wed | Overhead tricep extension – 8 lb | 2 x 11 | 2 x 12 | 3 x 12 |
| Wed | Plank hold | 2 x 25 sec | 2 x 30 sec | 2 x 30 sec |
| Fri | Romanian deadlift – 12 lb | 3 x 12 | 3 x 14 | 3 x 14 |
| Fri | Close-grip push-up | 3 x 9 | 3 x 10 | 3 x 10 |
| Fri | Sumo squat – 12 lb | 2 x 14 | 2 x 16 | **3** x 16 |
| Fri | Arnold press – 8 lb | 2 x 11 | 2 x 12 | 2 x 12 |
| Fri | Pallof press (band) | 3 x 12/side | 3 x 14/side | 3 x 14/side |

- **Tuesday and Thursday unchanged** — cardio is already at full length and mobility does not ramp with the strength days.
- **Labels raised to `~90-100 cal` / `~22-25 min total`**, just under week 20's `~95-105`, since Wednesday's two biggest items hold rather than land.

`week_26_workout.jsx` verified against `week_25_workout.jsx`: same 28 entries, none added or dropped, every `sets` change is one of the rows above, nothing exceeds week 20's value, no exercise gained a round, the 3-set cap and 8/12 lb limit hold, and the file parses.

**Rule for week 27:** the open question is whether the Wednesday reshuffle worked — ask specifically whether the overhead press held up in its new first slot. If it did, the press takes the next step (3 x 14, then week 20's 15) and week 27 can spend a round bump again. If the third round still fails there, the reps come down to 11 with the tempo kept, and the 4-count tempo itself is re-examined before the load is. Lateral lunge and sumo squat still hold at 2 rounds pending the inner-thigh felt-fine report.

### Week 27 (Light ramp — Wednesday reshuffle still unreported)

Generated 2026-10-02 by the scheduled routine. No report arrived on week 26, so per preference #9 it is **assumed trained** (not confirmed). Nothing was reported about whether the overhead press held up in its new first slot, so that fix is not yet confirmed either.

- **Bent-over row 3 x 14 → 3 x 15** and **alternating bicep curl 3 x 14 → 3 x 15/arm** — both reach week 20's ceiling.
- **Overhead press holds at 3 x 13 and knee push-up at 3 x 11** until the reshuffle is reported on. Overhead tricep extension holds at 2 x 12.
- **Monday, Friday, Tuesday, Thursday unchanged** — already at week 20's levels. **No round bump anywhere**; lateral lunge and sumo squat remain at 2 rounds pending the inner-thigh felt-fine report.
- Labels unchanged (`~90-100 cal` / `~22-25 min total`). Wednesday structure identical to week 26.

**Rule for week 28:** assume week 27 trained. If the press report says it held, press → 3 x 14 and push-up → 12, and one round bump may be spent (tricep extension to 3 rounds is the only candidate not gated). If it failed again, press drops to 11 reps with tempo kept.

### Week 28 (Light ramp — Wednesday reshuffle still unreported)

Generated 2026-10-09 by the scheduled routine. No report arrived on week 27, so per preference #9 it is **assumed trained** (not confirmed). The overhead press fix is still unconfirmed.

- **Knee push-up 3 x 11 → 3 x 12** (week 20's number) and **overhead tricep extension 2 x 12 → 2 x 13**. Push-ups were never the problem in the Wednesday failure, so they can step.
- **Overhead press holds at 3 x 13** for a third week until the reshuffle is reported on.
- **All other days unchanged** — already at week 20's levels. **No round bump anywhere**; lateral lunge and sumo squat remain at 2 rounds pending the inner-thigh felt-fine report.

**Rule for week 29:** assume week 28 trained. If the press report says it held, press → 3 x 14 and one round bump may be spent. If it failed, press drops to 11 reps with tempo kept.

**Report on week 28 (received 2026-10-10): NOT trained — strained neck and back.** The week 28 sessions were skipped. Per preference #9 this is an explicit missed-week report, so the ramp rolls back, and because it is an injury it is also a soreness gate: the week 28 push-up and tricep steps (12 / 13) were never performed and should not be treated as banked.

**Rule for week 29:** do not ramp off week 28. Build a return week from week 27 levels or lower, not week 28, with no rep or round increases anywhere. Neck/back-loading items need an explicit "felt fine" report before returning at full volume: overhead press, bent-over row, plank, dead bug, close-grip/knee push-ups, Arnold press, Romanian deadlift and the loaded hip-hinge work. Prefer gentle mobility (cat-cow, thoracic and chest openers, walking) and light lower-body work that does not load the spine, and drop anything that provokes pain. Ask how the neck/back is before progressing. Standing red-flag guidance applies: sharp or radiating pain, numbness or tingling in the arms or legs, or pain that is not improving warrants medical attention.

**Correction (2026-10-20): week 28 was repeated and went fine.** The user repeated the week 28 workout the following week and felt ok, so the neck and back are now reported as **felt fine** and the gate on the parked items is open. The first week 29 (a gentle bodyweight return week) and week 30 (cautious step) were generated but **never trained** and were deleted from the repo and the app. Week 28's push-up (12) and tricep (13) steps are now banked as performed.

### Week 29 (Light ramp — regenerated after week 28 was repeated and felt fine)

Generated 2026-10-20 on request, replacing the deleted gentle weeks 29 and 30. Built directly from week 28.

- **Overhead tricep extension 2 x 13 → 2 x 14.** The only rep step left: every other number is already at week 20's level.
- **Overhead press holds at 3 x 13** for a fourth week, still pending a report on the Wednesday reshuffle. Knee push-up holds at 3 x 12.
- **No round bump**, as the user is only just back from the strain. Lateral lunge and sumo squat remain at 2 rounds pending the inner-thigh felt-fine report.
- Labels unchanged (`~90-100 cal` / `~22-25 min total`).

**Rule for week 30:** assume week 29 trained. Ask how the neck and back held up on the overhead press and row. If the press report says it held, press → 3 x 14 and one round bump may be spent (tricep extension to 3 rounds is the only ungated candidate). If it failed, press drops to 11 with tempo kept. If the neck or back flared, roll back to a gentle week. Red-flag guidance stands: sharp or radiating pain, numbness or tingling, or pain that is not improving warrants medical attention.

### Week 30 (Progression reset after a program review)

Generated 2026-10-20 on request after a review found the program had effectively stalled at week 20's ceiling (rep-creep to 14-16 at 8-12 lb), pressing outweighed pulling roughly 4:1 for a desk worker, cardio was thin, and sets had no effort target. **No heavier dumbbells** (standing preference #2): progression comes from technique, not load.

- **Legs harder through technique, fewer reps:** goblet squat 3 x 8 (4-sec lowering, 2-sec pause); hip thrust is **3 x 12 with a 4-sec lowering and 3-sec squeeze** (see feedback below); reverse lunge becomes **rear-foot-elevated split squat 2 x 8/leg**; Romanian deadlift 3 x 8 (4-sec lowering); sumo squat 2 x 10 (3-sec lowering). Lateral lunge and calf raise unchanged. Adductor gate unchanged.
- **Push/pull balance:** Arnold press removed; **supported one-arm row 12 lb 2 x 10/arm** added Friday; **band face pull 2 x 12** added Wednesday; bicep curl 3 x 15 to 2 x 12 with a 5-sec lowering. Overhead press still 3 x 13 (fifth week unreported), tricep extension 2 x 14.
- **Cardio:** Tuesday offers an optional 6 x (1 min brisk / 1 min easy) interval structure; Saturday becomes an easy 30-40 min walk.
- **Effort target** added to the Mon/Wed/Fri notes: stop each set about 2 reps short of failure.
- New movements link to YouTube Shorts searches (search links with "shorts" in the query, not specific videos).
- Deferred: small bone-loading impact work (heel drops, tiny hops) and side plank / bird dog, once the new movements are bedded in.

**Feedback on week 30 Monday (2026-10-20):** the single-leg hip thrust was not doable — the bench was wobbly and the movement was too hard to follow — so the user did the old two-foot hip thrust for 15 reps. Calf raise was only 10 per leg, not 15. In response, week 30 was edited in place: hip thrust is now two-foot, 3 x 12, 4-sec lowering and 3-sec squeeze on a stable surface (sofa or stair), and calf raise is 2 x 10 per side. Single-leg hip thrust is parked; if it returns, use a floor single-leg glute bridge, not a bench. Per preference #6, targets follow what is actually completable, so calf raise stays at 10 until it feels comfortable.

**Rule for week 31:** assume week 30 trained. Ask how the single-leg hip thrust and split squat felt, and whether the neck and back were fine on the row and face pull. If fine, progress by slowing the lowering further or adding a pause, then a rep (hip thrust to 3 x 8/leg), one change at a time; hold anything that was unstable. Press fix report still outstanding.

### Week 31 (Repeat of week 30 — regenerated 2026-10-27)

The routine's original week 31 (goblet squat lowering 4 → 5 sec, face pull 12 → 14) was replaced on request. **Report on week 30: only Monday and Wednesday were trained.** Tuesday's walk, Thursday's mobility, Friday's session and Saturday's walk were skipped. Per preference #9 an explicit report of a missed session rolls the ramp back, so week 31 is **week 30 repeated with no ramps**: Friday's new movements (slow Romanian deadlift, sumo squat 2 x 10, supported one-arm row, close-grip push-up, Pallof) have never been performed, and the Monday hip thrust was done as the old 15-rep version, so the slow two-foot version is also untried. Goblet squat lowering goes back to week 30's 4 sec.

- **Rear-foot-elevated split squat replaced** (user: too unclear) by a plain **split squat 8 lb, 2 x 8/leg**, both feet flat on the floor, 3-sec lowering. Illustration reuses the reverse lunge; new link is a Shorts search.
- **Band face pull replaced** (user has no way to anchor the band) by a **prone T raise, bodyweight, 2 x 10** with a 2-sec hold, lying face down, forehead on a towel. Standing rule: the user has no band anchor or other accessories; do not prescribe anything that needs one. 
- **Pallof press replaced** (no anchor for the band) by a **side plank from the knees, 2 x 20 sec/side**. The band is still used for warm-up pull-aparts, which need no anchor. Pallof stays parked until an anchor exists.
- Everything else as week 30. No round bumps, adductor items still gated, no heavier weights.

**Rule for week 32:** if Friday is trained and nothing flares, allow one step (goblet squat 5-sec lowering, or face pull to 14). Ask about the split squat, the slow hip thrust, neck/back on the prone T raise and supported row, and the press report. If sessions are being missed, shorten rather than progress.

### Week 32 (Hold week 31 as trained — one small step, generated 2026-10-30)

No report arrived on week 31, so per preference #9 it is **assumed trained** and week 32 takes the single step week 31's rule allowed: **goblet squat lowering 4 → 5 seconds**. Everything else is unchanged — split squat (two feet on the floor), slow two-foot hip thrust, prone T raise, side plank from knees, supported one-arm row. No round bumps, adductor items still gated, no heavier weights, no band anchor needed.

**Rule for week 33:** ask whether Friday was actually done, and how the split squat, slow hip thrust, prone T raise, supported row and press felt. If clean, take one more step (face pull replacement to 12 reps on the prone T raise, or hip thrust pause). If sessions are being missed, shorten rather than progress.

### Week 33 (Hold week 32 as trained — one small step, generated 2026-11-06)

No report arrived on week 32, so per preference #9 it is **assumed trained** and week 33 takes the single step week 32's rule allowed: **prone T raise 2 x 10 → 2 x 12**. Goblet squat stays at the 5-second lowering. Everything else unchanged — split squat (two feet on the floor), slow two-foot hip thrust, side plank from knees, supported one-arm row. No round bumps, adductor items still gated, no heavier weights, no band anchor needed.

**Rule for week 34:** ask whether Friday was actually done, and how the split squat, slow hip thrust, prone T raise, supported row and press felt. If clean, take one more step (hip thrust pause). If sessions are being missed, shorten rather than progress.

### Week 34 (Return week after two weeks without training — regenerated 2026-11-16)

The routine's original week 34 (hip thrust bottom pause, otherwise a hold) was replaced on request. **Report (2026-11-16): no training for the past two weeks due to travel**, so weeks 32 and 33 were **never trained** and the assumed-trained bookkeeping for them is wrong. The last (assumed) trained week is week 31. Nothing about weeks 32 and 33's steps (5-second goblet squat lowering, prone T raise at 12) is banked. Travel activity is unknown, so this follows the week 23 reasoning rather than week 21's walking-trip one.

- **Volume down about 25 percent, nothing added:** goblet squat 3 x 6 (4-sec lowering, 2-sec pause), hip thrust 3 x 10 (3-sec lowering, no bottom pause), split squat 2 x 6/leg, lateral lunge 2 x 8/side, calf raise 2 x 8/side; overhead press 3 x 10, **bent-over row back to 2 rounds x 12**, knee push-up 3 x 9, dead bug 2 x 10/side, curl 2 x 10/arm, tricep extension 2 x 10, plank 2 x 20 sec, prone T raise 2 x 8; Romanian deadlift 3 x 6, close-grip push-up 3 x 6, sumo squat 2 x 8, supported row 2 x 8/arm, side plank 2 x 15 sec.
- **Finishers 45 sec**, Tuesday walk at conversational effort with no intervals, Saturday walk 20-30 min. Labels `~70-80 cal` / `~18-22 min`.
- **Thursday:** kneeling hip flexor stretch replaces the 90/90 (sitting on travel tightens hip flexors), pigeon 45 sec, spinal twist 1 round. Standing hamstring stretch untouched (preference #7).
- Adductor items still gated, no heavier weights, no band anchor needed.

**Rule for week 35:** ask whether this week was actually trained and how it felt. If it was, step back up to the week 31 levels (the last trained numbers) rather than week 33's. If sessions are being missed, shorten rather than progress. Ramp one step at a time as before.

### Week 35 (Back up to pre-travel levels — generated 2026-11-20)

No report arrived on week 34 (the return week), so per preference #9 it is **assumed trained**, and week 35 executes week 34's own rule: step back up to the **week 31 levels** (the last trained numbers), not week 33's. Built from `week_thirty_one_workout.jsx`; every number and prescription matches week 31 exactly, only the notes changed. Week 34's in-app Sunday note had already told the user "next week returns to the previous levels".

- **Restored to week 31:** goblet squat 3 x 8 (4-sec lowering, 2-sec pause), hip thrust 3 x 12 (4-sec lowering, 3-sec squeeze), split squat 2 x 8/leg, lateral lunge 2 x 12/side, calf raise 2 x 10/side; overhead press 3 x 13, knee push-up 3 x 12, dead bug 2 x 16/side, curl 2 x 12/arm (5-count lowering), tricep extension 2 x 14, plank 2 x 30 sec, prone T raise 2 x 10; Romanian deadlift 3 x 8 (4-sec lowering, 1-sec pause), close-grip push-up 3 x 10, sumo squat 2 x 10, supported row 2 x 10/arm, side plank 2 x 20 sec.
- **The one round bump:** bent-over row 2 x 12 → **3 x 15**. Nothing else gains a round.
- **Finishers back to 60 sec**, Tuesday interval option back, Saturday walk 30-40 min. Labels `~90-100 cal` / `~22-25 min`.
- **Thursday:** standard seven-stretch routine — 90/90 back in place of the kneeling hip flexor stretch, pigeon 60 sec, spinal twist 2 rounds.
- **Still parked:** week 32-33's steps (5-second goblet squat lowering, prone T raise at 12) and the hip thrust bottom pause — they were never trained. Adductor items still gated at 2 rounds, no heavier weights, no band anchor needed.
- Notes tell the user that if any restored number is too much, last week's number for that exercise is fine.

**Rule for week 36:** ask whether weeks 34 and 35 were actually trained and whether any restored number was too much. If clean, take one small step (goblet squat 5-second lowering is the first candidate, then prone T raise to 12, then the hip thrust bottom pause), one at a time. If a number was too much, hold it at the reported level. If sessions are being missed, shorten rather than progress.

**Reworked 2026-11-23 for a right-palm injury (user: "I hurt my right palm, I can't use it").** The week 35 file was edited in place before it was trained. Standing rules for the injury, until the palm is reported healed: **no gripping, pressing or weight-bearing through the right hand, and the right hand does not lift dumbbells.** The user should see a doctor if there is numbness, tingling, weakness, swelling, deformity, or pain that is not improving over a few days.

- **Legs go bodyweight (no two-hand holds):** bodyweight squat 3 x 10 (4-sec lowering, 2-sec pause), hip thrust (bodyweight) 3 x 12, split squat (bodyweight) 2 x 8/leg, lateral lunge (bodyweight) 2 x 12/side, sumo squat (bodyweight) 2 x 10, calf raise 2 x 10 (left fingertips on a wall), Romanian deadlift 3 x 8 with 12 lb in the **left hand only**, wall sit 2 x 25 sec replacing the close-grip push-up.
- **Wednesday becomes left-arm only:** overhead press 3 x 10 (8 lb, left), **supported one-arm row 3 x 10 (12 lb, left; right forearm resting on a chair, not the palm)** replacing the bent-over row, bicep curl 2 x 12 (left), overhead tricep extension 2 x 12 (left). **Knee push-up dropped.** Dead bug 2 x 12/side paired with prone T raise 2 x 10; forearm plank 2 x 30 with the right hand relaxed (skip if the palm complains).
- **Friday:** supported row 2 x 10 (left arm), side plank from knees 2 x 20 sec (forearm only; skip the right side if it bothers the palm).
- **Hand-loaded warm-ups and stretches adapted:** no band pull-aparts, wrist circles or goblet squat hold; cat-cow seated with hands on thighs; 90/90 without the forward fold; **pigeon pose replaced by figure-4 hip stretch on the back**; tricep stretch helped by the left hand only; cycling and swimming out. Standing hamstring stretch kept (preference #7), with the left hand on a chair.
- **Dropped round bump:** bent-over row's third round is gone for this week. New items link to YouTube Shorts searches. Labels `~80-90 cal` / `~20-24 min`.

**Update 2026-11-25:** the injury is actually the **right thumb and finger**, and the user can hold weights — just not do push-ups or press through the hand. Wednesday was edited in place: two-arm weights return (overhead press 3 x 10, bent-over row 3 x 12, alternating curl 2 x 12, overhead tricep extension 2 x 12, dead bug 2 x 16/side), the push-up stays dropped, prone T raise and forearm plank stay, and each note says to drop to left-hand-only or the supported row if the thumb or finger hurts. **Friday was then edited too** (user: only fix Friday): two-hand dumbbells return — Romanian deadlift 12 lb 3 x 7 (4-sec lowering, 1-sec pause), sumo squat 12 lb 2 x 8, supported row 2 x 10 per arm with the opposite forearm resting on a chair, wall sit 2 x 25 sec kept in place of the push-up, side plank unchanged; goblet squat hold and standard cool-down restored. Monday stays bodyweight (unchanged).

**Rule for week 36:** ask how the right palm is. If it can bear weight and grip again, return two-hand and palm-loaded work gradually (push-ups on knees or incline first, then goblet squat, two-hand row) at no more than week 34's reps. If it is still out, repeat this plan. Assume week 35 trained only if reported; the injury may mean sessions were missed.

### Week 36 (Normal week after the hand healed — regenerated 2026-11-30)

The routine's original week 36 (hand-safe hold) was edited in place on request. **Reports (2026-11-30): right hand all better; Friday of week 35 was not trained** (the rest of week 35 was). So Friday's loaded Romanian deadlift, wall sit, 12 lb sumo squat and forearm-supported rows are still untested.

- **Monday dumbbells return at week 31's last-trained reps** (legs were bodyweight last week): goblet squat 3 x 8, hip thrust 12 lb 3 x 10, split squat 8 lb in each hand 2 x 8/leg, lateral lunge back to 8 lb at 2 x 10/side (adductor gate unchanged), calf raise 2 x 10.
- **Wednesday:** knee push-up returns at **3 x 8** in Superset B with the dead bug (never behind a press, preference #10). Press 3 x 10, row 3 x 12, curl 2 x 12, tricep extension 2 x 12, plank 2 x 30, prone T raise 2 x 10 unchanged. Band pull-aparts and the hands-down cat-cow are back in the warm-up.
- **Thursday:** hands-down cat-cow, 90/90 with the forward fold, **pigeon pose back at 45 sec** (figure-4 retired).
- **Friday:** repeats last week's plan unchanged (RDL 12 lb 3 x 7, wall sit 2 x 25, sumo 12 lb 2 x 8, supported row 2 x 10/arm, side plank 2 x 20). Close-grip push-up not yet reintroduced.
- **Tuesday:** swimming and cycling allowed again. Labels back to `~90-100 cal` / `~22-25 min`. No round bumps, no heavier weights, no band anchor needed.

**Rule for week 37:** ask whether Friday was done this time and how the thumb and finger handled the knee push-up. If clean, push-up 3 x 9, close-grip push-up (or knee) returns to Friday in place of the wall sit at 3 x 6, and Monday steps toward week 20/30 numbers one change at a time. If sessions are being missed, shorten rather than progress.

### Week 37 (Push-ups come further back — generated 2026-12-04)

No report arrived on week 36, so per preference #9 it is **assumed trained** (Friday included — the week 35 Friday miss is not assumed to repeat). The hand was reported healed on 2026-11-30, so the injury gate is closed; how the thumb and finger *felt* on the knee push-ups is still unreported. Week 37 takes the push-up steps week 36's rule named and holds everything else:

- **Wednesday:** knee push-up 3 x 8 → **3 x 9** (still in Superset B with the dead bug). Press 3 x 10, row 3 x 12, curl 2 x 12, tricep extension 2 x 12, plank 2 x 30, prone T raise 2 x 10 unchanged.
- **Friday:** **close-grip push-up (or knee) returns at 3 x 6** in place of the wall sit, in Superset A with the RDL (a press paired with a hinge, consistent with preference #10). Note tells her to swap back to the wall sit if the thumb or finger complains. RDL 3 x 7, sumo 2 x 8, supported row 2 x 10/arm, side plank 2 x 20 unchanged.
- **Monday holds** at week 36's numbers (goblet squat 3 x 8, hip thrust 3 x 10, split squat 2 x 8, lateral lunge 2 x 10, calf raise 2 x 10) — one change area at a time. Thursday unchanged (pigeon 45 sec).
- Tidied stale hand-injury text on Tuesday (swimming allowed). No round bumps, adductors still gated, no heavier weights, no band anchor needed. Labels `~90-100 cal` / `~22-25 min`.

**Rule for week 38:** ask whether week 36 and 37 were trained (Friday especially) and how the thumb and finger handled both push-ups. If clean, Monday takes its first step back toward week 31 (hip thrust 3 x 10 → 3 x 12 with the 4-sec lowering), knee push-up 3 x 10, close-grip stays at 3 x 6. Pigeon back to 60 sec is a free step. If sessions are being missed, shorten rather than progress.

### Week 38 (Three small steps — generated 2026-12-11)

No report arrived on week 37 (or on week 36), so per preference #9 both are **assumed trained**, Friday included. How the thumb and finger felt on either push-up is still unreported. Week 38 takes exactly the steps week 37's rule named:

- **Monday:** hip thrust 3 x 10 → **3 x 12 with a 4-sec lowering** (3-sec squeeze kept) — back to week 31's last-trained prescription. Goblet squat 3 x 8, split squat 2 x 8, lateral lunge 2 x 10, calf raise 2 x 10 unchanged.
- **Wednesday:** knee push-up 3 x 9 → **3 x 10** (still Superset B with the dead bug). Everything else unchanged; note says stay at 9 if the thumb or finger ached.
- **Thursday:** pigeon pose 45 → **60 sec** (the free step). Friday cooldown pigeon left at 45 sec for time.
- **Friday holds:** close-grip push-up 3 x 6 (second week), RDL 3 x 7, sumo 2 x 8, supported row 2 x 10/arm, side plank 2 x 20.
- No round bumps, adductors still gated, no heavier weights, no band anchor needed. Labels `~90-100 cal` / `~22-25 min`.

**Report on week 37 (received 2026-12-10, user's own words via Claude):** on week 37's Wednesday she did the **last round of the alternating bicep curl and the overhead tricep extension with 12 lb instead of 8 lb**. This confirms week 37's Wednesday was trained. Week 38 was generated before this report reached the program, so it still lists both at 8 lb (2 x 12). Nothing was said about how the 12 lb felt or about the thumb and finger. Apply when building week 39: treat this as a confirmed step, not a guess. Note preference #8 (load jumps on curl and press failed in the past, technique first), so a cautious option is the first round at 8 lb and the second at 12 lb, or both rounds at 12 lb with fewer reps. Keep it visible in the Wednesday note that the 12 lb last round was her own move in week 37.

**Rule for week 39:** ask whether weeks 36-38 were trained and how the thumb and finger handled both push-ups. If clean, take one step per area: knee push-up 3 x 11, close-grip 3 x 7, and on Monday the next step toward week 31 (split squat or lateral lunge back to 12/side only with a felt-fine inner-thigh report). Goblet squat 5-sec lowering and prone T raise to 12 remain parked candidates. If sessions are being missed, shorten rather than progress.

### Week 39 (Two push-up steps, 12 lb second round made official — generated 2026-12-18)

No report arrived on week 38, so per preference #9 it is **assumed trained**, Friday included. Week 37's Wednesday is **confirmed** trained (the 12 lb report). How the thumb and finger felt on either push-up, and the inner-thigh felt-fine report, are still unreported. Week 39 takes the steps week 38's rule named:

- **Wednesday:** knee push-up 3 x 10 → **3 x 11** (still Superset B with the dead bug). **Alternating bicep curl and overhead tricep extension: round 1 at 8 lb, round 2 at 12 lb**, both still 2 x 12. This is the cautious option from the week 37 report: it makes her own move part of the plan rather than adding a new load. Notes say to stop at 8-10 reps or finish with 8 lb if the 12 lb round loses tempo or form (preference #8). The Wednesday note says the 12 lb round was her own week 37 move. Exercise names changed to "… – 8 lb, then 12 lb", with ILLUS/VIDEO aliases added.
- **Friday:** close-grip push-up 3 x 6 → **3 x 7**. RDL 3 x 7, sumo 2 x 8, supported row 2 x 10/arm, side plank 2 x 20 unchanged.
- **Monday holds** at week 38's numbers (goblet squat 3 x 8, hip thrust 3 x 12 with a 4-sec lowering, split squat 2 x 8, lateral lunge 2 x 10, calf raise 2 x 10). The only Monday number below week 31 is the lateral lunge (10 vs 12), and that is adductor-gated. **Thursday holds** (pigeon 60 sec).
- No round bumps, adductors still gated, no heavier weights beyond the 12 lb she already uses, no band anchor needed. Labels `~90-100 cal` / `~22-25 min`.

**Rule for week 40:** ask whether week 38 and 39 were trained, how the 12 lb round felt on the curl and tricep extension, and how the thumb and finger handled the push-ups. If clean, knee push-up 3 x 12 (back to the pre-injury level), close-grip 3 x 8. If the 12 lb round failed, return those to 8 lb with the tempo kept. Parked candidates for a quiet area: goblet squat 5-sec lowering, prone T raise to 12. The lateral lunge back to 12/side needs a felt-fine inner-thigh report. If sessions are being missed, shorten rather than progress.

## Open Threads / Next Steps for Week 28+

- **Highest priority — did the Wednesday reshuffle work?** Week 26 moved overhead press to first in the session and paired it with the bent-over row instead of the knee push-up, holding it at 3 x 13. Ask specifically: did the third round hold up this time, and did the row feel like a rest or like more work? If it held, the press resumes climbing (3 x 14, then week 20's 15) and week 27 can spend a round bump again. If it still failed, reps come down to 11 with the 4-count tempo kept, and the tempo itself gets re-examined before the load does.
- **Default: assume the previous week was trained** (preference #9, set 2026-09-18). A week with no report ramps off its predecessor; only an explicit report of a missed week, or of soreness, holds or rolls it back. Weeks 23 and 25 are **confirmed** trained; week 24 is **assumed**. Keep the distinction visible.
- **Ramp small, so a wrong assumption is cheap.** At most one round bump per week, reps stepping toward a known-good ceiling rather than past it. **Week 26 deliberately spent no round bump at all** — it already carried a structural change plus a rep ramp, and a fatigue report is not the week to add rounds.
- **Structure before load when something fails.** The week 25 overhead press failure was fixed by changing what it was paired with and when it was done, not by cutting reps. That is now preference #10, and it generalises: when an exercise fails late in a session, check what precedes it before assuming the prescription is too heavy.
- **The adductor items are gated on a felt-fine report, not on the trained/untrained question.** Lateral lunge and sumo squat sit at 2 rounds because of the old inner-thigh strain and the absence of any explicit "felt fine" report — thirteen weeks running. Week 25's Monday passed without complaint, which is encouraging but is not that report. They are now at week 20's reps (12/side and 16) with only the third round outstanding, so this single answer is the last thing standing between them and full week 20 volume.
- **Open:** how does the 1.5-rep goblet squat feel? At week 20's 12 reps as of week 26, unanswered thirteen weeks running.
- **Watching:** the bent-over row's third round has one confirmed week (25) and one assumed week (24) behind it; week 26 puts it at 3 x 14, one off week 18's 15. Also confirm Wednesday fits inside 25 minutes after the reshuffle — the reorder does not change total volume, and if it runs long the trim is the overhead tricep extension, not the row and not the press.
- **Resolved:** the kneeling hip flexor stretch handed its slot back in week 24 as training resumed; Thursday is back to the standard seven stretches.
- Standing red-flag guidance still applies: sharp pain, swelling, or instability warrant medical attention.

## Program Review Findings (July 2026) — Apply When Building Week 15+

A review of weeks 1–14 found the overall structure and feedback-driven adjustments sound, but the week 13 reset overshot in three ways that week 14 inherited. **Items 1–3 were applied to the revised week 14 file (July 2026)** — keep them in place for week 15+; items 4–5 remain open:

1. **Restore pulling work (highest priority).** Since the week 13 reset removed bent-over row (and renegade row disappeared with it), weeks 13–14 contain **zero pulling exercises** — both upper-body days are all push (push-up, overhead press, triceps) plus biceps. For a desk worker this risks postural/shoulder imbalance if it continues. Until the full bent-over row fits the time budget again, include at minimum a cheap pull — e.g. **band pull-aparts 2 × 12–15** (already in the warm-up repertoire, ~90 sec) or a 2-set row on Wednesday.
2. **Reinstate hamstring stretches on Thursday and Friday** (see standing preference #7). The Thursday standing hamstring stretch (present weeks 10–12 as **2 × 45 sec each leg**) and the Friday cooldown hamstring stretch (**30 sec each leg**) were both lost in the week 13 reset. Friday is RDL day — it needs one most.
3. **Resolve the finisher/calorie mismatch.** The Monday and Friday cardio finishers (2 min, later 90 sec of skaters) were silently removed in the week 13 reset, but the files still display "~95–105 cal" and the restoration explicitly targeted ~100 cal. Either restore a short (60–90 sec) finisher, or keep them removed for time and correct the calorie label — don't leave the two inconsistent.
4. **Plan lower-body progression via technique, not rep-creep.** Goblet squat and hip thrust have been static at 3 × 15 @ 12 lb since week 9. With the 12 lb ceiling, adding reps is the only lever being used, and longer sets are what caused the week 13 time blowout. Apply the same fix that worked for upper body (preference #8): **paused or 1.5-rep goblet squats, tempo work, or single-leg hip thrust progressions** — once the leg strain is resolved.
5. **Keep this file in sync with the artifacts.** Update the deliverables count and the evolution log whenever a new week file is added, and document intentional removals (like the finishers) so they aren't mistaken for accidental losses.
