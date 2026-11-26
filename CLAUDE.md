# Ray-Ban Meta - NoteBuddy

## Project Type
iOS SwiftUI app for Meta Ray-Ban smart glasses. Scans documents, whiteboards and
book barcodes, extracts text with Vision, summarizes it with an LLM, and
organizes the results into study decks with flashcard and quiz modes.

Built on the Meta Wearables SDK (MWDATCore, MWDATCamera), Vision, SwiftData, and
a three-tier summarization stack (Apple on-device, Apple Private Cloud Compute,
OpenAI).

Single app target, no SPM modules — every layer boundary below is a convention,
not something the compiler enforces.

## Core Architecture

```
Smart_GlassesApp → MainTabView ──┬── Library  (DeckLibraryView)
                                 ├── Scan     (LibraryScannerView)
                                 └── Settings (SettingsView)

CAPTURE (three sources, one pipeline)
  WearablesManager      glasses: MWDAT session / camera / stream, photo capture
  PhoneCameraManager    phone fallback: AVCaptureSession
  PDFImporter           file import: PDFKit text + page render
          ↓
VISION / EXTRACTION
  DocumentReaderProcessor
    boundary detection → perspective correction → downscale → preprocess → OCR
    barcode branch, stability-gated auto-capture, multi-page accumulator
          ↓
AI  (Services/)
  StreamingSummarizer ← orchestrator and router
      ├── AppleModelProvider ─┬── .onDevice            SystemLanguageModel
      │                       └── .privateCloudCompute PrivateCloudComputeLanguageModel
      ├── OpenAIProvider         chat + SSE streaming + TTS
      └── extractive fallback    no model at all
  supporting: TokenBudget (context fitting, batch packing)
              PageVisionSupport (image prep, per-mode prompts)
  siblings:   FlashcardGenerator, QuizGenerator (same shape, own prompts)
          ↓
PERSISTENCE
  SwiftData via SharedModelContainer → SummaryCard, SummaryDeck
          ↓
OUTPUT / SYSTEM
  VoiceFeedbackManager (TTS, haptics)   PDFGenerator (export)
  StudyEntities + StudyEntityIndexer (Spotlight)   StudyIntents, AppIntents (Siri)
```

## Key Managers & Singletons

| Class | File | Purpose |
|-------|------|---------|
| `WearablesManager.shared` | WearablesManager.swift | Glasses: registration, permissions, stream, photo capture, camera rebuild |
| `VoiceFeedbackManager.shared` | Audio/VoiceFeedbackManager.swift | TTS (Apple + OpenAI voices), haptics, audio routing |
| `NavigationState.shared` | Views/MainTabView.swift | Programmatic tab changes (intents, scanner menu) |
| `SharedModelContainer.shared` | SharedModelContainer.swift | The one SwiftData container, reachable from out-of-process intents |
| `DocumentReaderProcessor` | DocumentReader/ | Per-view OCR pipeline (`@StateObject`, not a singleton) |
| `StreamingSummarizer` | Services/ | Per-view summarization router (`@StateObject`) |

Hardware and audio are singletons because they are process-wide resources.
Pipeline objects are per-view `@StateObject`s.

## The AI Provider Layer

This is the part of the app with the most design in it. Read
`AppleFoundationModels.md` before changing it.

### Tiers and selection

`SummarizationProvider` (`Services/AppleModelProvider.swift`) has three cases
whose **raw values are persisted** in `@AppStorage("selectedProvider")` and must
not change: `"apple"` (on-device), `"pcc"` (Apple Cloud / Private Cloud
Compute), `"openai"`. `SummarizationProviderTests` pins this.

### Routing rules in `StreamingSummarizer.summarize()`

Four rules, in order. They are the reason the method is not a simple switch:

1. **OpenAI only when selected *and* keyed.** No API key in the Keychain means
   the selection is silently ignored.
