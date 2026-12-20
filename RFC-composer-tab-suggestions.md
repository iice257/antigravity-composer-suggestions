# RFC: Composer Suggested Replies (`Tab` to Accept)

**Status:** Draft Proposal  
**Target:** Antigravity Desktop / IDE / Web Composer, `product.v1.ConversationService`, `hooks.json`  
**Reference Parity:** Claude Code & OpenAI Codex prompt suggestions

---

## 1. Summary & Problem Statement

In multi-turn coding sessions, agent turns frequently end with a high-probability next user input: answering a closing confirmation question, running tests after an edit, reviewing a diff, or shipping verified work. Both Claude Code and OpenAI Codex reduce friction by rendering a predicted next prompt as inline ghost text inside the empty composer (`Tab` accepts it into the editable input; `Enter` sends).

Antigravity currently leaves the composer blank after `RUN_STATE_IDLE`. Users repeatedly re-type 20–60 keystrokes of routine follow-ups per turn, even when the exact next action is unambiguous.

This RFC proposes a low-cost, zero-blocking **two-tier architecture** for composer suggested replies:

1. **Tier 1 (Default):** An asynchronous post-turn `flash_lite` predictor that fires after `Stop` (`NO_TOOL_CALL`) with **0 ms** added to turn completion (~`\$0.00002`/turn).
2. **Tier 2 (Open Extensibility):** Optional camelCase fields on `StopHookResult` in `hooks.json` and `Conversation.state` in `product.v1.ConversationService`, allowing workspace/user plugins to provide deterministic zero-cost workflow suggestions that override Tier 1.

---

## 2. UX & Keyboard State Machine

### 2.1 Display Rules

A ghost suggestion is rendered in the composer **only** when all of the following hold:

- `state.runState == "RUN_STATE_IDLE"`
- Composer input is empty, **or** the current input text is a case-insensitive prefix of the active suggestion
- No blocking structured UI is active (`ask_question` prompt, plan approval card, `/` slash menu, or `@` mention autocomplete)
- The user has not dismissed suggestions for the current turn

### 2.2 State Diagram

```mermaid
stateDiagram-v2
    [*] --> Hidden
    Hidden --> Running : "USER_INPUT sent"
    Running --> Predicting : "Stop (NO_TOOL_CALL)"
    Predicting --> Suppressed : "NONE or invalid or >90 chars"
    Predicting --> IdleGhostVisible : "Valid candidate(s) ready"
    Suppressed --> Hidden : "Next USER_INPUT"

    IdleGhostVisible --> PrefixMatching : "Typed text prefixes active candidate"
    IdleGhostVisible --> Hidden : "Typed text diverges"
    PrefixMatching --> IdleGhostVisible : "Input cleared to empty"
    PrefixMatching --> Hidden : "Typed text diverges"

    IdleGhostVisible --> AcceptedEditing : "Tab or ArrowRight at end"
    PrefixMatching --> AcceptedEditing : "Tab or ArrowRight at end"
    IdleGhostVisible --> PrefixMatching : "Ctrl/Alt+ArrowRight (next word)"
    PrefixMatching --> PrefixMatching : "Ctrl/Alt+ArrowRight (next word)"

    IdleGhostVisible --> IdleGhostVisible : "Alt+] or Alt+[ (cycle)"
    IdleGhostVisible --> Dismissed : "Escape"
    PrefixMatching --> Dismissed : "Escape"
    Dismissed --> Hidden : "Next USER_INPUT (ignores blur/focus)"

    AcceptedEditing --> Hidden : "Enter submits USER_INPUT"
```

### 2.3 Keybindings

