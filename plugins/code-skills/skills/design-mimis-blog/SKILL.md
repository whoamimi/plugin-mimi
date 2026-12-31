---
name: "design-mimis-blog"
description: "Audits and improves interactivity, responsiveness and animation in Mimi's custom VitePress blog. Use for broken interactions, hydration errors, SPA navigation, transitions or responsive layout fixes."
---

# Design Mimi's Blog

## Interactivity, responsiveness and animation pass

**Goal:** Improve interactivity, responsiveness and animation consistency across the custom VitePress blog.

### Steps

1. **Audit.** Review `.vitepress/theme/`, custom layouts, Vue components and Markdown pages for broken interactions, hydration mismatches, unresponsive controls and animation failures. Record each finding with file, cause and fix before editing.
2. **Check navigation.** Verify standard SPA navigation is enabled (no forced full reloads, no `target="_self"` or `window.location` hacks on internal links). Inspect VitePress router lifecycle behaviour (`useRoute`, `router.onBeforeRouteChange`, `router.onAfterRouteChange` / `onAfterRouteChanged`) and confirm scripts re-run correctly after route changes.
3. **Refactor DOM-dependent JavaScript.** Move it into SSR-safe Vue 3 Composition API components:
   - Touch `window`, `document` or `localStorage` only inside `onMounted` or behind `inBrowser` / `import.meta.env.SSR` guards.
   - Remove every listener, observer and timer in `onBeforeUnmount`.
   - Use `watch(() => route.path, …)` for route-aware updates instead of one-off init scripts.
   - Wrap browser-only widgets in `<ClientOnly>` when they cannot render on the server.
4. **Add motion and interaction with Vue-native APIs.** Build reusable page transitions (`<Transition>` around the layout's content slot), scroll-reveal animations (an `IntersectionObserver` composable), hover effects (CSS) and interactive components. Add Motion or VueUse only when a native solution would be clearly worse, and state why in the change.
5. **Improve responsive behaviour.** Cover mobile, tablet and desktop with CSS Grid, Flexbox and container queries (`container-type: inline-size`). Prefer fluid `clamp()` sizing over stacks of breakpoints.
6. **Preserve what works.** Keep Markdown rendering, existing theme styles and CSS variables, SEO (head, meta, sitemap), accessibility (focus states, ARIA, keyboard support, `prefers-reduced-motion`) and static-site performance.
7. **Validate.** Test every changed interaction after a direct page load, internal navigation, browser back/forward navigation and a production build (`vitepress build` then `vitepress preview`). Check the console for hydration warnings in the production preview, not just dev.

### Constraints

- Preserve the existing VitePress architecture (theme extension via `.vitepress/theme/index.ts`, existing layouts).
- Avoid unnecessary dependencies, global DOM manipulation, hydration errors and excessive animation.
- Respect `prefers-reduced-motion`; keep animations short (roughly 150–300 ms) and purposeful.

### Output

Finish with a short table of findings (issue, file, fix, verified in), then list any added dependency with its justification.