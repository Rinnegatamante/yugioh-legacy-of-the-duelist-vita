# Yu-Gi-Oh! Legacy of the Duelist: Link Evolution Vita

<img src="shot1.png"></img>

Port of Yu-Gi-Oh! Legacy of the Duelist: Link Evolution for PSVita, based on the static recompilation of the Steam version of the game.

## Features

- Native 960x544 resolution.
- Native gamepad controls and PS Vita on-screen keyboard.
- Support for English, French, German, Italian, Spanish and Japanese (defaults to the system language, with English as fallback).

## Special Controls

- Tap the top-left corner of the front touchscreen to open the Vita-specific options menu, where the game language can be changed. Restart the game to apply the new language.

## How to Install

You'll need a legally obtained copy of [Yu-Gi-Oh! Legacy of the Duelist: Link Evolution for PC (Steam)](https://store.steampowered.com/app/1150640/).

1. Install `libshacccg.suprx`, if you haven't already, by following [this guide](https://cimmerian.gitbook.io/vita-troubleshooting-guide/shader-compiler/extract-libshacccg.suprx).
2. Install [CapUnlocker](https://github.com/GrapheneCt/CapUnlocker).
3. Install `yugioh_link_evolution.vpk` on your Vita.
4. Extract `setup.zip` on a folder on your PC.
4. Install [Python 3](https://www.python.org/downloads/) (3.10 or newer) on your PC, making sure to add Python to PATH.
5. On Windows, run `prepare_vita_windows.bat` from the folder where you extracted `setup.zip` and select the folder containing your Steam installation of the game. The script will install any missing Python dependencies and prepare the game data without modifying the original files.
6. Copy the contents of the resulting `vita_data` folder to `ux0:data/yugioh_link/` on your Vita.

Your folder structure should look like this:

```text
ux0:data/yugioh_link/
    YuGiOh.exe
    YGO_2020.dat
    YGO_2020.toc
    movies/
    save_data/
```

## Known Issues

- Online multiplayer and Steam-specific features are not supported.
- Complex AI turns may take longer than on PC.

## Changelog

### v.1.1.1

- Fixed a 31 seconds freeze when an Exodia summoning took place.

### v.1.1

- Fixed a bug causing link summons to virtually softlock the game.
- Greatly reduced loading times for battles (up to 80% faster now).
- Improved loading times for card images (should make pop-in in the Deck Build view less intense).

### v.1.0

- Initial release.