2. **A page image forces `.onDevice`.** Scanned page images never leave the
   device, whatever provider is selected. PCC is the big-context tier for
   *text*, not a general replacement for the local model. This is a privacy
   invariant and it lives in exactly one place — don't scatter it.
3. **A failed PCC round trip retries on-device** when
   `AppleModelProvider.isRecoverablePCCError` says the failure was transport or
   quota rather than content.
4. **No model at all falls back to extractive summarization** with a typewriter
   effect, so the UI behaves identically on a simulator or pre-iOS 26 device.

`activeProvider` is published *separately* from `selectedProvider` precisely
because of the above: the UI must report what actually ran, not what was asked
for.

### Deck summarization

Splits on size: `summarizeDeckDirect` when the combined card summaries fit the
context window, `summarizeDeckChunked` over `TokenBudget.pack` batches when they
don't. PCC exists mainly to make the direct path reachable for larger decks.

### Conditional compilation

Every AI file is wrapped in `#if canImport(FoundationModels)`, with duplicate
non-`@Generable` struct definitions in the `#else` branch. This is what keeps
simulator builds alive — see the memory note on `BarcodeReaderTool`.

## Document Scanning Flow

```
Scan tab appears
        ↓
MainTabView.handleStreamForTab() → WearablesManager.startStream()
   (and stops the stream on leaving, and stops speech on any tab change)
        ↓
Frames arrive → WearablesManager.latestFrameImage
   (or PhoneCameraManager.latestFrameImage when no glasses are connected)
        ↓
LibraryScannerView shows the preview + DocumentBoundaryOverlay
        ↓
processor.processFrameForAutoCapture()        (every 3rd frame)
        ↓
VNDetectDocumentSegmentationRequest → DocumentBoundary
        ↓
stable for `stableFramesRequired` frames → shouldTriggerPhotoCapture
        ↓
capturePhoto() on whichever camera is active → high-res still
        ↓
processor.captureAndProcess()
  ├── CIPerspectiveCorrection
  ├── scale to targetProcessingDimension
  ├── optional grayscale / contrast / adaptive threshold  (OCR copy only)
  └── VNRecognizeTextRequest
        ↓
DocumentReadingResult  (correctedImage for OCR, visionImage un-preprocessed
                        for the model, extractedText, textBlocks)
        ↓
result.isSummarizable(in: mode) ?           ← single source of truth
        ↓
StreamingSummarizer.summarize(text, pageImage:, mode:)
        ↓
SummaryCard → CardPreviewSheet → SwiftData
        ↓
StudyEntityIndexer reindexes on save → searchable immediately
```

Barcode mode skips all of this: it reads codes straight from the preview frames
and never captures a still.

## Multi-Page Scanning Flow

```
Page captured → showPageCapturedOptions
        ↓
"Add Page" → processor.addPageToSession()
             increments capturedPageCount, appends to pageTexts /
             accumulatedText / capturedPageThumbnails / capturedPageVisionImages
        ↓
repeat
        ↓
"Done" → finishMultiPageSession() → one summary over the combined text
       → one SummaryCard holding all pages
```

Single-page mode (`multiPageModeEnabled == false`) is the default and
auto-summarizes immediately after capture.

## Capture Modes

`CaptureMode` (`DocumentReader/DocumentReadingResult.swift`) drives the Vision
profile, the prompt, *and* the stream resolution.

| Mode | Boundary required | Text pipeline | Notes |
|------|-------------------|---------------|-------|
| `.document` | yes | yes | The default page-scanning profile |
| `.whiteboard` | no | yes | Image can stand alone — see below |
| `.barcode` | no | no | Reads the preview directly, never captures a still |

`canStandOnImageAlone` is true only for whiteboards: marker handwriting is where
`VNRecognizeTextRequest` is weakest, so a board with a diagram and four words
routinely yields no text at all — yet it is exactly what the user meant to
capture, and the model can read it from the image.

Whiteboard mode deliberately *inverts* the OCR profile: no grayscale (marker
colour carries meaning) and no contrast boost (it amplifies glare on a glossy
surface).

