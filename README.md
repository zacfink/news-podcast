![A sound wave made from the words of a real script, under the line "Welcome to today's news update"](docs/cover.png)

# News Podcast

A Python script that reads the news, writes a radio script about it and records it. You get an MP3.

> Ladies and gentlemen, welcome to today's news update, where we explore a variety of significant events shaping our world.

That's how the example opens. It came from a real run in September 2025, and [the whole script is here](newsFiles/script/script.txt).

## The rundown

| | Segment | Who's on |
|---|---|---|
| **1** | **Gather.** The top stories from four sources, cut to a short extract of each article | Google News, NewsAPI, NewsData, mediastack |
| **2** | **Edit.** Each source boiled down to 12 key points | GPT-4o mini |
| **3** | **Write.** One script from all of them, up to 500 words | GPT-4o mini |
| **4** | **Record.** The script read out loud, saved as `readScript/speech.mp3` | OpenAI text-to-speech |

If a site blocks the article, mediastack stories fall back to the feed's own description.

## Go on air

You need Python 3 and API keys for OpenAI, NewsAPI, NewsData and mediastack. Google News doesn't need one.

```bash
pip install openai python-dotenv pygooglenews newspaper3k nltk newsapi-python newsdataapi
cp .env.example .env   # add your four keys
python main.py         # run it from this folder
```

## Backstage

- `newsGetter/` has one small file per news source.
- `newsFiles/` keeps the stories, key points and script from each run.
- `readScript/` is the voice.
