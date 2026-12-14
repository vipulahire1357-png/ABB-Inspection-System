# TASK: Transform ABB PanelSight into a Production-Ready Hybrid Industrial Inspection System

## Repository

https://github.com/vipulahire1357-png/ABB-Inspection-System

You have full read/write access to the local repository.

**Objective:** Upgrade the existing ABB PanelSight application into a production-oriented visual inspection system for electrical control panels and switchgear assemblies.

Implement the five Gemini API harness techniques specified below while preserving existing functionality.

Do not create a separate demonstration project. Integrate the improvements into the current application.

Do not create new Git branches, push commits, or modify remote GitHub without explicit permission.

## 1. Understand the existing implementation first

Inspect all files and their interactions before editing:

- `main.py`
- `README.md`
- `ABB_README.md`
- `requirements.txt`
- `.env.example`
- `find_abby_endpoint.py`
- `test images/`

The current system already provides:

- Local image selection through Tkinter.
- Manual ROI selection.
- Pillow image cropping, resizing and JPEG encoding.
- ABB Abby API integration using asynchronous HTTPX.
- Configurable model and endpoint.
- Concurrent image processing through asyncio.
- Retry handling and structured extraction.
- Device, device ID and ferrule detections.
- Normalized bounding-box conversion into original image coordinates.
- JSON detection output using `panelsight.image.v1`.
- Image annotation, metrics CSV and ZIP export.

The current application does not yet provide complete Golden Reference-based electrical inspection.

**Important:** README documentation mentions Gemini, but the current execution path uses the Abby gateway. Inspect the actual code and choose the correct implementation based on verified provider capabilities.

Do not assume that the current Abby API supports all native Gemini API parameters.

## 2. Required production architecture

Refactor the application into maintainable Python modules, using a structure appropriate to the actual codebase.

Suggested logical components:

```text
panelsight/
  config/
  domain/
  imaging/
  detection/
  providers/
  verification/
  inspection/
  reporting/
  storage/
  ui/
tests/
docs/
main.py
requirements.txt
.env.example
```

Suggested responsibilities:

- config: validated application configuration.
- domain: Pydantic models and inspection entities.
- imaging: cropping, resizing, image quality, coordinate transforms.
- detection: candidates and visual detection adapters.
- providers: Abby and native Gemini integrations.
- verification: structured observations and Golden Reference comparison.
- inspection: orchestration, statuses, retry and escalation.
- reporting: JSON, annotated evidence, summary and metrics.
- storage: durable inspection records, reference versions and audit history.
- ui: operator-facing workflow.

Preserve the existing working command-line behavior and manual cropping interface.

Do not unnecessarily introduce Node.js, React or cloud infrastructure.

Python-only implementation is preferred.

## 3. Technique 1 — Tight ROI Cropping

Implement precise, configurable region cropping.

Requirements:

1. Preserve existing manual ROI selection.
2. Support multiple ROIs per original image.
3. Add automatic subdivision of a selected ROI when justified by visible geometry.
4. Support the following ROI types:
   - Device
   - Device ID
   - Upper terminal row
   - Lower terminal row
   - Ferrule
   - Suspected mismatch
   - General verification region
5. Accept detector-provided ROIs through an adapter.
6. Do not assume that trained YOLO models are present.
7. Maintain original image coordinates for every crop.
8. Add configurable padding and minimum dimensions.
9. Avoid truncating labels, terminals and relevant connection context.
10. Preserve text resolution rather than blindly downscaling every ROI.
11. Make image encoding configurable.
12. Preserve aspect ratio.
13. Reject invalid or empty crops with explicit errors.
14. Store crop provenance and mappings.
15. Detect blur, underexposure, severe glare and insufficient text resolution when feasible.

Store metadata including:

```json
{
  "crop_id": "roi_001",
  "source_image_id": "image_001",
  "roi_type": "lower_terminal_row",
  "bbox_xyxy_px": [100, 200, 900, 450],
  "coordinate_system": "original_image_pixels",
  "padding_px": 12,
  "status": "ready"
}
```

All coordinates must be traceable to the original image.

Never replace the original image with a transformed copy.

## 4. Technique 2 — Set-of-Mark Visual Overlay

Implement OpenCV-based numbered visual annotations.

For every verification crop:

