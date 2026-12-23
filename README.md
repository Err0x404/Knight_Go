
<!-- 圖片置中 -->
<p align="center">
  <img src="./pictures/BANNER.png" width="600" alt="Banner">
</p>

# Knight Go

- Knight Go is a desktop Go strategy game built with Python and `pygame-ce`. 
<p align="center">
  <img src="./pictures/screenshot_201.png" width="600" alt="Banner">
</p>

- A rock-paper-scissors magic duel decides who picks a knight first and plays Black,.
<p align="center">
  <img src="./pictures/screenshot_02.png" width="600" alt="Banner">
</p>

- And captures trigger character-specific battles. 
<p align="center">
  <img src="./pictures/screenshot_03.png" width="600" alt="Banner">
  <img src="./pictures/screenshot_04.png" width="600" alt="Banner">
</p>


- The board supports seasonal weather, move suggestions, and a draggable minimap.
  <p align="center">
  <img src="./pictures/screenshot_05.png" width="600" alt="Banner">
</p>

## Downloads (Prebuilt Binaries)

Grab the archive for your OS from the repository's **Releases** page. Extract the full bundle so bundled assets and config files stay intact:

| Platform | Suggested Archive | Launch & Notes |
| :--- | :--- | :--- |
| **Windows** | `KnightGo-2.0.8-windows.zip` | Extract and run `KnightGo.exe`; if SmartScreen warns, choose More info -> Run anyway |
| **macOS** | `KnightGo-2.0.8-macos.zip` | Extract and open `.app`; if blocked as unsigned, allow it via right-click or Privacy & Security |
| **Linux** | `KnightGo-2.0.8-linux.tar.gz` | Extract, ensure executable permissions (`chmod +x`), and launch from a terminal or file manager |

> Note: External/cloud AI connections are experimental; core turns, passes, and scoring work offline with the built-in logic.

## Play

Click an intersection to place a knight. Surround an opposing group to capture it. Both players can pass to end the game and score the board. Click a battle close-up to skip it, and press `F11` or `Alt+Enter` to toggle fullscreen.

## AI Opponents

- **Built-in AI:** Works offline.
- **External models:** Open AI settings, select the provider and model, and test the connection. For Ollama, start the local service first. For OpenAI-compatible endpoints, supply the API key via a local environment variable and keep credentials out of version control. During play, AI Takeover hands control to the configured opponent.

## Run from Source & Tests

Requires Python 3.12 or newer. Create and activate a virtual environment from the repository root, then install dependencies:

```sh
python -m venv .venv

```

* Windows PowerShell: `.venv\Scripts\Activate.ps1`
* macOS / Linux: `source .venv/bin/activate`

```sh
python -m pip install -r requirements.txt
python main.py

```

Run unit tests:

```sh
python -m unittest discover -s tests -v

```

## License

Source code is distributed under the **GNU General Public License, version 3 only (SPDX: `GPL-3.0-only`)**. See [LICENSE](https://www.google.com/search?q=LICENSE) for the full terms. Python, `pygame-ce`, and NumPy are installed separately and retain their respective licenses; note any separate source or usage terms for bundled art or audio where applicable.

```

Match the archive and executable names in the table to your actual release assets, and place `LICENSE` at the repo root before pushing.

```
