---
name: "microservice-design-system"
description: "Generates a minimal, rounded design system page for one of the user's microservices or apps: logo mark, pixel-art mascot agent with expressions, palette, type, components and docs/blog layout. Use when the user asks for a design system, brand kit, mascot or showcase frontend for a project."
---

# Microservice design system

Builds one self-contained HTML page that is the brand's design system and a working showcase of the service. The same page also serves as the docs and blog layout. The look is fixed across all of the user's projects: minimal, clean, white with one soft pastel tint, generous radii, pill controls, a rounded outline logo with two curved eyes, and a pixel-art chibi mascot. Cubby AI (a pantry agent) is the reference build; its values appear below as examples.

## 1. Ground it in the product

Before designing, collect these. Check past chats and the mimi-world skill first; ask only for what's missing (one AskUserQuestion, max 3 questions).

- **Name** and a 1–3 word **role pill** (Cubby: "Pantry Agent").
- **What it does**, in one plain sentence from the user's side.
- **Resources**: the 4–6 things the service manages (catalogues, collections, endpoints, MCP tool groups). These become the sidebar, tags and icons. Use the user's exact names.
- **The key human action**: the one moment the user acts (approve, publish, confirm, review). This becomes the signature interactive card.
- **Agent states**: 6–8 states the bot moves through (scanning, comparing, waiting, done, error, resting…). These become mascot expressions.
- **The object**: one everyday object from the product's world for the logo (Cubby: a pantry jar; a data tool: a folder or bucket; a mail tool: an envelope). It must read as a simple rounded outline.
- **Brand hue**: if the user names a colour, use it. Otherwise pick one pastel hue that suits the subject and differs from the user's other brands (Cubby = cream pink; DataBy = blue; Kobi = lavender).

Use real content throughout: real resource names, realistic example rows, local units and currency (the user is in Australia: AUD, metric, Australian spelling). Label example data as example data in the footer.

## 2. Tokens

Derive the palette from the brand hue with the same roles every time. Cubby's values as the pattern:

| Token | Role | Cubby (light) | Cubby (dark) |
|---|---|---|---|
| --white | page | #FFFFFF | #1C1417 |
| --cream | band / sidebar surface (hue at ~3% sat tint) | #FFF7F4 | #251B1F |
| --blush | active pill, icon tile, chip bg | #FCE9E7 | #3A2830 |
| --petal | brand colour, primary button fill (dark ink text) | #F6C9CF | #F3BDC6 |
| --rose | strong hue: marks, icons, toggles | #E58A9C | #F0A0AF |
| --rose-text | hue text that passes AA on white | #B4506A | #F6B5C1 |
| --ink | text, a dark tinted toward the hue | #3B2A31 | #FBEFF1 |
| --muted | secondary text | #8C737B | #BFA5AD |
| --line | hairlines | #F2E2E0 | #35262C |

Status colours (ok/low/out with soft backgrounds) live only in small chips. Rename the tokens to suit the brand if helpful, but keep the roles.

Type: **Nunito** (600–900) for headings, wordmark, pills and buttons; **Figtree** (400–600) for body; **JetBrains Mono** only for code and tool names. Radii: 10 / 14 / 20 / 28px and 999px pills. Shadow: one soft hue-tinted shadow, used only on the app window and the signature card.

Theme: full light and dark via tokens on `:root`, a `prefers-color-scheme: dark` block guarded by `:root:not([data-theme="light"])`, and `:root[data-theme="dark"]`, plus a top-bar toggle saved in localStorage (wrapped in try/catch).

## 3. Logo mark (SVG, viewBox 0 0 64 64)

A rounded outline of the chosen object, stroke 4.5–5, with two curved bracket eyes about 16 units apart, like `M24 32 q3.5 4.5 0 9 M40 32 q-3.5 4.5 0 9`. Nothing else: no mouth, no gradients. Ship three variants rendered by one `mark(kind)` function:

- `outline`: stroke `var(--mk, var(--ink))`, for white and cream surfaces and the wordmark lockup.
- `outline` on an ink tile with `--mk:#FFFFFF`, for the dark app icon.
- `filled`: body in --petal, accent part (lid, flap, tab) in --rose, eyes in ink, for the light app icon.

Wordmark: Nunito 900, letter-spacing −0.02 to −0.035em, mark beside it at about 1.6× cap height.