## DocumentReaderProcessor Configuration

Defaults on the type; `LibraryScannerView.configureProcessorForDistanceMode()`
overwrites them per mode on every mode or toggle change.

| Parameter | Default | Purpose |
|-----------|---------|---------|
| `documentConfidenceThreshold` | 0.5 | Minimum detection confidence |
| `textConfidenceThreshold` | 0.2 | OCR confidence |
| `stableFramesRequired` | 8 | Frames the document must hold still |
| `stabilityThreshold` | 0.03 | Maximum boundary movement allowed |
| `targetProcessingDimension` | 2500 | Image size handed to Vision |
| `minimumTextLines` | 2 | Minimum lines to accept a capture |
| `minimumCharacters` | 30 | Minimum characters to accept a capture |

### Per-mode profiles (what is actually applied)

| Setting | Close-up | Distance (default) | Whiteboard |
|---------|----------|--------------------|------------|
| `targetProcessingDimension` | 2000 | 3500 | 3000 |
| `preprocessImage` | no | yes | no |
| `convertToGrayscale` | no | yes | no |
| `useAdaptiveThreshold` | no | yes | no |
| `textConfidenceThreshold` | 0.4 | 0.2 | 0.15 |
| `documentConfidenceThreshold` | 0.5 | 0.35 | 0.25 |
| `minimumTextLines` | 3 | 1 | 1 |
| `minimumCharacters` | 50 | 15 | 1 |
| `stabilityThreshold` | 0.03 | 0.03 | 0.05 |
| `stableFramesRequired` | 8 | 8 | 10 |

Distance mode is on by default. Preprocessing affects the OCR copy and the
saved thumbnail; the model always receives the un-preprocessed `visionImage`.

## Stability Tracking

```
Boundary detected → compare corners frame to frame
        ↓
movement < stabilityThreshold → stableFrameCount++
        ↓
stabilityProgress = stableFrameCount / stableFramesRequired
        ↓
haptic feedback at 25% / 50% / 75%
        ↓
100% → trigger high-res capture
```

Overlay colours: white (no document), cyan (detected), yellow (>50% stable),
green (ready).

## Stream Quality

`WearablesManager.matchPreviewQuality(to:)` maps capture mode to
`PreviewQuality`: `.framing` for anything that captures a still, `.detail` for
barcode mode, which reads the frames themselves.

**Do not raise the resolution of the `.framing` configuration.** Taking a still
while streaming above `.low` ends video on the glasses and it never comes back —
measured on device, frames stop at the capture while `Stream.state` keeps
reporting `.streaming`. The codec is `.raw` for a related reason: HEVC frames
come back as nil from `VideoFrame.makeUIImage()` without a custom decoder. The
long-form explanation, including the MWDATCore link-lease mechanism behind it,
is in the `streamConfiguration` doc comment — read it before touching stream
config.

Configuration is fixed when the camera is added, so a quality change rebuilds
the camera (`rebuildCameraHoldingLastFrame`) rather than mutating the stream.

## Key Data Models

```swift
// SwiftData — the only two persisted types
@Model SummaryCard {
    id, title, summary, keyPoints: [String], sourceText
    visualDescription: String?      // diagrams/charts/tables seen in the image
    pageNumber: Int?
    thumbnailData: Data?            // @Attribute(.externalStorage)
    createdAt
    deck: SummaryDeck?
}

@Model SummaryDeck {
    id, title, deckDescription, colorHex
    cards: [SummaryCard]            // cascade delete
    createdAt, lastAccessedAt, isQuickCapture
    deckSummary, deckKeyPoints, summaryGeneratedAt    // cached deck summary
    flashcardsData: Data?, flashcardsGeneratedAt      // cached flashcards (JSON)
}
```

Staleness is computed, not stored: `isSummaryOutdated`, `areFlashcardsOutdated`,
`cardsAddedSinceSummary`, `cardsAddedSinceFlashcards` all compare card
`createdAt` against the generation timestamp.

