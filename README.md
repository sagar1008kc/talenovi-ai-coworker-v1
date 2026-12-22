# TaleNovi Studio

A local-first production studio for original, AI-generated serialized video. [Claude Code](https://claude.com/claude-code) handles the creative work (writing, directing, reviewing), and a deterministic Python pipeline handles generation, assembly, quality checks and budget control.

It produces roughly 90-second vertical episodes (1080×1920) from a locked cast and world, then recuts the same shots into 16:9 for longer compilations.

> **Status:** a working personal project, shared for reference. It runs on macOS, calls paid third-party APIs, and has no stable public API.

## Highlights

- **Motion-first rendering.** Each story beat is a generated video shot. The assembler refuses still-image substitutes, and QA rejects mostly frozen clips.
- **Locked show bible.** Character references, wardrobe, locations and voice assignments are fingerprinted with SHA-256 and verified before every paid step.
- **Shot-level state machine.** Each shot moves through `pending`, `rendered`, and `approved` or `qa_failed`. A retry regenerates only the part that failed.
- **Voice-locked lip sync.** Speech is synthesized first and measured, the motion model performs the line, and the locked voice is time-aligned to that performance.
- **Spending limits in code.** Per-episode and monthly caps are checked before each paid call, and every call is recorded in a ledger.
- **Automated QA.** Stream format, duration, motion, face visibility, loudness and speech-to-text are checked before an episode can be approved.
- **Guarded uploads.** The YouTube queue pins the target channel, blocks duplicates and halts on anything unexpected.

## How it works

```mermaid
flowchart LR
    A[Show bible<br/>cast, locations, voices] --> B[Shotlist<br/>15-22 shots]
    B --> C{Checks and<br/>cost estimate}
    C --> D[Voice]
    D --> E[Motion and<br/>lip sync]
    E --> F[Shot QA]
    F -- failed part only --> D
    F --> G[Mix and 9:16 master]
    G --> H[Episode QA and<br/>editorial review]
    H --> I[Approve]
    I --> J[16:9 cut and<br/>compilations]
```

| Stage | Tooling |
|---|---|
| Writing, direction, review | Claude Code, with the rules and skills in [`.claude/`](.claude/) |
| Reference images | FLUX 2 Flash on fal |
| Motion shots | Seedance 2.5 reference-to-video on fal |
| Speech and transcription | ElevenLabs text-to-speech and Scribe |
| Assembly, mixing, loudness | FFmpeg |
| 16:9 reframing | Apple Vision face detection, run locally |

The design is described in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md). Model IDs, parameters and prices are kept in [`config/providers.json`](config/providers.json) with their sources and verification dates.

## Requirements

- macOS. Face detection needs Swift from the Xcode Command Line Tools, and scheduling uses `launchd`.
- Python 3.11 or later
- FFmpeg and `ffprobe`
- For paid generation: [fal](https://fal.ai) and [ElevenLabs](https://elevenlabs.io) accounts

## Quick start

The offline demo uses placeholder media. It needs no API keys and costs nothing.

```bash
git clone https://github.com/sagar1008kc/talenovi-ai-coworker-v1.git
cd talenovi-ai-coworker-v1
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python director.py demo
```

## Configuration

1. Copy the environment template and add your own credentials:

   ```bash
   cp .env.example .env
   ```

   | Variable | Used for |
   |---|---|
   | `FAL_KEY` | Images and motion video |
   | `ELEVENLABS_API_KEY` | Speech and transcription |
   | `ELEVENLABS_<ROLE>_VOICE_ID` | One voice per casting role |
   | `ANTHROPIC_API_KEY` | Only the `main.py` commands that call the Claude API |

2. Set your own spending caps in [`config/studio.json`](config/studio.json) (`episode_caps` and `monthly_caps`) before any paid run.

## Producing an episode

```bash
# Create a show, then add its cast and locations
.venv/bin/python director.py show-init --slug my-show --title "My Show" --episodes 24

# Generate the reference images (paid), review them, then lock the bible
.venv/bin/python director.py bible-refs --show my-show --confirm-spend
.venv/bin/python director.py bible-lock --show my-show --reviewer "Your Name"

# Create an episode, write its shotlist, then validate, rehearse and price it for free
.venv/bin/python director.py episode-init --show my-show --episode 1 --title "Pilot"
.venv/bin/python director.py check --show my-show --episode 1
.venv/bin/python director.py produce --show my-show --episode 1 --dry-run
.venv/bin/python director.py estimate --show my-show --episode 1

# Produce (paid, within the caps), review, approve, and make the 16:9 cut
.venv/bin/python director.py produce --show my-show --episode 1 --confirm-spend
.venv/bin/python director.py approve --show my-show --episode 1 --reviewer "Your Name"
.venv/bin/python director.py wide --show my-show --episode 1
```

Characters and locations are added with `character-add` and `location-add`. Run any command with `--help` for its options. In Claude Code, the `/make-episode` skill runs the whole workflow; see [`SKILLS.md`](SKILLS.md).

`--confirm-spend` only acknowledges that a command costs money. The limits come from `config/studio.json`.

## Repository layout

| Path | Contents |
|---|---|
| `director.py`, `studio/director/` | Episode pipeline: bible, shotlist, generation, QA, assembly |
| `youtube_queue.py`, `upload_youtube.py` | Upload queue and single-video uploader |
| `promo_queue.py` | Separate queue that turns promotional images into Shorts |
| `main.py`, `studio/` | Shared modules, an earlier still-image pipeline, and a separate factual-video pipeline |
| `config/` | Provider catalog, spending caps, example account settings |
| `.claude/`, `CLAUDE.md` | Rules, skills and agents for Claude Code |
| `docs/`, `examples/` | Architecture document and content templates |
| `tests/` | Unit tests; provider calls are mocked |

This repository contains code, configuration templates and documentation only. Stories, shows, campaign artwork, music, generated media, reports, upload ledgers and account settings stay on the local machine and are ignored by Git.

## Uploading to YouTube

Uploads are optional and need your own Google Cloud OAuth client file, saved as `secrets/youtube_client_secret.json`. Copy `config/youtube_upload.example.json` to `config/youtube_upload.json` and set your channel ID; uploads to any other channel are refused. The OAuth token is stored in the macOS Keychain.

Story uploads are private or unlisted only. The promo queue has its own setting and can publish publicly if configured to.

## Testing

```bash
.venv/bin/python -m unittest discover -s tests
```

`test_end_to_end_dry_run_renders_and_validates_both_formats` needs an FFmpeg build with `libass`. Tests of local campaign content are skipped when that content is absent.

## Security

- Keep credentials in `.env` and OAuth client files in `secrets/`. Both are ignored by Git.
- Voice IDs are treated as secrets. Bible locks store only their hashes.
- Do not post credentials or exploit details in public issues. Open an issue asking for a private contact instead.

## Content standards

Stories are original, family-safe fiction. The project rules exclude real-person likenesses, voice cloning, franchise characters and unlicensed music, and require AI-generated media to be disclosed on upload. See [`STORY_STANDARD.md`](STORY_STANDARD.md) and [`.claude/rules/`](.claude/rules/).

## License

No open-source license has been granted, so all rights are reserved. Third-party services, models and music are subject to their own terms.
