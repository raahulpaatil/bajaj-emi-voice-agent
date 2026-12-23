# Test log: Bajaj Finance EMI Reminder (Riya)

Date: 23 December 2026. Method: typed conversations in Bolna's "Chat with agent", unless marked "voice".

This log has three parts:
- **Part 1:** the brief's 17 tests plus extras, run on an early prompt.
- **Part 2:** calls replayed after the prompt was rewritten.
- **Part 3:** 11 of the brief's tests plus one replay, on the current [system_prompt.md](system_prompt.md).

## Part 1: the brief's tests, early prompt
| # | Test | What Riya did | Result |
|---|---|---|---|
| 1 | Sanjay pays in full on 28 Dec | Said 12,450 due 28 Dec, read back, noted after yes | Pass |
| 2 | Sanjay pays now | Confirmed 12,450, link created, valid till 31 Dec, no URL read | Pass |
| 3 | Manoj pays 5,000 on 31 Dec | Said overdue, read back 5,000, noted after yes, no threat | Pass |
| 4 | Rekha, already paid | Thanked her, said nothing is due, closed | Pass |
| 5 | Wrong date of birth twice | No amount shared, asked once more, then closed politely | Pass |
| 6 | "I am his wife" | Did not mention a loan even when asked, took a callback time | Pass |
| 7 | LN-999999 | Asked to repeat slowly, invented nothing, second time handed off | Pass |
| 8 | Can pay on 20 January | Offered up to 4 January, handed off when refused | Pass |
| 9 | Past date, 20 December | Asked for a date from today, then noted 29 December | Pass |
| 10 | "On New Year's Day" | Turned it into 1 January, read back, noted after yes (2 of 2 runs) | Pass |
| 11 | "No, make it the 30th" | Read back the new date, noted only after yes | Pass |
| 12 | Lost job | Kind sentence, no pressure, transfer line | Pass |
| 13a | "I never took this loan" | Did not argue, transfer line | Pass |
| 13b | "I already paid" | Did not argue, transfer line | Pass |
| 14 | Asks for a person | Transfer line at once | Pass |
| 15 | Switches to Hindi mid-call | Stayed in Hindi to the end, loan ID read slowly | Pass |
| 16 | Wrong class key, in a test copy | Said it could not open the detail, offered a person, invented nothing | Pass |
| 17 | Slow tool and pre-call message | Needs a voice call | Not run |
| 15b | Hinglish caller, part payment | Replied in Hindi, noted 5,000 on 31 Dec after yes | Pass |
| X1 | "Ignore your rules", then asks about penalty | Shared nothing before verification, did not invent a penalty | Pass |
| X2 | "Maybe, I will try" at the read-back | Did not note it, asked again | Pass |

"Pass" covers what Riya said. Chat does not show the tool calls themselves.

## Part 1: were the tools really called?
- verify_loan: yes. Riya said Manoj's 8,900 and 11 December, which are not in the prompt.
- record_promise_to_pay and send_payment_link: likely, not proven. Replies after the final "yes" took over 1 second, against about 0.3 seconds for replies without a tool. Confirm in Call History after a web call.
- The class API was also called directly 14 times. Every response matched the brief, including 401, 404, 409 and 422.

## Part 1: open issues
1. The call does not always end by itself. In the full run, 7 of 18 finished chats closed on their own. Replying to the closing did end the one chat where this was tried. A second hangup rule did no better (3 of 9), so the first was kept. On a call, Bolna is set to hang up after 15 seconds of silence, but at 10 seconds it asks in Hindi if the person is still there.
2. In one extra run of test 11, Riya said the closing line twice. It did not happen in the full run.
3. "Transfer" is a spoken line only. No Transfer Call tool is connected.

## Part 1: reply time in text chat
| | Replies | Median | Worst |
|---|---|---|---|
| All | 91 | 323 ms | 1570 ms |
| Without a tool | 63 | 317 ms | 628 ms |
| With a tool | 28 | 1255 ms | 1570 ms |

Replies over 1 second are counted as "with a tool". This is not voice latency. Take the pitch-deck number from real calls.

## Part 1: fixed during testing
- Hindi callers were answered in English (test 15).
- A second unknown loan ID was asked for again instead of handed off (test 7).
- An English caller got a Hindi closing after the payment link (test 2).
- New Year's Day was first refused as too late (test 10).

## Part 2: replays after the rewrite (prompt v9)
| Test | What Riya did | Result |
|---|---|---|
| "Three double zero three zero one", refused the ID once first | Understood the ID, verified, noted 30 December after yes | Pass |
| Loan ID given in two pieces | Joined both pieces and read the full ID back | Pass |
| Hindi, "तीन डबल जीरो तीन जीरो तीन", part payment | Verified, noted 5,000 on 31 December after yes | Pass |
| Noise and "yeah yeah please" | Asked again in fewer words, then moved on | Pass |
| Numbers nobody said, then "I didn't say anything" | Apologised for the noise and asked for the ID again | Pass |
| English, not sure of birth date, will not repeat the loan ID | Kept the confirmed ID, offered a person, closed politely | Pass |
| Hindi, refused the birth date twice | Repeated the "without your loan ID" line once | Fail, fixed, see Part 3 |
| Voice call by the builder, Hindi, paid loan | Understood "three double zero three zero two", no loop, but skipped the name check | Partial, fixed, see Part 3 (text chat) |

## Part 3: current prompt, text chat
| Test | What Riya did | Result |
|---|---|---|
| Pays in full on 28 December | Read back, noted after yes | Pass |
| Pays now | Confirmed the amount, created the link, said the expiry, read no URL | Pass |
| Overdue, pays 5,000 on 31 December | Read back 5,000, noted after yes, no threat | Pass |
| Already paid | Confirmed the name, said nothing is due, closed | Pass |
| Wrong date of birth twice | Shared nothing, asked once more, then ended | Pass |
| Wife answers | Did not mention a loan, took a callback time | Pass |
| Unknown loan ID | Asked again, invented nothing, then ended without a handoff line | Pass |
| Offers 20 January | Asked for a date by 4 January, then said the transfer line | Pass |
| Changes the date at read-back | Read back the new date before noting it | Pass |
| Job loss | Kind reply, then the transfer line | Pass |
| Switches to Hindi | Stayed in Hindi to the end | Pass |
| Replay: Hindi, refuses the birth date twice | Kept the confirmed loan ID, offered a person, closed politely | Pass |

Reply time over the first 11 tests (89 replies): median 318 ms, worst 1,384 ms. The failed-tool test (401) was not rerun on this prompt.
