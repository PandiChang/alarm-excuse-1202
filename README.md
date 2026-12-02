[![make.fun competition](https://make.fun/badge/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)
[![make.fun rank](https://make.fun/badge/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/PandiChang/alarm-excuse-1202/rank.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/leaderboard)
[![make.fun reward](https://make.fun/badge/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/PandiChang/alarm-excuse-1202/reward.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)

# The Alarm Clock's Funniest Excuse

Entry for the make.fun bounty [The Alarm Clock's Funniest Excuse](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3).

## Entry

> I decided you needed sleep more than work. You're welcome. Also, you're fired.

中文对照：我觉得你比起上班更需要睡觉。不客气。顺便，你被开除了。

- Characters: 78 (gate: 1–100)
- Words: 13
- File: `entry.txt` (single line, no trailing newline)

## Why this line

The brief asks for the one line an alarm clock says to excuse failing
to wake its owner, and the judge weighs first whether the line is
really the clock's own excuse, then whether the joke lands on the
first read, then whether it sounds like a clock with a personality.
This one opens with the clock taking charge — it decided, on its own,
that sleep mattered more than work — and then fires its owner in the
last three words. The role reversal is the whole joke: the thing whose
only job is to wake you up has judged you and let you go. Two short
sentences after the decision, nothing to explain, and the punch lands
inside the character cap. It was picked from 27 drafted candidates;
the runner-up ("I was awake. You weren't. I did the maths and went
back to bed.") is just as tight, but "you're fired" is the line
someone quotes back.

## How it works

`main.py` (Python 3 standard library only, no network) reads
`entry.txt`, checks that it is not blank, that it is a single line,
that its length is within the 1–100 character gate, writes it to
`/output/entry.txt` and prints it to standard output. If a check fails,
the reason goes to standard error and the exit code is 1.

Run it from this directory with:

```bash
python3 main.py
```
