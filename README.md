# 🎸 Church Music Generator

> _Because manually formatting chord sheets is not how you want to spend your Saturday night._

This tool generates professional-looking chord sheets and lyric sheets as `.docx` files, formatted in the Providence Church house style. Feed it a song's chords and lyrics as a simple JSON file, and out pop two perfectly formatted documents — one with chords, one without.

It also builds print-ready PDF binders from local chord sheets or Planning Center service plans. Together, the workflows cover the complete lifecycle: generate, review, publish, and assemble the service binder.

## Quick Start

```bash
pnpm install
pnpm generate songs/my-song.json
```

That's it. Check the `generated/` folder for your shiny new `.docx` files.

## Building Binders

For Sunday/service binders, prefer chord charts downloaded from the Planning Center plan.
Use Google Drive only when a matching chart is missing or cannot be downloaded, searching
seasonal folders such as `Music/Christmas/Chords` when relevant. Ambiguous attachments,
including standard versus Capo charts, require a user selection rather than a Drive fallback.
Report any fallback sources and reasons. Explicit requests for local files take precedence.

Configure `CHORD_SHEETS_DIR` and `BINDER_OUTPUT_DIR` in `.env.local`, then resolve before building:

```bash
pnpm binder resolve "Amazing Grace" "How Great Thou Art"
pnpm binder build --name "Sunday Service" \
  "/path/to/Amazing Grace - Chord.docx" \
  "/path/to/How Great Thou Art - Chord.pdf"
```

To build from a Planning Center service plan, use the same `PLANNING_CENTER_*` credentials as publishing:

```bash
pnpm binder pco-resolve --date 2026-05-24
pnpm binder pco-build --date 2026-05-24 --name "Sunday May 24"
```

Ambiguous charts are never selected automatically. Rerun with the printed item-specific `--pick ITEM_ID=ATTACHMENT_ID`; this also distinguishes repeated uses of the same Song with different Keys. `pnpm binder doctor` performs a read-only Planning Center connectivity check.

`pco-build` uses Planning Center attachments only. For mixed-source fallback, download the
available Planning Center charts into gitignored staging, resolve missing charts from Drive,
then use `binder build` with explicit paths in Plan Item order. If Planning Center is
unavailable, report the failure and confirm the setlist before building entirely from Drive.

Binder layout guarantees:

- Page 1 stands alone; spreads are pages 2–3, 4–5, and so on.
- Two-page songs never cross a spread, and setlist order is preserved.
- Local sources may be `.doc`, `.docx`, or already-rendered `.pdf`; sources over two effective pages stop the build.
- Recurring header/footer-only trailing pages are trimmed with an explicit warning; source files are never modified.
- Continuation pages starting without a recognized section label produce `POSSIBLE_SPLIT_SECTION` warnings with source and binder page numbers. This text-based heuristic can flag unfamiliar labels and cannot validate scanned PDFs without text. Warnings do not stop the build.

Keep each verse, chorus, bridge, or other unit together on one page. LibreOffice conversion
does not guarantee Microsoft Word's pagination, even with matching fonts. For Word's layout,
export to PDF using Word, then pass that reviewed PDF to `pnpm binder build` alongside the
other source files. Supplied PDFs are merged without reconversion. Review warnings before printing.

### PDF conversion

Binders and previews prefer Microsoft Word on macOS when installed. Otherwise they use
LibreOffice. `PDF_ENGINE=auto` is the default; set `PDF_ENGINE=word` to require Word or
`PDF_ENGINE=libreoffice` for headless conversion and reproducible E2E tests. Auto mode
logs failures before switching the rest of the batch to LibreOffice. Both engines have
timeouts and their output must be a readable, nonempty PDF.

Word uses UUID-prefixed input and PDF files directly inside gitignored
`generated/word-conversion/`. Grant Word access to that folder if macOS asks.
Word never opens run-specific subfolders. Permission persistence depends on the local
Word/macOS setup. Successful runs remove only their run-prefixed files, leaving the
shared folder intact. Failed Word cleanup retains staging and reports its path.
Conversions run sequentially. Scripts close only their own documents and quit Word
only if they launched it and no unrelated documents remain. Pre-existing Word sessions
stay running. Existing PDFs bypass conversion. No Python package is required.

