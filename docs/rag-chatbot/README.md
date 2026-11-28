# My Portfolio Chatbot

I built a chatbot that answers questions about my portfolio. It only uses
what's on my site, and it links to the page each answer came from.

This is my applied project for the **Generative AI with Large Language
Models** certificate (DeepLearning.AI and AWS). It went live on 2026-11-23.

- **Try it:** [ryebriscoe.github.io](https://ryebriscoe.github.io). Click the `>_ ask` bubble in the bottom right.
- **Backend code:** [github.com/ryebriscoe/portfolio-chatbot](https://github.com/ryebriscoe/portfolio-chatbot)
- **Running app:** [huggingface.co/spaces/rye22/ask-about-ariya](https://huggingface.co/spaces/rye22/ask-about-ariya)

## How it works

1. My site saves all its content to one file, `chatbot-content.json`.
2. The backend splits that file into small chunks and turns each one into
   numbers (embeddings).
3. When someone asks a question, it finds the 4 chunks that match best.
4. A language model (`gpt-oss-20b` on Groq) writes a short answer from only
   those chunks.
5. If nothing matches, the bot says so instead of guessing.

## What's in this folder

| File | What it is |
|---|---|
| [eval-results.md](eval-results.md) | Test scores before and after each change |
| [model-comparison-answers.md](model-comparison-answers.md) | Four models answering the same 32 questions |

## How I built it

- **Hosting:** my site stays on GitHub Pages and Jekyll, and the bot runs on
  a free Hugging Face Space. I tune it with settings instead of training.
- **Search:** it mixes meaning and keyword matching, and gives a fixed
  "not covered" reply when nothing matches.
- **Model:** I tested models on Colab Pro, then moved to Groq so visitors
  never hit a GPU limit. `gpt-oss-20b` scored best.
- **Launch:** source links on every answer, hourly content refresh, and
  question limits per visitor.

## Where the chatbot files are

| Path | What it does |
|---|---|
| `chatbot-content.json` | Saves the site content for the bot |
| `_includes/chatbot/` | The chat bubble and the text cleanup |
| `assets/js/chatbot/` | The chat window code |
| `assets/css/main.css` | Chat styles (the `chatbot` section at the end) |
| `scripts/validate_chatbot_content.py` | Checks the content file after each build |
| `tests/chatbot/` | Tests |
| `.github/workflows/chatbot-content.yml` | Builds the site and runs the tests |

## Turn it on or off

In `_config.yml`, set `chatbot: enabled:` to `true` or `false`.
