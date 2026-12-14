# TASK: Build and Deliver ABB PanelSight — Production-Ready Industrial Inspection System

## 1. Role and working environment

Act as a senior software architect, computer vision engineer, AI integration engineer, Python developer and software quality assurance engineer.

You are responsible for designing, implementing, testing, documenting and delivering a complete working software application in your own available execution environment.

You do not have direct read/write access to my local computer or existing local project.

However, you may have read access to the following GitHub repository:

https://github.com/vipulahire1357-png/ABB-Inspection-System

If repository access is available, retrieve and analyze its contents before implementation.

If repository access is unavailable, use the technical specifications provided in this prompt to independently reconstruct the application. Clearly document which existing functionality could not be verified.

Do not depend on my local filesystem, existing virtual environment, unpublished files, trained model weights or private credentials.

Do not modify, commit to or push anything to my GitHub repository.

## 2. Primary objective

Build a complete, standalone, production-oriented version of ABB PanelSight for AI-assisted visual inspection of electrical panels and switchgear assemblies.

The system must verify:

- Right device.
- Right device ID.
- Right ferrule.
- Right ferrule ID.
- Right terminal assignment.
- Right physical position.
- Right orientation, wherever visually verifiable.

Implement all five Gemini API harness optimization techniques:

1. Tight ROI cropping.
2. Set-of-Mark visual overlays.
3. Prompt and context caching.
4. Strict structured outputs and minimal thinking.
5. Asynchronous concurrent crop verification.

Additionally, implement deterministic Golden Reference comparison, inspection reporting, auditability, security, error handling and automated testing.

**The final deliverable must be a downloadable ZIP containing the complete working project, not just code snippets, individual modules, a design document or an implementation plan.**

## 3. Understand the existing project

Analyze the GitHub repository if accessible.

Important existing files:

- `main.py`
- `README.md`
- `ABB_README.md`
- `requirements.txt`
- `.env.example`
- `find_abby_endpoint.py`
- `test images/`

The existing application implements:

- Python-based local desktop application.
- Tkinter image selection interface.
- Multiple image selection.
- Manual ROI cropping.
- Pillow image preprocessing.
- ABB Abby API integration.
- Asynchronous HTTPX requests.
- Configurable API endpoint and model.
- Concurrent image processing.
- Retry handling.
- Device detection.
- Device ID extraction.
- Ferrule detection and OCR.
- Normalized bounding-box conversion into original image coordinates.
- Annotated image generation.
- JSON extraction using `panelsight.image.v1`.
- Metrics CSV.
- Batch summary JSON.
- ZIP export.

The existing implementation is primarily a visual extraction prototype.

The upgraded application must provide actual reference-based inspection, rather than merely extracting visual information.

Important: The repository documentation mentions Gemini, but the current implementation uses the ABB internal Abby API gateway. Native Gemini API capabilities must not be assumed to work through Abby.

## 4. Development constraints

Build the application using:

- Python 3.11 as the primary supported version.
- Tkinter for the local desktop interface.
- OpenCV for computer vision and visual overlays.
- Pillow for image processing.
- Pydantic for strict data validation.
- HTTPX for Abby API integration.
- Official `google-genai` SDK for native Gemini integration.
- asyncio for concurrent processing.
- SQLite for durable local inspection records.
- Pytest for automated testing.

The target operating system is Windows 10/11.

The development environment available to you may be Linux or another operating system. Develop and test cross-platform core functionality wherever possible.

Constraints:

- No Node.js.
- No React.
- No mandatory Docker.
- No mandatory cloud server.
- No mandatory GPU.
- No mandatory model training.
- No mandatory paid service other than the explicitly configured vision API.
- No hardcoded API credentials.
- No dependency on my existing project folder.
- No unnecessary architectural complexity.

The core application must operate without trained YOLO or OCR model weights.

Optional local detection and OCR adapters may be included, but they must not block the main workflow.

## 5. Target application architecture

Implement a modular, maintainable architecture.

Suggested project structure:

```text
ABB_PanelSight/
│
├── main.py
├── setup.bat
├── run.bat
├── test.bat
├── demo.bat
├── requirements.txt
├── requirements-dev.txt
├── .env.example
├── .gitignore
├── README.md
├── CHANGELOG.md
├── VERSION
│
├── panelsight/
│   ├── __init__.py
│   ├── config.py
│   ├── domain/
│   ├── imaging/
│   │   ├── preprocessing.py
│   │   ├── quality.py
│   │   ├── roi.py
│   │   ├── coordinates.py
│   │   └── set_of_mark.py
│   ├── detection/
│   ├── providers/
│   │   ├── base.py
│   │   ├── abby.py
│   │   ├── gemini.py
│   │   ├── mock.py
│   │   └── capabilities.py
│   ├── prompts/
│   ├── caching/
│   ├── verification/
│   ├── inspection/
│   ├── storage/
│   ├── reporting/
│   ├── ui/
│   └── utils/
│
├── references/
│   ├── golden_reference.schema.json
│   └── example_reference.json
│
├── data/
│   └── .gitkeep
│
├── sample_images/
│
├── output/
│   └── .gitkeep
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── regression/
│   └── fixtures/
│
├── scripts/
│   ├── benchmark.py
│   ├── health_check.py
│   └── smoke_test.py
│
└── docs/
    ├── ARCHITECTURE.md
    ├── INSPECTION_WORKFLOW.md
    ├── GOLDEN_REFERENCE.md
    ├── API_INTEGRATION.md
    ├── DEPLOYMENT.md
    ├── OPERATOR_SOP.md
    ├── TESTING_AND_ACCEPTANCE.md
    ├── TROUBLESHOOTING.md
    └── BUILD_REPORT.md
```

This structure is a guideline. Adjust it when necessary, but maintain clear separation of responsibilities.

Every included Python module must contain working implementation where required by the application.

Do not create empty placeholder modules to make the architecture appear complete.

## 6. End-to-end inspection workflow

Implement the following complete workflow:

1. Start application.
2. Select or import an approved Golden Reference.
3. Select one or multiple panel images.
4. Validate image quality.
5. Select or automatically propose inspection ROIs.
6. Identify device, device ID, terminal rows and ferrule candidates.
7. Generate tight inspection crops.
8. Generate numbered Set-of-Mark overlays.
9. Construct provider-compatible verification requests.
10. Process independent crops concurrently.
11. Validate structured API responses.
12. Associate observations with physical candidates.
13. Compare observations against Golden Reference.
14. Identify mismatches and incomplete evidence.
15. Generate PASS, FAIL, REVIEW or ERROR results.
16. Display annotated visual evidence.
17. Save inspection records.
18. Export JSON, images, metrics and inspection ZIP.

All stages must be connected into a working application.

Do not implement isolated features without integrating them into the complete workflow.

## 7. Technique 1 — Tight ROI cropping

Implement precise ROI cropping using OpenCV and Pillow.

Support:

- Manual ROI selection.
- Multiple ROIs per image.
- Device ROI.
- Device ID ROI.
- Upper terminal row ROI.
- Lower terminal row ROI.
- Individual ferrule ROI.
- Suspected mismatch ROI.
- General inspection ROI.

Requirements:

- Preserve original images.
- Preserve original image coordinates.
- Maintain crop-to-original coordinate transformations.
- Support configurable crop padding.
- Prevent invalid and empty crops.
- Preserve aspect ratio.
- Avoid unnecessary image downscaling.
- Preserve small printed text.
- Support configurable JPEG quality and PNG encoding.
- Detect blur, glare, underexposure and insufficient image resolution where feasible.
- Retain enough surrounding context to identify physical terminal relationships.

Implement automatic candidate generation using available visual geometry or a first-pass vision extraction request.

When automatic candidate generation is unreliable, provide manual selection and correction.

Do not fabricate bounding boxes.

Each crop must have a unique ID and traceable source image information.

Example:

```json
{
  "crop_id": "roi_001",
  "source_image_id": "image_001",
  "roi_type": "lower_terminal_row",
  "bbox_xyxy_px": [100, 200, 900, 450],
  "padding_px": 12,
  "status": "ready"
}
```

## 8. Technique 2 — Set-of-Mark visual overlays

Implement numbered visual overlays using OpenCV.

Draw thin bounding boxes around candidate regions and assign stable identifiers:

- [1]
- [2]
- [3]
- [4]

Requirements:

