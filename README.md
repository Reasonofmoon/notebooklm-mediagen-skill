# NotebookLM Media Generation Skill

> Turn a source-backed NotebookLM notebook into the exact media you need: an infographic, slide deck, MP3 audio overview, or video. `/notebooklm` checks readiness, runs only the requested generation commands, and verifies completion before it reports success.

This is a portable [Codex Agent Skill](https://developers.openai.com/codex/skills/) for the local [`nlm`](https://github.com/jacob-bd/notebooklm-cli) command-line client. It does not bypass NotebookLM authentication and does not call undocumented APIs itself.

---

## Who this is for

| You need to… | `/notebooklm` does |
| --- | --- |
| Turn research sources into a visual brief | Generates a scoped infographic with orientation and detail controls. |
| Prepare a talk or workshop | Creates a detailed or presenter-oriented slide deck. |
| Produce an audio summary | Creates a NotebookLM audio overview with the requested format and length. |
| Create an explain-it-back video | Generates a video overview with a selected style and format. |
| Avoid accidental, unverifiable output | Checks authentication and sources, then confirms artifact completion through `nlm studio status`. |

## What you get

```mermaid
flowchart LR
  A["/notebooklm request"] --> B["Check login and sources"]
  B --> C["Confirm requested media scope"]
  C --> D["Run matching nlm create commands"]
  D --> E["Verify completed artifacts"]
  E --> F["Return IDs, status, and URLs"]
```

- One command surface for four NotebookLM media types.
- Source-scoped generation with `--source-ids` when only part of a notebook should be used.
- Korean and other BCP-47 language selection through `--language`.
- Completion-gated reporting: an artifact is not reported as produced until its status is `completed`.
- No deletes, no interactive REPL, and no unrequested artifact generation.

## Quick start

### 1. Install `nlm`

Install and authenticate the NotebookLM CLI first. This skill expects the `nlm` command to be available on your `PATH`.

```powershell
nlm --version
nlm login
```

`nlm login` opens Chrome. Sign in to the Google account that owns or can access the target NotebookLM notebook.

### 2. Install the skill

Clone this repository, then copy its contents into Codex's user skill directory as `notebooklm`.

```powershell
git clone https://github.com/Reasonofmoon/notebooklm-mediagen-skill.git
New-Item -ItemType Directory -Force "$HOME\.codex\skills\notebooklm"
Copy-Item -Recurse -Force .\notebooklm-mediagen-skill\* "$HOME\.codex\skills\notebooklm"
```

Restart Codex or start a new task so it discovers the new skill.

### 3. Generate only what you request

Use a notebook ID or alias. The skill will verify the session and sources before it creates anything.

```text
/notebooklm Use notebook marketing-q3 to create a Korean presenter slide deck
and a detailed landscape infographic about the launch strategy.
```

```text
/notebooklm From sources 12ab, 34cd in notebook research-2026, create a short
Korean audio overview and a whiteboard explainer video focused on agent reliability.
```

## The four media workflows

| Output | Command template | Key controls |
| --- | --- | --- |
| Infographic | `nlm infographic create <notebook> --confirm` | `--orientation`, `--detail`, `--focus` |
| Slides | `nlm slides create <notebook> --confirm` | `--format`, `--length`, `--focus` |
| Audio / MP3 | `nlm audio create <notebook> --confirm` | `--format`, `--length`, `--focus` |
| Video | `nlm video create <notebook> --confirm` | `--format`, `--style`, `--focus` |

Append `--language ko` for Korean output and `--source-ids <id1,id2>` to limit the source set.

## The execution contract

1. **Authenticate**: Run `nlm login --check`; use `nlm login` when a Chrome sign-in is required.
2. **Inspect sources**: Run `nlm source list <notebook>` and stop for input if the notebook has no usable sources.
3. **Scope the request**: State the notebook, artifact types, source scope, language, and optional format/style settings.
4. **Generate**: Run only the media commands the user requested, with `--confirm`.
5. **Verify**: Poll `nlm studio status <notebook> --full` until every requested artifact is `completed` or an explicit failure is returned.
6. **Report**: Return artifact type, ID, status, and output URL if the CLI supplies one.

## Safety gates

| Gate | Why it matters |
| --- | --- |
| Authentication check | Prevents opaque failures from expired or missing NotebookLM sessions. |
| Source inspection | Avoids generating media from an empty or unintended notebook. |
| Request-scoped commands | Prevents a request for slides from also creating audio or video. |
| Completion verification | Prevents claiming output exists while NotebookLM is still processing. |
| No delete commands | Keeps notebooks, sources, aliases, and artifacts intact. |

## Repository layout

```text
.
├── SKILL.md             # Trigger metadata and generation workflow
└── agents/
    └── openai.yaml      # Codex UI metadata
```

## Requirements and limits

- An installed, authenticated `nlm` CLI and a NotebookLM account with access to the chosen notebook.
- NotebookLM generation availability, formats, limits, and output URLs are controlled by NotebookLM and may vary by account or region.
- This skill coordinates the CLI; it does not download, transform, or host generated media itself.

## License

No license has been selected for this repository yet. Add one before distributing the skill under an open-source license.
