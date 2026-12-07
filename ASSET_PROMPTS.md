# Level Up Quest — asset prompts for Gemini

Every image and sound the game looks for, with a ready-to-paste prompt for each.
The game is fully playable without any of the images: it draws its own placeholders. Sound comes only from the three real files in `audio/`; a missing one just stays silent (there is no synthesised fallback). The moment a real file with the **exact filename** below lands in the right folder, the game uses it instead. Nothing else needs to change.

`assets.xlsx` is the canonical inventory. Filenames here match it exactly. One file is **not in the sheet yet**: `audio/stamp.mp3` (see the bottom of this page). Add its row to the sheet when the assets are processed.

## Folder layout

```
index.html
apple-touch-icon.png      ← app icon, 180 × 180
icon-512.png              ← app icon, 512 × 512
images/                   ← every other picture
audio/                    ← background-music.mp3, click.mp3, stamp.mp3
```

## Style block (prefix for every image prompt)

> Flat cartoon illustration, bold simple shapes, thick dark navy outlines, bright friendly colours, plain pure-white background, no text, no shadows on the background, children's education app style, centred with a little padding on every side.

Square images, PNG. A transparent background is even better than white if Gemini offers it.

---

## 1. Counting sets — `images/` (one object per image)

The game draws many copies of one picture and asks "How many …?", so each image is **one single object** that still reads clearly when shown small (about 60 px).

| Filename | Prompt (after the style block) |
|---|---|
| `count-apple.png` | One shiny red apple with a short brown stem and one green leaf. Square 1024 × 1024. |
| `count-car.png` | One small toy car seen from the side, bright blue body, two black wheels, light-blue windows. Square 1024 × 1024. |
| `count-tree.png` | One green pine-style tree with a short brown trunk. Square 1024 × 1024. |
| `count-ball.png` | One colourful beach ball with red, yellow and blue panels. Square 1024 × 1024. |
| `count-basketball.png` | One orange basketball with black seam lines. Square 1024 × 1024. |
| `count-soccer-ball.png` | One classic black-and-white soccer ball. Square 1024 × 1024. |
| `count-dinosaur.png` | One friendly green cartoon dinosaur (long neck or small T-rex style), smiling, side view. Square 1024 × 1024. |
| `count-santa-face.png` | One smiling Santa Claus face: red hat with white trim and pom-pom, white beard, rosy cheeks. Square 1024 × 1024. |
| `count-elf.png` | One cheerful Christmas elf face: pointy green hat, pointy ears, big smile. Square 1024 × 1024. |
| `count-toy.png` | One wrapped toy gift box in purple striped paper with a gold bow. Square 1024 × 1024. |
| `count-present.png` | One red present box with a yellow ribbon and a big bow on top. Square 1024 × 1024. |
| `count-candle.png` | One birthday candle, blue with white stripes, small yellow flame. Square 1024 × 1024. |
| `count-cake.png` | One small pink birthday cake with white icing drips and one lit candle. Square 1024 × 1024. |
| `count-berry.png` | One small cluster of three red berries with a green leaf. Square 1024 × 1024. |
| `count-lemon.png` | One yellow lemon. Square 1024 × 1024. |
| `count-fruit.png` | One small group of mixed fruit: an orange, a banana and a bunch of purple grapes. Square 1024 × 1024. |
| `count-watermelon.png` | One whole striped green watermelon. Square 1024 × 1024. |
| `count-watermelon-slice.png` | One triangle slice of watermelon: pink flesh, black seeds, green rind. Square 1024 × 1024. |

Want more object sets? Add a row to `assets.xlsx` first (filename pattern `count-<name>.png`); the game needs a one-line code change to pick up a new set.

## 2. Canadian money — `images/`

Cartoon versions only, **not** photo-real copies of currency. Each one should be instantly recognisable to a Canadian child by colour and shape, and show its value clearly.

| Filename | Prompt (after the style block, but allow the value text on these) |
|---|---|
| `money-coin-05.png` | A cartoon Canadian 5-cent coin (nickel): silver, a simple beaver on the face, "5" clearly visible. Front view, square 1024 × 1024. |
| `money-coin-10.png` | A cartoon Canadian 10-cent coin (dime): small silver coin, a simple sailing ship, "10" clearly visible. Front view, square 1024 × 1024. |
| `money-coin-25.png` | A cartoon Canadian 25-cent coin (quarter): silver, a simple caribou, "25" clearly visible. Front view, square 1024 × 1024. |
| `money-coin-100.png` | A cartoon Canadian 1-dollar coin (loonie): gold, eleven-sided, a simple loon on water, "1" clearly visible. Front view, square 1024 × 1024. |
| `money-coin-200.png` | A cartoon Canadian 2-dollar coin (toonie): silver outer ring with a gold centre, a simple polar bear, "2" clearly visible. Front view, square 1024 × 1024. |
| `money-bill-5.png` | A cartoon Canadian $5 bill: blue, simple design, "5" large on it. Landscape bill shape centred on a square 1024 × 1024 canvas. |
| `money-bill-10.png` | A cartoon Canadian $10 bill: purple, simple design, "10" large on it. Landscape bill shape centred on a square 1024 × 1024 canvas. |
| `money-bill-20.png` | A cartoon Canadian $20 bill: green, simple design, "20" large on it. Landscape bill shape centred on a square 1024 × 1024 canvas. |
| `money-bill-50.png` | A cartoon Canadian $50 bill: red, simple design, "50" large on it. Landscape bill shape centred on a square 1024 × 1024 canvas. |
| `money-bill-100.png` | A cartoon Canadian $100 bill: brown, simple design, "100" large on it. Landscape bill shape centred on a square 1024 × 1024 canvas. |