| Key | Condition | Action |
| :--- | :--- | :--- |
| `Tab` | Ghost suffix visible | Materialize remaining ghost suffix into real editable composer text; place caret at end. **Never auto-submits.** Pressing `Enter` sends immediately (`Tab` -> `Enter`). |
| `ArrowRight` | Caret at end of input, ghost suffix visible | Accept full remaining ghost suffix into editable text. |
| `Ctrl+ArrowRight` / `Alt+ArrowRight` | Caret at end of input, ghost suffix visible | Accept the next word (including trailing whitespace) of the remaining ghost suffix, matching IDE inline-completion muscle memory. |
| Printable keys | Any | If input case-insensitively prefixes the active candidate (e.g., candidate `"Run the end-to-end test suite"`, user types `"run"`), keep rendering the remaining suffix (`" the end-to-end test suite"`). Otherwise hide immediately with 0 ms input latency. |
| `Alt+]` / `Alt+[` | `2..N` candidates available | Cycle active candidate (`1/N`, `2/N`, ... up to configured `maxSuggestions`). Hidden when `N = 1` or only one candidate is returned. |
| `Escape` | Ghost suffix visible | Dismiss suggestion for the remainder of the current turn. Does not reappear on window blur/focus. |

### 2.4 Formatting & Rendering Constraints

- **Single-line only, max 90 characters.** Multi-line outputs or candidates exceeding 90 characters are discarded so the composer height never jumps asynchronously after a turn settles.
- **Imperative user voice.** Phrased the way a user actually types (`"Run the end-to-end test suite"`, `"Commit and ship changes"`), never polite assistant-style filler (`"Could you please..."`).
- **Inline suffix + hint pill.** Render via a font- and padding-matched mirror backdrop behind a transparent input (`pointer-events: none`) using the theme's `--placeholder` token, followed by a subtle monospace `Tab` hint pill (and `1/N` index indicator when 2 or more candidates are returned for the active turn).

---

## 3. Two-Tier Generation Architecture

### 3.1 Post-Turn Flow

```mermaid
sequenceDiagram
    participant U as User / Composer
    participant A as Agent Loop
    participant H as Stop Hooks (hooks.json)
    participant P as Async Predictor (flash_lite)
    participant S as ConversationService

    A-->>U: Turn completes (NO_TOOL_CALL)
    A->>H: Invoke Stop hooks
    H-->>S: Optional composerSuggestion / composerSuggestions
    alt Hook supplied non-empty suggestions
        S-->>U: Push state.composerSuggestions (Tier 2 override)
    else Mode == Auto (Flash-Lite)
        par Non-blocking (0 ms added to turn end)
            S->>P: Last user msg + final reply (max 24 out tokens)
            P-->>S: Single phrase or NONE (~250-400 ms)
        end
        S-->>U: Push state.composerSuggestions (if still idle)
    end
    Note over U: Tab accepts into input; Enter sends
    U->>S: Next USER_INPUT
    S->>S: Clear state.composerSuggestions
```

### 3.2 Tier 1 — Native Async `flash_lite` Predictor (Default)

- **Trigger:** Fires asynchronously *after* `Stop` (`terminationReason == "NO_TOOL_CALL"`). Adds **0 ms** to turn completion latency and never blocks streaming shutdown.
- **Race guard:** Tagged with the turn's `stepIdx` / generation token. If the user starts typing or submits a new message before the response arrives, the result is dropped silently.
- **Token & cost budget:**
  - Input: last explicit `USER_INPUT` + last `PLANNER_RESPONSE` final text (capped at ~400–800 input tokens).
  - Output: max 24 output tokens on `flash_lite`.
  - Latency: ~250–400 ms p50 from idle to ghost text.
  - Estimated cost: ~`\$0.00002` per turn.
- **Precision-over-recall prompt contract:** The predictor must output `NONE` whenever:
  - The task cleanly concluded with no obvious next action.
  - The reply ended with an open-ended brainstorm or design question where a single guess would bias the user.
  - Confidence is low. Suppressing noisy guesses keeps `Tab` trustworthy.
- **Configurable pool size (`maxSuggestions`, integer `N >= 1`):**
  - The harness provider sets the default `N` (e.g., `N = 3`) and policy upper bound per model tier, and can optionally expose **`Max Suggestions (1–N)`** in `Settings > Agent > Composer Suggested Replies` for end-user customization.
  - When `N = 1`, the composer renders a single predicted reply with zero cycling UI (`Tab` pill only, no `1/1` counter).
  - When `N > 1`, up to `N` ranked candidates are returned and `Alt+]` / `Alt+[` cycles `1/N .. N/N`.
