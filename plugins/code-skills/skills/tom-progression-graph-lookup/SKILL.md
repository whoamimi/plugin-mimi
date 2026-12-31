---
name: "tom-progression-graph-lookup"
description: "Add, update or remove posts, nodes or tabs on Tom's Progression graph (whoamimis.blog/building-a-friend-tom/progression/) via the WordPress.com connector."
---

# Tom's Progression graph: compact lookup

Site `whoamimis.blog`, page **4009**. Section 0 is the intro paragraph; section 1 is the HTML block (`.tom-kg`) holding the graph script. Load `docs({"topics":["edit-content"]})` before editing the page.

## How it works
- **Tab = AI subcategory, node = type tag.** A post shows on a node when it is in the tab's category **AND** has the node's tag.
- The script fetches `/wp-json/wp/v2/posts?categories=790184499,790184500,790184501&categories_exclude=18517` (Memoirs excluded), then draws the radial SVG, list and details. Node positions, counts and "open" gaps are automatic.
- Layout: more than 4 nodes gives radius 160; 4 or fewer gives 135 (vertical) or 150 (horizontal). With 2 nodes the hub label goes to the right.

## Posts: no page edit needed
Use `wpcom-mcp-posts-update`. Categories and tags replace the post's list, so send the existing IDs plus the change, and never send `status`.
| Goal | Change on the post |
|---|---|
| Show on a node | Add the tab's category + the node's tag |
| Show on nodes in two tabs | Add both categories + both tags |
| Remove from a node | Remove that tag (or the tab's category to leave the whole tab) |
| Hide entirely | Remove all three AI subcategories, or put it in Memoirs 18517 |
Titles and dates come from the post. The listed date is the publish date.

## IDs
**Tabs (categories):** Cognitive 790184499 · Memory 790184500 · Context Engineering 790184501 (parent AI 785045715)

**Nodes (tags):**
- Cognitive: Perception 790184531, Generation 790184532, Attention 790184533, Learning 790184534, Memory 1471, Reasoning 790184535, Metacognition 790184536, Executive functions 790184537, Problem solving 133044, Social cognition 790184538
- Memory: Episodic memory 790184539, Semantic memory 790184540
- Context Engineering: MCP 790184527, Tool & skill capabilities 790184541, Prompt & context design 790184542, Web security 790184543

Keep `tom` 790184524 on Tom posts so they also appear on the homepage Timeline. If an ID fails, re-list with `wpcom-mcp-tags-list` / `wpcom-mcp-categories-list` (per_page 100) and update this file.

## Structure edits (page HTML block)
Edit the `GRAPHS` array in section 1. Each tab is `{key, label, cat, arch, desc, nodes:[...]}` and each node is `{label, tag, desc}`. Order = clockwise from the top.
- **Add a node:** create the tag first (`wpcom-mcp-tags-create`, with its description), then add `{label, tag:<id>, desc}` to the tab.
- **Rename or reword:** change `label` or `desc` only. Renaming the tag itself does not change the graph.
- **Remove a node:** delete its object. Leave the tag in place unless the user asks to delete it.
- **Add a tab:** create a category under AI, add a tab object, and add its ID to the `cats` list used by the fetch (it is built from `GRAPHS` automatically). Also add a link to the `<noscript>` fallback.

Write flow: `wpcom-page-sections-list` (4009) → `wpcom-page-sections-replace` index 1 with the fresh `modified`, `content_hash` and `block_hash`, sending the whole HTML block.

## Rules
- In the script, avoid adding new literal `&` or `<` where possible. WordPress can rewrite them to `&#038;` and break it. Use `String.fromCharCode(38)` and reversed comparisons. After saving, read the page with `context: "view"` and confirm the script has no `&#038;`.
- Before publishing a structure change, test the script in jsdom with a mock `fetch` (tabs, node counts, click a node, switch tabs).
- Styling lives in global CSS section `15. Progression knowledge graph` (`kg-*` classes). Change it with `wpcom-global-styles-update` `css_edits` and keep the class names.
- The intro paragraph (section 0) names the tabs ("The Cognitive graph…"). Update it when renaming a tab.

## Verify
Fetch `https://whoamimis.blog/wp-json/wp/v2/posts?categories=790184499,790184500,790184501&categories_exclude=18517` and check each post's category and tag arrays against the intended nodes. Report node counts per tab and the edit link `https://whoamimis.blog/wp-admin/post.php?post=4009&action=edit`.