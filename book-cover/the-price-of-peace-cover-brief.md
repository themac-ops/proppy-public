# THE PRICE OF PEACE — Book Cover Production Brief

**Title:** THE PRICE OF PEACE
**Subtitle:** A Soldier's Journey Home
**Format:** Memoir / autobiography front cover, 6×9 in (2:3), minimum 1800×2700 px (print: 300 DPI + 3 mm bleed)

This brief contains everything needed to produce the final cover:

1. A master image-generation prompt (fixes every flaw in the reference image)
2. Model-specific variants (Midjourney, Gemini/Nano Banana, GPT-Image)
3. A negative prompt
4. Typography & layout spec for the title treatment
5. Authenticity notes (Danish military details the reference got wrong)

> **Key workflow advice:** Generate the artwork **without any text on it**, then add the
> title typography afterwards in Photoshop, Affinity or Canva. AI models still mangle
> lettering, and every real publisher sets type separately from the cover photograph.
> The reference image's "handwritten notebook" is gibberish for exactly this reason.

---

## 1. Master Prompt (structured — best for Gemini / Nano Banana / GPT-Image)

```
Ultra-photorealistic cinematic book cover photograph for a bestselling military
memoir, vertical 2:3 composition, shot on a full-frame cinema camera, 35mm lens,
deep depth of field. Award-winning documentary photography in the style of
National Geographic; premium publishing quality; natural anatomy and proportions;
no text anywhere in the image.

ONE CONTINUOUS SCENE — a single landscape that transforms from war to peace with
NO dividing line, no vertical seam, no split-screen effect. The transition is made
of light itself: battlefield smoke on the left drifts rightward and gradually
becomes golden-hour haze; the monochrome grading desaturates into warm colour so
smoothly the eye cannot find where one world ends and the other begins.

CENTRAL FIGURE — a tall broad-shouldered Danish man in his forties, seen fully
from behind, walking slowly out of the battlefield toward the light. His body
transforms along his stride: his trailing (left) half wears an authentic Danish
Army M/01 desert camouflage combat uniform with a small Dannebrog (Danish flag)
shoulder patch, dusty plate carrier and slung rifle; his leading (right) half has
already become a perfectly tailored deep navy-blue suit, fabric catching warm rim
light. The transformation is gradual and organic across his back — camouflage
fibres dissolving into navy wool — not a hard edge. He is the bridge between two
lives.

LEFT 40% — WAR (fully black-and-white, cold, high-contrast, heavy):
Helmand Province, Afghanistan. Scarred desert terrain, drifting dust and dense
smoke, distant jagged mountains, a burned-out military patrol vehicle, small
silhouettes of Danish soldiers moving through haze, two EH-101 Merlin transport
helicopters low in the grey sky. In the near foreground a lone Danish soldier
kneels beside a fallen comrade's memorial — inverted rifle, helmet and boots —
head bowed in grief. The atmosphere is exhausted, lonely, monumental: sacrifice,
loss, survival.

RIGHT 60% — HOME (rich warm colour, golden hour, hopeful):
Peaceful Danish countryside bathed in low amber sunlight. A small traditional
Danish farmhouse with warm light in one window, a tall white flagpole flying the
Dannebrog gently in the breeze, soft green fields, a vast luminous evening sky
with golden clouds.

THE FAMILY — standing together on the right, all seen from behind, watching the
sunset toward the farmhouse, completely natural and unposed: the same man now
fully in his navy suit, his right arm wrapped protectively around his wife; she
has long blonde hair and is only slightly shorter than him, leaning close into
his shoulder. Directly in front of the parents stand their two sons: the older
brother with one arm around his younger brother; the younger brother's arm around
his older brother while his shoulder gently leans back against his mother — trust,
comfort, security. The father's arm visually encloses the whole family. All
emotion is carried by body language alone.

FOREGROUND STILL LIFE — bottom right corner, subtle and softly lit, on a rustic
weathered wooden table: a small stack of old cloth-bound books, a worn leather
journal lying open with unreadable soft-focus handwriting, a steaming ceramic
coffee mug, a carpenter's hammer and a few hand woodworking tools resting
naturally as if just set down. Lived-in, not staged; shallow warm bokeh.

LIGHT & GRADE: left side cold monochrome with deep blacks and cinematic contrast;
right side warm amber, soft oranges, natural greens and deep navy accents; gentle
golden rim light outlining the man and his family; volumetric light rays where
smoke turns to sun. Hollywood one-sheet composition with generous negative space
in the sky's upper third for the title. 8K detail, hyper-real skin and fabric
texture, zero AI artifacts.

EMOTION IN ONE SENTENCE: "He survived the war. Now he lives for the people
waiting at home."
```