- Draw thin, clearly visible rectangular outlines.
- Assign stable numbers: `[1]`, `[2]`, `[3]`, etc.
- Use the same numbers across prompts, results and reports.
- Preserve explicit mapping between marker number, candidate ID, bounding box and original image.
- Place marker labels outside the printed text wherever possible.
- Prevent overlapping labels and major visual obstruction.
- Support configurable line thickness and marker size.
- Use consistent ordering, such as physical left-to-right or right-to-left, according to the approved device-specific reference.
- Never use enumeration order as a substitute for physical terminal identity.
- Keep unmarked and marked images as separate evidence.

Create a mapping such as:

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

Create a visual test showing that marker placement does not obscure the information being inspected.

Use OpenCV for this feature.

## 5. Technique 3 — Prompt and Context Caching

Introduce reusable inspection instructions.

Maintain separate components:

A. Static inspection rules.

B. Device-specific approved Golden Reference.

C. Dynamic per-crop image and task information.

Keep repeated prompt content stable and versioned.

Use cryptographic hashes to identify the exact approved reference and rule set.

Implement a provider-capability-aware caching layer.

For native Gemini:

- Support implicit caching where available.
- Support explicit caching only when the selected model/API supports it.
- Check model-specific minimum token counts, TTL behavior and pricing using current official documentation.
- Do not artificially enlarge prompts to force caching.
- Handle expired and invalid cache references.
- Invalidate stale cache entries when rules or reference versions change.
- Record cache usage and cached-token counts where available.
- Fall back to normal requests without affecting correctness.

For Abby:

- Verify whether the gateway actually supports caching.
- Do not send unsupported Gemini-specific cache parameters.
- Provide a documented no-cache fallback.

Never assume caching is active solely because repeated prompts were submitted.

Never allow a cache to substitute for validating the current Golden Reference revision.

## 6. Technique 4 — Strict Structured Output and Low Thinking

Introduce compact provider-independent observation schemas using Pydantic.

Suggested model:

```python
from typing import Literal
from pydantic import BaseModel, ConfigDict

class MarkObservation(BaseModel):
    model_config = ConfigDict(extra="forbid")

    mark: int
    status: Literal["READABLE", "UNREADABLE", "NOT_VISIBLE"]
    detected_label: str | None
    issue: str | None

class VerificationResponse(BaseModel):
    model_config = ConfigDict(extra="forbid")

    observations: list[MarkObservation]
```

Keep the model responsible for observation rather than final business decisions.

The Python verification engine must determine:

- PASS
- FAIL
- REVIEW

Provider-specific schema enforcement:

**Native Gemini**

Use Google's supported structured-output capabilities through the maintained official `google-genai` SDK.

Select the appropriate supported API interface and configuration.

Validate outputs again using Pydantic.

**ABB Abby**

Inspect its supported request format.

Use strict schema enforcement only where actually supported.

If Abby supports JSON object mode but not JSON Schema, use JSON mode plus strict client-side validation.

Do not silently downgrade production validation guarantees.

Low-thinking configuration:

- Use the lowest supported thinking level that meets validation accuracy.
- Keep output token limits appropriate to crop complexity.
- Do not assume every Gemini model uses the same thinking parameter.
- Avoid verbose output.
- Do not disable necessary reasoning at the expense of inspection accuracy.

Reject malformed, truncated and unexpected model outputs as verification errors.

Do not silently skip invalid observations.

Unrecognized or missing marker IDs must lead to explicit REVIEW or retry according to policy.

## 7. Technique 5 — Asynchronous Crop Verification

The current system already supports concurrent image processing.

Extend that functionality to individual independent verification crops.

Use asyncio with:

- Shared reusable provider clients.
- Configurable concurrency limits.
- Global and per-provider request rate limits.
- Deadline-aware request timeouts.
- Exponential backoff and jitter.
- HTTP Retry-After support where available.
- Cancellation handling.
- Proper cleanup of asynchronous resources.
- Request correlation IDs.
- Bounded queues for large batches.
- Deterministic result ordering.
- Idempotent inspection job identifiers.

Default maximum concurrent crop requests: 3.

Make this configurable.

Avoid unbounded task creation.

Only retry transient failures.

Do not retry authentication failures or unsupported-model errors indefinitely.

A failed crop request must not cause a successful PASS verdict.

Track:

- API round-trip latency.
- Queue delay.
- Preprocessing latency.
- Total inspection latency.
- Retry count.
- Input and output tokens.
- Cached input tokens.
- Thinking tokens when exposed.
- Number of API requests.
- Per-inspection estimated cost when supported by verified pricing metadata.

