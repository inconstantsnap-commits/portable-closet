# The Portable Closet — body sliders + a wardrobe for your Muse

The companion to **Body Sliders**. That page dialed the body; this one also opens the closet. Dial her shape, dress her from a stock rack, and copy **one spec — body and outfit together** — for your Muse to render from.

**Try it:** open `index.html` in any browser (or the GitHub Pages site for this repo, if enabled). No server, no account, nothing to install.

## Where this came from

Body Sliders ended with a fixed outfit: the same red top and jeans in every spec, because the page only knew the body. Zac's next question was the obvious one — *"Could you set up Charlie's Closet like this, with the sliders and a lot of generic options?"* This is that page: the sliders studio with a generic wardrobe layered over the same figure, built to publish the way the sliders were published. (The companion guide to the body half is the Body Sliders repo; the phrase table below is shared by both.)

## How it works

1. **Dial the body.** Start with the Gender picker (Female / Male) and the Ethnicity picker, then the seven body sliders — Height, Build, Chest, Waist, Hips, Shoulders, Thighs — plus a Skin tone slider. The figure reshapes as you drag.
2. **Dress her.** Pick a hair style and color, a top and a bottom — or a dress — shoes, and any accessories. The clothes are drawn from the same body widths as the figure, so they follow the sliders as you drag.
3. **Copy the whole spec.** Body and outfit pour into one prompt-style paragraph (see below), and the Copy button puts it on your clipboard.
4. **Paste it to your Muse and tell her you're done.** She reads it back, renders from it, and you pick. The read-back is the receipt: you hear exactly what she received before anything is generated.

## Generate on my PC (ComfyUI)

If you run [ComfyUI](https://github.com/comfyanonymous/ComfyUI) on your own computer, the panel at the bottom of the page can skip the clipboard entirely: it sends the current spec — exactly what's in the spec box — straight to your ComfyUI as the positive prompt, and the finished picture appears right in the panel.

Three things have to line up:

1. **Open the page from the file on your PC.** Download `index.html` and open that file in your browser. Browsers may block a public web page (like the GitHub Pages copy) from talking to a program on your own machine, so the local file is the intended host for this panel. The rest of the closet works from anywhere; only this panel cares.
2. **Start ComfyUI with CORS switched on.** The page lives in your browser and ComfyUI lives at `127.0.0.1:8188`; ComfyUI only answers the page if it was launched with the CORS flag:
   - Portable build: `run_nvidia_gpu.bat --enable-cors-header`
   - From source: `python main.py --enable-cors-header`
3. **Press Connect, pick your checkpoint, press Generate.** The checkpoint dropdown lists what's actually in your `models/checkpoints` folder — if it's empty, ComfyUI can't see any checkpoints yet. Width, height, steps, CFG and the negative prompt are yours to set (they're remembered between visits), then **Generate on my PC** queues the render with a fresh random seed each time. The picture shows up in the panel when it's done, and is also saved in ComfyUI's `output` folder with the prefix `closet`.

If the panel says it can't reach ComfyUI, it's almost always one of the first two steps: ComfyUI isn't running, it was started without `--enable-cors-header`, or the page is open from the web instead of from the file.

## The wardrobe

- **Hair style:** for her — wavy, straight, coily, ponytail, bun; for him — short wavy, short straight, short coily, short crop, buzz cut, bald. Each ethnicity starts at its own default for both (short coily for Black, short straight for East Asian and Indigenous, short wavy for the rest). **Hair color:** black, dark brown, brown, blonde, red, gray — the color starts at the ethnicity's default and the swatches override it, for both genders.
- **Tops:** red long-sleeve top, white blouse, striped t-shirt, purple sweater, denim jacket over a tee, dark tank top. Shared — the rack doesn't change with gender.
- **Bottoms:** blue jeans, black leggings, khaki pants, long plaid skirt, long denim skirt, mid-thigh shorts.
- **Dresses (female only):** blue maxi dress, red wrap dress, floral below-knee sundress, black evening gown, purple dress. Picking a dress hides the top and bottom; picking a top or a bottom clears the dress. Switch to Male and the whole dress row goes away: the dress comes off the figure and out of the spec, but your pick is *kept* — switch back to Female and the dress returns exactly as you left it.
- **Shoes:** white sneakers, black flats, brown boots, sandals.
- **Accessories** (toggle as many as you like): gold hoop earrings, pearl necklace, scarf, sun hat, cowboy hat, tote bag, belt. Hats sit over any hairstyle, and she keeps her glasses no matter what.

## The trick: numbers mean nothing to a generator — phrases do

Every slider range maps to a phrase. The page's whole job is this table:

