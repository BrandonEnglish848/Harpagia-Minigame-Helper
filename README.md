# Harpagia - Utilities

A free, fan-made web page that helps with Harpagia's minigames, glyphs and soulstones. It can read the game from your
mirrored phone and tell you what to do next.

**[Open Harpagia - Utilities](https://brandonenglish848.github.io/Harpagia-Minigame-Helper/)**

There is nothing to install and no account to make.

## Tools

| Tab | What it does |
|---|---|
| **School** | Finds the taps that give the highest score your board allows, in the fewest taps. |
| **Zen** | Watches the pattern during training, then shows which tile to tap now and which comes next. |
| **Sanctum** | Recommends your next guess and narrows down the remaining answers after each result. |
| **Diamond EV** | Shows the payouts for your wager and when to cash out. |
| **Soulstone Builds** | Scans your inventory and ranks the best soulstone and glyph sets for the affixes you want. |
| **Salvage Affixes** | Lists glyphs to salvage: ones you own better versions of, or whose affixes you don't want. |
| **Trading Helper** | Selling: scans your inventory and turns the items you pick into a post. Buying: reads sellers' posts and pictures into a list you can filter. |
| **Soulstone Enchanting** | Tells you which line to enchant next to reach 9/6/3 or 6/6/6. |

## Getting started

1. Mirror or cast your phone to your computer.
2. Open the page in Chrome, Edge or Brave on the computer.
3. Press **Capture Window** and choose the window that shows your phone.
4. Pick a tab and follow its **How to Use** section.

You only connect once. The capture stays on when you switch tabs.

You can also use the page without a capture:

- **School, Sanctum and Soulstone Enchanting:** enter what you see by hand.
- **Soulstone Builds, Salvage Affixes, Trading Helper and Soulstone Enchanting:** add screenshots.
- **Diamond EV:** never needs a capture.

Zen always needs one, because it has to watch the tiles light up.

## If something isn't read correctly

- Make the window that shows your phone larger.
- If School or Zen can't find the board, press **Set Board Area** and fit the box to the tiles.
- Each tab's **How to Use** section has more tips.

Check each glyph in the game before you salvage it, because a scan can be wrong.

## Privacy

Your screen, screenshots and saved items stay in your browser. The page doesn't upload them, and it has no analytics,
cookies or accounts. Your settings and scanned items are saved in your browser until you clear the site's data.

GitHub hosts the page, so it can see basic visit details such as your IP address.

## Running it yourself

The whole page is one file, `index.html`, with no build step. To run it on your computer:

```bash
git clone https://github.com/BrandonEnglish848/Harpagia-Minigame-Helper.git
cd Harpagia-Minigame-Helper
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Credits

- This is a fork of [AtlasHarp's Harpagia Minigame Helper](https://github.com/AtlasHarp/Harpagia-Minigame-Helper).
- Huge thanks to phoenixillusion, whom the Zen tab also credits.
- The page uses the [Cinzel](https://github.com/NDISCOVER/Cinzel) and
  [Manrope](https://github.com/googlefonts/manrope) fonts, both under the
  [SIL Open Font License](https://openfontlicense.org).

This is a fan-made tool. Please don't contact souptheduck about it.
