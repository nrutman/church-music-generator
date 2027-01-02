---
name: build-binder
description: Build a print-ready PDF binder from local chord-sheet titles or a Planning Center service date. Use for music, worship, chord-sheet, service-plan, or setlist binder requests. Do not use to author or publish song sheets.
compatibility: Requires pnpm, Poppler, Microsoft Word on macOS or LibreOffice, configured binder paths, and Planning Center credentials for service-plan mode.
---

# Build Binder

Read `README.md` and `AGENTS.md` completely before starting. Building a binder never authors or publishes song sheets.

## Safety contract

1. Resolve before building. Never silently guess a local match or Planning Center attachment.
2. Never choose between standard and Capo charts for the user.
3. Stop when a source has more than two effective pages.
4. Preserve setlist order. Page 1 stands alone and two-page songs stay on facing spreads.
5. Report every trailing chrome-only page trim and recommend cleaning the source document. Never edit the source automatically.
6. Report every `POSSIBLE_SPLIT_SECTION` warning with source and binder page numbers. Keep each verse, chorus, bridge, or other unit on one page. These text-based warnings are advisory; unfamiliar labels can trigger them and image-only PDFs cannot be checked. LibreOffice pagination is not Word-exact. Request a Word-exported PDF for affected songs and rebuild using that PDF without modifying the source.

## Source priority

For Sunday/service binders, resolve the Planning Center plan first and prefer its chord-chart downloads for every Song. Use Google Drive only when a matching chord chart is missing or cannot be downloaded from Planning Center. Do not replace an available Planning Center chart with a Drive copy because it appears newer. An ambiguous attachment or standard-versus-Capo choice requires the user's selection, not a Drive fallback.

For fallback charts, search the configured chord-sheet folder and relevant seasonal folders, including `Music/Christmas/Chords`. Verify the Song, Arrangement, and performed Key against the Plan Item. Report which charts came from Drive and why. If Planning Center is unavailable, report the failure and confirm the setlist before using Drive for the whole binder. Honor explicit requests for local files or a different source.

## Local workflow

1. Run `pnpm check-deps` on first use in a session.
2. Resolve titles with `pnpm binder resolve "Title" ...`.
3. If every title has exactly one credible candidate scoring at least 0.90, proceed; otherwise show all candidates and wait for the user's selections.
4. Build from explicit paths: `pnpm binder build --name "Sunday Service" FILE ...`.
5. Report the resolved songs, layout, trim warnings, and final PDF path.

## Planning Center workflow

1. Resolve the plan with `pnpm binder pco-resolve --date YYYY-MM-DD`.
2. Resolve Service Type or Plan ambiguity with `--service-type ID` or `--plan-id ID`.
3. For an ambiguous attachment, show every candidate and rerun with the printed item-specific `--pick ITEM_ID=ATTACHMENT_ID`. Item IDs are required when the same Song appears more than once.
4. Run `pnpm binder pco-build` with the identical date, selection, and pick arguments, plus an optional `--name`.
5. Report the final ordered song list, layout, warnings, and PDF path.

If any chart needs Drive fallback, `pco-build` cannot combine sources directly. Download the resolved Planning Center attachments through the read-only API/integration into gitignored staging, resolve only the missing charts from Drive using the local workflow, then run `pnpm binder build` with explicit paths for every Plan Item in service order. Preserve repeated Items and their selected Keys. Never publish or modify attachments to make the binder build succeed.

Use `pnpm binder doctor` for a read-only Planning Center authentication and Service Type check.

## Configuration

PDF conversion defaults to Word on macOS with visible LibreOffice fallback. Set `PDF_ENGINE=word` to require Word, or `PDF_ENGINE=libreoffice` for headless runs. Word uses copies under `generated/word-conversion/`; allow the stable parent folder when prompted. Only conversion-owned documents are closed. Word quits only when the run launched it and no unrelated documents remain. Report cleanup failures and retained staging paths.

Binder paths use `CHORD_SHEETS_DIR`, `BINDER_OUTPUT_DIR`, optional `FUZZY_MATCH_THRESHOLD`, and optional `SOFFICE_PATH`. Planning Center uses the same `PLANNING_CENTER_*` credentials as publishing. Real values belong only in gitignored `.env.local`; never display credentials.