- Stable marker-to-candidate mapping.
- Deterministic marker ordering.
- Configurable line thickness and font size.
- Prevent labels from obscuring ferrule text.
- Avoid overlapping annotations where possible.
- Preserve marked and unmarked crops separately.
- Retain original image coordinates.
- Support visual preview before API submission.

Marker mapping example:

```json
{
  "marks": [
    {
      "mark": 1,
      "candidate_id": "ferrule_001",
      "bbox_xyxy_px": [120, 220, 180, 260]
    },
    {
      "mark": 2,
      "candidate_id": "ferrule_002",
      "bbox_xyxy_px": [200, 220, 260, 260]
    }
  ]
}
```

The AI model must refer to these exact marker identifiers.

Never assume marker order proves electrical connectivity or terminal identity.

## 9. Technique 3 — Prompt and context caching

Separate prompts into:

A. Static inspection rules.

B. Approved Golden Reference information.

C. Dynamic crop-specific instructions and images.

Keep repeated prompt prefixes stable and version-controlled.

Implement a provider-capability-aware caching system.

For native Gemini:

- Support implicit caching where available.
- Support explicit caching where supported.
- Verify model-specific cache requirements using official documentation if accessible.
- Implement cache expiration and TTL handling.
- Invalidate caches when the model, rules or reference revision changes.
- Record actual cached-token usage where exposed.
- Fall back to uncached execution when caching is unavailable.
- Never artificially inflate prompts to meet caching thresholds.

For Abby:

- Use caching only if supported by the verified gateway capabilities.
- Do not send unsupported native Gemini parameters.
- Provide a reliable no-cache fallback.

Use SHA-256 hashes for reference and prompt version identification.

Avoid biasing OCR by unnecessarily showing the expected label to the observation model. Prefer blind transcription first, followed by deterministic comparison against the expected label.

Caching must improve efficiency without compromising inspection correctness.

## 10. Technique 4 — Strict structured outputs and minimal thinking

Implement strict Pydantic schemas for model observations.

Example response:

```json
{
  "observations": [
    {
      "mark": 1,
      "status": "READABLE",
      "detected_label": "-BAR1-L1",
      "issue": null
    },
    {
      "mark": 2,
      "status": "UNREADABLE",
      "detected_label": null,
      "issue": "GLARE"
    }
  ]
}
```

Requirements:

- Reject unexpected fields.
- Reject invalid marker IDs.
- Reject duplicate marker observations.
- Reject missing required observations.
- Reject malformed and truncated responses.
- Validate types and permitted status values.
- Never silently discard malformed detections.
- Never guess unreadable characters.

For native Gemini:

- Use the official `google-genai` SDK.
- Use supported structured-output configuration.
- Use the lowest supported thinking setting that meets inspection accuracy requirements.
- Make thinking configuration model-specific.
- Validate responses locally even when server-side schema enforcement is available.

For Abby:

- Preserve the existing supported image payload format.
- Use strict response schemas if supported.
- Otherwise use JSON object mode with strict local validation.
- Do not silently weaken validation.

Use compact responses to reduce output tokens and latency.

The AI model is responsible for observations. The deterministic Python verification engine is responsible for final inspection decisions.

## 11. Technique 5 — Asynchronous concurrency

Implement asynchronous processing of independent crops.

Requirements:

- Shared reusable API clients.
- asyncio-based execution.
- Default maximum concurrency of 3.
- Configurable concurrency limits.
- Bounded request queues.
- Request timeouts.
- Overall inspection deadlines.
- Exponential backoff with jitter.
- Retry-After handling.
- Cancellation support.
- Rate-limit handling.
- Deterministic result ordering.
- Proper client cleanup.
- Unique request correlation IDs.
- Idempotent inspection job identifiers.

Retry transient network and server failures only.

Do not repeatedly retry invalid credentials, unsupported models or permanently invalid requests.

Do not hold concurrency permits unnecessarily during retry delays.

A failed crop request must never generate an automatic PASS.

## 12. Vision provider architecture

Implement three interchangeable providers:

### AbbyVisionProvider

For ABB's internal Abby API gateway.

Support configurable:

- API key.
- Base URL.
- Chat endpoint.
- Authentication header.
- Authentication scheme.
- Model identifier.
- Image payload format.
- JSON response mode.
- Timeout.
- Retry limits.
- Concurrency.

