# unluckydip.com

Website for **unluckydip.com**, home of **Shitebox**: a mystery box of deliberately disappointing presents, around 60% of it upcycled from charity shops. This is a design preview. Nothing is for sale and no form stores anything yet.

**Rave Flyer is the chosen design** (Scott, 11 Nov 2026). Version 7 in `rave/` has his reviews up to 17 Nov applied. The other five designs are kept as they were for reference.

Preview: https://unlucky-dip.prakashved155.workers.dev/

| Page | Link |
| --- | --- |
| Home | [rave/](https://unlucky-dip.prakashved155.workers.dev/rave/) |
| Order ("Set the trap") | [rave/order](https://unlucky-dip.prakashved155.workers.dev/rave/order) |
| Ninja Box | [rave/ninja](https://unlucky-dip.prakashved155.workers.dev/rave/ninja) |
| Box Scan | [rave/scan](https://unlucky-dip.prakashved155.workers.dev/rave/scan) |
| Not So Shite (other shops' products) | [rave/not-so-shite](https://unlucky-dip.prakashved155.workers.dev/rave/not-so-shite) |
| A Not So Shite product page | [rave/nss-very-loud-pants](https://unlucky-dip.prakashved155.workers.dev/rave/nss-very-loud-pants) |
| Merch (headline: Wear Shite) | [rave/merch](https://unlucky-dip.prakashved155.workers.dev/rave/merch) |
| Hall of Fame (The Absolute Shite) | [rave/hall-of-fame](https://unlucky-dip.prakashved155.workers.dev/rave/hall-of-fame) |
| Privacy policy | [rave/privacy](https://unlucky-dip.prakashved155.workers.dev/rave/privacy) |
| After the scan: your box | [rave/your-box](https://unlucky-dip.prakashved155.workers.dev/rave/your-box) |
| WTF is Shitebox? | [rave/wtf](https://unlucky-dip.prakashved155.workers.dev/rave/wtf) |
| Small print | [rave/small-print](https://unlucky-dip.prakashved155.workers.dev/rave/small-print) |

Not chosen, unchanged since 11 Nov: `dip/` (Night Dip), `pop/` (Pop Shite, Scott's second choice), `os/` (Unlucky Dip 98), `maison/` (Maison Shite), `bric/` (Bric-a-Brac).

## What version 4 changed (Scott's review, 11 Nov 2026)

Home page
- Hero is shorter and leads with "You get what you're given." on a purple paint texture (the WTF page keeps the yellow one).
- "Sarcastic and superb." is a tagline under the headline, not an attributed quote.
- "Three sizes of disappointment", with the third shown as coming soon.
- Item counts are gone. Each box card has a size line ready for the real box dimensions.
- No "delivered" or "delivery included" next to a price. Postage (£4.70) is left to the checkout.
- Removed from the home page: the charity shopping run and till-receipt numbers, the certificate, the review quotes, the "not on sale yet" sign-up section and the questions about the victim.
- The second-hand disclaimer is centred.
- The home page is now hero, ticker, the three boxes, one calm white block ("We're nifty at being thrifty!") and the FAQ.

Menu and new pages
- Menu: The boxes, Ninja Box, Box Scan, WTF is Shitebox?, Basket.
- **Ninja Box** (`ninja.html`): the unbranded box. Deep purple page with a black box in the middle and the line "Don't let them know what shite they're about to get."
- **Box Scan** (`scan.html`): replaces "Got a box?". Where people land after scanning, with a box-number field. It does not show or mention what is scanned.
- **Order** (`order.html`): the buying experience. Pick a size, choose loud or Ninja, then the questions about the victim (who, what they're shite at, what they think they're great at, the stupidest thing they've done, harshness out of 10) with a large Randomise button.
- **Not on sale yet** is a pop-up with the email sign-up. It opens from the basket and from "Go to checkout".

WTF page
- Three wording changes as written by Scott, and the 14-day line removed from the short small print.

Copy
- The name is always unluckydip.com, one word, including the logo.
- 40% is now 60%.
- "Upcycled" and "We're nifty at being thrifty!" run through the pages.

## What version 5 changed (Scott's review of version 4, 12 Nov 2026)

- Prices show "+ £4.70 postage" beside them on the home and order pages. Scott confirmed the 14-day wording, and that a Ninja Box costs no extra.
- The Absolute Shite is "£???", the ticker says "Just blame us", and the Ninja Box banner reads "Want to make the shite more of a surprise? Make it a Ninja Box".
- FAQ order: upcycled, what's inside, make it personal, then the rest. One question uses "gift ideas".
- Footer tape redrawn so it no longer cuts off, with torn ends and the unluckydip.com name.
- Ninja Box: new section saying boxes are branded as standard and why you might hide one, "no extra cost", and a more mysterious box (lid open a crack, light leaking, eyes in a slot, blacked-out label).
- Box Scan: Scott's new intro (full Shitebox experience, easter eggs) and "Then there's nothing to scan idiot…".
- WTF page: the five charities show their own logos, set as shop signs (Ved, 12 Nov: use the logos directly). The files in `assets/charities/` come from each charity's own website. The line underneath still says they have not endorsed us.
- A "Shitebox." wordmark sits on the hero picture as a stand-in until Scott's new picture arrives.

## What version 7 changed (17 November 2026)

Sources: Scott's voice notes of 8, 14 and 17 November (transcripts in the project folder) and Ved's list of pointers.

- **Menu order**: The boxes, WTF is Shitebox?, Ninja Box, Merch, Not So Shite, Box Scan. Scott said WTF "needs to be right near the start" and that the full order is in his chat with Ved, which was not available, so this is a best guess. `PAGES` in `_src/build.py`.
- **Merch**: `wear-shite.html` is now `merch.html` and the menu says Merch (Scott, 14 Nov). The headline is still "Wear Shite". The old address forwards.
- **Upcycled wording** (Scott was warned about environmental advertising rules): the claim is "60% upcycled shite. 100% questionable taste." and is about the contents, never the box. The FAQ and small print say what upcycled means here: bought second-hand from charity shops and given a new job. `UPCYCLED_MEANS` in `_src/build.py`.
- **The Absolute Shite** is on sale at £59.99 (`PRICE_A`): numbered limited edition, Hall of Fame (`hall-of-fame.html`, one list a year from 2027), 10% of the price to charity, limited edition membership card.
- **Posting once a week**: order by 5pm Wednesday, posted Thursday (`POST_LINE`). The order page works out the real dates in UK time. The site does not promise the day it arrives.
- **Order page**: snare drawing, harshness cards pulse until picked (no default), optional "Him or her?" and age bracket, a note not to send health, sexuality, religion or race, and a link to the privacy policy on the consent tick.
- **Not So Shite** uses `body class="plain"`: white, yellow as the one accent, thin lines, no stickers (Scott, 14 Nov: it should look more normal than the rest).
- **After the scan** (`your-box.html`): Ved's wording, the items are a lucky dip (random order, random side, random tilt; a plain list without JavaScript), "buy them one back", Brown Points with no amounts.
- **Small print** is now the full terms: who we are, UK only, delivery, the joke rules (`#jokes`), The Absolute Shite, Brown Points, governing law. Sections live in `SMALL_FULL`.
- **Privacy policy** (`privacy.html`): written for a UK-only business under UK GDPR.
- **Age UK** added to the charities, with its logo from its own website.

## What version 6 changed (14 November 2026)

Sources: the Granola notes of the 13 and 14 November meetings, and Scott's voice note on the first Not So Shite draft.

- **Not So Shite** (`not-so-shite.html`) is other shops' products only. They are not ours and we do not sell them. The page says so in a yellow strip, in Scott's words. Do not use the word "affiliate" on the site (Scott, 14 Nov); the pages say "we may earn a commission" instead, which UK advertising rules still need.
- Each Not So Shite product gets its own short page (`nss-<slug>.html`), generated from `_src/rave/_nss-product.html` and the `NSS` list in `_src/build.py`: catchy copy and a picture, then a button to the shop.
- **Wear Shite** (`wear-shite.html`) is our own merch, our logo on clothes, printed to order. Products are the `WEAR` list in `_src/build.py`.
- **After the scan** (`your-box.html`): charities at the top, each item explained, email as PDF, share, Trustpilot review, rewards wallet. It is a made-up sample box. Typing SB-00042 on Box Scan opens it.
- **Order questions**: for you or someone else, name, occasion, good and bad at, three levels of harshness (not 1 to 10), "tell us anything else", and a consent tick that is needed before checkout unless Randomise is on.
- **Ninja Box**: plain taped box. Eyes and glow removed.
- The menu has six links and drops to its own row below 1240px.

Examples, not decisions: every Not So Shite product, the shops named (targets from the meeting, none is a partner), the Wear Shite range and prices, the sample box, the harshness level names, and the rewards name ("Brownie Points") and amounts.

Not done: the menu reorder (the note does not give the order), the Valentine's Day landing page, the Black Friday early-access idea.

## Rules that still apply

- Logo: the thumbs-down in the four colours, always on white.
- Founders only at the bottom of the WTF page. No names, no location.
- Say "shite", never the other word.
- What is in a box, and what is printed inside it, stays secret.
- Charities: say we buy from their shops. Never imply a donation, partnership or endorsement.

## Before anything is sold

None of the legal wording has been checked by a lawyer.

- **Business details.** The small print and privacy pages have dashed "to add" boxes for the registered name, company number, address and ICO registration number. UK law requires them before selling.
- **10% to charity.** A business that advertises a share of a price going to charity needs a written agreement with that charity and has to name it and state the amount. Do this before The Absolute Shite goes on sale.
- **The 60% figure.** It has to be true on average and provable. Decide whether it is counted by item or by value and keep the purchase records.
- **Delivery.** Scott wants boxes ordered by Wednesday to arrive on Friday. The site only promises posting on Thursday, because the arrival day depends on which Royal Mail service is bought.
- **Joke rules.** The published list rules out sexuality, health, race, religion and looks even when the buyer asks. Scott's voice note would allow some of it when the buyer brings it up. That information is "special category" under UK data protection law and the person it is about has not agreed, which is why the stricter line is published. Ved and Scott to decide.
- **Data leaving the UK.** Ved works from India, so customer information he can see counts as leaving the UK and needs the standard safeguards in place.
- **Charity logos.** They are on the site without the charities having been asked. If one objects, swap its logo for the name in `CHARITY_LOGOS`.
- **Shop names.** Oddballs, Hotel Chocolat and Interflora are named on Not So Shite as examples. None has agreed to anything.
- **Commission wording.** "We may earn a commission" must stay next to every link to another shop.
- **Forms.** Every form is a mock-up.
- `hello@unluckydip.com` and the WhatsApp number are placeholders.

## Building

Templates and the stylesheet are in `_src/rave/`. Shared copy (menu, footer, FAQ, small print, the pop-up) is in `_src/build.py`.

```
python _src/build.py
```

Deploy the preview to Cloudflare from this folder with `npx wrangler deploy`. `.assetsignore` keeps `_src`, the README and the git folder off the public site.
