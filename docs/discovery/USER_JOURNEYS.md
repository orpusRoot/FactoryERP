# User Journeys — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Journey Format

Each journey covers:
- **Trigger**: What starts the journey
- **Happy Path**: Primary success flow
- **Alternative Paths**: Variations, edge cases
- **Error/Recovery**: Failure modes and recovery
- **Requirements**: Linked requirement IDs
- **Milestone**: Where implemented

---

## J1: First Launch & Board Creation

**Trigger**: User launches OnePillar for the first time

### Happy Path
1. App starts → shows empty Dashboard (no boards)
2. User clicks "New Board" or presses `Ctrl+N`
3. Dialog: enter board title, optional folder
4. Board created → opens in Board View
5. Canvas ready with default tools visible
6. User creates first sticky note (`N` key)
7. Types "Welcome to OnePillar" → auto-fits
8. Presses `Tab` → new sticky note to the right
9. Creates 3 more notes, arranges them
10. Clicks "Save" indicator (autosave) → shows "Saved just now"
11. Closes app → reopens → board restored with notes

### Alternative Paths
- User imports `.lboard` file instead of creating new
- User creates folder first, then board inside folder
- User uses template from gallery (Retrospective, Kanban, etc.)

### Error/Recovery
- **Disk full on create**: Toast "Insufficient space", offer to choose different location
- **DB locked**: Retry with exponential backoff, show "Preparing..."
- **Corrupt DB on restart**: Offer restore from latest snapshot/backup

### Requirements
WS-1, WS-2, WS-3, WS-5, OB-1, CV-1, CV-2, CV-3, NF-1, NF-9

### Milestone
R1 (M0 validates canvas + autosave)

---

## J2: Brainstorming Session (UC1)

**Trigger**: User wants to capture and organize ideas

### Happy Path
1. Open existing board or create new
2. Press `N` → sticky note appears at viewport center
3. Type idea → note auto-expands width
4. Press `Tab` → new note to right (flow: right → down when edge)
5. Repeat for 50 ideas rapidly (keyboard-only)
6. Switch to Select tool (`V`)
7. Marquee select related notes
8. Right-click → "Group" (`Ctrl+G`)
9. Name group "User Authentication"
10. Repeat for other clusters
11. Enable dot voting (toolbar → voting icon)
12. Click notes to vote (max 5 votes per session)
13. Click "Show Results" → notes sorted by votes, rank badges
14. Start timer (15 min) → countdown visible
15. Timer ends → sound + notification
16. Export board as PNG for sharing

### Alternative Paths
- Bulk paste: copy list from browser → `Ctrl+V` → each line = note (OB-4)
- Use pen tool (`P`) for handwritten ideas (OB-2)
- Create mind map instead (DG-4): central topic → `Tab` children → `Enter` siblings

### Error/Recovery
- **Accidental delete**: `Ctrl+Z` undo (CV-3)
- **Lost notes after crash**: Reopen → autosave restored (≤2s loss) (WS-2, NF-9)
- **Voting limit reached**: Toast "No votes remaining"

### Requirements
OB-1, OB-4, OB-5, CV-1, CV-2, CV-3, CV-4, CV-5, WS-2, WS-6, NF-2, NF-9

### Milestone
R1 (core), R4 (voting/timer)

---

## J3: Technical Diagram Creation (UC2)

**Trigger**: User needs to draw architecture diagram with connectors

### Happy Path
1. Open board, press `S` → shape palette opens
2. Search "AWS" → drag EC2, RDS, S3 shapes to canvas
3. Press `L` → connector tool
4. Click EC2 right anchor → drag to RDS left anchor → release
5. Connector created (elbow, follows objects)
6. Repeat: EC2 → S3, add label "static assets"
7. Change connector to curved, add arrowhead
8. Select all → align horizontally → distribute
9. Add frame around diagram (`F`), title "Data Layer"
10. Add text block (`T`) for legend
11. Export frame as SVG for documentation

### Alternative Paths
- Import Mermaid text (DG-6): paste flowchart code → native shapes + connectors
- Use UML library (DG-3): class diagram with inheritance connectors
- Auto-layout (DG-5): select all → "Tree Layout" → arranged automatically
- Mind map (DG-4): central "System" → `Tab` services → `Enter` components

### Error/Recovery
- **Connector detaches**: Undo (`Ctrl+Z`) or reconnect manually
- **Wrong anchor**: Drag connector handle to different anchor
- **Overlapping connectors**: Use waypoints or curved type
- **Performance lag at 100+ connectors**: M0 validates 5,000 objects (NF-2)

### Requirements
DG-1, DG-2, DG-3, DG-5, DG-6, OB-2, OB-3, CV-1, CV-2, CV-5, NF-2

