# Final summary: Adversarial ChatBot

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook and the README in this repo.

## 1. Summary

- **What it does:** 2 AI chatbots talk to each other. One is argumentative and sarcastic. The other is polite and looks for agreement.
- **Models:** `gpt-4.1-mini` (the argumentative bot) and `claude-3-5-haiku-latest` (the polite bot).
- **Also in the notebook:** The same joke prompt sent to many OpenAI, Anthropic, and Google models, with streaming.

## Words used in this file

| Word | Meaning |
|---|---|
| **Persona** | A role that the system prompt gives the model, for example "argumentative and sarcastic". |
| **Role ("user" / "assistant")** | The label of each message. The model treats "assistant" messages as its own words. |
| **Temperature** | A setting from 0 upward. Higher values give more varied answers. |
| **Streaming** | The answer appears word by word while the model writes it. |

## 2. Final algorithm and model

- Each bot has its own system prompt (its persona).
- A loop runs 5 turns. Each bot gets the full conversation so far, with its own messages as "assistant" and the other bot's messages as "user".

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | 2 system prompts and 1 opening message for each bot. |
| **Output** | A 5-turn conversation transcript. |

**1 example: how each bot sees the same chat.** After GPT says "Hi there" and Claude says "Hi", the 2 bots get different message lists:
- GPT gets: system (argumentative) → assistant "Hi there" → user "Hi".
- Claude gets: system (polite) → user "Hi there" → assistant "Hi".

So each bot treats its own words as "assistant" and the other bot's words as "user".

## 4. Libraries and frameworks

- Python, OpenAI SDK, Anthropic SDK, Google Gemini SDK, python-dotenv, IPython display

## 5. Pipeline

1. Set the 2 personas.
2. Call GPT with the conversation. Add its reply.
3. Call Claude with the conversation. Add its reply.
4. Repeat for 5 turns and print each message.

## 6. How I checked the output

- **Reading the transcript:** The notebook prints each turn.
- **Error found in the code:** In `call_claude`, GPT's latest message is added inside the loop, so it repeats once for each turn. Claude then sees the same message many times.
- **Not measured:** No score for the conversations or the jokes.

## 7. What I tried

| What I tried | What it is | What I learned |
|---|---|---|
| 1 joke prompt on about 10 models | GPT-3.5 to GPT-5, Claude 3.5 Haiku to Claude Opus 4.1, Gemini 2.0 and 2.5 | Models differ in style, length, and humour. |
| Temperature and token limits | Temperature 0.2 and 0.7, and a maximum answer length | These 2 settings control how varied and how long an answer is. |
| Streaming output | Show the answer while it is written | The answer appears as it is made. |

## 8. Problems and fixes

| Problem | Fix |
|---|---|
| Each bot must see the other's words as "user" messages. | Build the message list again for each bot on each turn. |
| OpenAI and Anthropic have different message APIs. | 1 helper function for each provider (`call_gpt`, `call_claude`). |
| In `call_claude`, GPT's latest message repeats once for each turn. | Not fixed. Add it once, after the loop. |

## 9. How to repeat the result

| Item | What the repo has |
|---|---|
| Models | Fixed model names. Temperature 0.2 or 0.7 in the joke tests. No seed, so answers change between runs. |
| Library versions | Not fixed. There is no `requirements.txt` file. |
| How to run | Put the OpenAI, Anthropic, and Google API keys in a `.env` file and run [Project 01 LLMs.ipynb](Project%2001%20LLMs.ipynb). |

## 10. Impact and results

No measured results. This is a learning project.

## 11. Lessons learned

- The system prompt controls the personality of a bot.
- In a multi-agent chat, the role of each message changes with the viewpoint.