Preserve compatibility with the repository's existing Abby image format where verified.

### NativeGeminiVisionProvider

For Google's native Gemini API.

Support:

- Official SDK.
- Configurable model.
- Structured responses.
- Model-specific thinking configuration.
- Supported context caching.
- Token usage reporting.
- Asynchronous requests.

External processing of ABB images must require appropriate authorization.

Never silently fall back from Abby to native Gemini.

### MockVisionProvider

Mandatory.

Implement a deterministic mock provider for:

- Demonstration.
- Offline execution.
- Automated testing.
- PASS scenarios.
- FAIL scenarios.
- REVIEW scenarios.
- ERROR scenarios.
- Invalid response simulation.
- Timeout and rate-limit simulation.

Mock results must be clearly labeled as simulated.

The project must be demonstrable without an API key.

Mock mode must never produce a real production release authorization.

## 13. Golden Reference engine

Implement a deterministic Golden Reference comparison system.

The reference must contain:

- Reference ID.
- Reference revision.
- Approval metadata.
- Device identity.
- Device type.
- Expected ferrule labels.
- Explicit terminal identities.
- Terminal-to-ferrule associations.
- Physical reading order.
- Position requirements.
- Orientation requirements.
- Required inspection coverage.

Illustrative example:

```json
{
  "reference_id": "BAR1",
  "revision": "1",
  "device_type": "VMR",
  "reading_order": "right_to_left",
  "upper_terminals": [
    {
      "terminal_id": "L1",
      "expected_ferrule": "-BAR1-L1"
    },
    {
      "terminal_id": "L2",
      "expected_ferrule": "-BAR1-L2"
    },
    {
      "terminal_id": "L3",
      "expected_ferrule": "-BAR1-L3"
    }
  ],
  "lower_expected_ferrules": [
    "-BAR1-15",
    "-BAR1-18",
    "-BAR1-14",
    "-BAR1-11"
  ]
}
```

This example is illustrative and must be identified as unapproved demonstration data.

Do not invent lower terminal identities or claim that the example is an approved ABB configuration.

Implement checks for:

- Incorrect device.
- Incorrect device ID.
- Missing device.
- Incorrect ferrule.
- Missing ferrule.
- Extra ferrule.
- Incorrect terminal assignment.
- Incorrect physical sequence.
- Incorrect orientation.
- Unreadable labels.
- Conflicting observations.
- Incomplete image coverage.

A missing detection is not automatically proof that a physical component is absent.

Spatial proximity alone is not proof of electrical connectivity.

Unverified physical relationships must result in REVIEW.

Use explicit reference-controlled normalization rules. Do not silently correct OCR characters to match expected labels.

## 14. Inspection decision engine

Implement separate execution and inspection states.

### PASS

All required observations are valid, required coverage is complete, the reference is approved, and all required checks match.

### FAIL

A sufficiently verified physical mismatch exists.

### REVIEW

Evidence is unreadable, incomplete, contradictory, ambiguous or insufficient to establish correctness.

### ERROR

A technical failure prevented inspection execution.

Technical errors must not erase confirmed mismatches already collected.

An incomplete inspection must never become PASS.

Maintain issue codes, evidence references and reasons for every verdict.

Implement authorized human review with a recorded reviewer identity, timestamp, reason and disposition.

Never overwrite the original automated result when a human review is recorded.

## 15. Desktop user interface

Build a clean, professional, minimal Tkinter application suitable for industrial inspection operators.

Required interface sections:

### Inspection setup

- Inspection ID.
- Project or panel identification.
- Operator identification.
- Golden Reference selection.
- Provider selection.
- Image upload.

### Image preparation

- Original image preview.
- Zoom and pan.
- Multiple ROI selection.
- ROI editing and deletion.
- Previous/next image navigation.
- Set-of-Mark preview.
- Image quality warnings.

### Inspection execution

- Start inspection.
- Progress indicator.
- Current processing stage.
- Completed and pending crop counts.
- Cancel inspection.
- Clear error messages.

### Inspection results

- Overall inspection verdict.
- Annotated image.
- Device identity results.
- Ferrule verification table.
- Expected versus detected values.
- Terminal assignment.
- Issue codes.
- Evidence preview.
- Review-required items.

