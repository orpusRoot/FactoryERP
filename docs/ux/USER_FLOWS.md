# User Flows — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Flow Format

Each flow includes:
- **Trigger**: Entry point
- **Preconditions**: Required state
- **Happy Path**: Primary success steps
- **Alternatives**: Variations
- **Errors**: Failure handling
- **Postconditions**: End state
- **Requirements**: Linked requirement IDs

---

## FLOW-01: First Launch & Board Creation

**Trigger**: User launches OnePillar for first time
**Preconditions**: No existing data, clean install

### Happy Path
1. App starts → Splash (1-2s) → Dashboard empty state
2. User clicks "Create Board" or presses `Ctrl+N`
3. Dialog: Enter title "My First Board", select folder (optional)
4. Click "Create" → Board Workspace opens
5. Canvas ready, tool rail visible, "Press N for sticky" toast
6. User presses `N` → Sticky note at viewport center
7. Types "Welcome to OnePillar" → Auto-fits width
8. Presses `Tab` → New sticky to right
9. Creates 3 more notes, arranges with mouse
10. Autosave indicator: "Saved just now"
11. Closes app → Reopens → Board restored with notes

### Alternatives
- **A1**: Import `.lboard` file instead of creating new
- **A2**: Create folder first, then board inside folder
- **A3**: Use template from gallery (Retrospective, Kanban, etc.)

### Errors
- **E1**: Disk full on create → Toast "Insufficient space", offer different location
- **E2**: DB locked → Retry with backoff, show "Preparing..."
- **E3**: Corrupt DB on restart → Offer restore from snapshot/backup

### Postconditions
- Board created, persisted, recoverable
- User understands basic create/edit/save cycle

### Requirements
WS-1, WS-2, WS-3, WS-5, OB-1, CV-1, CV-2, CV-3, NF-1, NF-9

---

## FLOW-02: Brainstorming Session (UC1)

**Trigger**: User wants to capture and organize ideas
**Preconditions**: Board open

### Happy Path
1. Press `N` → Sticky at viewport center
2. Type idea → Auto-expands width
3. Press `Tab` → New note to right (flow: right→down at edge)
4. Repeat for 50 ideas rapidly (keyboard-only)
5. Press `V` → Select tool
4. Marquee drag select related notes
5. Right-click → "Group" (`Ctrl+G`)
6. Name group "User Authentication"
7. Repeat for other clusters
8. Click voting icon in toolbar → Dot voting mode
9. Click notes to vote (max 5 votes config)
10. Click "Show Results" → Notes sorted by votes, rank badges
11. Start timer (15 min) → Countdown visible
12. Timer ends → Sound + notification
13. Export board as PNG for sharing

### Alternatives
- **A1**: Bulk paste from browser → `Ctrl+V` → Each line = note (OB-4)
- **A2**: Pen tool (`P`) for handwritten ideas (OB-2)
- **A3**: Mind map instead (DG-4): Central topic → `Tab` children → `Enter` siblings

### Errors
- **E1**: Accidental delete → `Ctrl+Z` undo (CV-3)
- **E2**: Crash during session → Reopen → Autosave restored (≤2s loss)
- **E3**: Voting limit reached → Toast "No votes remaining"

### Postconditions
- Ideas captured, clustered, voted, timed
- Exportable artifact created

### Requirements
OB-1, OB-4, OB-5, CV-1, CV-2, CV-3, CV-4, CV-5, WS-2, WS-6, NF-2, NF-9

---

## FLOW-03: Technical Diagram Creation (UC2)

**Trigger**: User needs architecture diagram with connectors
**Preconditions**: Board open

### Happy Path
1. Press `S` → Shape palette opens
2. Search "AWS" → Drag EC2, RDS, S3 shapes
3. Press `L` → Connector tool
4. Click EC2 right anchor → Drag to RDS left anchor → Release
5. Connector created (elbow, follows objects)
6. Repeat: EC2 → S3, add label "static assets"
7. Change connector to curved, add arrowhead
8. Select all → Align horizontally → Distribute
9. Press `F` → Frame around diagram, title "Data Layer"
10. Press `T` → Text block for legend
11. Right-click frame → "Export as SVG"

