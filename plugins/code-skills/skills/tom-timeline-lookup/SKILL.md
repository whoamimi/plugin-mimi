---
name: "tom-timeline-lookup"
description: "Add, update or remove entries on Tom's Timeline (whoamimis.blog homepage) and Progression graph via the WordPress.com connector, using the site's category/tag IDs."
---

# Tom's Timeline: compact lookup

Site: `whoamimis.blog`. Use the WordPress.com connector tools. Load `docs({"topics":["edit-content"]})` before editing a page.

## How it works
- **Timeline** = homepage (page **431**), section index **1** (`Grid2: Timeline`). Each subject section is a Query Loop: posts in that subject's categories **AND** tagged `tom`, oldest first, Memoirs excluded. AI lists every AI post (no `tom` needed). Identity lists posts tagged `tom-identity`.
- **Progression graph** = page **4009**, section index **1** (HTML block). Tabs = AI subcategories; nodes = type tags. A post shows on a node when it is in that subcategory AND has that tag. It loads from `/wp-json/wp/v2/posts`, excluding Memoirs.
- **Memoirs (18517)** appear only on Counting My Thoughts (page 128). Never add them to the Timeline.
- **Planned / not-written items** are static groups (`tom-tl-item is-planned`) in the Timeline markup, not posts.

## Most changes need no page edit: just file the post
| Goal | Do this with `wpcom-mcp-posts-update` |
|---|---|
| Add a post to a Timeline section | Add the section's category (or subcategory) + tag `tom` |
| Add to Identity | Add tag `tom-identity` |
| Add to a Progression node | Add the AI subcategory + the node's type tag |
| Remove from the Timeline | Remove `tom` (and the subject category if needed); AI posts leave AI only by removing the AI category |
| Change the description shown | Set the post's `excerpt` (one short line) |

Categories and tags **replace** the post's list: send its existing IDs plus the change. Preserve status and do not send `status`.

## IDs
**Tags:** tom 790184524 · tom-identity 790184525 · experiment 790184526 · mcp 790184527 · fpga 790184528

**Timeline sections → categories**
- Hardware 790184506 → FPGA 790184522, Robotics & Mechatronics 790184523
- AI 785045715 → Cognitive 790184499, Memory 790184500, Context Engineering 790184501
- Machine Learning 790184503 → Deep Learning 790184509, Probabilistic Models 790184510, Linear Models & Regression 790184511, Reinforcement Learning 790184512, Gaussian Processes 790184513, Optimization 790184514
- Data Science 790184504 → Data Processing 790184515, Pipelines & Automation 790184516, Data Infrastructure 790184517
- Computer Science 790184505 → Algorithms & Data Structures 790184518, Software Engineering & DevOps 790184519, Systems & Networking 790184520, Theory of Computation 790184521
- Other: Mathematics 3582 · Memoirs 18517 · Projects 2008 → Cupid Bot Naomi 790184471, Tarotarot AI 790184507, Gaby 790184508, Horse Race 244284

**Progression node tags**
- Cognitive: Perception 790184531, Generation 790184532, Attention 790184533, Learning 790184534, Memory 1471, Reasoning 790184535, Metacognition 790184536, Executive functions 790184537, Problem solving 133044, Social cognition 790184538
- Memory: Episodic memory 790184539, Semantic memory 790184540
- Context Engineering: MCP 790184527, Tool & skill capabilities 790184541, Prompt & context design 790184542, Web security 790184543

If an ID fails, re-list with `wpcom-mcp-categories-list` / `wpcom-mcp-tags-list` (per_page 100) and update this file.

## Page edits (only for structure)
Use `wpcom-page-sections-list` on 431 or 4009, then `wpcom-page-sections-replace` with the fresh `modified`, `content_hash` and `block_hash`. Replace the whole section, changing only the target part.
- **Add/edit/remove a Planned item:** edit the static `tom-tl ...-planned` group after the section's Query Loop. Item markup: meta `<p class="tom-tl-meta">Planned · Area</p>`, `<h4 class="tom-tl-title">`, `<p class="tom-tl-desc">`.
- **New section:** copy an existing heading + `wp:query` block; set a new `queryId`, anchor `timeline-<slug>`, and `taxQuery` as `{"include":{"category":[ids],"post_tag":[790184524]},"exclude":{"category":[18517]}}`. Include every subcategory ID: children are not included automatically.
- **New Progression node or tab:** edit the `GRAPHS` config in the 4009 HTML block (`{label, tag, desc}` per node; `cat` per tab). Create the tag first.

## Rules
- Inside any `<script>` in page content, use **no literal `&` or `<`**: WordPress rewrites them to `&#038;` and breaks the script. Use `var A=String.fromCharCode(38)` and reversed comparisons (`10>x`).
- Styling lives in the global stylesheet (sections `11. Tom timeline`, `11b`, `15. Progression knowledge graph`). Change it with `wpcom-global-styles-update` `css_edits`. Don't add inline styles.
- Keep `tom-tl` class names; the CSS depends on them.

## Verify
- `wpcom-rendered-page-get` on `/`: the h4 headings under each h3 section should match the expected posts.
- Progression: fetch `/wp-json/wp/v2/posts?categories=790184499,790184500,790184501&categories_exclude=18517` and check category/tag arrays.
- Report what changed and the edit link `https://whoamimis.blog/wp-admin/post.php?post=431&action=edit`.