---

## 2. Midjourney v7 variant (single paragraph)

```
ultra-photorealistic cinematic book cover, one seamless landscape transforming
from black-and-white Helmand battlefield into golden-hour Danish countryside, no
split line, smoke dissolving into sunlight :: tall Danish veteran seen from
behind walking out of the war, his body gradually transforming from dusty Danish
M/01 desert combat uniform with Dannebrog patch into a tailored navy-blue suit ::
left 40% monochrome — dust, smoke, burned patrol vehicle, distant Danish
soldiers, two EH-101 Merlin helicopters, kneeling soldier mourning at a fallen
comrade's rifle-and-helmet memorial :: right 60% warm colour — small Danish
farmhouse, Danish flag on white flagpole, green fields, luminous amber sky ::
the man in the suit embraces his blonde wife, their two sons in front holding
each other, all viewed from behind, natural unposed body language :: rustic
wooden table in foreground with old books, open leather journal, steaming coffee
mug, carpenter's hammer and woodworking tools, soft bokeh :: National Geographic
documentary realism, Hollywood movie poster lighting, golden rim light,
volumetric rays, negative space in upper sky for title, no text
--ar 2:3 --style raw --v 7 --q 2
```

---

## 3. Negative prompt

```
text, letters, words, typography, watermark, logo, visible seam, split screen,
hard vertical line, US flag patch, American uniform, Black Hawk helicopter,
faces visible, extra limbs, deformed hands, plastic skin, oversaturation,
cartoon, illustration, painting, CGI look, posed studio family, gibberish
handwriting
```

---

## 4. Typography & layout spec (added after generation)

| Element | Spec |
|---|---|
| Title | `THE PRICE OF PEACE` — all caps, classic serif (Trajan Pro, Freight Display or Baskerville), letter-spaced +8%, warm off-white `#F2E9DC` with a very subtle dark outer glow for legibility over sky |
| Subtitle | `A Soldier's Journey Home` — italic serif, ~38% of title size, same off-white at 90% opacity |
| Author name | Bottom center or bottom left, small caps serif, amber-gold `#D9A441` |
| Placement | Title block in the upper quarter (the prompt reserves clean sky there); nothing over the family group |
| Optional blurb line | Above title, tiny: *"He survived the war. Now he lives for the people waiting at home."* |

## 5. Authenticity corrections vs. the reference image

- **Uniform:** Danish forces in Helmand (2006–2013) wore **M/01 desert camouflage** — the reference shows US-pattern camo and a **US flag patch** on the kneeling soldier. Specify the Dannebrog patch explicitly.
- **Helicopters:** The reference shows **UH-60 Black Hawks**, which Denmark never operated in Helmand. Danish EH-101 Merlins (or British Chinooks in support) are correct.
- **Memorial:** The kneeling-soldier moment reads stronger beside a **battlefield cross** (inverted rifle, helmet, boots) than kneeling alone.
- **Notebook text:** Never ask the model to render the handwritten words (Hope, Purpose, Family…) — it will produce gibberish. Keep the journal soft-focus/unreadable in the artwork; if you want the words legible, hand-letter them in post.

## 6. Title decision

Chosen subtitle: **A Soldier's Journey Home** — it reframes the book around the
homecoming rather than the war, matching the cover's 60/40 weighting toward peace.

Alternatives considered: *A Danish Soldier's Journey* · *From Helmand to Home* ·
*War, Family and Redemption*.
