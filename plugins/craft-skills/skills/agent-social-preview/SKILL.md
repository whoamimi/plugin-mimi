---
name: "agent-social-preview"
description: "Generate a 1536x1024 social preview for a microservice AI/bot agent from a brand name, design theme or description, and agent name, with a pixel-art sprite mascot."
---

# Agent Social Preview

Builds the fixed "Kobi" social preview layout for any microservice agent. The layout never changes; only the brand tokens, copy, sprite and app preview content change.

## Inputs (ask once, in one question, for anything missing)

1. **Brand name** (parent product, e.g. "DataBy AI").
2. **Design theme**: a link to a design-system or design canvas, an attached image, or a written description (colors, fonts, mood).
3. **Agent name** (e.g. "Kobi"). Always keep this exact name; never rename it to the brand.
4. **Tagline** (one short pill, e.g. "Self-Context Manager") and a **one-sentence pitch**.
5. **Four core features**, each a title plus one short line.
6. **Six agent states** for the expression row (defaults: Assist, Build, Remember, Connect, Customize, Explain).
7. Optional: an existing sprite image to reuse instead of generating one.

If features or app-preview content are not given, infer them from the agent's purpose and say what was assumed.

## Step 1 - Resolve brand tokens

Read the theme source first (design canvas files such as `theme/*.css`, `tokens/*.css`, brand pages; or sample colors from an attached image). Map them onto these slots and record the mapping:

| Slot | Meaning | Kobi / DataBy AI value |
|---|---|---|
| `--c-ground` | dark page ground | #09112C |
| `--c-panel` | glass window fill | rgba(14,26,63,.78) |
| `--c-row` | rows/chips inside window | #0F1E4A |
| `--c-input` | input fill | #050A1C |
| `--c-accent` | primary brand color (dark mode) | #6A9BF6 |
| `--c-accent-strong` | primary brand color (light mode) | #175FED |
| `--c-accent-soft` | soft accent tint | #9DBEFA |
| `--c-strong` | heading text | #F3F6FF |
| `--c-text` | body text | #DCE3F7 |
| `--c-muted` | muted text | #A3B1DE |
| `--c-band` | light bottom band | #FBFBFC |
| `--c-band-ink` | band heading ink | #0E1530 |
| `--c-band-muted` | band labels | #5F6C9C |
| `--c-pill` | expression pill fill | #E6EEFE |
| `--c-pill-ink` | expression pill text | #1449C4 |
| `--font-heading` / `--font-body` / `--font-mono` | type | Lexend / Inter / JetBrains Mono |

Also collect the brand **mark** images (dark app icon and light mark). If none exist, draw a simple geometric mark in inline SVG using `--c-accent-strong`. Status dots use the brand's success, warning and info colors when it has them.

## Step 2 - Make the pixel-art sprite set

Outputs: `sprite-hero.png` (the agent at a desk with laptop, mug and plant, transparent or soft-oval edge) and six transparent pose sprites `sprite-<state>.png`, one per state, each holding a state prop: laptop (Assist), puzzle piece (Build), database stack (Remember), connected nodes (Connect), gear (Customize), open book with lightbulb (Explain).

The outfit **must** use the brand colors: hoodie in `--c-accent-strong` with a `--c-accent` highlight, the brand mark printed on the chest in a light tint, pants in a dark brand neutral, hair in a deep brand-tinted neutral. Skin, face and gold props stay neutral.

Pick the first route that is available:

1. **User supplied a sprite**: cut it out (flood-fill the flat background to transparent from the edges), then hue-shift its outfit to the brand accent with the recolor script below. Check the result visually.
2. **An image-asset skill is listed** (for example `create-project-assets` or `mimi-sprite-studio`): use it to produce a chibi pixel-art character sheet in the brand colors with the six poses on a flat background, then slice and clean it with the same skill.
3. **Otherwise**: draw the sprites procedurally with the script below. It renders a 32x32 chibi on a grid, adds a 1px outline, and scales up with nearest-neighbour so the pixels stay crisp.

Always view the sprites before using them, and fix anything that reads wrong.

### Procedural sprite script

