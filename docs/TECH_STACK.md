# Tech Stack

This mirror describes the stack used by the private native iPad prototype. It avoids exact dependency claims beyond technologies verified in the project.

| Technology | Why Lynx Uses It |
| --- | --- |
| Swift | Provides native iPadOS performance, strong typing, value-oriented models, and direct access to Apple platform APIs. |
| SwiftUI | Hosts the app shell, toolbars, command strips, sheets, file browser, preview screens, and guided demo surfaces. |
| UIKit / UITextView | Powers the writing canvas where cursor behavior, selection, attributed text, and standard iPadOS keyboard input need mature platform behavior. |
| PDFKit | Displays generated PDF documents in a native preview surface. |
| UIGraphicsPDFRenderer | Generates local PDF output without a server rendering pipeline. |
| Foundation / FileManager | Handles local app-managed document storage, file metadata, import/export preparation, and temporary export files. |
| XCTest | Provides regression coverage for editor engines, semantic formatting, LaTeX serialization, PDF export, local file flows, and guided demos. |
| Xcode / iPadOS Simulator | Builds the private app, runs automated tests, and captures simulator screenshots for portfolio documentation. |

## Native UI Composition

Lynx combines SwiftUI and UIKit where each is strongest. SwiftUI provides fast iteration for command surfaces and app flow. UIKit provides the text editing surface because text selection, first-responder behavior, keyboard routing, and attributed display are core to the editor.

## Local Output

PDF and LaTeX output are generated locally from the semantic document model. This keeps preview/export behavior close to the native app and avoids depending on remote rendering services for prototype output.

## Test Coverage

The private project uses XCTest to protect the editor engines and document output paths. Tests cover core range behavior, prefix targeting, editing commands, semantic formatting and structure, templates, file workflows, LaTeX generation, PDF rendering/export, undo history, and guided demos.