### Alternatives
- **A1**: Import Mermaid (DG-6): Paste flowchart code → Native shapes + connectors
- **A2**: UML library (DG-3): Class diagram with inheritance
- **A3**: Auto-layout (DG-5): Select all → "Tree Layout" → Arranged
- **A4**: Mind map (DG-4): Central "System" → `Tab` services → `Enter` components

### Errors
- **E1**: Connector detaches → Undo or reconnect manually
- **E2**: Wrong anchor → Drag connector handle to different anchor
- **E3**: Overlapping connectors → Use waypoints or curved type
- **E4**: Performance lag at 100+ connectors → M0 validates 5k objects

### Postconditions
- Diagram complete, connectors stable, exportable

### Requirements
DG-1, DG-2, DG-3, DG-5, DG-6, OB-2, OB-3, CV-1, CV-2, CV-5, NF-2

---

## FLOW-04: Project Planning with Kanban + Timeline (UC3)

**Trigger**: User plans a sprint/project
**Preconditions**: Board open

### Happy Path
1. `Ctrl+K` → "New Card" or toolbar card icon
2. Card modal: Title "User login", Description, Due date, Tags, Priority
3. Card appears in Kanban "Backlog" column
4. Create 10 more cards across columns (Backlog→Ready→In Progress→Done)
5. Set WIP limit on "In Progress" = 3
6. Drag card Ready→In Progress (WIP indicator updates)
7. Click "Table" tab (top)
8. Table shows same 11 cards: Title, Status, Due, Priority, Tags
9. Sort by Due Date → Filter: Priority = High
10. Inline edit due date in Table → Kanban updates instantly
11. Click "Timeline" tab
12. Bars show start→due dates, drag to adjust
13. Drag from "API Design" bar to "Frontend" bar → Dependency
14. Dependency line appears, critical path highlighted
14. Export to CSV for stakeholder report

### Alternatives
- **A1**: Create cards directly in Table (inline add row)
- **A2**: Import from CSV (PL-6): Map columns → Cards created
- **A3**: Swimlanes by tag (P2): Group Kanban by "Frontend"/"Backend"

### Errors
- **E1**: Circular dependency → Blocked, toast "Creates cycle", undo offered
- **E2**: Edit conflict (two views) → Last-write-wins + toast
- **E3**: Data loss → Autosave + version history

### Postconditions
- Project planned, views synchronized, exportable

### Requirements
PL-1, PL-2, PL-3, PL-4, PL-5, PL-6, CV-3, WS-2, WS-4, WS-7

---

## FLOW-05: Study Session with Documents & PDFs (UC4)

**Trigger**: User studies topic with mixed materials
**Preconditions**: Board open

### Happy Path
1. Create board "React Learning"
2. Mind map (DG-4): Central "React" → `Tab` Hooks, Components, State
3. Drag "react-docs.pdf" → Pages as image objects
4. Open page 3, Highlighter (`P`→highlighter) on key concepts
5. Add text note on PDF: "Important: useCallback vs useMemo"
6. `Ctrl+K` → "New Document" → Write study notes (headings, code, checklist)
7. Link document to mind map node "Hooks" (DS-3)
8. Add comment pin on PDF page: "Review before exam" (DS-4)
9. Search "useCallback" → Finds in document, PDF text, mind map
10. Enter Presentation mode (DS-5): Frames = slides
11. Step through: Mind map → PDF highlights → Document notes
12. Export board as `.lboard` for backup
13. Export study guide as PDF (all frames)

### Alternatives
- **A1**: Template "Study Sheet" (DS-6) pre-structured
- **A2**: Annotate PDF with shapes/arrows (OB-2)
- **A3**: Flashcards as sticky notes (OB-1) front/back convention

### Errors
- **E1**: PDF too large → Lazy page rendering, progress indicator
- **E2**: Annotation lost → Comments + annotations in version history
- **E3**: Search misses Arabic → Arabic tokenizer in FTS5

### Postconditions
- Study materials organized, annotated, searchable, presentable

### Requirements
DS-1, DS-2, DS-3, DS-4, DS-5, DS-6, DG-4, OB-1, CV-6, WS-2, WS-4, WS-5, WS-6, WS-7, NF-2

---

## FLOW-06: Board Portability & Recovery

