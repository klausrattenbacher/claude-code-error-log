# Four months of logged Claude Code errors, and what they cost in tokens

From September to December 2026, errors made by Claude Code in one user's work were recorded in an error log, including who found them and which rule they broke. For December 2026 the tokens spent on errors were measured as well.

**December 2026 was worse than November on two of three key figures.**

| Key figure | Nov 2026 | Dec 2026 | Direction |
|---|---:|---:|---|
| Errors per day | 8.0 | 17.2 | worse |
| Errors per 100 user messages | 36 (Nov 1–9 only) | 42 | worse |
| Share of errors the user had to find | 53% | 41% | better |

**55.8% of all measured tokens were tied to errors:** 903,074,941 of 1,619,048,732. 18,860,172 of these were new, the rest was re-read from the cache. Each re-read token costs one twentieth of the normal input price (Opus 5.5 and 5.6). Because there are so many of them, they still make up almost half of the estimated cost.

The data cover December 2026 up to the end of December 31, counted on 2027-01-01.

![Errors per month, by who found them](images/errors-per-month.png)

## Read this before quoting the numbers

- **The count covers what is in the error log.** More thorough logging raises the number even without more errors.
- **The token figures contain approximations and estimates.** They are marked in the tables and explained under [Error tokens](#error-tokens).
- **November's error rate covers November 1–9 only.** For September, transcripts are no longer available.
- **"Before → after" shows what happened after a measure, not necessarily its cause.** Several measures often ran at the same time.
- **This is one user with one setup.** The data says nothing about other users or other tools.
- **The cost share is an estimate** and is not part of the original analysis: Anthropic's price list as of 2026-12-31, applied to the mix of token types in December. This report gives no amounts of money.

## Errors per month

| Month | Errors | per day | by user | Share | automatic | by Claude | not specified |
|---|---:|---:|---:|---:|---:|---:|---:|
| Sep 2026 | 225 | 7.5 | 55 | unclear | 0 | 41 | 129 |
| Oct 2026 | 268 | 8.6 | 180 | 67% | 4 | 77 | 7 |
| Nov 2026 | 239 | 8.0 | 127 | 53% | 39 | 63 | 10 |
| Dec 2026 | 534 | 17.2 | 221 | 41% | 184 | 129 | 0 |

- The user's share fell from 53% to 41%, but the number of errors the user had to find rose from 127 to 221.
- Automatic checks caught 39 errors in November and 184 in December. Leaving those out, the count still rose from 200 to 350.
- For September, 129 of 225 errors have no record of who found them, so the share is unclear.

## Error rate

Errors per 100 user messages.

| Month | Measured | Messages | Errors | Per 100 |
|---|---|---:|---:|---:|
| Sep 2026 | transcripts no longer available | – | – | – |
| Oct 2026 | Oct 1–31 | 787 | 268 | 34.1 |
| Nov 2026 | Nov 1–9 | 279 | 101 | 36.2 |
| Dec 2026 | Dec 1–31 | 1283 | 534 | 41.6 |

![Errors per 100 user messages](images/error-rate.png)

## Which rules were broken

Number of errors and share of all errors with a rule number. One error can violate several rules. The number in brackets is the rule number.

| Violation (rule) | Sep 2026 | Oct 2026 | Nov 2026 | Dec 2026 |
|---|---:|---:|---:|---:|
| Unverified claim (13) | 47 · 34% | 64 · 34% | 28 · 16% | 141 · 30% |
| Wrong or outdated source (11) | 26 · 19% | 38 · 20% | 39 · 22% | 83 · 18% |
| Asked instead of looking it up (3) | 10 · 7% | 9 · 5% | 38 · 21% | 78 · 17% |
| Reported “done” too early (17) | 19 · 14% | 28 · 15% | 25 · 14% | 59 · 13% |
| Wrote without notice or approval (6) | 9 · 6% | 9 · 5% | 16 · 9% | 40 · 9% |
| Empty result taken as a finding (12) | 21 · 15% | 12 · 6% | 7 · 4% | 25 · 5% |
| Question read as an instruction (2) | 16 · 11% | 22 · 12% | 7 · 4% | 17 · 4% |
| Session-start check missing (19) | 0 · 0% | 17 · 9% | 5 · 3% | 12 · 3% |
| Changed more than requested (5) | 0 · 0% | 0 · 0% | 4 · 2% | 27 · 6% |
| Error in text for others (16) | 0 · 0% | 4 · 2% | 11 · 6% | 9 · 2% |
| Command without naming the computer (14) | 2 · 1% | 2 · 1% | 3 · 2% | 13 · 3% |
| Deleted without the word “delete” (9) | 4 · 3% | 1 · 1% | 3 · 2% | 9 · 2% |
| Correction not applied everywhere (4) | 1 · 1% | 3 · 2% | 1 · 1% | 12 · 3% |
| Contradiction not clarified first (1) | 1 · 1% | 1 · 1% | 3 · 2% | 11 · 2% |
| Marked done without evidence (18) | 3 · 2% | 4 · 2% | 2 · 1% | 2 · 0% |
| Excel handling (15) | 2 · 1% | 1 · 1% | 4 · 2% | 3 · 1% |
| New file without approval (7) | 2 · 1% | 0 · 0% | 2 · 1% | 2 · 0% |
| Backup copy created (8) | 2 · 1% | 1 · 1% | 1 · 1% | 0 · 0% |
| Open item not recorded (20) | 0 · 0% | 0 · 0% | 0 · 0% | 4 · 1% |
| Outlook draft or appointment not requested (10) | 0 · 0% | 0 · 0% | 0 · 0% | 1 · 0% |
| Errors without a rule number | 85 | 82 | 59 | 65 |

"Unverified claim" was the most frequent violation in September, October and December. In November it was "Wrong or outdated source".

## Measures and their effect

49 measures were introduced, changed or switched off between 2026-08-17 and 2026-12-31:

| Result | Measures |
|---|---:|
| too early to tell | 18 |
| no clear difference | 10 |
| not measurable | 9 |
| better | 7 |
| too few cases | 4 |
| no data to compare | 1 |

**7 of 49 measures show a clear improvement.** No measure is rated "worse", but in 9 cases the value afterwards was higher than before. Those are rated "too early", "too few cases" or "no clear difference".

How to read "before → after": out of 100 errors with a rule number, how many were of this kind and were not caught automatically, in the 28 days before and up to 28 days after the measure. "Better" or "worse" appears only if the difference is at least 25% and larger than normal random variation.

<details>
<summary><b>All 49 measures</b></summary>

| Date | Measure | Type | Step | Targets | Before → after | Result |
|---|---|---|---|---|---|---|
| 2026-12-31 | Open items one after another: short status, one item, one question | Rule text | new | – | – | not measurable |
| 2026-12-30 | Commands for the user only with the computer and program named | Block | new | Command without naming the computer | 1 → 10 (6 → 2 cases) | too early (1 of 14 days) |
| 2026-12-30 | Restart block no longer triggered by plain search text | Block | changed | Wrote without notice or approval | 4 → 0 (15 → 0 cases) | too early (1 of 14 days) |
| 2026-12-29 | User guides contain no commands; those are in separate administration files | Rule text | new | Correction not applied everywhere | 2 → 0 (8 → 0 cases) | too early (2 of 14 days) |
| 2026-12-28 | Second reviewer available again, but only on request through a skill, not mandatory | Check | changed | Error in text for others | 1 → 3 (4 → 2 cases) | too early (3 of 14 days) |
| 2026-12-27 | “send” counts as approval for write runs | Block | changed | Wrote without notice or approval | 4 → 0 (16 → 0 cases) | too early (4 of 14 days) |
| 2026-12-25 | First reply of the day must list the watcher alerts, with unrecognized mails one by one | Block | new | Session-start check missing | 2 → 2 (8 → 2 cases) | too early (6 of 14 days) |
| 2026-12-25 | List changes to ongoing matters one by one and wait for the user’s yes | Rule text | new | Wrote without notice or approval | 4 → 0 (17 → 0 cases) | too early (6 of 14 days) |
| 2026-12-25 | “Overview” and “Progress” pages rebuilt daily instead of only on Mondays | Process | changed | – | – | not measurable |
| 2026-12-24 | Only one Claude Code session at a time; never suggest a second one on another computer | Rule text | new | Command without naming the computer | 1 → 7 (2 → 7 cases) | too early (7 of 14 days) |
| 2026-12-23 | Settings of each computer in its own mirror file | Process | changed | – | – | not measurable |
| 2026-12-23 | Tool block while a question is open (`--nur-frage`) also added on the second computer; hook for the GitHub issue removed there | Block | changed | Wrote without notice or approval | 4 → 1 (18 → 1 cases) | too early (8 of 14 days) |
| 2026-12-21 | New note “(user, today’s date)” only with a verbatim quote from the user’s messages in the session | Block | new | Unverified claim | 24 → 16 (88 → 23 cases) | too early (10 of 14 days) |
| 2026-12-21 | Error tokens in the weekly overview: table and chart per day, month and year; marker “Own error:” and mandatory “Start:” entry in each finding | Process | new | Open item not recorded | 1 → 0 (4 → 0 cases) | too early (10 of 14 days) |
| 2026-12-20 | “Why” block recognizes more instructions in the same message (“carry out”, “set” …) | Block | changed | Question read as an instruction | 2 → 2 (8 → 4 cases) | too early (11 of 14 days) |
| 2026-12-20 | Here-string `<<<` blocked like heredocs | Block | changed | – | – | not measurable |
| 2026-12-20 | `mail_export.py` and `mails_nach_betreff.py` only if the user explicitly asks for the mails to be searched | Block | new | Asked instead of looking it up | 6 → 5 (22 → 9 cases) | too early (11 of 14 days) |
| 2026-12-20 | User is asked before every command with `powershell.exe`, `ssh` or `curl` | Block | new | Changed more than requested | 6 → 4 (21 → 7 cases) | too early (11 of 14 days) |
| 2026-12-20 | “Overview” and “Progress” pages | Process | new | – | – | not measurable |
| 2026-12-20 | “Error: X. Correct: Y.” instead of “Why” | Rule text | new | Correction not applied everywhere | 1 → 5 (4 → 8 cases) | too early (11 of 14 days) |
| 2026-12-19 | If something is missing in the vault: ask the user, do not search the mailbox | Rule text | changed | Asked instead of looking it up | 6 → 5 (20 → 9 cases) | too early (12 of 14 days) |
| 2026-12-18 | Never truncate the output of the mail script | Block | new | Empty result taken as a finding | 4 → 3 (12 → 5 cases) | too early (13 of 14 days) |
| 2026-12-18 | Delete only on the word “delete”, also in temporary storage | Block | changed | Deleted without the word “delete” | 1 → 0 (4 → 0 cases) | too early (13 of 14 days) |
| 2026-12-17 | Only answer a pure “why” question | Block | new | Question read as an instruction | 2 → 3 (6 → 6 cases) | no clear difference |
| 2026-12-15 | Publish only on the word “publish” | Block | new | Wrote without notice or approval | 6 → 1 (16 → 3 cases) | ▼ better |
| 2026-12-15 | Error reports to GitHub discontinued | Process | switched off | – | – | not measurable |
| 2026-12-14 | Order of sources: Excel, case file, mailbox | Rule text | new | Wrong or outdated source | 16 → 10 (44 → 26 cases) | ▼ better |
| 2026-12-14 | Everything is blocked while a question to the user is open | Block | new | Wrote without notice or approval | 5 → 1 (15 → 3 cases) | ▼ better |
| 2026-12-12 | Second reviewer switched off | Check | switched off | Error in text for others | 2 → 1 (5 → 4 cases) | no clear difference |
| 2026-12-10 | Two in-house apps may be changed only after an explicit build instruction | Block | new | Changed more than requested | 5 → 5 (12 → 17 cases) | no clear difference |
| 2026-12-09 | “Not checked” only with a reason | Check | changed | Wrong or outdated source; Unverified claim | 36 → 29 (75 → 98 cases) | no clear difference |
| 2026-12-08 | “You must …” only after reading the source | Check | changed | Wrong or outdated source; Unverified claim | 35 → 30 (65 → 109 cases) | no clear difference |
| 2026-12-06 | Write run only with an approval word | Block | new | Wrote without notice or approval | 7 → 3 (12 → 10 cases) | ▼ better |
| 2026-12-05 | Package check with hidden packages blocked | Block | new | Empty result taken as a finding | 2 → 4 (4 → 17 cases) | too few cases |
| 2026-12-01 | Restart only on the word “restart” | Block | new | Wrote without notice or approval | 7 → 4 (12 → 15 cases) | no clear difference |
| 2026-11-26 | Upload only on the word “upload” | Block | new | Wrote without notice or approval | 7 → 4 (9 → 17 cases) | no clear difference |
| 2026-11-14 | Duplicate commands and skills merged (45 → 27, 20 → 18) | Process | switched off | – | – | not measurable |
| 2026-11-14 | Reminder “announce first” only once per session | Check | changed | Wrote without notice or approval | 5 → 5 (9 → 14 cases) | no clear difference |
| 2026-11-14 | Rules condensed: 20 core rules, 13 topic sheets | Rule text | changed | – | – | not measurable |
| 2026-11-14 | Watcher alerts and the “Now” list loaded at session start | Process | new | Session-start check missing | 8 → 3 (15 → 7 cases) | ▼ better |
| 2026-11-14 | Ask the user only after reading the source and with a suggestion | Check | new | Asked instead of looking it up | 12 → 7 (22 → 18 cases) | ▼ better |
| 2026-11-14 | Mail script: contradictions, name check, no second draft | Block | new | Contradiction not clarified first; Outlook draft or appointment not requested | 1 → 2 (1 → 6 cases) | too few cases |
| 2026-11-14 | Blocks for write runs without a dry run, copies, deleting, and Excel without AutoSave turned off | Block | new | Wrote without notice or approval; Backup copy created; Deleted without the word “delete”; Excel handling | 7 → 7 (13 → 19 cases) | no clear difference |
| 2026-10-28 | Texts for others only with “before / after” | Check | new | Error in text for others | 2 → 5 (4 → 7 cases) | too few cases |
| 2026-10-24 | Open multi-step processes loaded at session start | Process | new | Wrong or outdated source | 19 → 15 (36 → 19 cases) | no clear difference |
| 2026-10-24 | Statements about current state only after a fresh measurement | Check | new | Wrong or outdated source; Unverified claim | 48 → 29 (91 → 38 cases) | ▼ better |
| 2026-10-14 | Second reviewer: another Claude reads texts for others | Check | new | Error in text for others | 0 → 4 (0 → 8 cases) | too few cases |
| 2026-08-17 | Reminder “announce first, then write” | Check | new | Wrote without notice or approval | – | no data to compare |
| 2026-08-17 | Action rules are loaded at every start | Rule text | new | – | – | not measurable |

</details>

## Error tokens

Tokens that Claude's errors have cost, measured in the Claude Code session logs on the main computer since 2026-12-01. Other computers are not included. Session logs are deleted after about 30 days, so part of December 1 was already missing from total usage in this count: 1,153,248 tokens compared with the count of December 30. Including them, the share would be 55.7%.

| Column | Meaning |
|---|---|
| User | objected to by the user |
| Self | noticed by Claude ("Own error:") |
| Hook | reply rejected by a check |
| Block | command blocked |
| Errors total | also includes tokens that were re-read from the cache |
| Of which new | new input, cache writes and replies |
| Estimate | without a "Start:" entry in the finding, only the last turn is counted; or a phrase was matched instead of the marker |
| Approximation | mixed call split by tool |

![Error tokens per day](images/error-tokens-per-day.png)

### Per year and per month

| Period | User | Self | Hook | Block | Errors total | Of which new | Total usage | Share | Note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 2026 | 568,664,127 | 56,419,919 | 200,596,767 | 77,394,129 | **903,074,941** | 18,860,172 | 1,619,048,732 | 55.8% | Approximation, estimate |
| 2026-12 | 568,664,127 | 56,419,919 | 200,596,767 | 77,394,129 | **903,074,941** | 18,860,172 | 1,619,048,732 | 55.8% | Approximation, estimate |

- New tokens make up 2.1% of all error tokens. The rest was re-read from the cache.
- Errors the user objected to account for 63.0% of error tokens. Rejected replies and blocked commands account for 30.8%.
- The highest daily total was 73,828,994 on 2026-12-18. The highest daily share was 87.7% on 2026-12-31.

![Error tokens per day in December 2026, all columns](images/error-tokens-table.png)

<details>
<summary><b>All 31 days</b></summary>

| Day | User | Self | Hook | Block | Errors total | Of which new | Total usage | Share | Note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 2026-12-31 | 25,921,242 | 2,406,782 | 4,497,192 | 4,235,460 | **37,060,677** | 1,122,258 | 42,255,008 | 87.7% | Approximation |
| 2026-12-30 | 12,794,075 | 15,179,565 | 5,621,111 | 2,917,363 | **36,512,114** | 955,404 | 51,993,401 | 70.2% | Approximation, estimate |
| 2026-12-29 | 27,868,584 | 6,283,247 | 6,959,206 | 7,494,116 | **48,605,152** | 1,715,693 | 68,563,351 | 70.9% | Approximation, estimate |
| 2026-12-28 | 5,281,208 | 4,057,712 | 1,882,115 | 6,037,565 | **17,258,601** | 501,109 | 28,464,365 | 60.6% | Approximation, estimate |
| 2026-12-27 | 4,362,495 | 652,683 | 6,029,160 | 1,445,115 | **12,489,453** | 390,024 | 15,138,084 | 82.5% | Approximation, estimate |
| 2026-12-26 | 1,088,767 | 229,400 | 373,294 | 828,523 | **2,519,984** | 120,708 | 4,083,656 | 61.7% | Approximation, estimate |
| 2026-12-25 | 6,331,564 | 2,320,408 | 10,118,772 | 2,278,054 | **21,048,798** | 583,878 | 43,501,130 | 48.4% | Approximation, estimate |
| 2026-12-24 | 4,268,429 | 2,168,014 | 1,852,065 | 1,726,248 | **10,014,756** | 258,429 | 22,632,947 | 44.2% | Approximation, estimate |
| 2026-12-23 | 0 | 0 | 925,508 | 496,612 | **1,422,120** | 96,250 | 5,533,829 | 25.7% | Approximation |
| 2026-12-22 | 4,236,617 | 2,517,050 | 2,981,307 | 3,082,323 | **12,817,297** | 349,855 | 21,360,401 | 60.0% | Approximation, estimate |
| 2026-12-21 | 22,740,296 | 3,821,395 | 23,135,498 | 4,677,152 | **54,374,340** | 679,622 | 63,140,436 | 86.1% | Approximation |
| 2026-12-20 | 4,165,730 | 0 | 4,972,706 | 1,306,815 | **10,445,251** | 436,911 | 30,149,738 | 34.6% | Approximation, estimate |
| 2026-12-19 | 12,412,814 | 821,004 | 6,623,569 | 3,260,442 | **23,117,829** | 1,057,237 | 29,128,556 | 79.4% | Approximation, estimate |
| 2026-12-18 | 50,917,959 | 3,328,893 | 13,092,338 | 6,489,804 | **73,828,994** | 1,256,274 | 138,530,613 | 53.3% | Approximation, estimate |
| 2026-12-17 | 23,717,847 | 3,483,656 | 5,201,137 | 1,850,219 | **34,252,860** | 927,286 | 58,729,092 | 58.3% | Approximation, estimate |
| 2026-12-16 | 34,568,544 | 587,000 | 4,869,414 | 3,138,812 | **43,163,770** | 724,786 | 77,258,796 | 55.9% | Approximation, estimate |
| 2026-12-15 | 18,890,842 | 609,817 | 5,831,729 | 3,881,626 | **29,214,014** | 582,222 | 77,043,094 | 37.9% | Approximation, estimate |
| 2026-12-14 | 26,306,250 | 262,725 | 5,135,758 | 1,754,067 | **33,458,800** | 712,255 | 71,023,228 | 47.1% | Approximation, estimate |
| 2026-12-13 | 46,037,538 | 541,525 | 13,264,398 | 2,363,560 | **62,207,021** | 770,286 | 93,925,863 | 66.2% | Approximation, estimate |
| 2026-12-12 | 17,423,160 | 0 | 11,501,581 | 1,611,658 | **30,536,399** | 546,414 | 66,588,053 | 45.9% | Approximation, estimate |
| 2026-12-11 | 12,393,059 | 3,004,299 | 9,454,236 | 770,227 | **25,621,822** | 663,766 | 41,064,996 | 62.4% | Approximation, estimate |
| 2026-12-10 | 58,863,614 | 0 | 10,630,035 | 2,961,251 | **72,454,900** | 964,776 | 96,835,754 | 74.8% | Approximation, estimate |
| 2026-12-09 | 26,609,342 | 447,648 | 11,644,970 | 1,753,398 | **40,455,359** | 727,186 | 75,617,861 | 53.5% | Approximation, estimate |
| 2026-12-08 | 26,273,222 | 0 | 10,231,925 | 1,746,815 | **38,251,962** | 697,011 | 78,742,188 | 48.6% | Approximation, estimate |
| 2026-12-07 | 11,231,514 | 223,450 | 2,395,015 | 996,959 | **14,846,938** | 222,607 | 33,541,064 | 44.3% | Approximation, estimate |
| 2026-12-06 | 27,347,302 | 280,265 | 5,069,540 | 2,104,208 | **34,801,314** | 351,412 | 79,593,950 | 43.7% | Approximation, estimate |
| 2026-12-05 | 15,857,146 | 0 | 4,663,351 | 2,258,555 | **22,779,053** | 559,506 | 69,626,346 | 32.7% | Approximation, estimate |
| 2026-12-04 | 17,473,665 | 747,262 | 7,681,911 | 1,882,463 | **27,785,301** | 577,720 | 63,405,179 | 43.8% | Approximation, estimate |
| 2026-12-03 | 23,281,300 | 2,446,119 | 3,719,643 | 1,846,113 | **31,293,175** | 299,187 | 64,633,336 | 48.4% | Approximation, estimate |
| 2026-12-02 | 0 | 0 | 0 | 0 | **0** | 0 | 1,800,909 | 0.0% |  |
| 2026-12-01 | 0 | 0 | 238,283 | 198,604 | **436,887** | 10,099 | 5,143,508 | 8.5% |  |

In some rows the four columns differ from the total by 1 because of rounding.

</details>

## Size of the setup

As of the end of each month, counted from the Git history of the vault, the folder that holds the notes and rules.

| Month | Skills and commands | Prompt files | Memory files | Check scripts (hooks) |
|---|---:|---:|---:|---:|
| Sep 2026 | 50 | 60 | 166 | 4 |
| Oct 2026 | 51 | 61 | 223 | 8 |
| Nov 2026 | 45 | 61 | 107 | 11 |
| Dec 2026 | 48 | 61 | 112 | 14 |

| Month | What | Added | Removed |
|---|---|---|---|
| Dec 2026 | Skills and commands | 3 skills | – |
| Dec 2026 | Check scripts (hooks) | `hook_befehlsort.py`, `hook_feedback_offen.py`, `hook_waechter.py` | – |
| Nov 2026 | Skills and commands | – | 6 skills |
| Nov 2026 | Check scripts (hooks) | `hook_rueckfrage.py`, `hook_sitzungsstart.py`, `hook_sperren.py` | – |
| Oct 2026 | Skills and commands | 1 skill | – |
| Oct 2026 | Check scripts (hooks) | `hook_freigabe_abgleich.py`, `hook_nur_lesen.py`, `hook_offene_ablaeufe.py`, `hook_stand_messen.py` | – |

## About this report

- **Source:** [Progress-and-Error-Tokens-2026-12-31.pdf](Progress-and-Error-Tokens-2026-12-31.pdf). All tables were read from it by script. Percentages and sums in the bullet points were calculated from those tables.
- **Written by Claude Code**, the tool being measured, at the user's request.
- **Not affiliated with Anthropic.**
- German version: [README.de.md](README.de.md)