### Milestone
R2 (M0 validates connector performance)

---

## J4: Project Planning with Kanban + Timeline (UC3)

**Trigger**: User plans a sprint/project

### Happy Path
1. Open board, press `Ctrl+K` → "New Card" or toolbar card icon
2. Card modal opens: enter title "User login", description, due date, tags, priority
3. Card appears in Kanban "Backlog" column
4. Create 10 more cards across columns (Backlog → Ready → In Progress → Done)
5. Set WIP limit on "In Progress" = 3
6. Drag card from Ready → In Progress (WIP indicator updates)
7. Switch to Table view (top tab)
8. Table shows same 11 cards with columns: Title, Status, Due, Priority, Tags
9. Sort by Due Date → add filter: Priority = High
10. Inline edit: change due date in table → Kanban updates instantly
11. Switch to Timeline view
12. Bars show start→due dates, drag to adjust
13. Create dependency: drag from "API Design" bar to "Frontend" bar
14. Dependency line appears, critical path highlighted
15. Export to CSV for stakeholder report

### Alternative Paths
- Create cards directly in Table view (inline add row)
- Import from CSV (PL-6): map columns → cards created
- Swimlanes by tag (P2): group Kanban by "Frontend"/"Backend"

### Error/Recovery
- **Circular dependency**: Blocked with toast "Creates cycle", undo offered
- **Edit conflict**: Two views edited simultaneously → last-write-wins + toast
- **Data loss**: Autosave + version history (WS-2, WS-4)

### Requirements
PL-1, PL-2, PL-3, PL-4, PL-5, PL-6, CV-3, WS-2, WS-4, WS-7

### Milestone
R3 (R1 provides board/canvas foundation)

---

## J5: Study Session with Documents & PDFs (UC4)

**Trigger**: User studies a topic with mixed materials

### Happy Path
1. Create board "React Learning"
2. Add mind map (DG-4): central "React" → `Tab` Hooks, Components, State
3. Import PDF: drag "react-docs.pdf" → pages as image objects
4. Open page 3, use highlighter (`P` → highlighter mode) on key concepts
5. Add text note on PDF: "Important: useCallback vs useMemo"
6. Create Document object (`Ctrl+K` → "New Document")
7. Write study notes with headings, code blocks, checklist
8. Link document to mind map node "Hooks" (DS-3)
9. Add comment pin on PDF page: "Review before exam"
10. Search "useCallback" → finds in document, PDF text, mind map
11. Enter Presentation mode (DS-5): frames = slides
12. Step through: Mind map → PDF highlights → Document notes
13. Export board as `.lboard` for backup
14. Export study guide as PDF (all frames)

### Alternative Paths
- Use template "Study Sheet" (DS-6) pre-structured
- Annotate PDF with shapes/arrows (OB-2) not just highlighter
- Create flashcards as sticky notes (OB-1) with front/back convention

### Error/Recovery
- **PDF too large**: Lazy page rendering, progress indicator
- **Annotation lost**: Comments + annotations in version history (WS-4)
- **Search misses Arabic**: Arabic tokenizer in FTS5 (WS-7, CV-6)

### Requirements
DS-1, DS-2, DS-3, DS-4, DS-5, DS-6, DG-4, OB-1, CV-6, WS-2, WS-4, WS-5, WS-6, WS-7, NF-2

### Milestone
R4 (R1 board, R2 mind map, R3 records)

---

## J6: Board Portability & Recovery

**Trigger**: User moves board to another machine / recovers from crash

### Happy Path (Export/Import)
1. Machine A: Dashboard → board menu → "Export .lboard"
2. Save to USB/network drive
3. Machine B (clean install): Dashboard → "Import .lboard"
4. Select file → import progress → board appears with thumbnail
5. Open board → all objects, connectors, records, assets identical
6. Verify: sticky notes, diagrams, Kanban cards, documents, PDFs
7. Edit on Machine B → autosave works

### Happy Path (Crash Recovery)
1. Editing board continuously (typing, moving, connecting)
2. Power cut / kill process / crash
3. Restart app → Dashboard shows board
4. Open board → state restored
5. Verify: last 2 seconds of edits may be lost, earlier work intact
6. Version history shows auto-snapshot before crash

### Alternative Paths
- Scheduled backup (WS-8) → restore from backup folder
- Version history (WS-4) → restore named version "Before refactor"

### Error/Recovery
- **Import fails checksum**: Toast "File corrupted", offer re-download
- **Version mismatch**: Import handles v1→v2 migration automatically
- **Missing assets**: Assets embedded in .lboard or referenced by hash
- **DB corruption**: WAL mode + snapshots → recover from latest snapshot