Cubby reference:
```js
function mark(kind){
  if(kind==='filled') return '<rect x="17" y="6" width="30" height="11" rx="5.5" fill="#E58A9C"/>'+
    '<rect x="8" y="15" width="48" height="44" rx="18" fill="#F6C9CF"/>'+
    '<path d="M23 33 q3.5 4.5 0 9 M41 33 q-3.5 4.5 0 9" stroke="#3B2A31" stroke-width="4" stroke-linecap="round" fill="none"/>';
  var c='var(--mk, var(--ink))';
  return '<rect x="18" y="7" width="28" height="9" rx="4.5" fill="none" stroke="'+c+'" stroke-width="4.5"/>'+
    '<rect x="9" y="16" width="46" height="42" rx="17" fill="none" stroke="'+c+'" stroke-width="5"/>'+
    '<path d="M24 32 q3.5 4.5 0 9 M40 32 q-3.5 4.5 0 9" stroke="'+c+'" stroke-width="4.5" stroke-linecap="round" fill="none"/>';
}
```

## 4. Pixel-art mascot

A chibi character, 20×22 pixels, drawn as SVG `<rect>`s (class `pixel`, `shape-rendering:crispEdges`) from string grids. Keep the base body; vary per brand only the palette letters (hair colour, hoodie in --petal/--rose, the chest logo pixels) and the props. Each expression = eye variant + mouth variant + 1–2 props placed to the right (canvas 31×22). `data-crop="1"` renders just the head (viewBox 0 0 20 14) for avatars in cards and tips.

The engine (copy verbatim, then edit PAL, PROPS and POSES):
```js
var PAL={K:'#3B2A31',H:'#4A3340',h:'#6E4E60',S:'#FFE6D8',s:'#F6CDBB',B:'#F4A3B4',E:'#2A1C22',W:'#FFFFFF',
  P:'#F6C9CF',p:'#E58A9C',C:'#FFF7F4',Y:'#FFE3A3',G:'#9ED9B3',L:'#C9B3BB'};
var BODY=['......KKKKKKKK......','....KKHHHHHHHHKK....','...KHHHhhHHHHHHHK...','..KHHhhHHHHHHHHHHK..',
'..KHHHHHHHHHHHHHHK..','.KHHHHHHHHHHHHHHHHK.','.KHHHSSHHHHHHSSHHHK.','.KHHSSSSHHHHSSSSHHK.',
'.KHSSSSSSSSSSSSSSHK.','.KHSSWESSSSSSWESSHK.','.KHSSEESSSSSSEESSHK.','.KHSBBSSSSSSSSBBSHK.',
'..KHSSSSSKKSSSSSHK..','...KKSSSSSSSSSSKK...','....KKKKKKKKKKKK....','...KPPPPPPPPPPPPK...',
'..KPPPPPPCCPPPPPPK..','..KPpPPPCKKCPPPpPK..','..KPpPPPCCCCPPPpPK..','..KSSPPPPPPPPPPSSK..',
'...KKPPPPPPPPPPKK...','....KKKKKKKKKKKK....'];
var EYES={open:['.KHSSWESSSSSSWESSHK.','.KHSSEESSSSSSEESSHK.'],happy:['.KHSSSSSSSSSSSSSSHK.','.KHSKSSKSSSSKSSKSHK.'],
  shut:['.KHSSSSSSSSSSSSSSHK.','.KHSSKKSSSSSSKKSSHK.'],look:['.KHSSSWESSSSSSWESHK.','.KHSSSEESSSSSSEESHK.']};
var MOUTH={smile:'..KHSSSSSKKSSSSSHK..',o:'..KHSSSSKSSKSSSSHK..',flat:'..KHSSSSKKKKSSSSHK..'};
var PROPS={ /* 5–9 px wide grids using PAL letters, e.g. */
  check:['.KKKKKK.','KGGGGGGK','KGGGGWGK','KGWGGWGK','KGGWWGGK','KGGGGGGK','.KKKKKK.'],
  bubble:['.KKKKK.','KWWWWWK','KWKKKWK','KWWWKWK','KWWKWWK','.KWWWK.','..KWK..','...K...'],
  book:['KKKKKKKKK','KWWWKWWWK','KWLWKWLWK','KWWWKWWWK','KWLWKWLWK','KKKKKKKKK'],
  zzz:['LLL..','..L..','.L...','LLL.L','....L'], spark:['..Y..','.YYY.','YYWYY','.YYY.','..Y..'] };
var POSES={ /* one per agent state */
  waiting:{label:'Approve',use:'Waiting for your OK',eyes:'open',mouth:'o',props:[['bubble',21,2]]},
  done:{label:'Done',use:'Finished and confirmed',eyes:'happy',mouth:'smile',props:[['check',21,13],['spark',23,3]]},
  explain:{label:'Explain',use:'Help and docs',eyes:'open',mouth:'smile',props:[['book',20,14]]},
  rest:{label:'Rest',use:'Paused',eyes:'shut',mouth:'flat',props:[['zzz',22,2]]} };
function sprite(name,crop){var p=POSES[name],rows=BODY.slice();rows[9]=EYES[p.eyes][0];rows[10]=EYES[p.eyes][1];rows[12]=MOUTH[p.mouth];
  var out='';function draw(g,ox,oy){g.forEach(function(r,y){for(var x=0;x<r.length;x++){var c=r[x];if(PAL[c])out+='<rect x="'+(ox+x)+'" y="'+(oy+y)+'" width="1.02" height="1.02" fill="'+PAL[c]+'"/>';}});}
  draw(rows,0,0);if(!crop)p.props.forEach(function(pr){draw(PROPS[pr[0]],pr[1],pr[2]);});
  return {svg:out,vb:crop?'0 0 20 14':'0 0 31 22'};}
function paintPose(el){var s=sprite(el.dataset.pose,el.dataset.crop);el.setAttribute('viewBox',s.vb);el.innerHTML=s.svg;}
document.querySelectorAll('svg[data-pose]').forEach(paintPose);
```
Rules: every row exactly 20 characters; props sit right of the body (x ≥ 20) at hand height (y 12–14) or above the head (y 2–4) for bubbles and zzz; design each prop from the service's world (Cubby: camera, price tag, jar, basket). Always include waiting, done, explain and rest; add 2–4 service-specific states. Show 6 in the expression strip, each with a pill label and a one-line "use" caption.

