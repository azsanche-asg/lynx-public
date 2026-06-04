<p>
  <img src="assets/branding/lynx-logo.png" alt="Lynx logo" width="128">
</p>

# Lynx — Command-First Structured Document Editor for iPad

**A native iPad document editor that combines Vim-inspired precision, LaTeX-style semantic structure, local-first files, PDF/LaTeX export, and guided learning.**

`Swift` `SwiftUI` `UIKit / UITextView` `iPadOS` `PDFKit` `Local-first` `Private source`

## Screenshot Gallery

| Editor overview | Guided demos | Find candidates |
| --- | --- | --- |
| ![Editor overview](assets/screenshots/01-editor-overview.png) | ![Guided demos](assets/screenshots/02-guided-demos.png) | ![Find candidates](assets/screenshots/03-find-candidates.png) |

| Semantic structure | Source preview | Files browser | PDF preview |
| --- | --- | --- | --- |
| ![Semantic structure](assets/screenshots/04-semantic-structure.png) | ![Source preview](assets/screenshots/05-source-preview.png) | ![Files browser](assets/screenshots/06-files-browser.png) | ![PDF preview](assets/screenshots/07-pdf-preview.png) |

## Public Mirror Disclaimer

This public repository is a portfolio/documentation mirror. The production source code is private and proprietary. This repository contains screenshots, architecture notes, and product documentation only.

It is not an open-source release, not a runnable app repository, and not an App Store availability announcement.

## Overview

Lynx is a command-first structured document editor for iPad. It is designed for writers who want expert-level editing power without having to learn the hidden syntax of multiple expert tools.

The product combines:

- Vim-inspired precision editing without requiring users to memorize Vim commands.
- LaTeX-style semantic document structure without requiring users to write LaTeX.
- A terminal-inspired local file browser without requiring typed terminal commands.
- Local-first document creation, preview, export, and file management.
- Guided demos that teach the real Lynx interaction model.

Lynx exists because touch-first editors are comfortable for broad interaction but still awkward for exact edits. The command bar, Find / targeting, and semantic document layer make precise changes visible, repeatable, and easier to learn.

## What Makes Lynx Different

- **Command-first editing:** Delete, Change, Select, Format, and Structure actions are visible commands instead of hidden gestures.
- **Readable command bar:** The gray command bar exposes power-editing actions without asking users to memorize Vim syntax.
- **Touch plus Find /:** Touch handles broad targeting; Find / handles repeated words and phrases with numbered candidates.
- **Semantic document model:** Documents are structured as titles, sections, paragraphs, quotes, lists, and inline semantic styles instead of raw markup.
- **Local-first file browser:** Documents are created and managed in local app-managed storage.
- **Native PDF export:** PDF preview/export is generated locally through native iPadOS rendering.
- **LaTeX source export:** Semantic documents can be serialized to LaTeX source.
- **Guided demos:** Demos execute real editor actions, so learning flows match the product behavior.

## Key Features

- Standard iPadOS keyboard.
- Gray Lynx command bar.
- Find / candidate targeting.
- Delete / Change / Select workflows.
- Undo / Redo.
- Semantic Bold / Italic / Emphasis.
- Semantic Section / Subsection / Paragraph Title.
- Semantic Quotes and Lists.
- Local `.lynx` documents.
- `.txt` support.
- Autosave.
- Templates.
- Full LaTeX preview/export.
- Local native PDF preview/export.
- Guided learning demos.

## Technology Stack

| Technology | Role |
| --- | --- |
| Swift | Native application language and model/service implementation. |
| SwiftUI | App shell, toolbar, command surfaces, sheets, file browser, and demo UI. |
| UIKit / UITextView bridge | Core writing surface with cursor, selection, keyboard, and attributed text behavior. |
| PDFKit | Native PDF preview surface. |
| UIGraphicsPDFRenderer | Local PDF generation. |
| Foundation / FileManager | Local file storage and document import/export support. |
| XCTest | Regression coverage for editor engines, semantic models, file flows, PDF, LaTeX, and demos. |
| Xcode / iPadOS Simulator | Build, test, and simulator screenshot verification. |

## Architecture

```text
SwiftUI App Shell
    |
    +-- Toolbar / Sheets / File Browser / Demo UI
    |
    +-- WritingCanvasView
    |       |
    |       +-- UIKit UITextView editing surface
    |
    +-- Lynx Command Bar
            |
            +-- TextRangeEngine
            +-- PrefixJumpEngine
            +-- EditingCommandEngine
            +-- Formatting / Semantic engines
            +-- UndoHistory
            +-- SemanticDocumentSyncEngine
                    |
                    +-- LynxDocument semantic model
                            |
                            +-- LocalFileStore
                            +-- LaTeX serializers
                            +-- PDF renderer/export service
                            +-- Guided demo runner
```

## Technical Highlights

- A real semantic document layer sits behind the visible editor text.
- Local-first persistence keeps prototype document handling inside app-managed storage.
- Native PDF generation avoids server-side rendering costs for preview/export.
- Guided demos use real editor actions rather than static walkthrough screens.
- The standard iPadOS keyboard is paired with a command bar instead of a fake QWERTY keyboard.
- Conservative semantic sync protects export quality when text and structure diverge.
- Automated regression tests cover editor engines, semantic formatting, LaTeX, PDF, file workflows, and guided demos.

## Current Status

Lynx is a working private prototype. It is not production-ready, not App Store-ready, and not released as open source.

Development is currently in editor hardening. The latest private milestone completed normal Find / phrase input support and candidate UX tests, with the next planned private work returning to Delete / Change / Select edge cases.

This public mirror is intended for portfolio review, conference demos, and developer conversations.

## Repository Contents

This repository intentionally contains documentation and screenshots only:

- `assets/screenshots/` - simulator screenshots from the private prototype.
- `assets/branding/` - public mirror logo/branding asset.
- `docs/` - architecture, tech stack, product philosophy, privacy/local-first notes, screenshots, and development status.
- `LICENSE.md` and `NOTICE.md` - documentation-focused rights and mirror notices.

There are no Swift implementation files, Xcode project files, tests, binaries, build artifacts, provisioning profiles, or private internal handover notes in this public mirror.

## Conference / Demo Note

This mirror is designed to accompany live demos and technical conversations. It gives reviewers enough product and architecture context to understand Lynx without exposing the private source code.