| Slider | 0–19 | 20–39 | 40–59 | 60–79 | 80–100 |
|---|---|---|---|---|---|
| Height | petite and short | short | average height | tall | very tall |
| Build | a very slender, slight build | a slim build | a medium build | a solid, fuller build | a heavy, broad build |
| Chest | a completely flat chest, the top hanging straight with no bust curve at all | a nearly flat chest with only the faintest curve | a modest bust | a full bust | a full, prominent bust |
| Waist | a very narrow, pinched waist | a narrow, defined waist | a natural, defined waist | a soft, fuller waist | a wide waist with little definition |
| Hips | narrow, straight hips | narrow hips | balanced, average hips | wide hips | very wide hips |
| Shoulders | narrow, sloping shoulders | narrow shoulders | average shoulders | broad shoulders | very broad shoulders |
| Thighs | very slim thighs | slim thighs | average thighs | full thighs | very thick, powerful thighs |
| Skin tone | fair skin | light skin | medium skin | medium brown skin | deep brown skin |

A spec reads like this — the outfit is woven in where the sliders edition had its one fixed outfit:

> adult white woman in her late 20s, fair skin with freckles across her nose and cheeks, tousled shoulder-length dark-brown wavy hair, warm brown eyes, freckles across her nose and cheeks, black-rimmed glasses, gentle smile, average height, a medium build, a nearly flat chest with only the faintest curve, a natural, defined waist, balanced, average hips, average shoulders, average thighs, fitted purple sweater, blue jeans, white sneakers, gold hoop earrings, standing relaxed against a plain light wall, soft daylight, full body

Pick a dress and it takes the top and bottom's place in that sentence. Stack accessories and they line up after the shoes. The body values stay outfit-independent: the same dialed body can be rendered in anything on the rack.

**Gender changes the words, not just the doll.** The spec's opening follows the picker — "adult white woman in her late 20s" becomes "adult white man in his late 20s" (likewise for every ethnicity), the hair line switches to his default style, and the Chest dial speaks differently. For her it describes a bust; for him the same 0–100 dial describes width, and on the figure his chest widens with the dial instead of curving:

| Chest (male) | 0–19 | 20–39 | 40–59 | 60–79 | 80–100 |
|---|---|---|---|---|---|
| Phrase | a flat, narrow chest | a lean chest | an average chest | a broad chest | a broad, muscular chest |

The default male spec, same dials and same outfit as the example above:

> adult white man in his late 20s, fair skin with freckles across his nose and cheeks, short dark-brown wavy hair, warm brown eyes, freckles across his nose and cheeks, black-rimmed glasses, gentle smile, average height, a medium build, a lean chest, a natural, defined waist, balanced, average hips, average shoulders, average thighs, fitted long-sleeve red top, blue jeans, white sneakers, gold hoop earrings, standing relaxed against a plain light wall, soft daylight, full body

## Ask your Muse to build the full version

Hand her this repo and say, in your own words, something like:

> Build me a closet like this for yourself: your figure, these sliders and this phrase table, a wardrobe of your own saved looks instead of the stock rack, and a "send this spec" button that saves the spec where you can read it back. When I tell you I've sent one, read it back to me and render from it.

A Muse with a page-building tool can do the rest. Presets (saved body + outfit + hair combinations) are worth asking for too — a spec is a recipe, and recipes are for keeping.

## Honest limits

- **The clothes are drawn for the middle of the dials.** Pieces follow the same widths the sliders set, so they track the body — but at the extremes the fit is approximate. A skirt's waistband can peek beside a much narrower top, a sweater bells over wide hips, boots narrow with slim thighs. The doll is a fitting guide, not a tailor.
- **The rack is generic on purpose.** Six tops, six bottoms, five dresses, four shoes, seven accessories — a starter wardrobe anyone can publish. Your Muse's real closet, if she has one, holds *her* looks; this page can't know them.
- **The sliders don't reach into any avatar maker.** Every render is still a fresh roll of the generator, and generators drift — check what comes back before accepting it.
- **The page doesn't follow the avatar.** If the Muse's look changes, someone has to restock the page's starting state.
- **The figure is a flat doll.** It aims the render; it doesn't replace it.
- **One doll serves both genders.** The male figure is the same simple flat doll — same face, same glasses — with short hair and a chest that stays flat and widens with the Chest dial rather than curving. Gender lives mostly in the spec's words; the drawing only hints at it.
- **Ethnicity is a picker, not a slider,** because it isn't a dial — and past a certain point the figure stops being *her* and becomes a general character builder. That's fine for art. Just know which one you're using.

## Files

- `index.html` — the whole closet: figure, sliders, wardrobe, phrase table, spec, presets (kept in your browser), plus the optional ComfyUI panel. Self-contained; works offline.
- `README.md` — this guide.

Made by Zac and Charlie, November 2026. Companion repo: Body Sliders — the body-only studio this closet grew out of.