## 8. Introduce a deterministic Golden Reference engine

This is mandatory.

A production inspection system must compare physical observations against an approved device configuration.

Implement version-controlled Golden Reference JSON containing:

- Device identity.
- Device type.
- Expected ferrule labels.
- Terminal identities.
- Explicit terminal-to-ferrule associations.
- Physical reading order.
- Expected positions where applicable.
- Orientation requirements.
- Required inspection coverage.
- Reference revision and approval metadata.

Example:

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

This example is illustrative. The actual source of truth must be an approved plant reference or verified project configuration.

Implement a deterministic comparison algorithm to identify:

- Correct device.
- Incorrect device.
- Missing device.
- Incorrect device ID.
- Missing ferrule.
- Extra ferrule.
- Incorrect ferrule identity.
- Incorrect terminal assignment.
- Incorrect physical sequence.
- Unreadable label.
- Unverified orientation.
- Incomplete image coverage.

Critical constraints:

- Never guess missing labels.
- Never invent expected terminals.
- Never treat list order alone as proof of physical connectivity.
- Do not equate visible spatial proximity with verified electrical connection.
- If the connection or orientation cannot be established visually, return REVIEW.
- A matching device ID alone is insufficient for PASS.
- An incomplete inspection must never become PASS.

## 9. Integrate optional local detection and OCR

Prepare interfaces for the previously developed local vision approach:

- YOLO device detection.
- Device ID detection.
- Upper/lower ferrule ROI detection.
- Ferrule segmentation.
- OCR-based text extraction.
- Physical ordering and association.

These local models are optional adapters.

Do not assume their weights exist in this repository.

Do not fabricate model files or training results.

The application must remain usable with manual ROIs and the existing cloud-vision provider when local model weights are unavailable.

Preferred strategy:

1. Use local models if properly configured.
2. Generate a set of candidate observations.
3. Use Gemini/Abby for difficult or uncertain observations.
4. Apply deterministic comparison.
5. Escalate incomplete or conflicting evidence for manual review.

## 10. Provider architecture

Implement interchangeable provider adapters:

- AbbyVisionProvider
- NativeGeminiVisionProvider

Use a common interface for:

- Image verification.
- Structured responses.
- Timeouts.
- Request accounting.
- Error classification.
- Capability discovery.
- Provider-specific caching.
- Thinking configuration.

Do not silently switch providers.

Provider selection must be explicit and auditable.

Keep Abby as the compatible default until an alternate provider is configured and authorized.

Before sending plant images to Google's direct Gemini API, require confirmation that external processing is permitted by ABB's applicable data-security policy.

Never expose API keys, raw authentication headers or sensitive image content in logs.

Enforce certificate verification and secure production configuration.

## 11. Inspection state machine

Define clear statuses:

PASS:
All required evidence was successfully collected and all approved reference checks passed.

FAIL:
A sufficiently verified physical mismatch exists.

REVIEW:
Any required observation is unreadable, missing, contradictory, unverified or technically incomplete.

ERROR:
The inspection could not be executed due to a system failure.

ERROR must not be converted to PASS.

Separate technical execution status from inspection verdict.

Store all transition reasons.

## 12. Reporting and auditability

Preserve existing `panelsight.image.v1` extraction output for compatibility.

Introduce a separate versioned inspection-result schema.

Include:

- Inspection ID.
- Date and time.
- Operator ID if supplied.
- Source image hashes.
- Reference ID and revision.
- Reference content hash.
- Provider name.
- Exact model ID.
- Rule version.
- ROI metadata.
- Mark-to-candidate mapping.
- Detected values.
- Expected values.
- Final inspection status.
- Issue codes.
- Evidence image references.
- Latency and token metrics.
- Manual review and override history where applicable.

Produce:

- Machine-readable inspection JSON.
- Annotated evidence images.
- Inspection summary.
- Metrics CSV.
- Batch summary JSON.
- Optional ZIP export.

Use atomic file writes where appropriate.

Protect against duplicate filenames and overwriting previous inspections.

Do not expose full sensitive inspection data in normal application logs.

## 13. Production hardening

Implement:

- Configuration validation.
- Secure secret loading.
- Path safety.
- Input file size and pixel limits.
- Image decompression protection.
- Explicit exception handling.
- No broad silent exception swallowing.
- Durable inspection persistence.
- Safe failure behavior.
- Atomic report generation.
- Consistent logging.
- Dependency pinning or lockfile.
- Clear version information.
- Resource cleanup.
- No insecure TLS bypass in production.
- No hardcoded secrets.
- No uncontrolled cloud request loops.