```python
# python3 sprite.py OUT_DIR '{"accent":"#175FED","accent_hi":"#6A9BF6","hair":"#1C2445","skin":"#FFE3D1","outline":"#0E1530","pants":"#303A5E","light":"#E6EEFE","gold":"#F0BE62","prop":"#C9DBFD"}'
import sys, json, os
from PIL import Image, ImageDraw
out, P = sys.argv[1], json.loads(sys.argv[2]); os.makedirs(out, exist_ok=True)

def body(d):
    d.rectangle((9,3,22,12), fill=P['hair']); d.rectangle((7,6,24,15), fill=P['hair'])
    d.rectangle((10,8,21,17), fill=P['skin']); d.rectangle((10,8,21,9), fill=P['hair'])
    d.point([(9,10),(22,10)], fill=P['hair'])
    d.rectangle((13,12,13,13), fill=P['outline']); d.rectangle((18,12,18,13), fill=P['outline'])
    d.point([(12,15),(19,15)], fill='#F4A3A8'); d.point([(15,16),(16,16)], fill='#C2566B')
    d.rectangle((10,18,21,25), fill=P['accent']); d.line((10,18,21,18), fill=P['accent_hi'])
    d.rectangle((15,21,16,22), fill=P['light'])
    d.rectangle((8,19,9,24), fill=P['accent']); d.rectangle((22,19,23,24), fill=P['accent'])
    d.point([(8,25),(23,25)], fill=P['skin'])
    d.rectangle((11,26,14,28), fill=P['pants']); d.rectangle((17,26,20,28), fill=P['pants'])
    d.rectangle((10,29,14,29), fill=P['outline']); d.rectangle((17,29,21,29), fill=P['outline'])

def prop(d, kind):
    g, p, a = P['gold'], P['prop'], P['accent_hi']
    if kind == 'assist':    d.polygon([(17,21),(28,19),(30,26),(19,27)], fill=p); d.rectangle((22,22,24,24), fill=P['accent']); d.point([(27,8),(28,7),(29,8),(28,9),(28,11)], fill=g)
    if kind == 'build':     d.rectangle((24,18,29,24), fill=p); d.rectangle((26,16,27,17), fill=p); d.rectangle((30,20,30,21), fill=p)
    if kind == 'remember':  [d.ellipse((19,y,28,y+3), fill=p, outline=a) for y in (17,20,23)]
    if kind == 'connect':   d.line((23,19,28,10), fill=g); d.line((28,10,30,6), fill=g); [d.rectangle((x,y,x+1,y+1), fill=g) for x,y in ((27,9),(29,5),(25,4))]
    if kind == 'customize': d.ellipse((23,18,30,25), fill=p); d.ellipse((25,20,28,23), fill=P['accent']); [d.point([(x,y)], fill=p) for x,y in ((26,17),(31,21),(26,26),(22,21))]
    if kind == 'explain':   d.rectangle((19,20,29,26), fill=P['light']); d.line((24,20,24,26), fill=a); d.ellipse((26,2,30,6), fill=g); d.rectangle((27,7,29,8), fill=p)

def outline(im):
    px = im.load(); W, H = im.size; edge = []
    for y in range(H):
        for x in range(W):
            if px[x,y][3] == 0 and any(0<=x+dx<W and 0<=y+dy<H and px[x+dx,y+dy][3] for dx,dy in ((1,0),(-1,0),(0,1),(0,-1))):
                edge.append((x,y))
    for x,y in edge: px[x,y] = Image.new('RGBA',(1,1),P['outline']).getpixel((0,0))

for k in ['assist','build','remember','connect','customize','explain']:
    im = Image.new('RGBA', (32,32), (0,0,0,0)); d = ImageDraw.Draw(im); body(d); prop(d, k); outline(im)
    im.resize((192,192), Image.NEAREST).save(f'{out}/sprite-{k}.png')

# hero: sprite at a desk with laptop, mug and plant
im = Image.new('RGBA', (48,40), (0,0,0,0)); d = ImageDraw.Draw(im)
sub = Image.new('RGBA', (32,32), (0,0,0,0)); body(ImageDraw.Draw(sub)); im.alpha_composite(sub, (8,2))
d.rectangle((0,31,47,33), fill=P['pants'])
d.polygon([(24,22),(36,20),(38,30),(26,31)], fill=P['prop']); d.rectangle((30,24,32,26), fill=P['accent'])
d.rectangle((4,26,8,30), fill=P['light']); d.rectangle((9,27,9,28), fill=P['light'])
d.rectangle((40,26,44,30), fill='#C98A5B'); d.polygon([(42,26),(39,19),(42,22),(45,18)], fill='#4FA36A')
outline(im); im.resize((480,400), Image.NEAREST).save(f'{out}/sprite-hero.png')
```

