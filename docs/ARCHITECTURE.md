# Architecture and design

This document covers the episode pipeline (`director.py`, `studio/director/`) and the Claude Code agent that operates it. For setup and commands, see the [README](../README.md).

## Design goals

1. **Consistency.** The same faces, wardrobe, places and voices across 20 to 30 episodes.
2. **Predictable cost.** No paid call without a prior estimate, a cap check and a ledger entry.
3. **Recoverability.** A crash or a bad shot never means paying again for work that already passed.
4. **Verifiable output.** An episode is releasable only when automated checks and an editorial review both pass.

## System overview

Creative judgment and execution are separated. The agent decides what to make and whether it is good enough. The Python pipeline decides what is allowed, runs it, and records it.

```mermaid
flowchart TB
    subgraph Agent["Claude Code agent"]
        R[Rules<br/>CLAUDE.md, .claude/rules]
        K[Skills<br/>.claude/skills]
    end
    subgraph Core["Deterministic pipeline"]
        CLI[director.py] --> P[pipeline.py<br/>orchestration]
        P --> B[bible.py<br/>locks]
        P --> SL[shotlist.py<br/>state machine]
        P --> SP[spend.py<br/>caps and ledger]
        P --> ST[steps.py<br/>provider calls]
        P --> Q[qa.py, vision.py<br/>checks]
        P --> A[assemble.py<br/>FFmpeg]
    end
    subgraph Ext["External services"]
        F[fal]
        E[ElevenLabs]
    end
    Agent --> CLI
    ST --> F
    ST --> E
    P <--> D[(Local files<br/>shows/)]
```

## The agent

| Layer | Location | Role |
|---|---|---|
| Project instructions | `CLAUDE.md` | Mission, operating mode, workflow and limits |
| Rules | `.claude/rules/` | Always-on constraints: originality, safety, continuity, casting, cost, formats |
| Skills | `.claude/skills/` | Procedures for casting, writing, auditing, production and review |
| Agents | `.claude/agents/` | Operation of the upload queues |

The agent writes the bible and shotlist, runs the pipeline, reviews sampled frames from the shots, and rejects weak ones with a reason. Written instructions guide its judgment. Limits on spending, locked assets and release are also enforced in code, so they do not depend on the agent following instructions.

## Pipeline modules

| Module | Responsibility |
|---|---|
| `schema.py` | Typed Pydantic records for characters, locations, voices, shots and shotlists |
| `bible.py` | Registries, SHA-256 fingerprints, lock and verification |
| `shotlist.py` | Validation against the bible, status transitions, bounded retries |
| `spend.py` | Caps, reservations, cost reports and stop alerts |
| `steps.py` | Voice, motion, lip sync and transcription calls, with offline stand-ins for dry runs |
| `sync.py` | Aligns the locked voice to the on-screen performance |
| `vision.py` | Frame extraction, freeze detection and local face detection |
| `qa.py` | Shot checks and episode checks |
| `assemble.py` | 9:16 master, audio mix, 16:9 reframing and compilations |
| `pipeline.py` | Orchestration, estimates, resume, approval and release |

## Episode flow

```mermaid
sequenceDiagram
    participant A as Agent
    participant P as Pipeline
    participant S as Spend guard
    participant X as Providers
    A->>P: produce --confirm-spend
    P->>P: Validate shotlist and bible lock
    P->>S: Does the first pass fit the caps?
    loop Each shot
        P->>S: Check caps before each paid call
        P->>X: Synthesize the line
        P->>P: Measure it against the shot length
        P->>X: Generate motion and performance
        P->>P: Align the locked voice, then run shot QA
    end
    P->>P: Assemble, mix and run episode QA
    A->>P: Editorial review, then approve
```

### Shot state machine

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> rendered: take generated
    pending --> qa_failed: line does not fit
    rendered --> approved: QA passed
    rendered --> qa_failed: QA failed
    approved --> qa_failed: editorial rejection
    qa_failed --> pending: retry within the cap
