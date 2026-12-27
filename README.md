# LLM Overlay

A transparent frame that you place over any part of the screen, capture as a
screenshot and ask Google Gemini about, without leaving the app you are
working in.

![Windows](https://img.shields.io/badge/platform-Windows-blue)

The interface is in Swedish. Button and page names below are given in Swedish
with an English translation.

## Getting started

1. **Download the project**

   ```powershell
   git clone https://github.com/AxelFredriksson/AI-overlay.git
   cd AI-overlay
   ```

   (Or download it as a ZIP via *Code → Download ZIP* and unpack it.)

2. **Double-click `run.bat`**

   The first time, it creates a virtual environment and installs the
   dependencies, which takes a few minutes. After that the program starts
   right away.

   If Python is missing, `run.bat` offers to install it for you via winget, or
   points you to [python.org](https://www.python.org/downloads/). Requires
   Python 3.10 or later.

3. **Paste your API key**

   The settings open the first time you start the program. Get a free key at
   [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and paste
   it under *Modell & nyckel* (Model & key). The key is saved in a local `.env`
   file that never ends up in git.

## Usage

**Ctrl+Shift+O** shows and hides the frame wherever you are. The program stays
in the system tray while the frame is hidden.

- **Drag an edge** to move the frame, **drag a corner** to resize it. The
  dimensions are shown while you drag.
- The middle of the frame is click-through, so you can keep working in the
  window behind it.
- **Fråga** (Ask) captures what is inside the frame and opens the panel with
  the screenshot attached.
- **Chatt** (Chat) opens the panel without a screenshot, for a plain text
  question.
- **Inställningar** (Settings) opens the settings window, and **Dölj** (Hide)
  hides the overlay.

In the panel:

- Type a question and press Enter. The answer streams in as it is generated,
  and you can stop it halfway (**Stoppa**) or ask for a new answer (**Svara
  igen**).
- **Kopiera** (Copy) copies the answer. Code blocks have their own copy button.
- Click the session name in the top left to browse the **history**, with a
  search field and thumbnails.
- **+** starts a new session, and the sun/moon icon switches theme.
- The cross on the screenshot removes it as context, for questions that are
  not about the screen.

## Settings

| Page | Contains |
| --- | --- |
| Beteende (Behaviour) | Auto-send and default question, level of detail, reasoning level, theme, save history |
| Modell & nyckel (Model & key) | API key and choice of model (custom model names work) |
| Genvägar (Shortcuts) | The global hotkey |
| Overlay | Default size of the frame, line width, grip and corner zones, and colour |
| Historik (History) | Where the history is saved, and a shortcut to the folder |

The theme follows Windows by default, but can be locked to light or dark.

## Files created locally

None of these end up in git:

- `.env`: your `GEMINI_API_KEY`.
- `settings.json`: all the settings above.
- `history/`: screenshots (`images/`) and a log (`history.jsonl`) with the
  question and answer for each session, if history is turned on.
- `.venv/`: the virtual environment created by `run.bat`.

## Troubleshooting

- **Nothing happens when I run run.bat:** start it from a terminal with
  `.venv\Scripts\python main.py` to see any error messages.
- **"Modellen är inte tillgänglig längre" (The model is no longer available):**
  Google has retired the model. Choose another under *Modell & nyckel*.
- **The hotkey does not work:** the combination may be taken by another
  program. Change it under *Genvägar*.

## For developers

The interface is split into two layers. The frame, the toolbar, the global
hotkey and the screenshot are native Qt (PySide6), while the panel and the
settings are HTML/CSS/JS in a `QWebEngineView` that talks to Python over
`QWebChannel`. The colours are defined once in `theme.py` and passed to the web
pages as CSS variables.

```
main.py                     starts the program
llm_overlay/
    app.py                  connects overlay, toolbar, panel and system tray
    config.py               settings and API key
    theme.py                colour palette, theme and system mode
    capture.py              screenshot of the area inside the frame
    hotkey.py               global hotkey
    history.py              saved sessions
    markdown_lite.py        markdown to HTML for the answers
    worker.py               streaming calls in a background thread
    llm/                    the Gemini client behind a small interface
    ui/
        overlay_window.py   the frame (move, resize, click-through)
        overlay_toolbar.py  the toolbar above the frame
        panel_window.py     the chat panel: window + bridge to the web page
        settings_dialog.py  the settings window: dialog + bridge
        webview.py          setup of web view and channel
        web/                the interface of the panel and settings
```

`settings.json`, `.env` and `history/` are created in the project root, not in
the package.

Run directly from the source code with `.venv\Scripts\python main.py`.
