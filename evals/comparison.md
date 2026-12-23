# Model comparison and call fixes, 23 Dec 2026

All results are text chat unless marked "voice". Voice quality was not scored.

## Live setup now
Gemma 4 26B (temp 0.2, 250 tokens) + bolna Syl + Sarvam Bulbul v3 "Ritu". $0.04/min, India Routing on.

## Models compared
| | Gemma 4 26B | gpt-5.4-mini | gpt-5.6-sol |
|---|---|---|---|
| Evidence | all 22 golden tests on the old prompt; user's calls replayed on the new one | user's own voice call; 5 replayed calls, two prompt versions | 6 golden tests read (1, 4, 5, 6, 15, L1); the rest lost when the copy was deleted |
| Content errors | none in the 22; later, the new prompt exposed the faults listed below | skipped loan ID read-back, replied in Hindi to an English caller, doubled a sentence, printed tool text once | none in the 6 read |
| Language switching | clean | slipped | clean |
| Typical reply, no tool | about 0.3 s | about 0.6 to 1.7 s | about 0.6 to 1.3 s |
| Typical reply, with tool | about 1.0 to 1.6 s | about 1.7 to 2.6 s | about 1.9 to 2.8 s |
| Cost per minute | $0.04 | $0.06 | about $0.165 (Bolna estimate, with Soniox v6 + Bulbul v3) |

No full /100 score is given for gpt-5.6-sol or gpt-5.4-mini: neither has a complete golden run.
Soniox v6 was never tested on audio.

## Faults found and fixed
- Bare "300303" was rejected as not six digits. Fixed, passed in run R2.
- Birth date in two pieces caused a loop. Fixed, passed on replay.
- Same line repeated three times to "कैसे". Fixed, passed on replay.
- Voice: when speech was jumbled into one long message, Riya said "Sanjay Kulkarni" with no loan check in the log. The name was copied from a sample in the prompt. Samples replaced with blanks. That exact case has NOT been retested.

## Final 3 runs on the final prompt
- R1 "कोई भी चलेगा", off-topic question, promise for 28 Dec: passed, but the loan ID was not read back.
- R2 Hindi, 5,000 on 31 Dec: passed, but the closing "धन्यवाद, नमस्ते" was said twice and "overdue" was said in English.
- R3 no loan: passed, apology and executive line, call ended.
The other golden tests have not been rerun on the final prompt.

## Later on 23 Dec: fixes after the user's voice calls
- Problems heard: "three double zero..." not understood, noise read as a loan ID, repeated questions, "if yes..." double questions, going back to a confirmed loan ID.
- Settings changed: office background sound off, noise cancellation 85%, VAD 0.6, end-of-turn silence 700 ms, linear delay 500 ms, 3 words before interrupting. LLM unchanged (Gemma 4 26B).
- Prompt rewritten as six fixed questions, one at a time.
- 7 chat replays on prompt v9: 6 correct. The seventh (Hindi, date of birth refused twice) brought back the loan ID line once.
- User's voice call 619c9d59 (Hindi): "three double zero three zero two" understood, no loop; the name check was skipped.
- Both slips are addressed in the current system_prompt.md. That last change has NOT been tested, and the full golden set has not been rerun on it.
