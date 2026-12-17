# Synapsenraum (1.10)

The approved Synapsenraum replaces the fixed galaxy visual on KnowledgeFlow's home. A charcoal canvas fills the workspace, with a small daily welcome/thought and eight quiet navigation tiles at the left. Daily tasks and statistics remain in their workspaces; New task remains a Board action. Narrow panes stack the navigation above the graph.

## Move the entire model

- **Drehen / Rotate**: drag to orbit the real x/y/z network. Arrow keys also orbit. Orientation has no old ±1.5-radian pitch clamp.
- **Verschieben / Pan**: drag or use arrows to move the whole network. Shift-drag, right-button drag, middle-button drag and Shift + arrows also pan. The camera translates every projected point equally; it is not tethered to a central object or bounded to its initial screen position.
- Wheel, +/− and two-finger pinch zoom. A two-finger gesture also pans by the finger centroid. Pointer cancellation/capture loss prevents a stale drag from continuing.
- Click/tap selects; double-click/tap opens the existing owned note. Selection highlights real adjacent links without changing camera position.
- **Zentrieren / Fit view** explicitly fits the scene. **Hier fokussieren / Focus here** explicitly sets the selected note as the orbit target. They are the user actions that realign the camera after first display.
- Escape clears selection; Enter opens a selected note. Use **Netz erkunden → Notiz auswählen** and the details panel when targeting a small point is inconvenient.

Selection, search, source/orphan/type filters, neighborhood depth, routine redraws, resizing and navigating to another workspace do not automatically recenter the model. Positions are computed against the cached base graph; filtering does not invent a new spatial layout. Changed data can therefore leave a few new points outside the chosen view until the user explicitly fits it.

The camera is retained in the current view instance across navigation, not saved to Markdown or plugin settings. New view instances/plugin restarts initialize a new camera. No source/user metadata migration is performed.

## What colors and edges mean

| Color | Explicit note kind |
| --- | --- |
| Pastel blue | Knowledge page |
| Dusty rose | Meeting |
| Sage | Case |
| Apricot | Source snapshot |
| Lavender | Decision |

Text labels, note details and the legend provide non-color context. These colors do not assert topic inference, truth or priority; task status/priority behavior is unchanged. Node size reflects visible connection degree with a bounded display size.

Only actual related IDs, exact source-revision references and unambiguous Wikilinks create edges. Same project/tag/kind alone creates no link. No decorative stars, core, particles masquerading as notes or synthetic production records are included. Real note counts determine how dense the graph looks; a small corpus is intentionally sparse.

The existing limits remain: up to 500 base nodes and 240 visible nodes, most connected first, with omitted counts disclosed. Search/neighborhood filters operate on that bounded base, not every unrelated vault note.

## Rendering and failure behavior

Native WebGL renders the real 3D positions using local shaders and the same perspective transform used for picking/labels. No external renderer package or network resource is loaded. A CPU perspective renderer uses the same x/y/z model when WebGL is unavailable. If no graphics backend works, the accessible selector and details still open notes. Context interruption preserves the camera and keeps selection available.

A deterministic force layout runs when base topology changes. Bounded integration/final radial normalization avoid artificial Cartesian clipping walls. Frames are requested on input/resize/data changes, not through perpetual rotation or running physics. Leaving the graph cancels pending frames/timers, disconnects observers/listeners and releases GPU buffers, shaders, programs and the old context.

Browser acceptance and automated fixtures cover these behaviors with synthetic data. Native Obsidian/mobile/driver coverage and unbounded-vault frame rates are not claimed. The graph is read-only and never calls an AI provider.

## Delivery boundary

Only the independent KnowledgeFlow repository/release changes. No existing TaskFlow repository, Obsidian vault, plugin installation or settings are modified by this delivery.


## Parent-folder point network (1.25)

This supersedes the former note-type palette and degree-based node sizes. Actual top-level vault folders define parent categories. For example, `Arbeit/Projekt/Notiz.md` and `Arbeit/Referenzen/Quelle.md` inherit exactly the same Arbeit color; `Lernen/...` has its own color. Folder scope comes from the actual stored vault path, not an imported file's former external path. Within the present owned-knowledge graph, documents under `KnowledgeFlow/Wissen/...` therefore share the parent KnowledgeFlow. Existing source/inbox publication gates remain unchanged; the redesign does not automatically import arbitrary files or move notes into new folders.

A validated `settings.graphCategories` registry of version 2 stores mode `top-folder` and category entries containing the exact normalized top folder, stable ID, name and unique hex RGB. New parents use an unused reference color; after the seven reference hues, distinct nearby shades are allocated without recycling another parent's RGB. Existing entries remain reserved when parents disappear, so adding earlier-sorting parents or reopening a vault does not recolor existing categories. Invalid registries remain visible and are not silently reset. Root-level documents without a folder cannot invent a parent; any such unresolved eligible record is visibly diagnostic grey. Existing explicit version-1 mappings remain supported for reviewed configurations.

Registry persistence uses the existing serialized settings update, preserves unrelated settings and checks the previous registry before replacing it. No document body or frontmatter changes. The first seven parent colors use gold, green, turquoise, blue, pink, coral and violet; these refer to actual parent identities, never inferred note kinds. All descendants retain their parent's color during selection, hovering, filters and navigation. A thin same-color outline identifies a selected ordinary-sized point.

The point model remains genuinely three-dimensional. No orbits, galaxy textures, decorative stars or invented document nodes/edges. Deterministic seeded folder centers influence the existing force layout; full-model pan is unrestricted, with rotation, wheel/buttons/pinch zoom, keyboard access and camera persistence. Small real corpora remain sparse. A synthetic fixture can demonstrate multiple parents without adding fake production notes.

Local browser preview and two loopback test cases require technical local-network permission. Where unavailable, record that limitation explicitly and distinguish CI and native production checks from an isolated browser rendering check. No claim of production-scale driver performance or mobile certification.

## Dauerhaft sichtbare Verbindungen (1.25.3)

Alle tatsächlichen Verbindungen zwischen den aktuell sichtbaren Notizen bleiben auch ohne Hover sichtbar. Beim Überfahren oder Auswählen werden zugehörige Linien weiterhin hervorgehoben; die übrigen Linien behalten ihre Grundsichtbarkeit. Das gilt für WebGL und die perspektivische Canvas-Ersatzdarstellung. Filter können weiterhin Notizen und deren Verbindungen ausblenden. Es werden keine zusätzlichen Beziehungen erzeugt.

## Kategorien und geprüfte Inhalte (1.27)

Zusätzlich zu echten Dokumentpunkten gibt es nun ausdrücklich autorisierte Kategoriepunkte für tatsächlich dargestellte übergeordnete Ordner. Gestrichelte Mitgliedschaftslinien sind eine eigene Strukturebene; durchgezogene Inhaltslinien benötigen vorhandene Links oder eine separate Nutzerfreigabe. Kategorien sind keine Wissensnotizen und haben getrennte Zähler. Vorschläge und Freigaben: [GRAPH-CONNECTIONS.md](GRAPH-CONNECTIONS.md).
