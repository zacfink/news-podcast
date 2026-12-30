![A sound wave made from the words of a real script](docs/cover.png)

# News Podcast

One command turns today's news into a short radio show, written and read out loud by AI.

> Ladies and gentlemen, welcome to today's news update...

[Read a whole episode](newsFiles/script/script.txt), from September 2025.

It collects top stories from Google News, NewsAPI, NewsData and mediastack. GPT-4o mini writes the script, and OpenAI reads it into an MP3.

## Make one

You need Python 3 and keys for OpenAI, NewsAPI, NewsData and mediastack.

```bash
pip install openai python-dotenv pygooglenews newspaper3k nltk newsapi-python newsdataapi
cp .env.example .env   # add your keys
python main.py         # saves readScript/speech.mp3
```