Run `RUN_WORD_E2E=1 pnpm exec vitest run src/__tests__/pdf-conversion-word.test.ts` on a Mac
with Word to opt into native integration coverage. Normal E2E fixtures force LibreOffice;
unit tests cover Word selection, session ownership, export failure, and fallback without
opening desktop applications. Native tests may require macOS Automation/file-access approval.
Native tests are always skipped in CI and when Word is not installed, even if opt-in is set.

## How It Works

1. **Describe your song** as a JSON file in `src/songs/` (see below)
2. **Run the build** — the generator creates both a chord sheet and a lyric sheet
3. **Automatic verification** — the build checks that everything fits within 2 pages

### Song JSON Format

Drop a file like this in `src/songs/`:

```json
{
  "title": "Amazing Grace",
  "composers": "John Newton",
  "copyright": "© Public Domain",
  "key": "G",
  "sections": [
    {
      "type": "intro",
      "chords": ["G    D    G"]
    },
    {
      "type": "verse",
      "number": 1,
      "lines": [
        {
          "chords": [
            ["G", 0],
            ["C", 15],
            ["G", 24]
          ],
          "lyrics": "Amazing grace how sweet the sound"
        },
        {
          "chords": [
            ["G", 0],
            ["D", 15]
          ],
          "lyrics": "That saved a wretch like me"
        }
      ]
    },
    {
      "type": "chorus",
      "lines": [
        {
          "chords": [
            ["C", 0],
            ["G", 5],
            ["D", 10],
            ["G", 15]
          ],
          "lyrics": "Hallelujah what a Savior"
        }
      ]
    }
  ]
}
```

**Section types** match the source material (e.g., `intro`, `verse`, `chorus`, `bridge`, `tag`)

- `verse` sections require a `number` field
- `intro` sections have `chords` (array of strings) instead of `lines`
- All other sections have `lines` with `chords` as `[chordName, charIndex]` pairs
- Chord-sheet rows with empty or whitespace-only `lyrics` render chords without a blank lyric paragraph. Use `lyricHide: true` for instrumental-only sections that should not appear on lyric sheets.
- Each chord's `charIndex` is a 0-based offset into the `lyrics` string identifying which syllable the chord sits above

The generator converts these character positions into fixed-width, borderless table columns. Headers use the same table-based alignment. Lyric section starts use a fixed tab stop at the BodyText start position so the smaller section label shares the first lyric line's baseline.

**Song-level options:**

- `key` — Audible/performed key (for example, `"E"`). Required only when publishing. A Capo chart written in D for a song performed in E still uses `"key": "E"`.
- `ccliNumber` — Optional numeric CCLI song number. Publishing also recognizes common CCLI number forms in `copyright`.
- `capo` — Generates an additional Capo chord sheet transposed down by this many half steps.
- `skipPublish` — When `true`, `pnpm publish-song` refuses to publish the song. Omitted/`false` publishes normally.
- `planningCenterArrangement` — Selects an existing Planning Center Arrangement by exact name or offers to create it. Omit this for the default/single Arrangement.
- `lyricSize` — Base lyric font size in points (default 18). Use a smaller size like 16 when a song has too many verses to fit at the standard size. The generator scales all lyric line heights proportionally.
- `chordLyricSize` — Optional chord-sheet-only lyric font size. Use this when chord sheets need tighter pagination without shrinking the lyric sheet; it defaults to `lyricSize`, then 18.

**Section-level options:**

- `lyricsOnly` — When `true` on a lines section, chord lines are omitted on the chord sheet. The section renders with just a label and lyrics (like a lyric sheet). Use this for verses that share the same chord pattern as an earlier verse — musicians can reference the first verse's chords. This saves significant vertical space on dense songs.

## What You Get

For each song, two documents land in `generated/`:

- **`Song Name - Chord.docx`** — Chords above lyrics, sized for a music stand. Section labels, intro chords, the works.
- **`Song Name - Lyric.docx`** — Just the words. Great for projection or for people who don't want to think about Fsus4.

## The Rules

The generator follows some opinionated formatting rules:

- **2 pages max.** Nobody wants to flip pages mid-song.
- **Chorus on every page** if it fits. If space is tight, it appears once where it naturally falls.
- **Every verse gets chords** when possible. If space is tight, it'll drop chords from middle verses first.
- **Sections never split across pages.** The whole verse stays together.
- **Long lines shrink** (down to 15pt) before they wrap. If even that won't fit, it'll ask for help.
- **Reduce section gaps if needed.** The standard gap between sections is two empty lines (chord sheets) or one empty line (lyric sheets). If the page is tight, reduce a section gap from two to one to make content fit. Prefer this over dropping chords from a verse.
- **Space at top of subsequent pages.** After a page break, add two empty lines at the top of the new page (before the first section), as long as it doesn't push the document over the 2-page limit.