## 5. Page structure

Single file, max-width ~1160px, 20px side gutter via `max(20px, env(safe-area-inset-*))`. In order:

1. **Sticky top bar**: mark + wordmark, 4 pill nav links, theme toggle. Translucent white with blur, hairline bottom.
2. **Hero**, two columns (stack under 900px). Left: large mark + wordmark, the role pill (blush bg, rose-text), a 1–2 sentence lede (max 42ch, muted), two pill CTAs (primary petal, secondary outline). Right: a mock **app window** (white, 28px radius, soft shadow, hairline title bar with mark and three grey dots). The window has a cream sidebar listing the resources with icons (the active one in petal) and a main area with 3 realistic rows carrying status chips, a pill step flow (A › B › C with the current step in blush), and one toggle row. A large mascot (~210px, gentle bob animation, disabled under reduced motion) overlaps the window's lower-left corner.
3. **Four features**: 48px blush icon tile + Nunito title + one muted sentence each. 4 columns, 2 under 960px, 1 under 520px.
4. **Cream bands** (28px radius, 36px padding, 24px gap between bands), each with an h2 and one muted sentence:
   - **Brand assets + mascot expressions** side by side: dark tile, filled tile, lockup, a usage sentence; the expression strip.
   - **Colour**: 6 swatches (name, hex) + status chips.
   - **Typography**: 3 white cards (display, body, code-only mono).
   - **Components**: white cards for buttons (primary petal, outline, dark ink), status chips, pill search field with focus ring, resource tags (icon in blush circle). Then the **signature card** for the key human action: mascot head avatar, title, status chip, line items or details, a cream total or summary block, a primary action named for exactly what happens. Clicking it disables the button, switches the avatar to the `done` pose and shows a plum pill toast whose wording reuses the button's verb.
   - **Docs and blog page**: a white frame with a pill sidebar nav (active in blush), an article column of about 64ch (breadcrumbs, Nunito 900 title, updated chip, numbered steps with blush number circles for a real sequence only, a cream tip with the explain-pose avatar, a code block with a Copy button, previous/next cards), and an "On this page" outline that hides under 1000px.
5. **Footer**: version on the left, "… shown are example data" on the right.

Icons: a small `ICON` map of 24px stroke-2 line icons, one per resource, injected via `data-icon`.

## 6. Style rules

- Minimal: no gradients, glows, mesh backgrounds or glass panels; colour comes from flat pastel surfaces. One shadow style, used twice.
- Everything rounded; controls are pills.
- Don't put an uppercase label above every heading or use numbered section markers. Small hue-coloured captions (`.cap`, sentence case) label cards only.
- Copy: sentence case, plain verbs, the user's resource names exactly. Errors say what happened and what to do.
- Accessibility: visible focus ring in --rose, `role="switch"` toggles with aria-checked, reduced motion respected, `min-width:0` on grid children, no horizontal page scroll at 400px.
- Copy button: `navigator.clipboard.writeText` in the click handler, falling back to selecting the text.

## 7. Build, check, publish

1. Write the page to a file in the working directory named `<brand>-design-system.html`, with `<title><Brand> Design System</title>` and the `claude:viewport-fit-sides` meta.
2. Take one Playwright screenshot pass: desktop 1280 light, full page, plus phone 400 dark. Confirm scrollWidth equals the viewport, the mascot rows render correctly (a wrong-length row shows as a skewed face) and the hero window fits. Make one round of fixes.
3. Publish with the Artifact tool (icon `palette`, a one-sentence description), then reply with 2–4 short lines on the direction. Mention that the page is private until shared, and offer once to record the tokens in a Design System artifact.
4. On later feedback (including artifact comments), edit the same file and republish to the same URL. Keep resource names consistent everywhere they appear: sidebar, tags, features and docs copy.