```swift
// In-memory only
struct Flashcard          { id, front, back, sourceCardTitle, category }
struct QuizQuestion       { id, question, options, correctAnswerIndex, sourceCardTitle }
struct FlashcardStudyResult / QuizResult   // session results, computed score

// Document processing
struct DocumentReadingResult {
    documentBoundary: DocumentBoundary?
    correctedImage: UIImage?    // preprocessed — OCR input and thumbnail
    visionImage: UIImage?       // un-preprocessed — what the model sees
    extractedText, textBlocks: [RecognizedTextBlock]
    timestamp, processingTimeMs
}
struct DocumentBoundary   { topLeft/topRight/bottomRight/bottomLeft, confidence }
struct RecognizedBarcode  { payload, symbology, isISBN }

// Generated output
@Generable DocumentSummaryOutput { summary, keyPoints, suggestedTitle,
                                   documentType, visualDescription }
@Generable DeckSummaryOutput     { summary, keyThemes, cardCount }
@Generable ScannedBookCode       { code, isISBN, recognizedTitle }

// States
enum DocumentReaderState { idle, scanning, detectingDocument, processingDocument,
                           documentDetected, readingText, reading, complete, error }
enum SummarizerState     { idle, preparing, summarizing, complete, error }
enum AppleModelTier      { onDevice, privateCloudCompute }
enum SummarizationProvider { onDevice, privateCloudCompute, openAI }
```

Flashcards and quizzes are not SwiftData models. Flashcards are cached as a JSON
blob on the deck; quiz questions are regenerated every session.

## File Structure

```
Smart Glasses/
├── Smart_GlassesApp.swift          # Entry, URL handling, indexer startup
├── SharedModelContainer.swift      # The SwiftData container (app + intents)
├── WearablesManager.swift          # Glasses singleton
├── WearablesConfig.swift           # Meta SDK initialization
├── PhoneCameraManager.swift        # AVFoundation fallback camera
├── AppIntents.swift                # ScanDocument / CapturePhoto + shortcuts provider
│
├── Models/
│   ├── SummaryCard.swift           # @Model
│   ├── SummaryDeck.swift           # @Model + Color(hex:)
│   ├── Flashcard.swift             # struct + study result
│   └── QuizQuestion.swift          # struct + quiz result
│
├── DocumentReader/
│   ├── DocumentReaderProcessor.swift  # Vision pipeline, auto-capture, multi-page
│   └── DocumentReadingResult.swift    # Results, CaptureMode, capture rules
│
├── Services/
│   ├── LLMProvider.swift           # Protocol (only OpenAI conforms — see below)
│   ├── StreamingSummarizer.swift   # Orchestrator and router
│   ├── AppleModelProvider.swift    # Tiers, sessions, error classification
│   ├── OpenAIProvider.swift        # Chat, SSE streaming, TTS, JSON parsing
│   ├── TokenBudget.swift           # Context fitting, greedy batch packing
│   ├── PageVisionSupport.swift     # Image prep + per-mode prompt construction
│   ├── FlashcardGenerator.swift    # Study-mode generation
│   ├── QuizGenerator.swift         # Study-mode generation
│   ├── BookBarcodeScanner.swift    # ISBN → deck title
│   ├── PDFImporter.swift           # PDFKit text + thumbnails
│   ├── PDFGenerator.swift          # Export
│   ├── StudyEntityIndexer.swift    # Spotlight reindex on SwiftData save
│   └── KeychainHelper.swift        # OpenAI API key storage
│
├── Intents/
│   ├── StudyEntities.swift         # AppEntity + IndexedEntity + StudyEntityStore
│   └── StudyIntents.swift          # ReadCard, SummarizeDeck
│
├── Audio/
│   └── VoiceFeedbackManager.swift  # TTS (Apple + OpenAI), haptics, routing
│
└── Views/
    ├── MainTabView.swift              # Tabs + stream and speech lifecycle
    ├── SettingsView.swift             # Connection, scanning, voice, provider
    ├── DocumentBoundaryOverlay.swift  # Boundary polygon + stability ring
    ├── PreviewSamples.swift           # #if DEBUG preview fixtures
    │
    ├── DeckLibrary/
    │   ├── DeckLibraryView.swift      # Library grid
    │   ├── DeckDetailView.swift       # Card carousel, playback, study entry
    │   ├── LibraryScannerView.swift   # Scanning screen (and the scan pipeline)
    │   ├── PDFImportView.swift        # Page-by-page import + summarize
    │   ├── BookDeckSheet.swift        # Create a deck from a scanned ISBN
    │   └── PhoneCameraPreviewLayer.swift
    │
    ├── DocumentScanner/
    │   └── CardPreviewSheet.swift     # Save-card dialog, deck picker
    │
    ├── FlashcardMode/
    │   ├── FlashcardView.swift        # Session host
    │   ├── FlashcardCardView.swift    # Flip card
    │   └── FlashcardStudyResultsView.swift
    │
    └── QuizMode/
        ├── QuizView.swift             # Session host
        └── QuizResultsView.swift
```

