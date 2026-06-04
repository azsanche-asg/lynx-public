# Architecture

Lynx is organized around a native editor surface, a visible command layer, core text engines, a semantic document model, local file services, local output services, and guided demo orchestration.

This public mirror intentionally omits the private source code. The diagram and notes below describe the system at a public architecture level only.

```text
SwiftUI App Shell
    |
    +-- Editor Toolbar
    +-- Options / Preview / Export Sheets
    +-- File Browser
    +-- Guided Demo Browser and Playback Bar
    |
    +-- WritingCanvasView
    |       |
    |       +-- UIKit UITextView bridge
    |               |
    |               +-- Cursor and selection tracking
    |               +-- Standard iPadOS keyboard input
    |               +-- Find highlighting and candidate badges
    |               +-- Attributed display of semantic styles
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

## Editor UI

The editor UI is built as a SwiftUI shell around a UIKit text editing surface. SwiftUI owns navigation, sheets, toolbars, file browser screens, command chips, and guided demo UI. The actual writing canvas uses a `UITextView` bridge because cursor placement, text selection, attributed text, and standard iPadOS keyboard behavior are central to the prototype.

## Command Layer

The Lynx command bar turns editing actions into visible controls. Users can enter a mode such as Delete, Change, Select, Format, Structure, or Find /. The command layer keeps the active mode explicit so users can understand what the next action will do.

## Core Text Engines

Core editor engines handle range calculation, prefix-based targeting, edit execution, formatting, semantic block changes, undo/redo, and synchronization between visible text and the semantic document model.

Important engine responsibilities include:

- Computing safe text ranges for characters, words, sentences, paragraphs, and selections.
- Finding repeated candidate targets from typed prefixes or phrases.
- Applying Delete / Change / Select workflows without relying on fragile touch-only cursor manipulation.
- Applying semantic inline styles and block structures.
- Maintaining undo history for editor operations.
- Conservatively syncing text mutations back into the semantic document model.

## Semantic Document Model

Lynx maintains a semantic document representation behind the visible editor text. The model can represent titles, sections, subsections, paragraphs, quotes, lists, inline styles, math-oriented structures, metadata, and template references.

This layer is what allows the prototype to present document structure as user intent and later serialize that structure into LaTeX or render it as PDF.

## Local File Layer

The local file layer is built around app-managed storage. It supports local `.lynx` documents, text files, templates, autosave-oriented flows, and file browser operations such as opening, creating, renaming, copying, moving, deleting, and exporting.

## Output Layer

The output layer serializes semantic documents to LaTeX and generates local PDFs. PDF preview uses native iPadOS PDF rendering, while export services create files locally for preview or sharing.

## Guided Demo Layer

Guided demos are part of the product experience, not only internal test material. Demo scripts drive the same editor commands users would invoke manually, allowing the product to teach Find / targeting, command-first edits, semantic structure, preview, and export through real behavior.