**Trigger**: User moves board to another machine / recovers from crash
**Preconditions**: Board exists with content

### Happy Path A: Export/Import
1. Machine A: Dashboard → Board menu → "Export .lboard"
2. Save to USB/network drive
3. Machine B (clean install): Dashboard → "Import .lboard"
4. Select file → Import progress → Board appears with thumbnail
5. Open board → All objects, connectors, records, assets identical
6. Verify: Sticky notes, diagrams, Kanban cards, documents, PDFs
7. Edit on Machine B → Autosave works

### Happy Path B: Crash Recovery
1. Editing continuously (typing, moving, connecting)
2. Power cut / kill process / crash
3. Restart app → Dashboard shows board
4. Open board → State restored
5. Verify: Last 2 seconds may be lost, earlier work intact
6. Version history shows auto-snapshot before crash

### Alternatives
- **A1**: Scheduled backup (WS-8) → Restore from backup folder
- **A2**: Version history (WS-4) → Restore named version "Before refactor"

### Errors
- **E1**: Import fails checksum → Toast "File corrupted", offer re-download
- **E2**: Version mismatch → Auto-migration v1→v2
- **E3**: Missing assets → Assets embedded or referenced by hash
- **E4**: DB corruption → WAL + snapshots → Recover from latest snapshot

### Postconditions
- Board portable, recoverable, data integrity verified

### Requirements
WS-2, WS-3, WS-4, WS-5, WS-8, NF-9, NF-10

---

## FLOW-07: Arabic Content Creation (CV-6)

**Trigger**: User writes mixed Arabic/English content
**Preconditions**: Board open

### Happy Path
1. Press `N` → Sticky note
2. Type Arabic: "مرحبا بالعالم" → Renders correctly, shaped
3. Type English: "Hello World" → LTR
4. Mix: "مرحبا Hello عالم" → Visual order correct per UAX#9
5. Cursor moves logically (arrow keys by character, not visual)
6. Selection highlights logical range
7. Create Document (`Ctrl+K` → "New Document") → Arabic paragraphs RTL, English LTR
8. Table cell (PL-3) → Mixed text correct
9. Export to PNG → Visual order preserved
10. Export to PDF → Text selectable, correct direction

### Alternatives
- **A1**: Pen tool (`P`) with Arabic handwriting (pressure sensitive)
- **A2**: PDF import with Arabic text → Searchable (PDF.js text layer)
- **A3**: Mermaid flowchart with Arabic node labels (DG-6)

### Errors
- **E1**: Font missing glyph → Fallback to bundled Noto Sans Arabic
- **E2**: Export breaks RTL → Embed fonts in SVG/PDF, test in M0
- **E3**: Punctuation misplaced → BiDi algorithm handles parentheses, numbers

### Postconditions
- Arabic content correct in editor and all exports

### Requirements
CV-6, OB-1, DS-1, DS-2, DG-6, PL-3, WS-6, WS-7, NF-7

---

## FLOW-08: Keyboard-Only Operation (Accessibility)

**Trigger**: User operates entirely by keyboard
**Preconditions**: App launched

### Happy Path
1. Launch → Dashboard focused
2. `Tab`/`Shift+Tab` navigate: Board list, folders, toolbar
3. `Enter` on board → Opens Board Workspace
4. `V` Select, Arrow keys move selection
5. `N` Sticky, `S` Shape, `T` Text, `P` Pen, `L` Connector, `F` Frame
6. `Ctrl+K` Command palette → Search "export" → `Enter` → PNG export
7. `Ctrl+Z` Undo, `Ctrl+Y` Redo
8. `Space`+drag (mouse) or Arrow keys pan canvas
9. `+`/`-` Zoom, `0` Zoom to fit
10. All dialogs: `Tab` order logical, `Esc` closes, `Enter` confirms

### Alternatives
- **A1**: High contrast mode (Windows) → UI adapts
- **A2**: Reduced motion (Windows) → Animations disabled
- **A3**: Screen reader: ARIA labels, live regions for toasts

### Errors
- **E1**: Focus lost → `Ctrl+K` always opens command palette as escape hatch
- **E2**: Keyboard trap → `Esc` always exits modal/tool
- **E3**: Missing shortcut → Command palette shows all commands

