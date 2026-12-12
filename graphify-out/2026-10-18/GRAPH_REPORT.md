# Graph Report - obsidian-quiet-outline  (2026-10-04)

## Corpus Check
- 68 files · ~905,696 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 664 nodes · 956 edges · 45 communities (37 shown, 8 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 60 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `c46c7f0e`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- [[_COMMUNITY_Navigator Base Classes|Navigator Base Classes]]
- [[_COMMUNITY_Canvas Type Definitions|Canvas Type Definitions]]
- [[_COMMUNITY_Package Dependencies|Package Dependencies]]
- [[_COMMUNITY_Outline UI Controllers|Outline UI Controllers]]
- [[_COMMUNITY_Markdown Kanban Nav|Markdown Kanban Nav]]
- [[_COMMUNITY_Heading Link Updates|Heading Link Updates]]
- [[_COMMUNITY_Canvas Navigator|Canvas Navigator]]
- [[_COMMUNITY_Markdown Icon Extensions|Markdown Icon Extensions]]
- [[_COMMUNITY_Settings Localization|Settings Localization]]
- [[_COMMUNITY_Embed Markdown Nav|Embed Markdown Nav]]
- [[_COMMUNITY_Search Inline Callouts|Search Inline Callouts]]
- [[_COMMUNITY_App TypeScript Config|App TypeScript Config]]
- [[_COMMUNITY_Search Feature Demos|Search Feature Demos]]
- [[_COMMUNITY_Node TypeScript Config|Node TypeScript Config]]
- [[_COMMUNITY_Changelog Generator|Changelog Generator]]
- [[_COMMUNITY_Plugin Lifecycle Commands|Plugin Lifecycle Commands]]
- [[_COMMUNITY_Heading Tree Store|Heading Tree Store]]
- [[_COMMUNITY_Markdown Heading Edits|Markdown Heading Edits]]
- [[_COMMUNITY_Plugin Settings Core|Plugin Settings Core]]
- [[_COMMUNITY_Plugin Manifest|Plugin Manifest]]
- [[_COMMUNITY_Line Ending Checker|Line Ending Checker]]
- [[_COMMUNITY_Fork Architecture Docs|Fork Architecture Docs]]
- [[_COMMUNITY_README Feature Overview|README Feature Overview]]
- [[_COMMUNITY_Context Menu System|Context Menu System]]
- [[_COMMUNITY_Quiet vs Core Outline|Quiet vs Core Outline]]
- [[_COMMUNITY_Settings Enums Helpers|Settings Enums Helpers]]
- [[_COMMUNITY_Outline View Lifecycle|Outline View Lifecycle]]
- [[_COMMUNITY_Persistent Data Manager|Persistent Data Manager]]
- [[_COMMUNITY_Vue Outline Commands|Vue Outline Commands]]
- [[_COMMUNITY_Outline Theme Colors|Outline Theme Colors]]
- [[_COMMUNITY_Inline Callouts Contract|Inline Callouts Contract]]
- [[_COMMUNITY_Changelog Feature History|Changelog Feature History]]
- [[_COMMUNITY_Canvas Navigation Demo|Canvas Navigation Demo]]
- [[_COMMUNITY_Auto Expand Demo|Auto Expand Demo]]
- [[_COMMUNITY_Drag Reorder Demo|Drag Reorder Demo]]
- [[_COMMUNITY_Markdown Render Demo|Markdown Render Demo]]
- [[_COMMUNITY_Hover Preview Demo|Hover Preview Demo]]
- [[_COMMUNITY_Default Level Demo|Default Level Demo]]
- [[_COMMUNITY_Level Switch Demo|Level Switch Demo]]
- [[_COMMUNITY_Publish Script|Publish Script]]
- [[_COMMUNITY_Version Bump Script|Version Bump Script]]
- [[_COMMUNITY_Root TypeScript Config|Root TypeScript Config]]
- [[_COMMUNITY_Vite Bundle Config|Vite Bundle Config]]

## God Nodes (most connected - your core abstractions)
1. `Nav` - 33 edges
2. `MarkDownNav` - 26 edges
3. `QuietOutline` - 25 edges
4. `Quiet Outline Plugin` - 18 edges
5. `compilerOptions` - 17 edges
6. `compilerOptions` - 16 edges
7. `CanvasNav` - 14 edges
8. `PdfNav` - 14 edges
9. `OutlineView` - 13 edges
10. `scripts` - 11 edges

## Surprising Connections (you probably didn't know these)
- `Markdown Render Support` --references--> `Markdown Render GIF Demo`  [EXTRACTED]
  README.md → public/markdown.gif
- `Level Switch Bar` --references--> `Level Switch Bar GIF Demo`  [EXTRACTED]
  README.md → public/switch.gif
- `Default Level` --references--> `Default Level GIF Demo`  [EXTRACTED]
  README.md → public/default-level.gif
- `Persist Markdown State 0.5.0` --semantically_similar_to--> `Remember Expand State`  [INFERRED] [semantically similar]
  CHANGELOG.md → README.md
- `Vite Build Migration 0.5.8` --semantically_similar_to--> `Vite Build Pipeline`  [INFERRED] [semantically similar]
  CHANGELOG.md → AGENTS.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Inline Callouts Integration Surfaces** — agents_inline_callouts, agents_heading_renderer, agents_inline_callout_parser, readme_markdown_render [EXTRACTED 1.00]
- **Multi-View Outline Navigation** — readme_canvas_nav, readme_kanban_nav, agents_navigators, readme_quiet_outline [INFERRED 0.85]
- **Release and Changelog Pipeline** — workflows_release, workflows_manual_release, workflows_changelog, workflows_plugin_artifacts [INFERRED 0.85]
- **Auto Expand Demo Flow** — public_auto_expand_gif, public_auto_expand_scroll_sync, public_auto_expand_locate_marker, public_auto_expand_quiet_pane [INFERRED 0.85]
- **Drag and Modify Note Flow** — public_drag_gif, public_drag_reorder_headings, public_drag_modify_note_structure, public_drag_drop_indicator [INFERRED 0.85]
- **Markdown Render Feature Set** — public_markdown_rich_labels, public_markdown_math_in_outline, public_markdown_code_in_outline, public_markdown_bold_italic [INFERRED 0.85]

## Communities (45 total, 8 thin omitted)

### Community 0 - "Navigator Base Classes"
Cohesion: 0.06
Nodes (7): DummyNav, Nav, getHeaders(), outlineItemToPdfHeading(), PdfHeading, PdfNav, traverseOutlineItems()

### Community 1 - "Canvas Type Definitions"
Cohesion: 0.06
Nodes (41): App, BBox, Canvas, CanvasComponent, CanvasEdge, CanvasEdgeExt, CanvasFileNode, CanvasGroupNode (+33 more)

### Community 2 - "Package Dependencies"
Cohesion: 0.05
Nodes (38): author, dependencies, @codemirror/view, html-to-text, marked, monkey-around, vue, description (+30 more)

### Community 3 - "Outline UI Controllers"
Cohesion: 0.07
Nodes (23): traverse(), EditorEvent, idxToKey(), Options, offset(), useOutlineExpand(), arrToTree(), getNode() (+15 more)

### Community 4 - "Markdown Kanban Nav"
Cohesion: 0.07
Nodes (19): createKnownNav(), createNav(), isKnownNav(), NavConstructor, NavigatorMap, NavigatorName, NAVIGATORS, NavigatorViewMap (+11 more)

### Community 5 - "Heading Link Updates"
Cohesion: 0.10
Nodes (23): AliasProtector, applyFileChanges(), encodeLinkText(), getFileExtension(), getFileName(), getFileNameWithoutExtension(), HeadingUpdater, isAliasProtector() (+15 more)

### Community 6 - "Canvas Navigator"
Cohesion: 0.08
Nodes (10): area(), cacheTitle, CanvasNav, canvasNodesToHeaders(), cmpArea(), enableVim(), insert(), isInside() (+2 more)

### Community 7 - "Markdown Icon Extensions"
Cohesion: 0.08
Nodes (14): props, Extension, formula, highlight, internal_link, loadMarkedExtensions(), remove_ref, tag (+6 more)

### Community 8 - "Settings Localization"
Cohesion: 0.13
Nodes (8): lang, localeMap, t(), SettingTab, ConfirmModal, ConfirmModalOptions, prependIconToButton(), resolveText()

### Community 9 - "Embed Markdown Nav"
Cohesion: 0.15
Nodes (8): editorScroll(), EmbedMarkdownFileNav, EmbedMarkdownTextNav, getHeader(), previewScroll(), setEphemeralState(), MarkdownHeading, calcModifies()

### Community 10 - "Search Inline Callouts"
Cohesion: 0.12
Nodes (15): mdToHtmlTextContent(), regexFilter(), simpleFilter(), getOrigin, htmlToText, applyColor(), backgroundColor(), calloutColor() (+7 more)

### Community 11 - "App TypeScript Config"
Cohesion: 0.10
Nodes (19): compilerOptions, allowJs, baseUrl, importHelpers, inlineSourceMap, inlineSources, isolatedModules, jsx (+11 more)

### Community 12 - "Search Feature Demos"
Cohesion: 0.15
Nodes (19): Search Match Highlighting, Markdown HTML Pierce Search, Cross-Syntax Search Screenshot, Rendered Heading Labels in Search, Hide Irrelevant Search Results, Hide Irrelevant GIF Demo, Live Outline Filtering, Outline Search Box (+11 more)

### Community 13 - "Node TypeScript Config"
Cohesion: 0.11
Nodes (18): compilerOptions, allowImportingTsExtensions, erasableSyntaxOnly, lib, module, moduleDetection, moduleResolution, noEmit (+10 more)

### Community 14 - "Changelog Generator"
Cohesion: 0.28
Nodes (14): buildChangelog(), env(), envBool(), envInt(), fetchAllReleases(), formatDateISOToYMD(), getMinHeadingLevel(), isFenceLine() (+6 more)

### Community 16 - "Heading Tree Store"
Cohesion: 0.20
Nodes (12): getChildren(), getParent(), getSiblings(), Heading, ModifyKeys, SupportedIcon, addOrRemoveOrModify(), AddOrRmDiff (+4 more)

### Community 17 - "Markdown Heading Edits"
Cohesion: 0.23
Nodes (11): Content, findSection(), findSectionIn(), modifyHeadingLevel(), moveHeading(), parseMarkdown(), parseMetaDataCache(), removeHeading() (+3 more)

### Community 19 - "Plugin Manifest"
Cohesion: 0.20
Nodes (9): author, authorUrl, description, fundingUrl, id, isDesktopOnly, minAppVersion, name (+1 more)

### Community 20 - "Line Ending Checker"
Cohesion: 0.49
Nodes (9): checkStaged(), fixFiles(), fixModified(), fixWorktree(), git(), hasCrlf(), isBinary(), splitNull() (+1 more)

### Community 21 - "Fork Architecture Docs"
Cohesion: 0.29
Nodes (7): Luke Fork Agent Guide, Plugin Entrypoint src/plugin.ts, Vite Build Pipeline, Vite Build Migration 0.5.8, Manual Release Workflow, Plugin Release Artifacts, Tag Release Workflow

### Community 22 - "README Feature Overview"
Cohesion: 0.28
Nodes (9): Buy Me a Coffee Funding, Chinese README, No Cross-Level Headings, Default Level, Hotkeys, Lazy-Rendering Jump Limitation, Level Switch Bar, Quiet Outline Plugin (+1 more)

### Community 23 - "Context Menu System"
Cohesion: 0.33
Nodes (7): danger(), MenuItemConfig, MenuItemHandler, normal(), parent(), separator(), setupMenu()

### Community 24 - "Quiet vs Core Outline"
Cohesion: 0.31
Nodes (9): Built-in Outline Auto Expand, Editing Distracts Outline Tree, Expand on Heading Edit, Core Outline Auto-Expand GIF, Quiet Outline Stability GIF, No Auto Expand on Edit, Stable Outline While Editing, Quiet vs Core Outline Contrast (+1 more)

### Community 25 - "Settings Enums Helpers"
Cohesion: 0.20
Nodes (8): AutoExpandMode, CanvasSortOrder, DEFAULT_SETTINGS, Direction, ModifierKey, QuietOutlineSettings, TextDirectionDecideBy, assertType()

### Community 28 - "Vue Outline Commands"
Cohesion: 0.22
Nodes (6): MarkdownStates, registerCommands(), LeafEphemeralState, store, debounceCb(), stringifyHeaders()

### Community 29 - "Outline Theme Colors"
Cohesion: 0.33
Nodes (4): cssColorToRgba(), getDefaultColor(), MakeRequired, ThemeOverrides

### Community 30 - "Inline Callouts Contract"
Cohesion: 0.33
Nodes (6): Heading Renderer Hook, Inline Callout Parser, Inline Callouts Compatibility, No Hard Runtime Dependency, Markdown Sanitization Contract, Markdown Render Support

### Community 31 - "Changelog Feature History"
Cohesion: 0.33
Nodes (6): Auto Update Heading Links, Per-Theme Heading Color, Changelog, Persist Markdown State 0.5.0, Remember Expand State, Generate Changelog Workflow

### Community 32 - "Canvas Navigation Demo"
Cohesion: 0.32
Nodes (8): Outline Navigators, Canvas Settings Tab, Jump to Canvas Card from Outline, Canvas Navigation GIF Demo, Canvas Group Hierarchy in Outline, Canvas Outline Tree, Navigation in Canvas, Navigation in Kanban

### Community 33 - "Auto Expand Demo"
Cohesion: 0.60
Nodes (5): Auto Expand GIF Demo, Current Heading Locate Marker, Quiet Outline Side Pane, Scroll-Synced Outline Expansion, Auto Expand and Collapse

### Community 34 - "Drag Reorder Demo"
Cohesion: 0.60
Nodes (5): Drop Target Indicator Line, Drag Reorder GIF Demo, Drag Modifies Note Structure, Drag Reorder Headings, Drag and Modify Note

### Community 35 - "Markdown Render Demo"
Cohesion: 0.70
Nodes (5): Bold Italic in Outline Labels, Inline Code in Outline, Markdown Render GIF Demo, Math Formulas in Outline, Rich Markdown Heading Labels

### Community 36 - "Hover Preview Demo"
Cohesion: 0.50
Nodes (5): Hover Preview GIF Demo, Heading Hover Preview Popover, Section Content in Popover, Preview Without Leaving Outline, Hover Preview

### Community 37 - "Default Level Demo"
Cohesion: 0.67
Nodes (4): Chinese Settings UI, Collapsed Outline Tree by Level, Default Level GIF Demo, Default Expand Level Setting

### Community 38 - "Level Switch Demo"
Cohesion: 0.83
Nodes (4): Bulk Expand Collapse by Level, Level Switch Bar GIF Demo, H1 to H6 Level Buttons, Heading Level Switch Bar

## Knowledge Gaps
- **175 isolated node(s):** `RenderMethodType`, `id`, `name`, `version`, `minAppVersion` (+170 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **8 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Nav` connect `Navigator Base Classes` to `Markdown Kanban Nav`, `Canvas Navigator`, `Embed Markdown Nav`, `Plugin Lifecycle Commands`, `Vue Outline Commands`?**
  _High betweenness centrality (0.094) - this node is a cross-community bridge._
- **Why does `MarkDownNav` connect `Markdown Kanban Nav` to `Navigator Base Classes`, `Markdown Heading Edits`, `Context Menu System`?**
  _High betweenness centrality (0.055) - this node is a cross-community bridge._
- **Why does `QuietOutline` connect `Plugin Lifecycle Commands` to `Navigator Base Classes`, `Settings Localization`, `Heading Tree Store`, `Settings Enums Helpers`, `Outline View Lifecycle`, `Persistent Data Manager`, `Vue Outline Commands`?**
  _High betweenness centrality (0.047) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Quiet Outline Plugin` (e.g. with `Luke Fork Agent Guide` and `Buy Me a Coffee Funding`) actually correct?**
  _`Quiet Outline Plugin` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `RenderMethodType`, `id`, `name` to the rest of the system?**
  _182 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Navigator Base Classes` be split into smaller, more focused modules?**
  _Cohesion score 0.06464646464646465 - nodes in this community are weakly interconnected._
- **Should `Canvas Type Definitions` be split into smaller, more focused modules?**
  _Cohesion score 0.05574912891986063 - nodes in this community are weakly interconnected._