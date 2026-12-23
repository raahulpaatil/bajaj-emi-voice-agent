# Riya: Bajaj Finance EMI reminder voice agent

An outbound voice agent built in [Bolna](https://www.bolna.ai) for a Mesa School of Business assignment. Riya verifies the borrower, says what is due, then notes a payment date or creates a payment link, in English or Hindi.

This is a student project using test data. It is not affiliated with Bajaj Finance.

## What is here
| File | What it is |
|---|---|
| [ONE_PAGER.md](ONE_PAGER.md) | Start here: the project on one page |
| [CHAT.md](CHAT.md) | The full build chat with Claude |
| [system_prompt.md](system_prompt.md) | The current prompt |
| [welcome_message.txt](welcome_message.txt), [hangup_prompt.md](hangup_prompt.md) | Opening line and hangup rule |
| [tools/](tools) | `verify_loan`, `record_promise_to_pay`, `send_payment_link` |
| [test_log.md](test_log.md) | The brief's tests on an early prompt, then replays after the rewrite |
| [evals/](evals) | Scorecard, model comparison and later fixes |
| [history/](history) | Earlier prompts and tool files |

## Setup
LLM: Gemma 4 26B, temperature 0.2. Speech to text: Bolna Syl. Voice: Sarvam Bulbul v3, Ritu.

To use the tools, replace `YOUR_API_KEY` in each JSON file with your own key. Never commit the real one.

## Status
On the current prompt, 11 of the brief's tests were rerun in text chat and passed. It has not been tested on a voice call. See [evals/comparison.md](evals/comparison.md).
