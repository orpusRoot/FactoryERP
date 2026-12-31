# PRD: OnePillar — Offline Visual Whiteboard

Version 1.0 · December 31, 2026 · Status: Draft for approval · Owner: orpusRoot

## 1\. Summary

OnePillar is a Windows desktop application that delivers the Miro working experience on one computer, fully offline: an infinite canvas with sticky notes, diagrams, Kanban, timelines, documents, tables and presentations. All data stays on the local disk. OnePillar is a working name; the product uses its own branding, icons and templates.

## 2\. Problem, goals and non-goals

**Problem.** Miro is a cloud product. The owner needs the same visual workflow without an internet connection, an account, a subscription or board limits.

**Goals**

* G1: Every core workflow runs with networking disabled.
* G2: One board holds brainstorming, diagrams, planning and study notes together.
* G3: No work is lost after a crash or power cut beyond the last 2 seconds of edits.
* G4: Boards are portable as a single file and exportable to open formats.

**Non-goals**

* Real-time collaboration, accounts, permissions, SSO, guest sharing, video calls.
* Cloud integrations (Jira, Asana, Slack, Drive) and a public app marketplace.
* Mobile and web versions.
* AI features in version 1.x (planned as a later phase, section 10).

## 3\. User and use cases

One user, one Windows 10/11 PC, mouse and keyboard, optional pen tablet. Content is in Arabic and English.

|ID|Use case|Success looks like|
|-|-|-|
|UC1|Brainstorming|Capture 50 ideas by keyboard, cluster them, vote, rank|
|UC2|Technical diagrams|Flowchart, UML, ERD and architecture diagrams with connectors that stay attached|
|UC3|Project planning|Kanban board and timeline that share the same cards|
|UC4|Study and notes|Mind maps, documents, annotated PDFs, searchable across boards|

## 4\. Feature parity map

|Miro capability|OnePillar|Release|
|-|-|-|
|Infinite canvas, zoom, pan, minimap|Yes|R1|
|Sticky notes, text, shapes, pen, highlighter, eraser|Yes|R1|
|Connectors, frames, grouping, locking, layers|Yes|R1|
|Images and file attachments|Yes|R1|
|Flowchart, UML, ERD, BPMN shape libraries; auto-layout; Mermaid import|Yes|R2|
|Mind maps|Yes|R2|
|Kanban, cards, tables, timeline/Gantt|Yes|R3|
|Documents, PDF import and annotation, comments (personal notes)|Yes|R4|
|Templates, presentation mode, slides|Yes|R4|
|Timer, dot voting, estimation|Yes, single-user|R4|
|Wireframe kit and clickable prototypes|Yes|R5|
|Screen and voice walkthroughs (Talktrack equivalent)|Yes, recorded locally|R5|
|AI generation, clustering, summaries|Local model|R6|
|Private mode, live cursors, collaboration, cloud integrations|Excluded: need other users or servers|—|

## 5\. Functional requirements

Priority: **P0** blocks the release, **P1** ships in the release unless it threatens quality, **P2** is optional.

### 5.1 Workspace and files

|ID|Requirement|P|
|-|-|-|
|WS-1|Dashboard with create, rename, duplicate, delete, folders, tags, favorites, thumbnails|P0|
|WS-2|Autosave within 2 seconds of any change|P0|
|WS-3|Deleted boards go to Trash and are restorable for 30 days|P0|
|WS-4|Version history: automatic snapshots and named versions, with restore|P0|
|WS-5|Export and import a board as one `.lboard` file including assets|P0|
|WS-6|Export selection, frame or board to PNG, SVG and PDF|P0|
|WS-7|Full-text search across all boards, Arabic and English|P1|
|WS-8|Scheduled backup to a folder the user chooses|P1|

### 5.2 Canvas and editing

