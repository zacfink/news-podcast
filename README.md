# News Podcast

Turns today's headlines into a short spoken news briefing. It's a Python script: run it, get an MP3.

```mermaid
flowchart LR
  g["Google News"] --> s
  n["NewsAPI"] --> s
  d["NewsData"] --> s
  m["mediastack"] --> s
  s["GPT-4o mini<br/>12 key points per source"] --> w["GPT-4o mini<br/>one script, up to 500 words"]
  w --> v["OpenAI text-to-speech"] --> a(["speech.mp3"])
```

1. Pulls the top stories from four news sources and makes a short extract of each article. If a site blocks it,
   mediastack stories fall back to the feed's own description.
2. GPT-4o mini boils each source down to its key points, then writes one script from all of them.
3. OpenAI text-to-speech reads the script out to `readScript/speech.mp3`.

`newsFiles/script/script.txt` is an example script from a real run in September 2025.

## Run it

You need Python 3 and API keys for OpenAI, NewsAPI, NewsData and mediastack. Google News doesn't need one.

```bash
pip install openai python-dotenv pygooglenews newspaper3k nltk newsapi-python newsdataapi
cp .env.example .env   # add your four keys
python main.py         # run it from this folder
```

## What's where

| | |
|---|---|
| `newsGetter/` | one small file per news source |
| `newsFiles/` | the stories, key points and script each run writes |
| `readScript/` | the text-to-speech step |
