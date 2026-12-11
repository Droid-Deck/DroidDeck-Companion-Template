# DroidDeck companion template

Start a bottom-screen companion package for DroidDeck on dual-screen handhelds (AYN Thor, Retroid Pocket Duo). Use this repository as a template, or copy `template/` into your own.

A companion package (`.ddcompanion`) is a zip that runs inside DroidDeck: a web page drawn in the bottom screen's Companion panel, plus the files and launch changes the game-side mod needs. Players import it, flip a switch on the game, and play. No separate app, no Steam launch options.

The format is specified in DroidDeck's [`docs/development/bottom-screen-companion-api.md`](https://github.com/Droid-Deck/DroidDeck/blob/feat/companion-packages/docs/development/bottom-screen-companion-api.md#companion-packages) (on the `feat/companion-packages` branch until it merges).

## Example packages

| Package | Game | Mod |
| --- | --- | --- |
| [isaac-duo](packages/isaac-duo) | The Binding of Isaac: Repentance (250900) | [isaacDuo](https://github.com/Kyss007/isaacDuo)'s Lua mod, unchanged (MIT) |

## Make one

1. Copy [`template/`](template) to `packages/<your-id>/` and fill in `companion.json`.
2. Get the game talking: most PC games have a mod loader (BepInEx, SMAPI, SKSE/F4SE, ASI loader, Lua mods) whose mods can open a TCP socket to `127.0.0.1`. Send one line per message. If a mod already exists for another dual-screen app, point `link` at its port instead.
3. Write the page in `page/` with plain HTML, CSS and JavaScript. DroidDeck's WebView is Chromium 109, so skip newer web features.
4. Preview it in a desktop browser with sample lines: `python tools/preview.py packages/<your-id>` and open http://127.0.0.1:8765/.
5. Try it on a device with debugging tools on: `droiddeckctl companion push packages/<your-id> --app <steam appid>`. `chrome://inspect` shows the page's console.
6. To share it, zip the folder (`python tools/pack.py packages/<your-id>`) and attach the `.ddcompanion` to a release. Players put it in `Download/DroidDeck/Companions` and import it from the Packages button.

[`AGENTS.md`](AGENTS.md) has the same steps for coding agents, so "make a companion for <game>" works in Claude Code or Codex from this folder.
