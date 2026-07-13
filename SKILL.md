---
name: notebooklm
description: "Operate the local NotebookLM CLI (`nlm`) to create and verify NotebookLM media. Use whenever the user writes `/notebooklm`, asks to generate NotebookLM media, or requests an infographic, slide deck, MP3/audio overview, or video from NotebookLM sources. Follow the authentication, source-selection, confirmation, and completion-check workflow before reporting results."
---

# NotebookLM Media Workflow

Use `nlm` as the default command. If it is not on `PATH`, locate the user's installed NotebookLM CLI before proceeding; do not substitute a different API or web UI.

## 1. Establish the requested output

- Parse which artifacts the user requests: `infographic`, `slides`, `audio`, and/or `video`.
- Reuse the notebook ID or alias the user supplies. If none is supplied, list notebooks and ask the user which notebook to use; create a notebook only when they explicitly request one.
- Reuse the requested source subset with `--source-ids <id1,id2>`. Otherwise use all notebook sources.
- Use `--language ko` for Korean output when requested; otherwise preserve the CLI default or the user's explicit language.
- Do not create an artifact that the user did not request. Do not delete anything.

## 2. Verify readiness

Run these checks in order:

```powershell
nlm login --check
nlm source list <notebook>
```

If authentication is invalid, run `nlm login`, explain that Chrome sign-in is required, and wait for it to complete. If the notebook has no usable sources, ask for a URL, text, YouTube URL, or Drive document to add. Add a source only with the user's supplied content or explicit permission.

Before remote creation, state the notebook, requested artifact types, source scope, language, and any format/style/focus settings. The user's request is the confirmation to run the matching generation commands; use `--confirm` only for those requested commands.

## 3. Generate requested media

Use the following templates, replacing optional flags only when specified by the user:

```powershell
# Infographic
nlm infographic create <notebook> --orientation <landscape|portrait|square> --detail <concise|standard|detailed> --focus "<topic>" --confirm

# Slide deck
nlm slides create <notebook> --format <detailed|presenter> --length <short|default> --focus "<topic>" --confirm

# MP3 audio overview
nlm audio create <notebook> --format <deep_dive|brief|critique|debate> --length <short|default|long> --focus "<topic>" --confirm

# Video overview
nlm video create <notebook> --format <explainer|brief> --style <auto_select|classic|whiteboard|kawaii|anime|watercolor|retro_print|heritage|paper_craft> --focus "<topic>" --confirm
```

Append `--language <BCP-47>` and `--source-ids <comma-separated-ids>` when established in step 1. Insert a short delay between more than one create command to reduce rate-limit pressure.

## 4. Verify completion and report

Run until all requested artifacts are `completed` or a failure is reported:

```powershell
nlm studio status <notebook> --full
```

Return a compact result table with artifact type, status, artifact ID, and output URL when the CLI supplies one. If an artifact fails, return its status and error details, do not silently retry or substitute another artifact type.

## Guardrails

- Never run `nlm chat start`; use one-shot commands only.
- Never invoke `notebook`, `source`, `studio`, `alias`, or `auth` delete commands unless the user separately asks and explicitly confirms the irreversible action.
- Do not report a media artifact as produced until `studio status` shows it completed.