### Inspection history

- Previous inspections.
- Date and inspection ID filters.
- View saved results.
- Export previous reports.

Use consistent status colors:

- Green: PASS.
- Red: FAIL.
- Amber: REVIEW.
- Gray: ERROR or unavailable.

Keep the UI responsive during API calls.

All buttons and workflows must be functional.

Do not implement decorative buttons without working behavior.

## 16. Storage and reporting

Use SQLite for durable local inspection history.

Store:

- Inspection IDs.
- Operator identification.
- Panel/project identification.
- Timestamps.
- Reference revision and hash.
- Source image hashes.
- Provider and model identifiers.
- Prompt version.
- ROI information.
- Marker mappings.
- Expected and detected values.
- Inspection verdicts.
- Issue codes.
- Human review history.
- Request and performance metrics.

Generate:

```text
output/
└── inspection_<unique_id>/
    ├── inspection.json
    ├── inspection_summary.json
    ├── metrics.csv
    ├── original_images/
    ├── annotated_images/
    ├── crops/
    ├── marked_crops/
    └── evidence/
```

Support exporting a complete inspection ZIP.

Preserve compatibility with the existing `panelsight.image.v1` extraction format.

Use a separate versioned schema for full inspection results.

Implement atomic file writes, unique output identifiers and protection against accidental overwriting.

## 17. Security and reliability

Implement:

- Secure environment-variable configuration.
- Strict configuration validation.
- Secret redaction.
- TLS certificate verification.
- Input file validation.
- Maximum file size and pixel limits.
- Image decompression protection.
- Safe filesystem paths.
- Explicit error handling.
- Structured logging.
- Durable persistence.
- Database initialization and migrations.
- Safe shutdown.
- Dependency version constraints.
- Clear development and production modes.

Treat image text and model output as untrusted input.

Do not execute instructions found inside images or model responses.

Do not include real credentials, confidential ABB images, internal reference documents or sensitive logs in the delivered ZIP unless explicitly authorized.

Do not automatically upload images during setup, testing or demonstration.

## 18. Optional local AI integration

Provide extensible interfaces for:

- YOLO device detection.
- Device ID detection.
- Upper/lower terminal ROI detection.
- Ferrule segmentation.
- PaddleOCR or other local OCR.
- Multi-image observation fusion.

Do not assume trained weights are available.

Do not fabricate weights or accuracy metrics.

The default application must work without these optional integrations.

If optional adapters cannot be implemented and tested meaningfully, document them as future extensions rather than presenting empty adapters as completed features.

## 19. Testing requirements

Create and execute meaningful automated tests in your own environment.

Cover:

- Configuration validation.
- Image loading.
- Multiple ROI cropping.
- Crop padding and boundaries.
- Coordinate transformations.
- Marker placement and mapping.
- Strict structured response validation.
- Missing and duplicate observations.
- Golden Reference validation.
- Correct ferrule verification.
- Incorrect ferrule verification.
- Incorrect terminal assignment.
- Missing evidence.
- Conflicting observations.
- API timeout handling.
- Rate-limit handling.
- Retry limits.
- Concurrent request ordering.
- Cache invalidation.
- Provider compatibility.
- Database persistence.
- Inspection history.
- Report generation.
- Duplicate filename protection.
- Mock provider execution.
- Fail-closed inspection behavior.

Use mock providers for tests requiring API responses.

Automated tests must not require real API credentials.

Run a complete offline end-to-end inspection using synthetic sample images and demonstration Golden References.

Test at least:

1. Successful matching inspection.
2. Confirmed mismatch.
3. Unreadable label.
4. Missing required evidence.
5. Invalid model response.
6. API failure.

If your environment does not support Windows GUI execution, test the core logic independently and clearly document that Windows GUI acceptance remains pending.

Do not claim tests passed unless they were actually executed.

## 20. Benchmarking

Implement a reproducible benchmark script.

Measure where applicable:

- Image preprocessing time.
- API latency.
- Queue delay.
- Total inspection latency.
- P50 and P95 latency.
- Input and output tokens.
- Cached tokens.
- Thinking tokens.
- API request count.
- Estimated cost using verified pricing.
- Exact ferrule label accuracy.
- False PASS rate.
- False FAIL rate.
- REVIEW rate.