### Postconditions
- Full app operable without mouse

### Requirements
CV-8, NF-7, CV-1, CV-2, CV-3, CV-4, CV-5, WS-1, WS-6

---

## FLOW-09: Template Usage & Creation

**Trigger**: User wants to start from template or save as template
**Preconditions**: Board open or dashboard

### Happy Path A: Use Template
1. Dashboard → "New Board" → Template Gallery opens
2. Browse: Retrospective, SWOT, Kanban, Mind Map, Study Sheet
3. Hover → Preview thumbnail
4. Click "Use" → New board with template content
5. Edit, save as own board

### Happy Path B: Save as Template
1. Board Workspace → Board Menu → "Save as Template"
2. Dialog: Name "Sprint Retrospective", Description, Category
3. Select content: All / Current Frame / Selection
4. Click "Save" → Appears in Template Gallery under "Custom"

### Alternatives
- **A1**: Built-in templates read-only, custom templates editable
- **A2**: Template includes: Objects, Styles, Frames, Records, Kanban config

### Errors
- **E1**: Template export fails → Toast, retry
- **E2**: Template import version mismatch → Auto-migrate

### Requirements
DS-6, WS-1, WS-5, OB-3, PL-1

---

## FLOW-10: Presentation Mode

**Trigger**: User presents board as slides
**Preconditions**: Board with frames

### Happy Path
1. Board has 5 frames in Frames Panel order
2. Click "Present" in Top Bar or press `Ctrl+Shift+P`
3. Full-screen: Frame 1 fills screen
4. Navigate: `→`/`Space`/`Click` = Next, `←` = Previous
5. `Esc` exits presentation
6. Laser pointer: Hold `L` + mouse → Red dot
7. Auto-hide UI after 3s idle
8. Works offline

### Alternatives
- **A1**: Presenter notes (P2): Notes panel visible to presenter only
- **A2**: Auto-advance timer (P2): Slides advance after set time

### Errors
- **E1**: No frames → Toast "Add frames to create presentation"
- **E2**: Exit fullscreen fails → `Esc` always works

### Requirements
DS-5, OB-3, CV-1, NF-5

---

## Flow Coverage Matrix

| Flow | UC1 | UC2 | UC3 | UC4 | Critical Flows |
|---|---|---|---|---|---|
| FLOW-01 First Launch | | | | | Offline, Portability |
| FLOW-02 Brainstorming | ● | | | | Crash Safety |
| FLOW-03 Technical Diagrams | | ● | | | Connectors |
| FLOW-04 Kanban+Timeline | | | ● | | Shared Records |
| FLOW-05 Study+PDF | | | | ● | Arabic Export |
| FLOW-06 Portability/Recovery | | | | | Offline, Crash, Portability |
| FLOW-07 Arabic Content | | | | | Arabic RTL |
| FLOW-08 Keyboard Only | | | | | Accessibility |
| FLOW-09 Templates | | | | | - |
| FLOW-10 Presentation | | | | | - |

---

## Edge Case Flows

| Scenario | Handling |
|---|---|
| App update available | Notification on dashboard, user downloads installer |
| Disk full during autosave | Toast, pause autosave, resume when space freed |
| Asset file deleted externally | Ref count mismatch → GC detects, shows broken image placeholder |
| Concurrent board open (two windows) | Second window read-only, sync via IPC broadcast |
| Massive board (10k objects) | Virtualization + LOD, warning toast "Performance may degrade" |
| Import .lboard v2 into v1 app | Block with "Update app required" |
| Network drive disconnect during backup | Retry 3x, then fail with toast, resume on reconnect |
| Pen device disconnected mid-stroke | Stroke completes on mouse-up, pressure defaults to 1.0 |

---

## Acceptance Test Mapping

| Critical Flow (PRD §6) | Flow | Test Type |
|---|---|---|
| Offline operation | FLOW-01, FLOW-06 | E2E (network disabled) |
| Crash safety | FLOW-06 | Chaos (kill process) |
| Portability | FLOW-06 | Integration (export→import) |
| Connectors stay attached | FLOW-03 | E2E (move/resize/group) |
| Arabic RTL in export | FLOW-07 | Visual regression (PNG/PDF) |