```

State is stored in `shotlist.json` and saved after each step, so a run can stop and resume. A retry reuses the parts that passed. For example, a picture failure keeps the existing voice take.

## Key design decisions

### Locked show bible
Each character, location and voice entry is hashed together with its reference files into `bible.lock.json`. Paid runs verify the lock first, so an edited reference or a swapped voice stops production. New entries can be added, but locked ones cannot change silently.

### Voice before video
Speech is far cheaper than video, so the line is synthesized and measured first. If it does not fit the shot, the shot fails before any video is bought.

### Voice-locked lip sync
The motion model performs the line on camera, but in its own voice and timing. The pipeline transcribes that performance and time-stretches each phrase of the locked voice onto it, between 0.67x and 1.5x. Mouth movement follows the performance while the character keeps the same voice. If the spoken words do not match the script, only the motion is regenerated.

### No still-image fallback
The assembler accepts only shots that have a video. A provider failure stops the run instead of quietly lowering quality.

### Spending as a hard constraint
- `estimate` prices all pending shots, and a run that does not fit the remaining caps is refused before any call.
- Caps are checked again before each generation call, and costs are recorded per shot.
- `--confirm-spend` signals consent. It does not raise or bypass a cap.
- A cap hit, provider failure or exhausted retry limit writes `reports/ALERT.json` and stops the run.

### One paid shot set, two formats
Shots are generated once in 9:16. The 16:9 cut reuses them, choosing a filled, framed or full layout from detected face positions and limiting upscaling. Compilations join existing 16:9 cuts.

### Two kinds of review
Automated QA covers what can be measured: streams, duration, motion, visible faces, transcription and loudness. Identity, acting and story are judged in an editorial review. Automatic face-similarity scoring was tested and disabled because it did not reliably tell characters apart.

## Audio

Dialogue, ambience, sound effects and music are mixed as separate tracks. Music and ambience are ducked under dialogue with sidechain compression, and the master is normalized to -14 LUFS with a -1.5 dBTP true-peak target. Settings are in `config/studio.json` under `director.audio`.

## Data layout

All production data is local and ignored by Git.

```text
shows/<slug>/
  show.json                 season plan
  continuity.json           approved canon
  bible/
    characters/  locations/  voices.json  bible.lock.json
  episodes/epXX/
    shotlist.json           episode state
    shots/<shot_id>/takeNN/ every paid take
    reports/                QA, spend, review and alerts
    master_9x16.mp4  master_16x9.mp4  release.json
  compilations/
```

## Publishing

`approve` writes `release.json` with the QA results, provenance, spend and master checksum. The upload queue requires it for episodes under `shows/`.

The uploader records a pending entry before each upload and confirms it afterwards, so an interrupted upload blocks a repeat instead of creating a duplicate. It also verifies the signed-in channel and halts on an unexpected result. OAuth tokens are stored in the macOS Keychain.

## Testing

Provider calls are mocked in the unit tests. `produce --dry-run` and `director.py demo` run the full flow with locally generated placeholder media, including assembly and QA, at no cost.

## Guide for engineers

Suggested reading order:

1. `studio/director/schema.py` for the data model
2. `studio/director/shotlist.py` for shot states and retries
3. `Director.produce` and `Director.render_shot` in `studio/director/pipeline.py` for the main loop
4. `tests/test_director.py` for expected behaviour

Common extension points:

| Change | Where |
|---|---|
| Try another motion model | Add a verified entry to `config/providers.json`, set `director.motion_model` in `config/studio.json`, and confirm that `Steps.motion` builds the request the model expects |
| Add a shot check | `shot_checks` in `qa.py`, then map it to the part it should regenerate in `shotlist.py` (`VOICE_CHECKS` or `PICTURE_CHECKS`) |
| Change episode length, audio levels or QA thresholds | The `director` section of `config/studio.json` |
| Change how the agent writes or reviews | `.claude/rules/` and `.claude/skills/` |

Run the unit tests and `director.py demo` after any change. Both are free.

## Known limitations

- macOS only for face detection, Keychain storage and scheduling.
- Shots are produced one at a time.
- Lip sync on stylized, animated faces has not been validated.
- The originality check compares only against local scripts, not the internet.