## Agent Workflow

When an agent generates a song from a source PDF, the process follows this flow:

```mermaid
flowchart TD
    A[Source PDF] -->|Agent reads visually| B[Identify structure:\ntitle, composers, copyright,\nsections, chord positions]
    B --> C[Create song JSON in src/songs/]
    C -->|Character-index chord positions| D["pnpm generate songs/my-song.json"]

    subgraph generate ["generate.ts (our code)"]
        D --> E[Read song JSON]
        E --> F[Plan page layout]
        F --> G["Align chords over lyrics\n(font metrics)"]
        G --> H[Build .docx paragraphs]
    end

    subgraph externals ["External libraries"]
        H -->|docx npm package| I[Write Chord .docx + Lyric .docx]
    end

    I --> J["pnpm preview (LibreOffice)"]
    J --> K[Render PDF to PNG with pdftoppm]
    K --> L{Agent compares generated\noutput vs source PDF}
    L -->|Chords on wrong word\nor lines wrapping| C
    L -->|Looks good| M[Done ✓]
```

Key points:

- The **agent** drives the entire process: reading the source, creating JSON, running commands, and verifying output
- **Chord positioning** is the hardest part — source PDFs use proportional fonts, so the agent must visually identify which word each chord sits above rather than estimating from column positions
- The **feedback loop** (compare → fix → regenerate) is critical for accuracy

### Repository agent skills

Two repository skills provide the conversational workflow around the deterministic project commands:

- `generate-song-sheets` — Extracts a source, creates song JSON, generates both sheets, previews them, and performs visual verification. After verification, it asks whether to publish.
- `publish-song-sheets` — Backs up current files, reviews a publish dry-run, obtains explicit approval, publishes sequentially, and verifies both destinations by hash.

Pi discovers the canonical skills from `.agents/skills/`. Claude Code discovers the same files through `.claude/skills`, which is a symlink to `../.agents/skills`.

Invoke them directly with `/skill:generate-song-sheets` or `/skill:publish-song-sheets` in Pi, and `/generate-song-sheets` or `/publish-song-sheets` in Claude Code. Their descriptions also allow agents to load them automatically for matching requests.

## Pipeline

### Build Scripts

| Script               | Purpose                                                                                                                        |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `src/generate.ts`    | Reads song JSON, generates both Chord and Lyric `.docx` files. Handles page layout automatically (page breaks, gap reduction). |
| `src/chord-align.ts` | Aligns chord strings over lyrics using approximate Arial font metrics so chords sit above the correct syllables.               |
| `src/verify.ts`      | Checks `.docx` files fit within 2 pages by extracting XML and estimating content height.                                       |
| `src/build.sh`       | Runs generate + verify in one step.                                                                                            |
| `src/check-deps.sh`  | Verifies all required and optional system dependencies are installed.                                                          |
| `src/preview.sh`     | Converts generated `.docx` files to PDF via LibreOffice and opens them for visual review.                                      |
| `src/publish.ts`     | Interactively mirrors reviewed `.docx` files to Google Drive and Planning Center.                                              |
| `src/publish.sh`     | Loads `.env`/`.env.local` and starts the publishing CLI.                                                                       |
| `src/binder/`        | Resolves local/Planning Center setlists and builds spread-safe PDF binders.                                                    |
| `src/binder.sh`      | Loads `.env`/`.env.local` and starts the binder CLI.                                                                           |

Build a single song:

```bash
pnpm generate songs/my-song.json       # path relative to src/
pnpm generate src/songs/my-song.json   # path from project root also works
pnpm generate src/songs/my-song.json --chords-only # preserve an unchanged lyric sheet
```

Build all songs:

```bash
pnpm generate
```

### Utilities

```bash
pnpm check-deps                      # Verify system dependencies
pnpm extract-chords source.pdf       # Extract chord positions from PDF text
pnpm extract-chords-ocr source.pdf   # OCR fallback (requires Tesseract)
pnpm preview                         # Convert all .docx to PDF and open
pnpm preview "Song Name"             # Preview one song
pnpm preview "Song Name" --no-open   # Convert only, don't open
pnpm clean-previews                  # Remove preview files (auto-cleaned on next preview)
```

