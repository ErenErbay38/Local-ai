# Astro

**A local AI assistant for Windows that lives in your terminal.**

Astro runs a 9B language model on your own computer. It can chat, work with your files, open apps, look at the screen, search the web and remember earlier conversations. No account or subscription is needed.

> **Looking for something lighter?** [Astro Lite](../astro-lite/README.md) is a smaller chat version for computers with 8 GB of RAM.

<p align="center">
  <img src="images/chat.png" alt="Astro's terminal window with a pixel-art astronaut, answering the question 'What can you help me with?'" width="420">
</p>

## Download

Click each file to download it. Save them all in the same folder.

| File | Size |
|---|---|
| [**Astro-Setup.zip.001**](https://github.com/ErenErbay38/Local-ai/releases/download/v1.0/Astro-Setup.zip.001) | 1.6 GB |
| [**Astro-Setup.zip.002**](https://github.com/ErenErbay38/Local-ai/releases/download/v1.0/Astro-Setup.zip.002) | 1.6 GB |
| [**Astro-Setup.zip.003**](https://github.com/ErenErbay38/Local-ai/releases/download/v1.0/Astro-Setup.zip.003) | 1.6 GB |
| [**Astro-Setup.zip.004**](https://github.com/ErenErbay38/Local-ai/releases/download/v1.0/Astro-Setup.zip.004) | 1.5 GB |
| [**JOIN.cmd**](https://github.com/ErenErbay38/Local-ai/releases/download/v1.0/JOIN.cmd) | 1 KB |

Then follow the [installation steps](#installation).

## What it can do

- **Files:** list, read, write, move, copy and search. Deleted files go to the Recycle Bin.
- **Apps and windows:** open apps, switch between windows, type text and send keyboard shortcuts.
- **Screen and mouse:** look at the screen, find buttons by name and click them.
- **Web:** search, read pages and give the source.
- **Drawing:** create simple PNG pictures from shapes.
- **Memory:** remember earlier conversations, stored only on your computer.
- **GitHub (optional):** read and comment on issues in one repository you choose.

Astro answers in the language you write in. The interface is in English.

## Screenshots

### It asks before it acts

Astro shows what it is about to do and waits for your permission.

<p align="center">
  <img src="images/permission.png" alt="Astro reads a budget file, adds up the total and asks for permission before creating a summary file" width="420">
</p>

### It remembers

This is a new chat. The cat was mentioned in an earlier one.

<p align="center">
  <img src="images/memory.png" alt="Astro recalls the name and age of the user's cat from an earlier conversation" width="420">
</p>

### It searches the web and names its source

<p align="center">
  <img src="images/web-search.png" alt="Astro searches the web for the height of Mount Everest and answers with Wikipedia as the source" width="420">
</p>

### Commands

<p align="center">
  <img src="images/commands.png" alt="The list of Astro's commands" width="420">
</p>

## Requirements

| | |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Memory | 16 GB of RAM or more (the model uses about 6 GB) |
| Disk | About 14 GB free during installation, about 6.5 GB afterwards; the download needs up to 13 GB more until you delete the parts and the zip |
| Terminal | [Windows Terminal](https://aka.ms/terminal) (included in Windows 11) |

A graphics card is not required. Without one, answers are slow: on a desktop PC with no dedicated graphics card, the first answer took about a minute and a half, and later ones usually 10 to 40 seconds.

## Installation

The setup package contains the program, the model, Python and Ollama, so installation itself works offline.

1. [Download](#download) all 4 parts (6.3 GB in total) and `JOIN.cmd` into the same folder.
2. Double-click `JOIN.cmd`. It joins the parts into `Astro-Setup.zip` and checks that the file is complete. You can then delete the parts.
3. Extract the whole zip to a permanent folder, for example `D:\Programs`.
4. Open the `Astro` folder and double-click `SETUP.cmd`.
5. Setup copies the model, which can take a few minutes, and then asks whether to delete the leftover model files. Answering `y` frees about 6 GB.
6. When you see **SETUP COMPLETE**, open Astro from the desktop icon.

Windows may show a "protected your PC" warning because the files are not signed. If you trust the source of your download, choose **More info > Run anyway**.

## Usage

Type what you want in plain language:

```text
Find the PDF files in my Downloads folder
Read notes.txt on my Desktop and summarize it
Open Notepad and write a shopping list
Search the web for the tallest building in Europe
What did we talk about yesterday?
```

| Command | What it does |
|---|---|
| `/commands` | Show all commands |
| `/think` | Turn thinking mode on or off (better answers, much slower) |
| `/clear` | Start a new chat and reset the permission |
| `/permissions` | Show the folders Astro may use |
| `/memory` | Show the memory status |
| `/chat [HH:MM]` | Talk automatically in a GitHub issue until the given time |
| `/bye` | Quit |

Press `Ctrl+C` to stop Astro while it is working.

## Safety and privacy

- **Permission:** Astro asks once per chat before it changes files, controls apps or uses the keyboard and mouse. After you say yes, it does not ask again until that chat ends, so keep an eye on what it does. `/clear` makes it ask again.
- **Limited folders:** by default it works only in Desktop, Documents, Downloads, Pictures, Music and Videos. System folders are blocked.
- **Local by default:** the model, your chats and the memory stay on your computer. Astro goes online only for web searches, web pages and the optional GitHub feature.
- **Secrets:** Astro tries to remove passwords, access keys and card numbers before saving a conversation, but do not rely on this. Avoid typing them.

> [!WARNING]
> Astro uses an "abliterated" model: its refusals and safety filters have been removed. It can give wrong or inappropriate answers and is not suitable for children. Check important information, and do not leave it unattended with permission to control your computer.

## Settings

Astro creates `astro_settings.json` in its own folder the first time it starts.

| Setting | Meaning |
|---|---|
| `allowed_folders` | Folders Astro may work in |
| `memory_on` | Turn the conversation memory on or off |
| `context_size` | How much of a chat the model sees at once; higher uses more RAM |
| `keep_loaded_minutes` | How long the model stays in RAM after the last answer |
| `brave_api_key` | Optional [Brave Search](https://brave.com/search/api/) key for full web search; without it, Astro searches Wikipedia |
| `github_repo` | Optional repository (`owner/repo`) for the GitHub feature; needs [GitHub CLI](https://cli.github.com) |

## How it works

Astro is written in Python and uses only the standard library. It talks to the model through [Ollama](https://ollama.com) on your own computer. When a request needs an action, the model picks one of Astro's tools; Astro checks the request against its safety rules, asks for permission if needed, runs the tool and passes the result back to the model.

## Credits

- **Model:** [Huihui Qwen3.5 9B Abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3.5-9B-abliterated), based on [Qwen3.5 9B](https://huggingface.co/Qwen/Qwen3.5-9B) (Apache 2.0), in the [GGUF version by mradermacher](https://huggingface.co/mradermacher/Huihui-Qwen3.5-9B-abliterated-GGUF)
- **Runtime:** [Ollama](https://github.com/ollama/ollama) (MIT) and [Python](https://www.python.org) (PSF License)