Support comparison between:

A. Full-ROI baseline.

B. Tight cropping.

C. Cropping plus Set-of-Mark.

D. Cropping plus structured output.

E. Complete optimized pipeline.

Do not fabricate performance improvements.

When live API credentials or approved ground-truth datasets are unavailable, report the corresponding metrics as not measured.

## 21. Windows setup and execution

Create working Windows batch scripts.

### setup.bat

Must:

- Check for Python 3.11.
- Create a local `.venv`.
- Install required dependencies.
- Create required application directories.
- Initialize the database.
- Copy `.env.example` to `.env` only if `.env` does not already exist.
- Run a basic installation health check.
- Display clear success or failure messages.

Do not overwrite existing configuration.

Do not require administrator privileges.

### run.bat

Must:

- Verify the virtual environment exists.
- Start the application using the virtual environment's Python interpreter.
- Use paths relative to the extracted project directory.
- Handle paths containing spaces.
- Display actionable errors when setup is incomplete.

### demo.bat

Must:

- Start the application in explicitly labeled mock/demo mode.
- Require no API key.
- Use bundled synthetic sample images and demonstration references.
- Allow the complete inspection workflow to be demonstrated.

### test.bat

Must:

- Run the automated test suite.
- Display test results.
- Return an appropriate exit code.

Provide equivalent manual Python commands in README.md.

The application must not require the user to manually modify Python source files before running it.

## 22. Configuration

Include a complete `.env.example`.

Example configuration structure:

```env
APP_MODE=demo
VISION_PROVIDER=mock

ABBY_API_KEY=
ABBY_BASE_URL=https://api.abby.abb.com
ABBY_CHAT_PATH=/api/v1/chat/completions
ABBY_AUTH_HEADER=Authorization
ABBY_AUTH_SCHEME=Bearer
ABBY_MODEL=
ABBY_IMAGE_FORMAT=abby_file

GEMINI_API_KEY=
GEMINI_MODEL=

MAX_CONCURRENCY=3
MAX_RETRIES=3
REQUEST_TIMEOUT_S=120
MAX_LONG_SIDE=2048
JPEG_QUALITY=92

ENABLE_CONTEXT_CACHE=true
ENABLE_SET_OF_MARK=true
ENABLE_IMAGE_QUALITY_CHECK=true

ALLOW_EXTERNAL_IMAGE_PROCESSING=false
```

Adjust these variables to match the actual implementation.

Use verified model identifiers or require explicit configuration rather than inventing supported model names.

Production mode must reject mock providers, insecure TLS settings and unapproved references.

## 23. Documentation and SOP

Include complete documentation inside the project.

### README.md

Explain:

- Application purpose.
- Features.
- Architecture overview.
- System requirements.
- Installation.
- API configuration.
- Demo mode.
- Production mode.
- Execution.
- Testing.
- Troubleshooting.

### docs/OPERATOR_SOP.md

Document:

1. Prepare the inspection.
2. Confirm approved Golden Reference.
3. Capture clear panel images using approved plant procedures.
4. Import images.
5. Select or verify ROIs.
6. Preview numbered overlays.
7. Execute inspection.
8. Review detected versus expected results.
9. Interpret PASS/FAIL/REVIEW/ERROR.
10. Recapture or correct incomplete evidence.
11. Reinspect corrected assemblies.
12. Record authorized quality disposition.
13. Export and retain inspection evidence.

Clarify that visual inspection does not replace required electrical testing or plant safety procedures.

### docs/DEPLOYMENT.md

Include Windows deployment instructions, configuration, network requirements, data retention, backups, recovery and production acceptance requirements.

### docs/BUILD_REPORT.md

Include:

- Repository access status.
- Source files inspected.
- Existing features preserved.
- Features implemented.
- Architectural decisions.
- Commands executed.
- Actual test results.
- Benchmark results.
- Known limitations.
- Untested functionality.
- Required user configuration.
- Remaining production blockers.

## 24. Autonomous implementation procedure

Execute the work in your own environment in the following order.

Phase 1 — Retrieve and analyze the existing repository.

Phase 2 — Establish the project architecture and dependencies.

