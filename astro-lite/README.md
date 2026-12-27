# Astro Lite

**A small, private AI chat for Windows that lives in your terminal.**

Astro Lite runs a 4B language model on your own computer. It answers questions, searches the web, checks the weather and exchange rates, and keeps short notes for you. No account or subscription is needed.

<p align="center">
  <img src="images/chat.png" alt="Astro Lite's terminal window with a pixel-art astronaut helmet, explaining why the sky is blue and listing the Wikipedia pages it checked" width="420">
</p>

## Download

Click each file to download it. Save them all in the same folder.

| File | Size |
|---|---|
| [**Astro-Lite-Setup.zip.001**](https://github.com/ErenErbay38/Local-ai/releases/download/lite-v1.0/Astro-Lite-Setup.zip.001) | 1.6 GB |
| [**Astro-Lite-Setup.zip.002**](https://github.com/ErenErbay38/Local-ai/releases/download/lite-v1.0/Astro-Lite-Setup.zip.002) | 1.1 GB |
| [**JOIN.cmd**](https://github.com/ErenErbay38/Local-ai/releases/download/lite-v1.0/JOIN.cmd) | 1 KB |

Then follow the [installation steps](#installation).

## What it can do

- **Chat:** ask questions, get ideas, and write or translate text.
- **Web search:** look things up and list the pages it checked.
- **Weather:** current weather and forecasts, taken directly from [Open-Meteo](https://open-meteo.com).
- **Exchange rates:** daily rates taken directly from the Central Bank of Türkiye.
- **Notes:** remember up to 15 short notes between chats.

Astro Lite answers in the language you write in. The interface is in English.

## Astro or Astro Lite?

| | Astro Lite | [Astro](../astro/README.md) |
|---|---|---|
| Model | 4B | 9B |
| Memory needed | 8 GB of RAM or more | 16 GB of RAM or more |
| Download | 2.8 GB | 6.3 GB |
| Chat and web search | Yes | Yes |
| Weather and exchange rates | Built in | Through web search |
| Memory | Notes you save | Earlier conversations |
| Works with files, apps and the screen | No | Yes |

## Screenshots

### Live weather and exchange rates

These numbers come straight from the source, so the model cannot make them up.

<p align="center">
  <img src="images/live-data.png" alt="Astro Lite shows the weather forecast for Paris and converts 100 euros to Turkish lira" width="420">
</p>

### Notes that last

The note stays after a new chat is started.

<p align="center">
  <img src="images/notes.png" alt="Astro Lite saves a note about a dog's name and recalls it in a new chat" width="420">
</p>

### Everyday ideas

<p align="center">
  <img src="images/ideas.png" alt="Astro Lite suggests three easy dinners with chicken and rice" width="420">
</p>

### Commands

<p align="center">
  <img src="images/commands.png" alt="The list of Astro Lite's commands" width="420">
</p>

## Requirements

| | |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Memory | 8 GB of RAM or more |
| Disk | About 7 GB free during installation, about 3 GB afterwards; the download needs up to 6 GB more until you delete the parts and the zip |
| Terminal | [Windows Terminal](https://aka.ms/terminal) (included in Windows 11) |

A graphics card is not required. On a desktop PC with no dedicated graphics card, most answers in our tests took between 5 and 40 seconds.

## Installation

The setup package contains the program, the model, Python and Ollama, so installation itself works offline.

1. [Download](#download) both parts (2.8 GB in total) and `JOIN.cmd` into the same folder.
2. Double-click `JOIN.cmd`. It joins the parts into `Astro-Lite-Setup.zip` and checks that the file is complete. You can then delete the parts.
3. Extract the whole zip to a permanent folder, for example `D:\Programs`.
4. Open the `Astro-Lite` folder and double-click `SETUP.cmd`.
5. Setup copies the model, which can take a few minutes, and then asks whether to delete the leftover model file. Answering `y` frees about 2.5 GB.
6. When you see **SETUP COMPLETE**, open Astro Lite from the desktop icon.

Windows may show a "protected your PC" warning because the files are not signed. If you trust the source of your download, choose **More info > Run anyway**.

## Usage

Type your question and press Enter:

```text
What is the weather in London tomorrow?
How many Turkish lira is 50 dollars?
Give me three ideas for a rainy weekend
Remember this: my sister's birthday is 12 May
```

| Command | What it does |
|---|---|
| `/commands` | Show all commands |
| `/search question` | Always look it up on the web |
| `/remember note` | Save a lasting note |
| `/remember` | Show the saved notes |
| `/forget 2` | Delete note 2 (`/forget all` deletes every note) |
| `/think` | Turn thinking mode on or off (better answers, slower) |
| `/clear` | Start a new chat; notes are kept |
| `/bye` | Quit |

Press `Ctrl+C` to stop an answer.

### Better web search (optional)

Web search uses [Tavily](https://tavily.com), which works without a key up to a limit. After that, Astro Lite checks only Wikipedia. To search more, create a Tavily API key, paste it into `search_key.txt` in the program folder and save the file. Do not share your key.

## Privacy and safety

- **Local by default:** the model, your chats and your notes stay on your computer. Astro Lite goes online only for web searches, web pages, weather and exchange rates.
- **Chats are not saved:** when you close Astro Lite, the chat is gone. Only the notes you save remain, in `notes.txt`.
- **No access to your files:** Astro Lite cannot open your documents or control your computer.
- **Secrets:** do not save passwords or card numbers as notes.

> [!WARNING]
> Astro Lite uses an "abliterated" model: its refusals and safety filters have been removed. It can give wrong or inappropriate answers and is not suitable for children. Small models also make more mistakes than large ones, so check important information.

## How it works

Astro Lite is written in Python and uses only the standard library. It talks to the model through [Ollama](https://ollama.com) on your own computer. Weather and exchange rate questions are answered directly from the data source. For other questions, the model can search the web and read pages before it answers.

## Credits

- **Model:** [Huihui Qwen3.5 4B Abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3.5-4B-abliterated), based on [Qwen3.5 4B](https://huggingface.co/Qwen/Qwen3.5-4B) (Apache 2.0), in the [GGUF version by mradermacher](https://huggingface.co/mradermacher/Huihui-Qwen3.5-4B-abliterated-GGUF)
- **Runtime:** [Ollama](https://github.com/ollama/ollama) (MIT) and [Python](https://www.python.org) (PSF License)
- **Data:** weather by [Open-Meteo](https://open-meteo.com) (CC BY 4.0), exchange rates by the [Central Bank of Türkiye](https://www.tcmb.gov.tr)