## Settings (`@AppStorage` keys)

There is no settings model type — services read `UserDefaults` keys directly, so
a key rename has to be chased across both views and services.

| Key | Default | Read by |
|-----|---------|---------|
| `selectedProvider` | `"apple"` | SettingsView, StreamingSummarizer, PDFImportView |
| `useVisionSummarization` | `true` | SettingsView, StreamingSummarizer |
| `openAIModel` | `"gpt-4o-mini"` | SettingsView, OpenAIProvider |
| `openAIVoice` | `"nova"` | SettingsView, VoiceFeedbackManager |
| `appleVoiceIdentifier` | `"best"` | SettingsView, VoiceFeedbackManager |
| `distanceModeEnabled` | `true` | SettingsView, LibraryScannerView |
| `multiPageModeEnabled` | `false` | SettingsView, LibraryScannerView |
| `autoSummarize` | `true` | SettingsView, scanner |
| `speakSummaries` | `false` | SettingsView, scanner |
| `captureMode` | `"document"` | LibraryScannerView |
| `hideOpenAIRecommendation` | `false` | PDFImportView |

The OpenAI API key is **not** in `UserDefaults` — it lives in the Keychain via
`KeychainHelper`.

## Siri, Shortcuts and Spotlight

| Intent | File | Opens app |
|--------|------|-----------|
| `ScanDocumentIntent` | AppIntents.swift | yes |
| `CaptureGlassesPhotoIntent` | AppIntents.swift | yes |
| `ReadCardIntent` | Intents/StudyIntents.swift | no |
| `SummarizeDeckIntent` | Intents/StudyIntents.swift | no |

`SummaryCardEntity` / `SummaryDeckEntity` are `AppEntity + IndexedEntity`, which
serves both Siri parameter resolution and Spotlight
(`CSSearchableItemAttributeSet`). `sourceText` is deliberately **excluded** from
the Spotlight attribute set — `StudyEntityTests` guards that.

Two things to know before touching lookup:

- `StudyEntityStore.searchTerms` strips filler words because Siri passes whole
  spoken phrases ("the notes about photosynthesis"). Matching the raw string
  finds nothing.
- Matching uses `localizedStandardContains`, which folds case *and* diacritics
  and handles prefixes, so "mitochondria" matches "Mitochondrial respiration".
- Filtering happens in Swift rather than a `#Predicate` because the rules reach
  across relationships and into arrays, which the predicate compiler can't do.

`StudyEntityIndexer.startObservingChanges()` runs at launch and reindexes on
every SwiftData save, so a card is searchable the moment it's scanned.

Deep links: `smartglasses://scan`, `smartglasses://connect`. MWDAT URLs go to
`Wearables.shared.handleUrl`.

## Key Patterns

1. **Singletons** for process-wide resources (glasses, audio, navigation,
   container); **per-view `@StateObject`** for pipeline objects.