## Publishing reviewed sheets

Publishing is an explicit step after generation, previewing, and visual review. It never runs automatically as part of `pnpm generate`.

Temporary publish backups belong under `.publish-backups/<timestamp>/` in the repository root. This directory is gitignored. Keep a batch backup until Google Drive and Planning Center both pass post-publish hash verification, then delete that batch directory. Preserve it and report its path if publishing or verification is incomplete.

`pnpm generate` writes only to `generated/`; it never copies files into Google Drive or prompts for publication. When an agent uses the `generate-song-sheets` skill, the agent asks whether to publish only after visual verification succeeds.

Copy the publishing entries from `.env` to `.env.local` and configure the two local Google Drive Desktop sync folders plus a Planning Center Personal Access Token. `.env.local` is gitignored.

Preview the complete plan without changing either system:

```bash
pnpm publish-song src/songs/my-song.json --dry-run
pnpm publish-song src/songs/my-song.json --dry-run --chords-only
```

Publish after reviewing the plan:

```bash
pnpm publish-song src/songs/my-song.json
pnpm publish-song src/songs/my-song.json --chords-only
```

The publisher treats Google Drive as the master and Planning Center as its mirror:

- Lyrics go to the lyric folder and the selected Planning Center Arrangement.
- Standard and Capo chord sheets go to the chord folder and the song's performed Planning Center Key.
- Planning Center Attachment Types are discovered automatically for lyrics, chord charts, and Capo chord charts. If the organization has no classified types, files remain untyped like existing attachments.
- Existing `.doc` or `.docx` files with the same case-insensitive filename stem are replaced by the generated `.docx`.
- Songs are looked up by CCLI Song number first, then by title. Duplicate matches prompt for selection; conflicting title, writer, or CCLI metadata requires confirmation.
- If no Song exists, publishing offers an existing Song URL/ID, creation, or cancellation. A known CCLI number imports metadata by sending that number as the new Song's title, without overwriting imported credits with local values.
- New CCLI imports are read back and displayed beside the source metadata. Confirmation is required even with `--yes`, before any file upload or Drive change. A rejected/failed import remains in the library for inspection; reruns look it up rather than creating another copy. The automatically created Default Arrangement is reused.
- Dry runs never create Songs or import metadata. They show the proposed CCLI import and file placement; imported metadata can only be reviewed after actual Song creation.
- If CCLI is unknown, agents check the source footer, then search the web for the title plus artist/songwriters (for example, “what is the CCLI number for [TITLE] by [WRITERS]”). Compare title, writers, and copyright against the source; confirm uncertain or conflicting matches with the user. Never identify a Song by title alone. Save the verified Song number in `ccliNumber` before generation. The CLI can also accept a confirmed number interactively and rechecks the library before creating anything; manual creation without CCLI requires explicit metadata approval.
- If Planning Center fails after Drive is updated, `.publish-state/` records the incomplete mirror. Rerun the same command to reconcile it.

Use `"skipPublish": true` for a generated song that must never be published. Omitted/`false` is the default and allows publishing.

### Development

```bash
pnpm typecheck   # Type check with tsc
pnpm lint        # Lint with Oxlint
pnpm format      # Check formatting with Oxfmt
pnpm test        # Run unit tests with Vitest
```

### Pull Request Change Summary

