---
name: slide-export-handoff
description: "Prepare a presentation handoff across editable PPTX, Google Slides or PDF while preserving design fidelity, notes, accessibility and source integrity."
---

# Slide export, handoff and editability QA

## Workflow

1. Confirm required output format, slide dimensions, whether editable deck, PDF or both, and who will use it. Keep original file unchanged unless the user asks to modify it.
2. Use existing host's supported deck workflow; don't promise compatibility or editability without verifying actual output. Preserve editable text, shapes and charts where feasible; identify rasterized elements.
3. Check fonts/fallbacks, slide order, speaker notes, hidden slides, hyperlinks, chart data labels, images, master/layout consistency and metadata relevant to sharing.
4. Render slides at delivery resolution and inspect each slide for clipping, overflow, unwanted reflow, wrong colors and missing assets. Open exported output where available; distinguish visual from actual editable check.
5. Provide a brief deliverable inventory, verification status and known limitations. Do not publish/share externally without explicit authorization.

## Deliverable

Return finished files or implementation-ready specs plus QA status, font/asset dependencies, and known format limitations.

## Worked fictional example

Fictional 16:9 editable deck and PDF handoff: verify 12/12 rendered pages, charts and notes in editable file, all references in corresponding slides, disclose unsupported animation if PDF excludes it.

## Content and action boundaries

Use supplied or authorized material and preserve the user's requested format, brand and existing workflow. Label fictional examples, estimates and assumptions. Do not invent evidence, access unapproved records or publish/share the deck without authorization. If an editing or rendering tool is unavailable, return a clear implementation-ready slide specification and state what has not been verified.
