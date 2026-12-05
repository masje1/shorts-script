# Rule IDs (lookup: search for an ID, don't read the whole file)

What `scripts/check_script.py` prints. Thresholds are calibrated on Harper's five approved scripts (`references/approved/`): none of them FAILs. FAIL = must fix, WARN = fix or say why not, TIP = a nudge, not scored. What the checker cannot see (a vague line 1, line 2 contradicting line 1, synonyms for one thing, a signpost that only announces more setup) is judged in the critique pass in `SKILL.md` and by the examples in `references/approved/notes.md` and `references/rejected.md`.

Budget at 165 wpm: 30 s = 75-85 words · 40 s = 100-115 · 45 s = 110-135 · 60 s = 150-175. Harper's five approved scripts run 101-135 words: 37-49 s by this estimate, but 34-42 s on screen (he speaks and is cut faster than 165 wpm). Take `--target` from the brief; with none, use 45.

- B1 WARN/FAIL: words against the budget for `--target`. Pass within 10%, WARN within 20%, FAIL beyond. Cut whole facts, never "talk faster".
- H6 FAIL: no greeting or intro in the opening ("Hey guys", "In this video", "Today we're", "Did you know", "Let's dive in").
- H2 WARN: hook (first sentence) aim 10 words or fewer, warn above 12. Line 1 must be short and punchy: the viewer thinks "wtf? how?" or "really?". The checker only counts words; whether it provokes that reaction is judged in the critique pass. (Two approved hooks, Voyager at 20 spoken words, Astronauts at 15 and Hottest at 14, are longer than this and now WARN; they are the older style.)
- H4 TIP: the hook is a question or an extreme claim.
- H7 WARN: line 1 introduces instead of claiming: "This is a/an/the …", "These are …", "Meet …", "Watch …", "You've seen …" in 8 words or fewer, or a hook of 1-2 words ("16."). On the channel these kept ~59% of viewers past the swipe, against 69-71% for an extreme fact or a myth flip (approved 2026-12-03). "This is how much the astronauts got paid…" is a claim and passes. `iss-air` WARNs here.
- O1 TIP: a question, bet or open loop in the ~40 words after the hook.
- E0 WARN: never ~80 spoken words without a number, question, "but" or teaser.
- E9 WARN: at least one "but" twist. E9+ WARN: two or more in an Argument-engine script (`--engine argument`).
- T2 WARN: at least one number, or the proof is on screen.
- E13 WARN: at least one felt comparison somewhere (than / like / compared / times).
- P1 WARN: payoff at 50-85% of the runtime (only checked when the payoff line is labelled `ANSWER:`). P2b TIP: the payoff on a line of 8 words or fewer.
- C1 WARN: the last line ends on "…" or ":" and runs into line 1. The default ending: on the channel these average 91% AVP, against 79% overall (approved 2026-12-03). Skip it only when no seam reads naturally, and then end on the idea itself.
- C2 WARN: the last line is a question. Question, summary and joke endings had the channel's lowest AVP (53-64%).
- C4 FAIL: no recap, CTA, "like and subscribe" or outro.
- W1 WARN: one idea per sentence; median 15 words or fewer, none over ~35.
- W2 WARN: with `--engine journey`, "you/your" at least 2.5 per 100 words (INFO otherwise).
- W4 TIP: at least two "this / here / these" pointing at the visuals.
- W6 WARN: at most 3 intensifiers ("crazy", "insane", "wild"...).
- S1 WARN: numbers spelled out as said; years and decades stay digits; a digit after a capitalised word that is not a common sentence starter is read as part of a name ("Voyager 1" is fine). Known blind spot: "On Venus 465 degrees" is exempted too; read the digits yourself.
- S2 WARN: title on the first line, then a blank line.
- S3 WARN: the footer is exactly the one the checker prints.
- Q1 WARN: three or more signpost phrases ("here's the...", "here's how", "let me explain", "there is a catch"). One or two are fine when each leads into real content.
- Q2 WARN: no two lines in a row start with the same And / So / But / Because.
- Q4 WARN: a bare signpost line: "Here's why.", "Here's how.", "So, what is it?", "But first, you need to know…". These lost 3.4-9.2 %/s on the channel; the median line loses 1.6. A pivot that carries content ("But here's the part most people don't know about Venus.", 0.88) passes.
- D1 WARN: a background line that opens on a date ("In 1859, …", "Back in 2013, …") or names a month and year ("landed in February 2021"). Lines opening "In <year>," lost a median 5.8 %/s on the channel. A year inside a consequence ("And in 1997, one set a space station on fire.") passes.
- Q3 TIP: a number with no comparison in its line or the next (number pairs and self-explaining durations can trip it; judge it).