2. **`@MainActor`** on essentially every manager and processor.
3. **`ObservableObject` + `@Published` + Combine**, not the `@Observable` macro.
4. **SwiftData `@Query`** in views; `FetchDescriptor` in intents.
5. **async/await** with explicit `Task` cancellation (`currentTask?.cancel()`).
6. **Frame throttling** — every 3rd frame reaches Vision.
7. **Graceful degradation everywhere**: PCC → on-device → extractive; glasses →
   phone camera; `@Generable` → hand-rolled JSON parsing.
8. **Lifecycle centralized in `MainTabView`** — it starts/stops the stream and
   stops speech on tab change. Speech outlives the view that started it (the
   synthesizer and the OpenAI player are on a singleton), and per-view
   `onDisappear` fires inconsistently inside an inactive tab's navigation stack.
   Don't move this back into individual views.

## Known Rough Edges

Worth knowing before you work in here; none of it is load-bearing in a way that
should stop a change.

- **`LibraryScannerView` is ~1,400 lines and holds the scan pipeline.** Four
  `@StateObject`s, camera-source selection, capture → OCR → summarize → card
  construction → save, plus multi-page UI state. The pipeline logic is in
  `handleCapturedPhoto` / `startSummarization` / `finishAndSummarize` /
  `createCardAndShowSelector`. It is the least-tested part of the app.
- **`LLMProvider` is a half-built abstraction.** Only `OpenAIProvider` conforms;
  the Apple paths bypass it. Provider routing is hand-written `if
  selectedProvider == "openai"` branching repeated in `StreamingSummarizer`,
  `FlashcardGenerator` and `QuizGenerator`, each with its own
  OpenAI/Apple/fallback triplet. Changing routing means changing three places.
- **Two `DocumentReaderProcessor` instances exist.**
  `WearablesManager.documentReaderProcessor` is wired up with Combine
  subscriptions into `latestDocumentResult`, but the scan flow uses the one
  `LibraryScannerView` creates. The manager's copy is effectively unused by the
  scanner.
- **Services depend on `UserDefaults` string keys**, which makes provider
  behavior awkward to pin in tests and previews.

## Tests

`Smart GlassesTests` is a Swift Testing bundle hosted by the app. It uses a
**file-system synchronized group**, so a new `.swift` file dropped in the folder
is picked up automatically — there is nothing to register in the project file.

```
xcodebuild test -project "Smart Glasses.xcodeproj" -scheme "Smart Glasses" \
  -destination 'platform=iOS Simulator,id=<an iOS 27 sim UDID>'
```

Target simulators by UDID: several share the name "iPhone 17 Pro" across iOS
17/26/27 and `name=` resolves to one that fails the iOS 27 deployment target.

| Suite | Covers |
|-------|--------|
| `CaptureRulesTests` | `isSummarizable` / `canStandOnImageAlone`, `CaptureMode`, ISBN detection |
| `SummarizationProviderTests` | `SummarizationProvider` raw values, tier mapping, display labels |
| `SearchMatchingTests` | `StudyEntityStore.searchTerms` / `matches` — Siri and Spotlight fallback lookup |
| `TokenBudgetTests` | Budget arithmetic and greedy batch packing |
| `DocumentBoundaryTests` | Vision (bottom-left) → SwiftUI (top-left) coordinate conversion |
| `DeckTests` | Summary/flashcard staleness, aggregation, hex colors |
| `SummaryCardTests` | Spoken text, preview truncation |
| `StudyEntityTests` | What Spotlight is given, including the deliberate `sourceText` exclusion |
| `PageVisionImageTests` | Attachment downscaling |
| `PreviewSamplesTests` | The preview fixtures themselves |

Two seams exist purely for tests, both with defaults so callers are unaffected:
`DocumentReadingResult.isSummarizable(in:visionSupported:)` and
`TokenBudget.pack(_:into:measuring:)`. The real values depend on the device's
model variant and tokenizer, which vary between devices on the same OS.

Tests must stay free of model inference, network, and glasses hardware.

