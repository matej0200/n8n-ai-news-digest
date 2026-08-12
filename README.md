# Daily AI News Digest (n8n)

An n8n workflow that collects AI news from the last 24 hours, removes news I have
already seen, and sends me one short digest every morning.

I built this to learn how to work with LLM APIs inside an automation tool, and
because I was reading the same AI news twice from different sources.

## How it works

1. **Schedule Trigger** - runs once a day.
2. **Fetches news (Perplexity)** - searches for results from the last 24 hours,
   filtered by recency.
3. **Checks against sheet (Anthropic)** - cleans up the results: a 1-2 sentence
   summary per item plus the source URL, and removes duplicates. A Google Sheet is
   connected to this node as a tool, so the model can read the log of news already
   sent and skip anything reported before, even if it is worded differently.
4. **Writes email (Gmail)** - sends me the digest.
5. **Append news in sheet (Google Sheets)** - writes today's items into the log, so
   tomorrow's run knows what I already got.
6. **If mentions OpenAI (If -> Telegram)** - extra branch: if the digest mentions
   OpenAI, it also goes to me on Telegram.

## What I learned

- The difference between a search query and an instruction. My first attempt put
  "find only 5 most interesting articles" into the search field. A search API matches
  words, it does not follow instructions - the count has to be set as a parameter, and
  the judgement of "most interesting" belongs to the model, in a later step.
- How an agent is put together: a model, the tools it is allowed to call, and some
  memory. Here the model is the Anthropic node, the tool is the Google Sheet it can
  read, and the same sheet works as memory - it is the only reason the workflow knows
  what it already sent yesterday.
- How the system prompt differs between providers: OpenAI treats it as a message with
  role `system`, Anthropic keeps it as a separate top-level field.
- That the model's output has to be checked. Deduplication looks like it works until
  the same story appears with different wording, so the log and the prompt both matter.
- Naming nodes after what they do, instead of leaving the default names, makes the
  workflow readable later.

## What I would improve next

- Ask the model for a fixed output structure instead of free text, so the format does
  not drift between runs.
- Add error handling for the case where the search returns nothing.
- Make the OpenAI branch configurable, so I can watch other companies without editing
  the node.

## Credits

I built this while following a freeCodeCamp n8n course, then changed it to fit my own
use. Credentials are not included in the exported JSON.

## How to run it

Import `workflow.json` into your own n8n, then add your own credentials for
Perplexity, Anthropic, Gmail and Google Sheets.