|ID|Requirement|P|
|-|-|-|
|CV-1|Zoom 5%–400%, pan, zoom to fit, zoom to selection, minimap|P0|
|CV-2|Multi-select, move, resize, rotate, align, distribute, snap, grid|P0|
|CV-3|Undo and redo of at least 200 steps per session|P0|
|CV-4|Copy and paste inside and between boards; paste images and text from Windows|P0|
|CV-5|Group, lock, bring forward, send back|P0|
|CV-6|Correct RTL rendering and editing for Arabic and mixed text|P0|
|CV-7|Light and dark themes|P1|
|CV-8|Command palette and configurable shortcuts|P1|

### 5.3 Objects and brainstorming

|ID|Requirement|P|
|-|-|-|
|OB-1|Sticky notes with colors, auto-fit text; `Tab` creates the next note|P0|
|OB-2|Shapes, text blocks, pen with pressure, highlighter, eraser|P0|
|OB-3|Frames with titles, order list and navigation|P0|
|OB-4|Bulk paste: each line becomes one sticky note|P1|
|OB-5|Cluster by color or tag; dot voting with ranked results; timer|P1|

### 5.4 Diagrams and mind maps

|ID|Requirement|P|
|-|-|-|
|DG-1|Straight, elbow and curved connectors bound to anchors; they follow moved objects|P0|
|DG-2|Arrowhead styles, connector labels, line styles|P0|
|DG-3|Flowchart, UML, ERD and BPMN libraries with search|P0|
|DG-4|Mind map with keyboard child and sibling creation, collapse, auto-layout|P0|
|DG-5|Auto-layout of a selection (tree, layered)|P1|
|DG-6|Mermaid text to editable objects for flowcharts; other diagram types render as images|P1|

### 5.5 Planning

|ID|Requirement|P|
|-|-|-|
|PL-1|Cards with title, description, status, due date, tags, checklist, priority|P0|
|PL-2|Kanban with custom columns, drag and drop, WIP limits|P0|
|PL-3|Table with typed columns, sort, filter, group|P0|
|PL-4|Timeline with day, week and month scales and dependencies|P1|
|PL-5|Kanban, table and timeline are views of the same records: one edit updates all|P0|
|PL-6|CSV import and export|P1|

### 5.6 Documents, study and presentation

|ID|Requirement|P|
|-|-|-|
|DS-1|Rich-text document object: headings, lists, tables, code blocks, links|P0|
|DS-2|Import PDF pages onto the canvas; highlight and annotate|P0|
|DS-3|Links between objects, frames and boards|P1|
|DS-4|Comment pins with resolve state|P1|
|DS-5|Presentation mode that steps through frames|P0|
|DS-6|Built-in templates (retro, SWOT, Kanban, mind map, study sheet) and save-as-template|P1|

## 6\. Acceptance criteria for critical flows

* **Offline:** with all network adapters disabled, a fresh install creates, edits, exports and reopens a board. A network monitor records zero outbound requests.
* **Crash safety:** kill the process during continuous editing; on restart the board opens and loses at most 2 seconds of work.
* **Portability:** export a board containing every object type, import it on a clean install, and get identical content and assets.
* **Connectors:** move, resize and group connected shapes; no connector detaches.
* **Arabic:** typing mixed Arabic and English in a sticky note, document and table keeps correct order in the editor and in PNG and PDF export.

## 7\. Non-functional requirements

|Area|Target|
|-|-|
|Startup|Under 3 seconds to dashboard on an SSD|
|Canvas|60 fps pan and zoom at 1,000 objects; at least 30 fps at 5,000|
|Board open|Under 2 seconds for 5,000 objects|
|Memory|Under 1 GB for a 5,000-object board|
|Privacy|No telemetry, no remote fonts, scripts or update calls|
|Security|Renderer sandboxed, context isolation on, imported files validated, no script execution from imports|
|Accessibility|Full keyboard operation of main actions, visible focus, WCAG AA contrast|

Performance figures are targets, verified in milestone M0 on the owner’s PC.

## 8\. Technical architecture