## Previews

Every file in `Views/` has at least one `#Preview`. Shared fixtures live in
`Views/PreviewSamples.swift` (`#if DEBUG`, so none of it ships):

| Fixture | Use |
|---------|-----|
| `PreviewSamples.container` | In-memory store seeded with 3 decks / 5 cards — attach with `.modelContainer(PreviewSamples.container)` |
| `PreviewSamples.deck` / `.card` | A populated deck and one of its cards |
| `PreviewSamples.flashcards` / `.quizQuestions` / `.quizResult(correct:)` / `.flashcardStudyResult` | Study-mode content |
| `PreviewSamples.pdfURL` | A real 3-page PDF on disk for the import flow |
| `PreviewSamples.scannedBook` / `.documentBoundary` | Scanning fixtures |

Two views cannot show their happy path in a preview, by nature rather than
oversight: `QuizView` always calls the model (questions aren't cached the way
flashcards are), so it settles on the generating state; `PhoneCameraPreviewLayer`
renders black because previews have no camera. Both are labelled as such.

The sample deck ships with **cached flashcards** so `FlashcardView` loads from
cache rather than waiting on a model the canvas can't run. `PreviewSamplesTests`
guards the fixtures themselves — a preview that compiles can still crash the
canvas, and that isn't caught by a build.

## Common Tasks

| Task | Location |
|------|----------|
| Adjust OCR sensitivity | `LibraryScannerView.configureProcessorForDistanceMode()` (per-mode profiles), defaults on `DocumentReaderProcessor` |
| Add a capture mode | `CaptureMode`, the profile function above, `matchPreviewQuality`, `PageVisionPrompt` |
| Change summarization prompts | `StreamingSummarizer.documentInstructions` / `.deckInstructions`, `PageVisionPrompt` |
| Change provider routing | `StreamingSummarizer.summarize()` — and the matching branches in `FlashcardGenerator` / `QuizGenerator` |
| Add an LLM provider | `SummarizationProvider` (keep raw values stable), `AppleModelProvider` or a new `LLMProvider`, plus all three routing sites |
| Change flashcard/quiz generation | `FlashcardGenerator` / `QuizGenerator` |
| Change TTS behavior | `VoiceFeedbackManager` (Apple voices and the OpenAI TTS extension) |
| Add deck colors | `SummaryDeck.presetColors` |
| Change auto-capture timing | `stableFramesRequired` / `stabilityThreshold` |
| Change stream resolution | `WearablesManager.streamConfiguration` — read the doc comment first |
| Change PDF layout | `PDFGenerator` |
| Add a Siri intent | `Intents/StudyIntents.swift` + `SmartGlassesShortcuts` |
| Change what Spotlight indexes | `StudyEntities.swift` `attributeSet` (and update `StudyEntityTests`) |
| Add a tab | `MainTabView` + `AppTab` |

## Dependencies

| Framework | Purpose |
|-----------|---------|
| MWDATCore, MWDATCamera | Meta Wearables SDK |
| SwiftUI / SwiftData | UI and persistence |
| Vision | Document segmentation, OCR, barcode detection |
| CoreImage | Perspective correction, preprocessing |
| AVFoundation | Phone camera, audio session, TTS |
| PDFKit | Import and export |
| FoundationModels | On-device + Private Cloud Compute summarization (iOS 26+) |
| AppIntents / CoreSpotlight | Siri and search |
| Security | Keychain (OpenAI API key) |

## Reference Docs

| File | Read it before |
|------|----------------|
| `AGENTS.md` | Touching any MWDAT SDK code — session lifecycle, `Stream`/`Camera` setup, photo capture, permissions/registration, MockDeviceKit, Display, Info.plist keys. Verbatim copy of the upstream [meta-wearables-dat-ios](https://github.com/facebook/meta-wearables-dat-ios) AGENTS.md; treat it as the API source of truth over memory. |
| `AppleFoundationModels.md` | Changing summarization, guided generation, or tier selection. |
