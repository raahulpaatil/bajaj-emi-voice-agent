# Riya: EMI reminder voice agent for Bajaj Finance

**Rahul Patil, Mesa School of Business, 23 December 2026.** Student project with test data, not affiliated with Bajaj Finance.

Riya calls borrowers about their EMI in English or Hindi. She verifies who they are, says what is due, then either notes a payment date or creates a payment link.

## The files
| Needed | Link |
|---|---|
| Prompt | [system_prompt.md](system_prompt.md) |
| Tool JSON | [verify_loan](tools/1_verify_loan.json), [record_promise_to_pay](tools/2_record_promise_to_pay.json), [send_payment_link](tools/3_send_payment_link.json) |
| Test log | [test_log.md](test_log.md) |

The API key in the tool files is a placeholder, because the brief says the key must stay private.

## How a call goes
1. Riya asks for a language, then checks she is speaking to a customer.
2. She asks for the loan ID, reads it back, then asks for the date of birth.
3. `verify_loan` checks both. She shares no loan details before it succeeds.
4. She confirms the name, then says the amount and due date. If the EMI is already paid, she says so and closes.
5. **Pay later:** she reads back the date and amount. After a clear yes, `record_promise_to_pay` runs.
6. **Pay now:** she confirms the amount. After a clear yes, `send_payment_link` runs.

## Safety rules
- If someone else answers, she does not mention a loan and asks when to call back.
- She never threatens, and never invents an amount, date or penalty.
- For a dispute, a job loss, a failed tool or a request for a person, she hands over to a human.

## Setup
| Part | Choice |
|---|---|
| Platform | Bolna, about $0.04 a minute as shown in Bolna |
| Speech to text | Bolna Syl |
| LLM | Gemma 4 26B, temperature 0.2 |
| Voice | Sarvam Bulbul v3, Ritu |

## Test results
- **The brief's 17 tests, early prompt, text chat:** 16 passed. Test 17 (slow tool) was not run.
- **Current prompt, text chat:** 11 of the brief's tests rerun, 11 passed. The failed-tool test passed on the early prompt only.
- **After the first rewrite:** 6 of 7 replayed calls passed. One voice call reached the right result but skipped the name check.
- **Reply time in text chat, current prompt:** median 318 ms, worst 1,384 ms. Voice delay is not measured yet.

## Known limits
- The current prompt has been tested in text chat only, not on a voice call.
- The human handoff is a spoken line. No live transfer is connected.
- Some calls stay open after the closing line until the silence timer ends them.