Treat the script as a starting point: adjust hair shape, accessories and props so the character fits the agent's personality.

### Recolor script (for a supplied sprite)

```python
# python3 recolor.py IN OUT TARGET_HUE  (e.g. 219 for #175FED)
import sys, colorsys
from PIL import Image
im = Image.open(sys.argv[1]).convert('RGBA'); px = im.load(); hue = float(sys.argv[3]) / 360
for y in range(im.height):
    for x in range(im.width):
        r, g, b, a = px[x,y]; h, s, v = colorsys.rgb_to_hsv(r/255, g/255, b/255)
        if a and s > .28 and v > .38 and not (.08 < h < .2):  # skip skin and gold
            r, g, b = colorsys.hsv_to_rgb(hue, min(s*1.55, .92), v)
            px[x,y] = (round(r*255), round(g*255), round(b*255), a)
im.save(sys.argv[2])
```

Narrow the hue window to the outfit's original hue when other saturated colors (props, plants) should stay unchanged.

## Step 3 - Build the preview (exact layout)

Canvas is **1536 x 1024**, dark ground, absolute positioning. Do not move, add or drop regions; change only the content inside them.

| Region | Position | Content |
|---|---|---|
| Background | full canvas | `--c-ground` with three accent radial glows and a 56px grid masked to fade out |
| Hero text | left 72, top 84, width 440 | 112px dark app icon + agent name (Lexend 700, 96px) + "by BRAND" caps label; tagline pill; pitch paragraph (24px) |
| Mascot | left 520, top 220, 300 x 360 | `sprite-hero.png` over a soft accent glow |
| App window | right 64, top 64, width 640 | Title bar (icon, agent name, three dots); 168px sidebar with 4 nav items (first active, accent fill); content with three sections (caps labels): a skill row with input and toggle plus a dashed "+ Add" row, a 3-step chip flow (last step highlighted), and three status-dot chips plus a mono stats line |
| Features | left 72, right 64, top 600 | 4-column grid; each is a 52px tinted icon tile, a 21px title and a 15px muted line |
| Bottom band | 24px inset, height 250, radius 24 | Light `--c-band`. Left (340px): "BRAND ASSETS" label and ONE lockup only (mark plus agent wordmark, 64px). Divider. Right: "EXPRESSIONS · AI AGENT STATES" label and a 6-column row of pose sprites (108px) with pill labels |

The app-window sections and sidebar items describe the agent's own frontend: replace them with the agent's real screens, nav items and controls, keeping the same section count and component types. Icons are simple inline stroke SVGs.

### Where to build it

- If the user linked a design canvas (a Claude Design project or Design artifact) for the brand, add the preview there as a new page named `<Agent> Social Preview` (a `.dc.html` file at the project root using the brand's stylesheets, a `$preview` of 1536 x 1024, and the sprites under `assets/<agent>/`). Change nothing else in that canvas.
- Otherwise create a new canvas from the Design artifact type, titled `<Agent> Social Preview`, using the brand's design system if one is listed, or the resolved tokens if not.
- Keep copy as literal text in the markup so the user can retype it in place, and render the expression row from a small list in `renderVals()`.

## Step 4 - Check and hand over

- View the sprites before building, and confirm the outfit is in brand colors.
- Check that text does not overlap the mascot or the app window. Hero text ends at x=512, the mascot spans 520-820, and the window starts at x=832.
- Reply in two or three sentences covering what was made, which brand tokens were used, and any assumed features.
- Offer one next step: a 1280 x 640 crop for GitHub, or a PNG export from the canvas.

## Rules

- Never rename the agent, and never put another company's mascot or logo in the preview.
- Show exactly one lockup in Brand assets, so the band does not look crowded.
- Keep exactly six expressions, four features and one app window.