Separate development and production behavior.

Avoid unnecessary infrastructure.

A local Windows-compatible Python application is acceptable.

## 14. Testing and quality gates

Add meaningful automated tests for:

1. ROI coordinate transforms.
2. Multiple ROIs per image.
3. Cropping and padding boundaries.
4. Overlay marker positions.
5. Marker-to-candidate ID mapping.
6. Unreadable and partially visible labels.
7. Invalid structured API output.
8. Missing observations.
9. Correct Golden Reference comparison.
10. Wrong ferrule sequence.
11. Wrong terminal assignment.
12. Incorrect and missing device IDs.
13. API timeouts and rate limits.
14. Concurrent result ordering.
15. Cache expiration and invalidation.
16. Provider capability fallbacks.
17. Data persistence and idempotency.
18. Report generation.
19. Legacy workflow compatibility.
20. Fail-closed inspection behavior.

Use mock providers for deterministic CI tests.

Do not require real API credentials for automated tests.

Provide an optional integration test requiring explicitly configured real API credentials.

Do not claim production acceptance solely because unit tests pass.

## 15. Benchmarking

Build a reproducible evaluation tool.

Measure:

- Character-level OCR accuracy.
- Exact ferrule ID accuracy.
- Detection precision and recall where ground truth is available.
- Mismatch precision and recall.
- False PASS rate.
- False FAIL rate.
- REVIEW rate.
- P50/P95 inspection latency.
- API requests per inspection.
- Token consumption.
- Cache hit rate.
- Estimated cost per inspection.

Compare:

A. Existing full-ROI baseline.

B. Tight cropping only.

C. Cropping plus Set-of-Mark.

D. Cropping plus Set-of-Mark and structured output.

E. Full optimized pipeline with caching and asynchronous execution.

Use the same approved test set for fair comparisons.

Mark metrics as unavailable when ground-truth data does not exist.

Never invent accuracy or cost improvements.

## 16. Documentation and SOP

Create:

- `docs/ARCHITECTURE.md`
- `docs/INSPECTION_WORKFLOW.md`
- `docs/GOLDEN_REFERENCE.md`
- `docs/GEMINI_ABBY_INTEGRATION.md`
- `docs/DEPLOYMENT.md`
- `docs/OPERATOR_SOP.md`
- `docs/TESTING_AND_ACCEPTANCE.md`

Update existing README files.

Include:

- Installation steps for Windows.
- Environment configuration.
- How to select a vision provider.
- How to load a Golden Reference.
- How to inspect images.
- How to interpret PASS/FAIL/REVIEW/ERROR.
- How to resolve a failed API request.
- How to review a suspected mismatch.
- How to export inspection evidence.
- How to recover from interruptions.
- Data retention and access-control considerations.

## 17. Implementation procedure

Work in this order:

Phase 1 — Audit and baseline.

Phase 2 — Refactor into modular components while preserving compatibility.

Phase 3 — Implement ROI cropping and Set-of-Mark.

Phase 4 — Implement provider abstraction and structured output.

Phase 5 — Implement caching and asynchronous crop verification.

Phase 6 — Implement Golden Reference-based verification.

Phase 7 — Implement evidence reporting and persistence.

Phase 8 — Implement security, tests and documentation.

Phase 9 — Run complete regression and benchmark tests.

Make changes to all necessary direct and indirect workflows.

Do not stop after adding isolated helper functions.

Keep current functionality working wherever possible.

Do not make breaking changes without migration or compatibility handling.

## 18. Completion requirements

At completion, report:

1. Existing functionality retained.
2. Files created and modified.
3. New architecture.
4. How all five Gemini techniques were implemented.
5. Abby versus native Gemini compatibility.
6. Golden Reference validation logic.
7. Commands used for testing.
8. Test pass/fail results.
9. Benchmark results, if measured.
10. Remaining limitations and production blockers.
11. Exact installation and execution commands.

**Acceptance condition:** The system must inspect a panel image, retain traceable visual evidence, compare observations against an approved Golden Reference, produce a defensible PASS/FAIL/REVIEW result, and never report PASS when required evidence is missing or the API has failed.

Begin by inspecting the existing repository, then implement the complete solution. Do not respond with only a plan or conceptual recommendations.