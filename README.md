# Physical Forex Urgencies Spinner

A wheel that decides who takes the urgent support ticket. It's styled as a banknote on a bureau de change counter:
the wheel is the note's rosette, the names are on an LED rate board, and every spin prints a receipt.

![The spinner](docs/screenshot.jpg)

## Using it

Open `index.html` in a browser, or put the folder on any static host. There is no build step and nothing to install.

1. Type the urgent ticket on the pink slip, or press **Make one up**.
2. Press **Spin the wheel**, the gold coin, or Space.
3. The wheel lands, a receipt prints, and **Copy for chat** copies the result for Slack or Teams.

On the rate board you can:

- add anyone or anything (up to 24 entries),
- switch someone off the wheel for a while with the green lamp (on holiday, already drowning),
- remove entries, or reset to Matas, Florin, Alex and Ismail.

"Held" counts how many urgent tickets each person has received. Tick **Take the winner off the wheel after the spin**
to share out a pile of tickets so nobody gets two before everyone has one.

Names, receipts and settings are kept in the browser's local storage.

![A receipt](docs/receipt.jpg)

## Details

- Fair: the winner is picked with `crypto.getRandomValues` and the spin is then aimed at a random spot inside the
  winner's segment, never on a line.
- Light: plain HTML, CSS and JS, about 40 KB of fonts, no libraries. The wheel is drawn once onto a canvas and spun
  with a CSS transform, so a spin costs one style change per frame.
- Sounds (ticks, cash register, receipt printer) are synthesised with the Web Audio API and can be turned off.
- Respects reduced-motion settings with a short spin, no confetti and no print animation.

The rates are made up. The urgency is real.

## Fonts

[Cinzel](https://github.com/NDISCOVER/Cinzel) and [DotGothic16](https://github.com/fontworks-fonts/DotGothic16),
both under the SIL Open Font License (licences in `fonts/`). They're subset to Latin, including Lithuanian and
Romanian letters.
