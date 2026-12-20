# "Speakeasy Secrets" — App Specification
### Unit 3 Interactive App · 11th Grade U.S. History (1920–1941) · *Common Build Standards apply (Pattern B — Standalone Widget)*

> 7th grade reading level for all student-facing text. **Federal Navy palette** (Section 4) — cool navy/gold, never the Texas brown/tan/parchment.

## 1. At a Glance
| **TEKS** | (6)(A) — causes and effects of Prohibition, the Red Scare, nativism, and the Scopes Trial | **Type** | Clickable hidden-room scene — single HTML, GitHub Pages, embedded in Wix |
|---|---|---|---|
| **Interaction** | A furnished 1920s room. Click the **bookshelf door**, the **jazz band**, and the **disguised soda counter** (plus four supporting hotspots) to reveal fact cards on Prohibition, organized crime, and flapper culture. A **"knock the password"** micro-interaction opens the bookshelf door before its card appears. |

**Pitch:** The front room looks like an ordinary soda shop. Click around to find out what's really going on behind the shelf, the counter, and the music — and why an entire amendment couldn't stop it.

## 2. Content Inventory (the seven hotspots)

| Hotspot | What it teaches |
|---|---|
| **The bookshelf door** | Speakeasies were illegal bars hidden behind ordinary storefronts. Getting in often took a password or a membership card. New York's real 21 Club had shelves that collapsed at the push of a button, dumping bottles down a chute before agents could find them. |
| **The jazz band** | Speakeasies mixed music and rebellion. Jazz — born from Black musicians in New Orleans and spread by the Great Migration — became the soundtrack of the decade. Some clubs, called "black and tan," even let Black and white patrons mix, a rarity in segregated America. Name the Harlem Renaissance and Duke Ellington's Cotton Club as real context, with dignity for the Black artists who built the sound. |
| **The disguised soda counter** | Many speakeasies hid in plain sight as soda fountains, drugstores, or diners. A "regular" customer knew to ask for something off the menu. This teaches how deep the black market for alcohol ran once the 18th Amendment passed. |
| **The WCTU/Anti-Saloon League poster on the wall** | Why Prohibition happened: the 18th Amendment (effective January 1920) capped a century-long temperance movement. Groups like the Woman's Christian Temperance Union and the Anti-Saloon League blamed alcohol for poverty, violence, and corruption; WWI added anti-German feeling (many breweries were German-owned) and a push to save grain. |
| **The gangster's ledger (Al Capone)** | Prohibition's biggest unintended effect: organized crime. Chicago's Al Capone built a bootlegging empire reportedly worth $60 million a year, using bribery and violence to control the liquor trade. |
| **The flapper's corner** | The "New Woman" of the 1920s: bobbed hair, knee-length dresses, dancing the Charleston, smoking and drinking in public — small acts of rebellion against Victorian rules. Note honestly that this lifestyle mostly belonged to young, single, urban, middle-class white women; married women, rural women, and women of color lived very differently. |
| **The prohibition agent's badge (Izzy Einstein)** | Enforcement was a losing fight. Agents Izzy Einstein and Moe Smith became famous for clever disguises; Izzy once found a drink in New Orleans in 35 seconds flat. The Bureau of Prohibition was underfunded, and bribery was common. |

Each hotspot opens a short fact card (3–5 sentences, 7th grade level) with one plain-language vocabulary term bolded on first use (*speakeasy, bootlegging, temperance, nativism*).

## 3. Build Notes
**Data shape:** `{ hotspots: [{ id, x, y, label, icon, card: { title, body, term, definition } }] }` positioned over one full-scene background image. The bookshelf door hotspot carries an extra `{ locked: true, unlockAction: 'knock' }` — three clicks in a simple rhythm pattern (or a single "Try the password" button) flips `locked:false` and plays a short door-slide animation before the card opens. All other hotspots open immediately on click/tap.

**Interaction detail:** Hotspots pulse gently (colorblind-safe: icon + label, not color alone) to invite exploration; a small counter ("5 of 7 secrets found") encourages full coverage. No scoring, no server, no tracking — a pure exploration widget per Pattern B.

**Palette (Federal Navy — state this in the build, not the Texas brown/tan):**

| Token | Hex | Use |
|---|---|---|
| `--paper` | `#f6f7fb` | Page background |
| `--card` | `#ffffff` | Card/panel surfaces |
| `--ink` | `#20242b` | Body text |
| `--ink-soft` | `#565f6e` | Secondary text |
| `--brand` | `#1f3864` | Federal navy — headers, hero, accents |
| `--brand-deep` | `#152947` | Darker navy for gradients/hover |
| `--gold` | `#b8860b` | Muted gold accent |
| `--app` | `#2f6f8f` | Steel-teal — this app's accent color |
| `--line` | `#dde2ea` | Borders/dividers |

Hero gradient `linear-gradient(135deg,#152947,#1f3864 55%,#2c4a7c)`; rounded 14px cards; system UI font stack; footer **"Made for 11th Grade U.S. History · TEKS §113.41(d)(6)(A)."**

**Higgsfield prompts** (art direction on every prompt: *"Semi-realistic 1920s interior illustration, warm lamplight, dignified period detail, no alcohol glorified as a product — treat bottles as historical artifact only, no gore, no text/logos, diverse cast shown with dignity and specificity, especially the Black musicians."*):
1. Full-scene background — "A cozy 1920s front room styled as a soda shop, a tall bookshelf against one wall, a small jazz combo playing in the back corner, a marble soda counter with a hidden switch, warm and inviting."
2. Bookshelf door reveal — "The same bookshelf swung open on a hinge, a narrow stair down to a lamplit speakeasy room, shadows and warmth, no people visible."
3. Jazz band close-up — "A dignified four-piece jazz combo — trumpet, piano, upright bass, drums — Black musicians in sharp 1920s dress, mid-performance, warm stage light."
4. Flapper portrait — "A young woman in a dropped-waist dress and bobbed hair mid-dance step, joyful and confident, 1920s city backdrop."
5. Gangster ledger vignette — "A closed leather ledger and a fedora on a dim table corner — implication, not a person, tasteful and non-glamorizing."
6. Prohibition agent badge — "A simple 1920s federal badge and disguise props (false mustache, notebook) on a desk, playful but factual."

**Model & effort workflow:** Fable writes all seven fact cards + the intro/how-to-explore copy at 7th grade level, holding tone (playful discovery, honest history). Sonnet builds the scene, hotspot layer, unlock micro-interaction, and responsive layout, then wires in Higgsfield art. Opus is not needed — the click-to-reveal interaction is a proven pattern from the Texas apps, so this stays a Sonnet build end to end after Fable's copy pass. Build order: **Fable copy → Sonnet build → Higgsfield art → Sonnet polish → GitHub Pages → embed in Wix → test at phone width.**

Companion study tool for the Bootleggers' Run game — students explore the culture here, then play a Prohibition-era role there.
