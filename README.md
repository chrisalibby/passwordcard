# Password Card

A printable wallet card of random characters for building a strong master password, in the spirit of the old PasswordCard.org (which is no longer online).

**Live version:** https://chrislibby.info/tools/passwordcard/

![Password card front and back](screenshot.png)

## What it does

- Generates a credit-card-size card (85.6 × 54 mm): a header row of 29 column symbols over 8 colored, numbered rows of random characters.
- Prints two copies per page. Each copy has the front and back side by side; cut it out, fold on the dashed line, and laminate.
- The back has a compact numbered key of the column symbols, the row colors, brief usage instructions, how to recreate the card (website and GitHub), and the card number.
- Options: include symbols, and digits only in the lower half. Look-alike characters (0/O, 1/l/I) are left out.

## PDF downloads

**Download card PDF** and **Download clue sheet PDF** build the PDF in your browser, so nothing is uploaded. Use them in **Safari**: printing straight from the page lays out correctly in Chrome but not in Safari. They also help with any browser that prints at the wrong size. Choose Letter or A4, then print the PDF at 100% ("Actual size"). The card PDF has a 50 mm bar you can measure to check the scale.

- Each page is drawn at 300 dpi and saved as an image at the exact paper size. That way it prints the same in any viewer, and no fonts need to be embedded.
- The card PDF contains your card. Delete it once you've printed.

## Clue sheet

**Print clue sheet** prints a landscape form for your clues, one row per account. Each row has the row (color or number), column (symbol or number), direction, wrap, length, twist, where the MFA is kept, and dates set and last rotated. The sheet also has short instructions for whoever opens it, and lines for tamper-evident bag serial numbers.

- The safest way is to print it blank and fill it in with a pen.
- You can also type into it on the page: click an arrow to circle it and the box to tick wrap. Typed text stays in the page only. Nothing is sent or saved, the fields are cleared when you reload, and autocomplete and spellcheck are off so the browser doesn't keep or send what you type. **Clear clue sheet** empties it.
- A filled-in PDF is named `clue-sheet-FILLED-….pdf` and contains your clues. Print it, delete it, and never keep it in the same place as the card or the card PDF.
- If you've generated a card, the card ID shows only the **last 4 characters** of its card number, so you can match clues to the right card. It never shows the full number.
- Store the clue sheet apart from the card and the card number.

## How it works

- Everything runs in your browser. It's a single static HTML file with no dependencies.
- The page's Content Security Policy blocks all network connections (`connect-src 'none'`) and allows only its own script, pinned by hash. Nothing about your card leaves the page.
- A new card gets a random 128-bit **card number** from `crypto.getRandomValues`.
- The grid is derived from the card number with SHA-256 in counter mode, using rejection sampling so every character is equally likely. The same card number and options always produce the same card.
- Anyone with your card number can regenerate your card, so treat the number like a password. Keep it somewhere separate from the card, for example in a safe.

The generation algorithm is versioned (`v1`, printed on the card) and will not change, so a card number keeps working indefinitely.

## Using the card

Pick a rule you can remember, for example "row 3, starting at the ★ column, 16 characters to the right", and type what you read. The card is something you have, and the rule (your "clue") is something you know. Different clues on the same card give different passwords.

## Self-hosting

Copy `index.html` to any static web server, or open it from disk. If you change the script, update the `sha256-…` hash in the Content Security Policy `<meta>` tag, or the browser will refuse to run it:

```sh
python3 - <<'EOF'
import re, hashlib, base64
s = open("index.html", encoding="utf-8").read()
js = re.search(r"<script>(.*?)</script>", s, re.S).group(1)
print("sha256-" + base64.b64encode(hashlib.sha256(js.encode()).digest()).decode())
EOF
```

Changing anything in the card-generation code (alphabets, stream, layout) changes every card. Make that a new version instead of editing `v1`.

## License

MIT. See [LICENSE](LICENSE).