|Layer|Decision|Reason|
|-|-|-|
|Shell|Electron|One language (TypeScript), consistent rendering, mature Windows installer|
|UI|React, TypeScript, Vite|Fast development, large ecosystem|
|Canvas|React Flow (xyflow), MIT|Viewport, nodes and connectors built in; documents, tables and cards are normal React components|
|Ink|perfect-freehand, MIT|Natural pen strokes|
|Rich text|Tiptap open-source core, MIT|Extensible editor with RTL support to be verified in M0|
|Layout and diagrams|elkjs, Mermaid|Auto-layout and text-to-diagram|
|Storage|SQLite plus an assets folder|Transactions give crash safety; FTS5 gives search|
|PDF|PDF.js|Local PDF rendering|

**Rejected alternatives.** The tldraw SDK requires a license key for production use. Excalidraw is MIT licensed, but it is a finished drawing editor, and this product needs deep custom objects (tables, documents, shared records).

**Processes.** The Electron main process owns the database and file system. The renderer reaches them only through a typed, allow-listed IPC bridge.

**Data model**

|Entity|Key fields|
|-|-|
|Board|id, title, folder, tags, createdAt, updatedAt|
|Item|id, boardId, type, x, y, width, height, rotation, z, parentId, style, content|
|Connector|id, boardId, sourceItem, sourceAnchor, targetItem, targetAnchor, style, label|
|Record|id, boardId, fields (backs cards, table rows, timeline bars)|
|Asset|id, hash, mimeType, path, size|
|Snapshot|id, boardId, createdAt, name, data|

Every schema change ships with a migration and an automatic pre-migration backup.

## 9\. UX

Layout: dashboard, then board view with a left tool rail, top bar (board name, undo, export, present), contextual toolbar above the selection, and minimap with zoom controls bottom right.

Default shortcuts: `V` select, `H` pan, `N` sticky note, `S` shape, `T` text, `P` pen, `L` connector, `F` frame, `Ctrl+K` command palette, `Ctrl+Z` undo, `Space`+drag pan.

## 10\. Delivery plan

Each milestone ends with a usable build. The next one starts only after its exit criteria pass.

|Milestone|Scope|Exit criteria|
|-|-|-|
|M0 Prototype|Canvas with 5,000 nodes, Arabic editing, SQLite autosave|Section 7 canvas targets met, or canvas technology changed|
|R1 Core board|Workspace, canvas, basic objects, export|Offline, crash and portability tests pass|
|R2 Diagrams|Libraries, connectors, mind maps, Mermaid|Connector test passes|
|R3 Planning|Records, Kanban, table, timeline|One record edit updates all views|
|R4 Study and facilitation|Documents, PDF, presentation, templates, voting, timer|UC1 and UC4 completed end to end|
|R5 Prototyping|Wireframes, clickable links, local recording|Prototype plays offline|
|R6 AI (later)|Optional local model through Ollama: generate, cluster, summarize|App works fully with AI disabled|

Dependencies: M0 gates everything. R1 defines the data model that every later release uses, so it must be stable before R2 starts.

## 11\. Testing

* Unit tests for the data model, geometry and migrations.
* End-to-end tests with Playwright for the flows in section 6.
* Performance benchmark with generated boards of 1,000 and 5,000 objects, run before each release.
* Manual Arabic and RTL checklist per release.
* Development commands run from Windows CMD.

## 12\. Risks

|Risk|Impact|Response|
|-|-|-|
|DOM rendering slows on large boards|High|Test in M0; render only visible items; simplify items at low zoom|
|Full parity is very large for one builder|High|Ship by release; R1 alone is already usable|
|Arabic breaks in SVG or PDF export|Medium|Test in M0; embed local fonts|
|Database corruption or disk failure|High|Transactions, snapshots, scheduled external backup|
|Library license changes|Low|Pin versions; review licenses before upgrades|

## 13\. Definition of done (per release)

All P0 requirements pass, no open data-loss defects, section 6 tests that apply to the release pass offline, performance benchmark recorded, and a Windows installer produced.