- **Settings surface:**  
  `Settings > Agent > Composer Suggested Replies`:
  - Mode: `Auto (Flash-Lite)` *(default)* | `Hooks Only` | `Off`
  - Max Suggestions (`maxSuggestions`): `1..N` (provider default, optionally user-editable)

### 3.3 Tier 2 — Open `hooks.json` & `ConversationService` Extension

Extend `StopHookResult` (protojson stdout of `Stop` hooks in `hooks.json`) with two optional camelCase fields:

```json
{
  "decision": "allow",
  "composerSuggestion": "Run the end-to-end test suite",
  "composerSuggestions": [
    "Run the end-to-end test suite",
    "Commit and ship changes"
  ]
}
```

- When both fields are present, `composerSuggestions` takes precedence; `composerSuggestion` is treated as a 1-element shorthand for ergonomics.
- Validation enforces single-line strings, trimmed, max 90 characters, max `N` candidates (per active `maxSuggestions` setting, provider-capped). Invalid entries are skipped (fail open, matching existing `hooks.json` behavior).
- **Precedence:** Any non-empty hook suggestion overrides Tier 1 for that turn, enabling deterministic zero-cost workflows (for example, a test-runner hook suggesting `"Commit and ship changes"` immediately after a green suite, or `"Fix the 2 failing auth tests"` after a red run).

Extend `Conversation.state` in `product.v1.ConversationService` with ephemeral turn-scoped state:

```json
{
  "state": {
    "summary": "Fix OAuth refresh race condition",
    "runState": "RUN_STATE_IDLE",
    "maxSuggestions": 3,
    "composerSuggestions": [
      "Run the end-to-end test suite",
      "Commit and ship changes"
    ],
    "updateTime": "2026-12-19T22:00:00Z"
  }
}
```

- Automatically cleared on the next `USER_INPUT`.
- Optionally writable via `UpdateConversation` (e.g., for plugins/external tools that compute a suggestion asynchronously via HTTP+JSON).
- Does **not** persist as a conversation annotation; it is ephemeral UI state tied to the current idle turn.

---

## 4. Rollout & Telemetry Metrics

### Phased Rollout

1. **Phase 1 (Internal Dogfood):** Enable Tier 2 `StopHookResult` fields + Tier 1 `flash_lite` behind a feature flag. Verify no composer layout jitter, IME composition conflicts, or focus traps.
2. **Phase 2 (Opt-Out Default):** Enable `Auto (Flash-Lite)` with `Settings > Agent > Composer Suggested Replies` toggle. Document hook fields in `hooks.json` docs.
3. **Phase 3 (Refinement):** Tune the suppression threshold and prefix-matching ergonomics using aggregate engagement metrics (no prompt text logged).

### Success Metrics

| Metric | Definition | Target |
| :--- | :--- | :--- |
| **`Tab` accept rate** | Turns with visible ghost text where user presses `Tab`, `ArrowRight`, or `Ctrl/Alt+ArrowRight` | >= 25% |
| **Accept-then-send vs. accept-then-edit** | Split of accepted suggestions submitted unchanged vs. edited before `Enter` | Track ratio (high edit rate indicates overly generic wording) |
| **`Esc` explicit dismiss rate** | Turns with visible ghost text explicitly dismissed with `Escape` | < 8% |
| **p50 / p95 time-from-idle-to-suggestion** | Elapsed ms from `RUN_STATE_IDLE` render to ghost text appearing | p50 <= 350 ms, p95 <= 800 ms |
| **Suppression rate** | Share of eligible `NO_TOOL_CALL` turns where Tier 1 returns `NONE` | 25%–40% (keeps suggestions high-signal) |
| **Zero-regression guardrails** | Composer input latency on non-matching keystrokes; CLS on suggestion arrival | +0 ms / 0.00 CLS |

---

## 5. Edge Cases & Non-Goals

- **IME / dead-key composition:** Ignore `Tab`, `ArrowRight`, and `Escape` while `isComposing === true` so CJK/accented input is never interrupted.
- **Screen readers:** Expose active suggestion via `aria-describedby` rather than injecting duplicate text into the editable value; announce `"Suggested reply available, press Tab to accept"` politely once per turn.
- **Non-goals:** Auto-submitting on `Tab`, multi-line code/prompt completion, or replacing `ask_question` structured UI choices.