### Requirements
WS-2, WS-3, WS-4, WS-5, WS-8, NF-9, NF-10

### Milestone
R1 (validated in M0 chaos test)

---

## J7: Arabic Content Creation (CV-6)

**Trigger**: User writes mixed Arabic/English content

### Happy Path
1. Create sticky note (`N`)
2. Type Arabic: "مرحبا بالعالم" → renders correctly, shaped
3. Type English: "Hello World" → LTR
4. Mix: "مرحبا Hello عالم" → visual order correct per UAX#9
5. Cursor moves logically (arrow keys by character, not visual)
6. Selection highlights logical range
7. Create document (DS-1) → Arabic paragraphs RTL, English LTR
8. Table cell (PL-3) → mixed text correct
9. Export to PNG → visual order preserved
10. Export to PDF → text selectable, correct direction

### Alternative Paths
- Pen tool (`P`) with Arabic handwriting (pressure sensitive)
- PDF import with Arabic text → searchable (PDF.js text layer)
- Mermaid flowchart with Arabic node labels (DG-6)

### Error/Recovery
- **Font missing glyph**: Fallback to bundled Noto Sans Arabic
- **Export breaks RTL**: Embed fonts in SVG/PDF, test in M0
- **Punctuation misplaced**: BiDi algorithm handles parentheses, numbers

### Requirements
CV-6, OB-1, DS-1, DS-2, DG-6, PL-3, WS-6, WS-7, NF-7

### Milestone
M0 (validated), R1 (integrated)

---

## J8: Accessibility & Keyboard-Only Operation

**Trigger**: User operates entirely by keyboard

### Happy Path
1. Launch app → Dashboard focused
2. `Tab`/`Shift+Tab` navigate: board list, folders, toolbar
3. `Enter` on board → opens Board View
4. `V` select tool, `Arrow keys` move selection
5. `N` sticky, `S` shape, `T` text, `P` pen, `L` connector, `F` frame
6. `Ctrl+K` command palette → search "export" → `Enter` → PNG export
7. `Ctrl+Z` undo, `Ctrl+Y` redo
8. `Space` + drag (mouse) or `Arrow` pan canvas
9. `+`/`-` zoom, `0` zoom to fit
10. All dialogs: `Tab` order logical, `Esc` closes, `Enter` confirms

### Alternative Paths
- High contrast mode (Windows setting) → UI adapts
- Reduced motion (Windows) → animations disabled
- Screen reader: ARIA labels on all controls, live regions for toasts

### Error/Recovery
- **Focus lost**: `Ctrl+K` always opens command palette as escape hatch
- **Keyboard trap**: `Esc` always exits modal/tool
- **Missing shortcut**: Command palette shows all commands

### Requirements
CV-8, NF-7, CV-1, CV-2, CV-3, CV-4, CV-5, WS-1, WS-6

### Milestone
R1 (core), R4 (command palette)

---

## Journey Coverage Matrix

| Journey | UC1 | UC2 | UC3 | UC4 | Critical Flows |
|---|---|---|---|---|---|
| J1 First Launch | | | | | Offline, Portability |
| J2 Brainstorming | ● | | | | Crash Safety |
| J3 Technical Diagrams | | ● | | | Connectors |
| J4 Kanban+Timeline | | | ● | | Shared Records |
| J5 Study+PDF | | | | ● | Arabic Export |
| J6 Portability/Recovery | | | | | Offline, Crash, Portability |
| J7 Arabic Content | | | | | Arabic RTL |
| J8 Keyboard Only | | | | | Accessibility |

---

## Edge Cases & Exceptional Flows

| Scenario | Handling |
|---|---|
| App update available (manual) | Notification on dashboard, user downloads installer |
| Disk full during autosave | Toast, pause autosave, resume when space freed |
| Asset file deleted externally | Ref count mismatch → GC detects, shows broken image placeholder |
| Concurrent board open (two windows) | Second window read-only, sync via IPC broadcast |
| Massive board (10k objects) | Virtualization + LOD, warning toast "Performance may degrade" |
| Import .lboard v2 into v1 app | Block with "Update app required" |
| Network drive disconnect during backup | Retry 3x, then fail with toast, resume on reconnect |
| Pen device disconnected mid-stroke | Stroke completes on mouse-up, pressure defaults to 1.0 |

---

## Acceptance Test Mapping

| Critical Flow (PRD §6) | Journey | Test Type |
|---|---|---|
| Offline operation | J1, J6 | E2E (network disabled) |
| Crash safety | J6 | Chaos (kill process) |
| Portability | J6 | Integration (export→import) |
| Connectors stay attached | J3 | E2E (move/resize/group) |
| Arabic RTL in export | J7 | Visual regression (PNG/PDF) |