The `Lines Changed` workflow posts and updates a PR comment using
[`nrutman/lines-changed-gha`](https://github.com/nrutman/lines-changed-gha). The headline
`+/-` counts only **Source Code** (files not matched by another group). Tests (including
fixtures), documentation (including agent skills), configuration (including lockfiles),
and generated files appear separately and do not count toward that headline.

Groups in `.github/workflows/lines-changed.yml` use first-match-wins ordering. No generated
source is currently tracked; `dist/` and `generated/` are gitignored, but the generated
group also covers those paths and `*.generated.ts`/`*.generated.tsx`/`*.generated.js` files
if they are committed later. No Python-specific patterns are configured for the planned
TypeScript port.

The workflow uses `pull_request_target` to comment on fork PRs without checking out or
executing PR code. Its job needs `pull-requests: write` to post PR timeline comments,
even though the action uses the issues comment API. It compares against each PR's own base, including stacked PRs. It
becomes active once the workflow exists on the base branch; after stacking the port on
this branch, open or update its PR to trigger the summary.

### Chord extraction regression coverage

All application logic and tests run in TypeScript; Python, pytest, and Ruff are no longer required. `pnpm test` builds the CLI entry points and runs Vitest; `pnpm test:typescript` remains an alias for compatibility.

The extraction tests port the original Python cases and retain golden results captured from both Python scripts at d9ec826. The fixtures cover chord recognition, annotations, grouping thresholds, character boundaries, trailing chords, Unicode indices, and exact report formatting. Frozen Poppler XML/Tesseract TSV inputs avoid OCR-version-dependent test failures. A synthetic two-page PDF also checks the text CLI against Python's report when Poppler is installed (required in CI). Fixture provenance is documented in `src/__tests__/fixtures/extraction-parity.md`.

Text and OCR modes keep their distinct original thresholds. External tool failures now stop with a nonzero status rather than silently returning incomplete OCR output; temporary OCR files are isolated and removed on success or failure. No extraction heuristic changes are bundled with the language port.

### Dependency Safety

Package versions must be published for at least three full days before they are installed or upgraded. `pnpm-workspace.yaml` enforces this 4,320-minute minimum release age for direct and transitive dependency resolution. Do not bypass the gate or add exclusions without explicit approval.

Dependency updates include the `vite` and `esbuild` overrides in `package.json` when
newer eligible releases are available. Validate updates with a frozen-lockfile install,
formatting, lint, type checking, tests, and `pnpm audit`. Changes to `docx` also require
generation and visual preview checks; never publish smoke-test artifacts.

### Input Sources

- Chord charts may come as PDFs — extract text with `pdftotext -f [page] -l [page] file.pdf` and render with `pdftoppm -jpeg -r 150` for visual reference
- The user will specify which key/page to use from multi-key PDFs
- Existing `.doc` files can be read with `textutil -convert txt -stdout` on macOS

### Source Sheets (Reference)

Existing chord sheets: `/Users/nathan/Google Drive/My Drive/Music/Chord Sheets/`
Existing lyric sheets: `/Users/nathan/Google Drive/My Drive/Music/Lyric Sheets/`

These are `.doc` and `.docx` files. Use them as formatting reference. The `.docx` files can be unpacked for XML inspection using the docx skill's unpack script. The `.doc` files can be read with `textutil -convert txt -stdout "file.doc"` on macOS.

## Project Structure

```
├── CLAUDE.md              # Symlink → AGENTS.md
├── AGENTS.md              # Detailed format spec (for AI agents)
├── README.md              # You are here
├── .agents/skills/        # Canonical repository agent skills
├── .claude/skills         # Symlink → ../.agents/skills
├── package.json
├── pnpm-workspace.yaml    # Dependency resolution safety settings
├── .oxfmtrc.json          # Oxfmt configuration
├── tsconfig.json
├── vitest.config.mts
├── generated/             # Output .docx files (git-ignored)
├── dist/                  # Compiled JS (git-ignored)
└── src/
    ├── __tests__/         # Unit tests (colocated with source)
    ├── build.sh           # One-command build + verify
    ├── check-deps.sh      # System dependency checker
    ├── preview.sh         # .docx → PDF preview via LibreOffice
    ├── publish.ts         # Interactive Google Drive + Planning Center publisher
    ├── publish.sh         # Publishing config wrapper
    ├── types.ts           # Song data type definitions
    ├── chord-align.ts     # Chord-over-lyric alignment (font metrics)
    ├── layout.ts          # Page layout planning (pure logic)
    ├── generate.ts        # The generator engine
    ├── verify.ts          # Page count & height verification
    └── songs/             # Song JSON data files (git-ignored)
```

## Requirements

- Node.js (see `.nvmrc` for version)
- **pnpm** for package management
- **poppler** (`brew install poppler`) for PDF text extraction and rendering
- **Tesseract** (`brew install tesseract`) for the optional OCR extraction command
- **Microsoft Word on macOS** or **LibreOffice** (`brew install --cask libreoffice`) for previews and binders. LibreOffice provides headless fallback and E2E coverage.
- macOS `textutil` for reading legacy `.doc` files
- Run `pnpm install` then `pnpm check-deps` to verify everything is set up.