Phase 3 — Implement configuration, domain models and storage.

Phase 4 — Implement image preprocessing and ROI management.

Phase 5 — Implement Set-of-Mark overlays.

Phase 6 — Implement Abby, Gemini and mock providers.

Phase 7 — Implement structured outputs, caching and asynchronous processing.

Phase 8 — Implement Golden Reference comparison and decision logic.

Phase 9 — Implement the desktop UI.

Phase 10 — Integrate all direct and indirect workflows.

Phase 11 — Implement reporting, history and evidence export.

Phase 12 — Implement security and reliability safeguards.

Phase 13 — Execute automated tests and offline end-to-end demonstrations.

Phase 14 — Create documentation and Windows setup scripts.

Phase 15 — Package and validate the final ZIP.

Continue autonomously using reasonable engineering decisions.

Do not stop after providing an implementation plan.

Do not ask for API credentials merely to implement or test the application. Use the mock provider when credentials are unavailable.

If a required external capability cannot be verified, implement a safe configurable integration and explicitly document the limitation.

Prioritize a complete working core application over speculative or incomplete advanced features.

## 25. Final ZIP packaging requirements

Create a downloadable archive named:

`ABB_PanelSight_Production_v1.0.0.zip`

The ZIP must contain the complete project.

Include:

- All source code.
- All required modules.
- Dependency files.
- Configuration template.
- Windows setup and execution scripts.
- Synthetic demonstration images.
- Example Golden References.
- Database initialization logic.
- Automated tests.
- Documentation.
- Operator SOP.
- Build and testing report.

Do not include:

- Virtual environment directories.
- Python cache files.
- Real API keys.
- Real `.env` files.
- Git metadata.
- Temporary development files.
- Confidential production data.
- Unnecessary dependencies.
- Unlicensed model weights.
- Broken symbolic links.
- Absolute paths tied to your development environment.

Use relative paths throughout the application.

The ZIP must not depend on files outside the extracted project folder, except for documented system prerequisites and installed dependencies.

## 26. Final package validation

Before delivering the ZIP:

1. Create the complete archive.
2. Extract it into a fresh temporary directory.
3. Verify all required files exist.
4. Verify archive integrity.
5. Verify imports and dependencies.
6. Execute automated tests from the extracted directory.
7. Execute an offline smoke test from the extracted directory.
8. Generate and inspect a sample inspection report.
9. Verify no development-environment paths remain.
10. Verify no secrets are included.
11. Record the actual validation results.

If dependency installation or execution is restricted in your environment, clearly document the exact blocker and which validation steps remain unexecuted.

Do not claim that the ZIP was created unless an actual archive exists.

Do not claim that Windows setup was tested unless it was actually executed in a Windows environment.

## 27. Final deliverables

Your final response must contain:

### A. Downloadable project ZIP

`ABB_PanelSight_Production_v1.0.0.zip`

Provide an actual downloadable artifact link.

### B. Quick-start instructions

Explain how to:

1. Extract the ZIP.
2. Run `setup.bat`.
3. Run `demo.bat`.
4. Configure Abby or Gemini in `.env`.
5. Run `run.bat`.
6. Execute tests using `test.bat`.

### C. Implementation summary

Briefly describe:

- What was implemented.
- What existing functionality was preserved.
- How the five Gemini techniques were integrated.
- Application architecture.
- Actual test results.
- Remaining limitations.

### D. Production acceptance status

Clearly distinguish:

- Implemented and tested.
- Implemented but not externally verified.
- Requires real API credentials.
- Requires Windows acceptance testing.
- Requires approved ABB inspection references.
- Requires plant quality and IT approval.

## 28. Definition of done

The task is complete only when:

- A complete downloadable project ZIP exists.
- The project can be extracted independently.
- Installation instructions and setup scripts are included.
- The application does not require access to my original local project.
- The offline demonstration works in the tested environment.
- All five Gemini optimization techniques are implemented with provider-aware safeguards.
- Golden Reference verification is integrated.
- Inspection decisions are traceable to evidence.
- Missing or invalid evidence cannot produce a production PASS.
- Tests and documentation are included.
- Remaining production blockers are honestly documented.

Deliver a working software project, not a proposal.

Begin implementation now in your own environment.