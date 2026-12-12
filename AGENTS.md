# Quiet Outline agent guide

Instructions for agents working on Luke's fork of the Quiet Outline Obsidian plugin.

## Project

- This is a user-maintained fork of the Quiet Outline community plugin. `upstream` is the original project; `origin` is Luke's fork. Preserve local behavior when incorporating upstream changes.
- The main local feature is compatibility with the installed Inline Callouts plugin at `/Users/luke/Obsidian/.obsidian/plugins/inline-callouts/`: inline-callout codes in headings render as icons in the outline.
- This is a TypeScript, Vue 3, and Naive UI plugin built with Vite. The entrypoint is `src/plugin.ts`; production assets are the root `main.js` and `styles.css`.
- The plugin supports desktop and mobile and declares Obsidian `1.7.2` as its minimum version. Do not adopt newer-only APIs without an explicit compatibility decision.
- Use npm and preserve `package-lock.json`.

## Obsidian skill routing

Use all installed Obsidian-specific skills that apply to the task, rather than relying only on generic TypeScript or web-development guidance. Load multiple skills when a task crosses their scopes.

- `obsidian-dev`: plugin implementation, debugging, lifecycle, and coding patterns.
- `obsidian-ref`: Obsidian APIs, manifests, file formats, UX rules, and reference-project conventions.
- `obsidian-ops`: builds, versioning, release readiness, repository operations, and distribution assets.
- `obsidian-theme-dev`: CSS, theme compatibility, and styling behavior.
- `obsidian-markdown`: Obsidian-flavored Markdown parsing, rendering, and syntax changes.
- `obsidian-cli`: vault-aware reads, live-plugin inspection, and Obsidian commands when working against a development vault.
- `obsidian-bases`: any `.base` integration or Bases behavior.
- `json-canvas`: any `.canvas` parsing or Canvas-file changes.

Do not load an unrelated skill merely because the project targets Obsidian. When compatibility depends on actual app behavior, inspect the installed plugin or test in Obsidian instead of guessing from browser behavior.

## Commands

```sh
npm install             # install or update dependencies and the lockfile
npm run dev             # development build in watch mode with inline source maps
npm run check           # Vue and TypeScript type-check
npm run lint            # oxlint
npm run build           # check, lint, and production build
npm run eol:check       # verify staged-file line endings
```

Run `npm run build` after code changes. There is currently no automated test script, so also smoke-test behavior affected by Obsidian, Vue rendering, navigation, or the Inline Callouts integration. Do not stage, commit, push, publish, version, or release unless the user explicitly requests that Git or release action.

## Architecture

- `src/plugin.ts`: plugin lifecycle, view registration, workspace events, persistence, settings, and navigation coordination.
- `src/navigators/`: outline sources for Markdown, Canvas, PDF, Kanban, and embedded Markdown views.
- `src/ui/`: the Vue outline view, tree state, heading rendering, searching, drag-and-drop, expansion, and popovers.
- `src/ui/use-heading-renderer.ts`: Markdown rendering for outline labels and the Inline Callouts post-processing hook.
- `src/ui/use-search.ts`: heading search, including conversion of inline callouts to searchable label text.
- `src/utils/inline-callout.ts`: inline-callout parsing, Lucide icon lookup, DOM construction, color validation, and search-text replacement.
- `src/quiet-outline.css`: plugin styling, including scoped `.quiet-outline .inline-callout*` rules.
- `vite.config.ts`: bundles `src/plugin.ts` to root `main.js` and `styles.css` while externalizing Obsidian, Electron, CodeMirror, and Node APIs.

## Inline Callouts compatibility contract

- Treat the live installed Inline Callouts plugin as the behavioral reference when its syntax or rendering is in question. Read it as needed, but do not modify that separate plugin unless the user explicitly asks.
- Preserve the supported code-span forms: `` `[!!icon]` ``, `` `[!!icon|label]` ``, and `` `[!!icon|label|color]` ``.
- Preserve Lucide resolution through Obsidian's `getIcon`, including the existing `lucide-` fallback.
- Keep Markdown sanitization before DOM insertion. Never allow callout contents to introduce unsanitized HTML, arbitrary styles, or unsafe color values.
- Run post-processing after the Vue node mounts and updates so rerendered headings retain their icons.
- Search should use an inline callout's label when present and should not expose the raw icon code as searchable prose.
- Preserve the existing `.inline-callout`, `.inline-callout-icon`, and `.inline-callout-label` hooks and their Inline Callouts CSS custom properties unless a deliberate compatibility change requires otherwise.
- Avoid creating a hard runtime dependency on another plugin or its undocumented internals without the user's approval. The current integration reproduces the relevant heading behavior locally.
- When merging upstream work, explicitly verify that these four local surfaces remain connected: parser, heading renderer, search normalization, and CSS.

## Coding conventions

- Follow the style of the file being edited. Source files generally use strict TypeScript, four-space indentation, and double-quoted imports.
- Prefer typed Obsidian APIs and the plugin's injected `this.app` reference. Avoid the global `app` or `window.app`.
- Register events, views, timers, and other resources through Obsidian lifecycle helpers so unload and reload do not leak state.
- Preserve released command IDs, settings keys, view types, stored state shapes, and serialized data unless a migration or breaking change is explicitly approved.
- Keep pure parsing and transformation logic separate from Obsidian, Vue, and DOM effects where practical.
- Use Obsidian DOM helpers or safe DOM APIs for variable content. Do not add unsanitized `innerHTML`, `outerHTML`, or `insertAdjacentHTML` paths.
- Keep UI text in sentence case and CSS scoped under stable plugin classes. Prefer Obsidian variables and overridable custom properties over hardcoded theme values.
- Do not introduce network access, transmit vault content, or require cloud services without a clear user-facing need and explicit approval.
- Preserve unrelated fork changes and keep upstream ports narrowly scoped and reviewable.

## Verification

- Run `npm run build` for every code change.
- For Inline Callouts work, test icon-only, icon-plus-label, colored, unknown-icon, and escaped syntax in headings with Markdown rendering enabled; also verify search results and heading edits.
- Smoke-test the affected navigator or view in Obsidian, including plugin reload/unload. Check both light and dark themes for visual changes.
- Because `isDesktopOnly` is `false`, avoid desktop-only APIs or guard them explicitly, and include mobile behavior in compatibility reasoning.
- Confirm production output remains `main.js`, `styles.css`, and `manifest.json`, with no production source map.