## 3. Mute button icons — `images/`

Shown at about 30 px on the top-right of every question screen, next to the hint (i) button.

| Filename | Prompt (after the style block) |
|---|---|
| `icon-speaker.png` | A dark-blue speaker / volume icon with two curved sound waves coming out of it. Simple and bold, square 512 × 512, transparent background if possible. |
| `icon-speaker-muted.png` | The same dark-blue speaker with sound waves, with a bold red circle around it and an angled red line through it (top-left to bottom-right), meaning muted. Square 512 × 512, transparent background if possible. |

## 4. App icons — site root (next to `index.html`)

These go on an iPad Home Screen. Fill the whole square (no transparent corners; iPadOS rounds the corners itself).

| Filename | Prompt |
|---|---|
| `apple-touch-icon.png` | App icon for a kids' math game called Level Up Quest: a friendly open notebook with blue ruled lines and a red margin line, a big yellow pencil leaning on it, and a gold star. Bright, bold, flat cartoon style with thick outlines, filling the whole square edge to edge, solid light background. Square 180 × 180. |
| `icon-512.png` | The same Level Up Quest app icon as above, square 512 × 512. |

## 5. Audio — `audio/`

If Gemini cannot make audio, any royalty-free source is fine; keep the exact filenames. MP3, as short and small as possible.

| Filename | Prompt |
|---|---|
| `background-music.mp3` | A calm, gentle, cheerful background-music loop for a kids' study game: soft piano and light plucked strings, slow and unobtrusive, about 60 seconds, seamless loop (the end flows straight back into the start), no vocals, no drums that pound, no sudden changes in volume. It plays quietly under homework, so it must never be distracting. |
| `click.mp3` | One very short, soft, warm wooden click for a button press, about 0.08 seconds, quiet, no echo, no tail. |
| `stamp.mp3` ⚠️ **not in assets.xlsx yet** | One single satisfying rubber-stamp "thunk": a teacher pressing an ink stamp firmly onto a sheet of paper on a wooden desk. A soft papery thud with a little wooden knock, about 0.3–0.4 seconds, no echo, no voice, one hit only. The thunk should land right at the start of the file. |

The stamp sound plays once on the results screen, at the moment the big red percentage stamp hits the page. It obeys the Sound effects toggle and the mute button. There is no correct-answer or wrong-answer sound anywhere in the game, by design.

---

## One-shot prompt (paste this with assets.xlsx attached)

> I'm attaching assets.xlsx. For every row, generate the file named in column A, exactly as named, in the folder in column D (images/, audio/, or root). Use this style for every picture: flat cartoon illustration, bold simple shapes, thick dark navy outlines, bright friendly colours, plain white or transparent background, centred, children's education app style, no text (except the values on the money). Money must be cartoon versions of Canadian coins and bills, never photo-real. Each counting picture is ONE single object that still reads clearly when shown very small. Also make one extra file that is not in the sheet: audio/stamp.mp3, a single satisfying rubber-stamp thunk on paper, about 0.3 seconds, the hit right at the start, no echo. Give me everything as one zip with the folders in place.

## Every filename the game expects (35)

```
apple-touch-icon.png
icon-512.png
images/count-apple.png
images/count-car.png
images/count-tree.png
images/count-ball.png
images/count-basketball.png
images/count-soccer-ball.png
images/count-dinosaur.png
images/count-santa-face.png
images/count-elf.png
images/count-toy.png
images/count-present.png
images/count-candle.png
images/count-cake.png
images/count-berry.png
images/count-lemon.png
images/count-fruit.png
images/count-watermelon.png
images/count-watermelon-slice.png
images/money-coin-05.png
images/money-coin-10.png
images/money-coin-25.png
images/money-coin-100.png
images/money-coin-200.png
images/money-bill-5.png
images/money-bill-10.png
images/money-bill-20.png
images/money-bill-50.png
images/money-bill-100.png
images/icon-speaker.png
images/icon-speaker-muted.png
audio/background-music.mp3
audio/click.mp3
audio/stamp.mp3        ← not in assets.xlsx yet
```
