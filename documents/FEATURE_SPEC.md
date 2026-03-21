# Feature Spec: Claude Commit Message Generator

> **Current Version**: 1.4.1 | **Last Updated**: 2026-03-21

## 1. Problem Statement

Developers spend significant time writing commit messages that accurately describe their changes. Crafting good commit messages that follow conventional commit format requires context-switching from coding to documentation, and often results in either overly terse messages ("fix bug") or inconsistent formatting across a team.

This problem affects all developers using VS Code with Git, occurring multiple times per day during active development. Poor commit messages create technical debt in the form of unclear git history, making code reviews, debugging, and onboarding harder.

**Evidence**: Conventional Commits has become an industry standard, yet manual adherence is inconsistent. AI-assisted writing tools have seen rapid adoption for documentation tasks.

**Additional Problem (v1.1.0)**: Different developers have access to different AI tools. Some use Claude Code CLI, others have GitHub Copilot subscriptions. Forcing a single AI provider limits adoption and excludes users who prefer or only have access to alternative providers.

---

## 2. Goals

| Goal | Metric | Target |
|------|--------|--------|
| Reduce time to write commit messages | Time from staging to commit | < 5 seconds (vs ~30 seconds manual) |
| Improve commit message quality | Messages following conventional commit format | > 95% adherence |
| High adoption among installers | Users who generate at least one message per week | > 60% weekly active rate |
| Seamless workflow integration | Users who complete commit after generation | > 80% completion rate |
| Improved reliability | Successful generation rate | > 98% (vs CLI spawn issues) |
| Provider flexibility | Users able to use their preferred AI provider | 100% of supported providers work |
| Model cost control | Users can select cost-appropriate models | Haiku/Sonnet/Opus options available |

---

## 3. Non-Goals

| Non-Goal | Reason |
|----------|--------|
| Automatic commit without user review | Users must approve AI-generated messages for accountability |
| Multi-repository QuickPick selector | Auto-detection covers most cases; manual repo picker adds complexity for minimal benefit |
| Custom authentication flow | Each provider handles its own auth (Claude Code CLI, VS Code LM) |
| Agentic file operations | Simple message generation does not require file editing capabilities |
| Commit message history/learning | Would require persistent storage and significantly increase scope |
| Integration with other Git clients | Focus on VS Code SCM view only |
| Auto-fallback between providers | Users should explicitly choose their provider; silent fallback could cause unexpected costs |
| Provider-specific prompt tuning | Same prompt works across providers; no per-provider customization |

---

## 4. User Stories

### Primary Flow
- **As a developer**, I want to generate a commit message from my staged changes with one click so that I can commit faster without context-switching to write descriptions.

- **As a developer**, I want the generated message to follow conventional commit format (type(scope): description) so that my commit history remains consistent and parseable.

- **As a developer**, I want to see a progress indicator while the message generates so that I know the extension is working.

- **As a developer**, I want generation to be faster and more reliable than CLI spawning so that my workflow is not interrupted.

### Split Commit Flow
- **As a developer**, I want Claude to detect when I have unrelated changes staged so that I can split them into atomic commits.

- **As a developer**, I want to pick from suggested commits via a QuickPick menu so that I can choose which commit to make first.

- **As a developer**, I want the extension to automatically stage only the relevant files for my selected commit so that I don't have to manually unstage/stage files.

- **As a developer**, I want a "Stage all step by step" option that walks through each suggested commit sequentially so that I can commit all splits without re-running generation.

- **As a developer**, I want the extension to auto-advance to the next commit after I commit so that the step-by-step flow is seamless.

- **As a developer**, I want a status bar item showing my progress (e.g., "Split 1/3") so that I know where I am in the split workflow.

- **As a developer**, I want to cancel a split session at any point (during staging or between commits) so that I can abort if I change my mind.

- **As a developer**, I want the extension to verify staging is correct before showing the commit message so that I don't accidentally commit the wrong files.

- **As a developer**, I want files that appear in multiple AI-suggested commits to be automatically deduplicated so that each file is committed exactly once.

### Multi-Repository Support (v1.5.0)
- **As a developer working in a multi-root workspace**, I want the extension to automatically detect which repo I'm working in so that it generates commit messages for the correct repository.

- **As a developer**, I want the sparkle button in each repo's SCM view to target that specific repo so that I don't have to worry about which repo is "active".

### Configuration
- **As a developer**, I want to customize the system prompt so that I can adjust the style of generated messages to my team's conventions.

- **As a developer**, I want to customize the user prompt template so that I can control how the diff is presented to the AI.

- **As a developer**, I want to configure the timeout so that I can adjust for slow network conditions.

### Multi-Provider Support (v1.1.0)
- **As a developer with Claude Code**, I want to use Claude for commit message generation so that I get high-quality messages from my preferred AI.

- **As a developer with GitHub Copilot**, I want to use VS Code Language Models so that I can leverage my existing Copilot subscription without installing additional tools.

- **As a developer**, I want to choose which AI model to use so that I can balance cost vs quality (e.g., Haiku for speed, Sonnet for quality).

- **As a developer**, I want clear error messages when my selected provider is unavailable so that I know how to fix the issue.

- **As a developer**, I want the progress notification to show which provider is being used so that I know which AI is generating my message.

### Error Handling
- **As a developer**, I want a clear error message when no changes are staged so that I understand why generation did not start.

- **As a developer**, I want a clear error message when Claude Code is not installed or authenticated so that I can fix my environment.

- **As a developer**, I want generation to timeout gracefully if the API is unresponsive so that VS Code does not hang.

- **As a developer**, I want to be able to cancel an in-progress generation so that I can abort if it takes too long.

---

## 5. Requirements

### Must-Have (P0) - **All Completed in v0.0.6**

| Requirement | Acceptance Criteria | Status |
|-------------|---------------------|--------|
| Claude Agent SDK integration | Extension uses `@anthropic-ai/claude-agent-sdk` instead of spawning CLI process | **Done** |
| Generate commit message from staged diff | Given staged changes exist, when user clicks sparkle button, then a commit message appears in the input box within 30 seconds | **Done** |
| Access via SCM input box button | Button with sparkle icon appears in SCM input box when a git repo is open | **Done** |
| Access via SCM title bar | Button appears in SCM title bar as fallback for environments without proposed API | **Done** |
| Conventional commit format output | Generated messages match pattern `type(scope): description` | **Done** |
| Progress notification | User sees "Generating commit message..." during generation with cancel option | **Done** |
| Cancellable generation | User can cancel in-progress generation via progress dialog | **Done** |
| Error handling: no staged changes | Warning message "No staged changes to commit" when diff is empty | **Done** |
| Error handling: no git repo | Error message "No git repository found" when no repo is active | **Done** |
| Error handling: Claude Code not available | Error message with instructions to install/authenticate Claude Code | **Done** |
| Error handling: API errors | Clear messages for rate limits, network errors, authentication failures | **Done** |
| 30-second timeout | Generation aborts with timeout message after 30 seconds | **Done** |
| Cross-platform support | Works on Windows, macOS, and Linux | **Done** |
| Split commit detection | When diff contains unrelated changes, suggest splitting into multiple commits | **Done** |
| Smart staging workflow | QuickPick UI to select a commit; auto-stage only relevant files | **Done** |
| Step-by-step split commits | "Stage all step by step" option walks through each commit sequentially with auto-advance | **Done** |

### Must-Have (P0) - **v1.1.0 Multi-Provider**

| Requirement | Acceptance Criteria | Status |
|-------------|---------------------|--------|
| Provider abstraction | Extension supports pluggable AI providers via `CommitProvider` interface | **Done** |
| Claude provider | Users can generate messages using Claude Agent SDK (default) | **Done** |
| VS Code LM provider | Users can generate messages using VS Code Language Model API (GitHub Copilot, etc.) | **Done** |
| Provider selection | Users can select provider via `claude-commit.provider` setting | **Done** |
| Model selection | Users can select model via `claude-commit.model` setting (haiku/sonnet/opus or LM family) | **Done** |
| Provider availability check | Extension checks if selected provider is available before generation | **Done** |
| Clear unavailability errors | When provider unavailable, show specific error with setup instructions | **Done** |
| Provider name in progress | Progress notification shows which provider is generating | **Done** |

### Must-Have (P0) - **v1.3.0 Split Workflow Robustness**

| Requirement | Acceptance Criteria | Status |
|-------------|---------------------|--------|
| Cancellable split staging | User can cancel file staging during any step of the split workflow via progress dialog | **Done** |
| Cancellable split session | User can cancel the entire split session via status bar click or QuickPick menu | **Done** |
| Staging readiness verification | Extension verifies VS Code Git API reflects correct staged files before setting commit message | **Done** |
| Auto-advance on commit | After user commits, extension automatically stages next commit's files and sets message | **Done** |
| Skip/cancel between commits | Status bar click opens QuickPick with skip-to-next and cancel options | **Done** |
| Split session cleanup | Cancelling or completing a split session properly disposes status bar and listeners | **Done** |

### Must-Have (P0) - **v1.4.0 File Deduplication**

| Requirement | Acceptance Criteria | Status |
|-------------|---------------------|--------|
| File deduplication across commits | When AI assigns the same file to multiple commits, file stays in the first commit only (first-wins strategy) | **Done** |
| Empty commit pruning | Commits left with 0 files after deduplication are dropped entirely | **Done** |
| User notification | User is informed when files are consolidated, with count and context | **Done** |
| Single commit fallback | If deduplication reduces to a single commit, skip the split picker and use that commit directly | **Done** |

### Must-Have (P0) - **v1.5.0 Multi-Repository**

| Requirement | Acceptance Criteria | Status |
|-------------|---------------------|--------|
| SCM context auto-detection | When user clicks sparkle in a specific repo's SCM view, that repo is targeted via rootUri matching | **Done** |
| Active editor fallback | When no SCM context (e.g., keybinding), resolve repo from active editor's workspace folder (deepest match) | **Done** |
| Single-repo short-circuit | When only one repo exists, skip all resolution logic with no overhead | **Done** |
| First-repo fallback | When no context is available and multiple repos exist, fall back to first repo | **Done** |

### Nice-to-Have (P1)

| Requirement | Rationale | Status |
|-------------|-----------|--------|
| Configurable timeout | Users with slow connections may need longer timeout | **Done** (v0.0.7) |
| Configurable system prompt | Teams have different commit message conventions | **Done** (v0.0.7) |
| Configurable user prompt | Customize how diff is presented to AI | **Done** (v0.0.7) |
| Token usage display | Show token count after generation for cost awareness | Not Started |
| Keyboard shortcut | Quick access via keybinding (e.g., Ctrl+Shift+G) | Not Started |

### Future Considerations (P2)

| Requirement | Notes |
|-------------|-------|
| Edit generated message inline before accepting | Requires UI beyond input box |
| Multiple message suggestions to choose from | Would require custom UI |
| Smart diff summarization | For large diffs, summarize low-signal files to stay within token budgets |
| Streaming response | Show message as it generates for perceived speed |
| Integration with GitHub/GitLab PR description generation | Separate but related feature |
| Commit message templates per project | Requires workspace-level config |

---

## 6. Success Metrics

### Leading Indicators (1-4 weeks post-launch)

| Metric | Measurement | Target |
|--------|-------------|--------|
| Install count | VS Code Marketplace | 500 installs in first month |
| Command invocations | Would require telemetry (not currently implemented) | N/A |
| Error rate | GitHub issues reporting errors | < 5% of users report errors |

### Lagging Indicators (1-3 months)

| Metric | Measurement | Target |
|--------|-------------|--------|
| Retention | Weekly active users / Total installs | > 30% |
| User satisfaction | Marketplace rating | > 4.0 stars |
| Uninstall rate | Marketplace analytics | < 40% |

---

## 7. Open Questions

| Question | Owner | Status |
|----------|-------|--------|
| What is the minimum Claude Agent SDK version required? | Engineering | **Resolved** - Using ^0.1.0 |
| Does the SDK support AbortController for cancellation? | Engineering | **Resolved** - Yes, via options.abortController |
| Which VS Code LM API to use? | Engineering | **Resolved** - Using vscode.lm (Language Model API) |
| Should we auto-fallback between providers? | Product | **Resolved** - No, show clear error instead |
| Should we add telemetry to measure usage? | Product/Engineering | Open |
| Should we support commit message body (multi-line) in addition to subject? | Product | Open (v1 focuses on subject line) |
| How should we handle very large diffs (>10k chars)? | Engineering | **Spec'd** - Smart diff summarization (see Section 11); currently no size handling |
| Should model setting use user-friendly names or full IDs? | Engineering | **Resolved** - User-friendly (haiku/sonnet/opus) with pass-through for full IDs; CLI resolves to latest model at runtime |

---

## 8. Timeline Considerations

- **Dependency**: Requires either Claude Code CLI OR a VS Code Language Model provider (GitHub Copilot, etc.)
- **API Dependency**: Uses VS Code proposed API `contribSourceControlInputBoxMenu` for optimal UX (SCM input box button); falls back to stable `scm/title` API
- **VS Code Version**: VS Code Language Model API requires VS Code 1.85.0+
- **Migration**: Non-breaking change; Claude remains default, VS Code LM is opt-in via settings
- **No hard deadlines**: This is an open-source community extension

---

## 9. Technical Architecture

### Current Architecture (v1.5.0)

```
[User clicks sparkle]
    -> [Cancel any active split session]
    -> [Resolve target repo: SCM context > active editor > first repo]
    -> [Get staged diff via vscode.git API]
    -> [Filter sensitive files via excludePatterns]
    -> [Load config: provider, model, prompts]
    -> [Create provider via createProvider(type, model)]
    -> [Check provider.isAvailable()]
    -> [If unavailable: show error and stop]
    -> [Build prompt with system instructions + diff]
    -> [Call provider.generateCommitMessage() with cancellable progress]
    -> [Parse JSON response via Zod schemas]
    -> [If split suggested: deduplicateCommitFiles() (first-wins, drop empty commits)]
    -> [If dedup reduces to 1 commit: use directly, skip picker]
    -> [Show QuickPick with "Stage all step by step" + individual commits]
    -> [Single pick: unstage complement files -> waitForStagingReady() -> insert message]
    -> [Stage all: startSplitSession() -> auto-advance via onDidCommit]
        -> [Each advance: stageFiles() -> waitForStagingReady() -> insert message]
        -> [User can cancel at any staging step or via status bar QuickPick]
        -> [Last commit done: cleanup session and notify]
```

### File Structure

```
src/
  extension.ts    - VS Code integration, commands, UI, config
  providers.ts    - Provider interface, ClaudeProvider, VSCodeLMProvider
```

### Provider Interface

```typescript
interface CommitProvider {
  readonly name: string;
  isAvailable(): Promise<boolean>;
  generateCommitMessage(
    diff: string,
    abortController: AbortController,
    config: ProviderConfig,
    logDebug: (msg: string, data?: unknown) => void
  ): Promise<GenerateResult>;
}
```

### Supported Providers

| Provider | Implementation | Requirements |
|----------|---------------|--------------|
| `claude` | ClaudeProvider | Claude Code CLI installed and authenticated |
| `vscode-lm` | VSCodeLMProvider | VS Code 1.85+, GitHub Copilot or other LM provider |

### JSON Response Format

Both providers expect the same JSON response format:

```json
{
  "suggest_split": boolean,
  "commits": [
    {
      "message": "feat(auth): add JWT token validation",
      "files": ["src/auth/jwt.ts"],
      "reasoning": "Brief explanation for logging"
    }
  ]
}
```

### File Deduplication (v1.4.0)

When the AI suggests splitting into multiple commits, `deduplicateCommitFiles()` ensures each file appears in exactly one commit:
1. Iterates commits in order; the first commit to reference a file "owns" it
2. Duplicate references in later commits are removed
3. Commits left with 0 files are dropped entirely
4. User is notified of consolidated files

### Configuration Schema (v1.1.0)

```json
{
  "claude-commit.provider": {
    "type": "string",
    "enum": ["claude", "vscode-lm"],
    "default": "claude",
    "description": "AI provider for commit message generation"
  },
  "claude-commit.model": {
    "type": "string",
    "default": "haiku",
    "description": "Model to use (Claude: haiku/sonnet/opus, VS Code LM: model family)"
  },
  "claude-commit.timeout": {
    "type": "number",
    "default": 30000,
    "minimum": 5000,
    "maximum": 120000,
    "description": "Timeout in milliseconds for commit message generation"
  },
  "claude-commit.prompt": {
    "type": "string",
    "default": "",
    "editPresentation": "multilineText",
    "description": "Custom system prompt. Leave empty for default."
  },
  "claude-commit.userPrompt": {
    "type": "string",
    "default": "",
    "editPresentation": "multilineText",
    "description": "Custom user prompt template. Use {diff} placeholder."
  }
}
```

### Model Resolution (Claude Provider)

The Claude provider passes user-friendly model names (e.g., `haiku`, `sonnet`, `opus`) directly to the Claude Code CLI via the Agent SDK. The CLI resolves these to the latest available model IDs at runtime, so the extension does not hardcode any model ID mappings. Full model IDs (e.g., `claude-sonnet-4-20250514`) are also accepted as pass-through.

**Key Dependencies**:
- `vscode.git` extension (built-in)
- `@anthropic-ai/claude-agent-sdk` (bundled, for Claude provider)
- `vscode.lm` API (built-in VS Code 1.85+, for VS Code LM provider)
- Claude Code CLI (runtime, only for Claude provider)
- GitHub Copilot or other LM extension (runtime, only for VS Code LM provider)

---

## 10. Migration Notes

### For Users (v1.4 -> v1.5)

- **No breaking changes** - Same sparkle button workflow
- **New**: Multi-repository auto-detection (SCM context, active editor fallback)
- **Improved**: Clicking the sparkle button in a specific repo's SCM view now targets that repo

### For Users (v1.3 -> v1.4)

- **No breaking changes** - Same sparkle button workflow
- **New**: File deduplication across split commits (first-wins strategy)
- **New**: User notification when files are consolidated across commits
- **Improved**: If deduplication reduces to a single commit, the split picker is skipped

### For Users (v1.2 -> v1.3)

- **No breaking changes** - Same sparkle button workflow
- **Improved**: Split commit workflow now supports cancellation at every step
- **Improved**: Staging verification ensures correct files before commit message appears
- **New**: Status bar QuickPick with skip-to-next and cancel options between commits
- **New**: `claude-commit.nextSplitCommit` command for programmatic split session control

### For Users (v1.1 -> v1.2)

- **No breaking changes** - Same sparkle button workflow
- **New**: Step-by-step split commit workflow with auto-advance on commit

### For Users (v1.0 -> v1.1)

- **No breaking changes** - Claude remains the default provider
- **New option**: Can now use VS Code Language Models (GitHub Copilot) instead of Claude
- **New setting**: `claude-commit.provider` to switch between `claude` and `vscode-lm`
- **New setting**: `claude-commit.model` to select specific model (haiku/sonnet/opus)
- Same sparkle button workflow

### Switching to VS Code LM Provider

1. Ensure you have GitHub Copilot or another VS Code LM provider installed
2. Open VS Code Settings
3. Set `claude-commit.provider` to `vscode-lm`
4. Optionally set `claude-commit.model` to your preferred model family (e.g., `gpt-4o`)

### For Development

**v1.5.0 Architecture Changes:**
1. Added `resolveRepository()` function with priority: SCM rootUri > active editor > first repo
2. Command handler now accepts `...args` to receive SCM context from menu contributions
3. Single-repo workspaces short-circuit with `repos.length === 1` check

**v1.4.0 Architecture Changes:**
1. Added `deduplicateCommitFiles()` function using first-wins strategy
2. Normalizes file paths (backslash to forward slash) before dedup comparison
3. Drops commits left with 0 files after deduplication
4. Shows user notification with consolidated file count and context
5. Falls back to single commit if dedup reduces to 1 commit (skips QuickPick)

**v1.3.0 Architecture Changes:**
1. Added `SplitSession` interface to track step-by-step commit state
2. Added `waitForStagingReady()` to verify VS Code Git API reflects correct staged files (polling with retry)
3. Added `stageFiles()` for staging files during step 2+ of split sessions
4. Added `advanceSplitSession()` with cancellable progress notifications
5. Added `cancelSplitSession()` for proper cleanup (dispose status bar, listeners)
6. Added `updateSplitStatusBar()` to show progress (e.g., "Split 1/3 | Next: ...")
7. Added `claude-commit.nextSplitCommit` command with skip/cancel QuickPick
8. All staging operations now accept `CancellationToken` for user cancellation
9. Re-generating cancels any active split session automatically

**v1.1.0 Architecture Changes:**
1. Split `extension.ts` into two files: `extension.ts` and `providers.ts`
2. Created `CommitProvider` interface for provider abstraction
3. Implemented `ClaudeProvider` and `VSCodeLMProvider`
4. Added `createProvider()` factory function
5. Extracted shared helpers: `buildPrompt()`, `withTimeout()`
6. Updated config to include `provider` and `model` settings

### Breaking Changes (v1.5)

- None for end users
- Internal: Added `resolveRepository()` and updated command handler signature to accept SCM args

### Breaking Changes (v1.4)

- None for end users
- Internal: Added `deduplicateCommitFiles()` and single-commit fallback logic

### Breaking Changes (v1.3)

- None for end users
- Internal: Added `SplitSession` state management and `nextSplitCommit` command

### Breaking Changes (v1.1)

- None for end users
- Internal: `generateCommitMessage()` function moved to provider classes

---

## 11. Feature Spec: Smart Diff Summarization

> **Status**: Planned | **Target**: P2 / Later

### Problem Statement

When a developer stages a large number of changes (e.g., dependency updates, large refactors, or mixed feature work), the raw diff can be tens of thousands of lines. Currently the extension sends the entire diff to the AI provider with no size handling. This causes:

1. **Token limit failures** - Provider rejects the request or silently truncates, producing poor or no output
2. **Degraded quality** - Large diffs overwhelm the model; commit messages become vague ("update multiple files")
3. **Wasted tokens/cost** - Sending 5000 lines of `package-lock.json` changes provides near-zero signal for commit message generation
4. **Slow generation** - More input tokens = longer processing time

**Who is affected**: Developers who stage many files at once, work in monorepos, or commit dependency updates alongside code changes.

**Current behavior**: The raw diff is passed through `filterSensitiveDiff()` (which only removes files matching exclude patterns) and then sent directly to `provider.generateCommitMessage()` with no size awareness.

### Goals

| Goal | Metric | Target |
|------|--------|--------|
| Stay within provider token limits | Successful generation rate for large diffs | > 95% (currently fails on very large diffs) |
| Preserve commit message quality for large diffs | Quality parity with small diffs | Comparable conventional commit adherence |
| Reduce unnecessary token usage | Tokens sent for low-signal files | < 10% of budget spent on generated/lock files |
| Transparent to users | User knows when summarization occurs | Warning shown with file count |

### Non-Goals

| Non-Goal | Reason |
|----------|--------|
| Per-provider token counting | Token counting APIs differ across providers; use character-based estimation instead |
| User-configurable summarization rules | Adds complexity; sensible defaults should cover most cases |
| Semantic code analysis | Parsing ASTs to understand changes is out of scope; use heuristic classification |
| Diff caching | Not needed; diffs are generated fresh each invocation |

### User Stories

- **As a developer committing a dependency update alongside code changes**, I want the extension to prioritize my code changes over lock file noise so that the commit message accurately describes what I did.

- **As a developer staging a large refactor**, I want the extension to handle the diff gracefully instead of failing or producing a vague message.

- **As a developer**, I want to be informed when diff summarization occurs so that I understand the AI did not see the full diff.

- **As a developer**, I want summarization to be automatic and require no configuration so that it just works.

### Requirements

#### Must-Have (P0)

| Requirement | Acceptance Criteria |
|-------------|---------------------|
| Character budget | Configurable max diff size (default ~32,000 chars, ~8K tokens). When diff exceeds budget, trigger summarization pipeline |
| File classification | Classify each diff section as: generated/lock file, rename/whitespace-only, small meaningful, or large meaningful |
| Priority-based inclusion | Include files by signal density: source code > config > docs > generated. Higher-priority files get full diff; lower-priority get summaries |
| Per-file summarization | Low-priority files are represented as one-line summaries (e.g., "package-lock.json: updated 15 dependencies") |
| Budget fitting | Progressively demote files from full diff to summary until total fits within budget |
| User notification | Show warning when summarization occurs: "Diff summarized: N files shown in full, M files summarized" |
| Under-budget passthrough | When diff is within budget, send as-is with zero overhead (no classification, no summarization) |

#### Nice-to-Have (P1)

| Requirement | Rationale |
|-------------|-----------|
| Configurable budget via setting | Power users may want to adjust based on their provider's token limits |
| Per-file-type summary templates | Better summaries for known file types (lock files, migrations, test snapshots) |
| Debug logging of classification | Helps users understand why certain files were summarized |

### Technical Design

#### File Classification

```
classify(filePath, diffContent) -> Category:

  GENERATED (lowest priority):
    - package-lock.json, yarn.lock, pnpm-lock.yaml
    - *.min.js, *.min.css, *.bundle.js
    - *.generated.*, *.g.dart, *.pb.go

  LOW_SIGNAL:
    - Rename-only (diff has only rename header, no content changes)
    - Whitespace-only (diff lines are only +/- whitespace)
    - Binary files

  CONFIG:
    - *.json, *.yaml, *.yml, *.toml, *.xml, *.ini
    - .eslintrc, tsconfig.json, Dockerfile, Makefile
    - (excluding lock files, already classified as GENERATED)

  DOCS:
    - *.md, *.txt, *.rst, LICENSE, CHANGELOG

  SOURCE (highest priority):
    - Everything else (*.ts, *.js, *.py, *.go, *.rs, etc.)
```

#### Summarization Pipeline

```
[Raw diff after sensitive file filtering]
    |
    -> [Check total character count]
    |
    |-- [Under budget] -> Return as-is (fast path, no overhead)
    |
    |-- [Over budget] -> Enter summarization:
        |
        -> [Parse into per-file sections (existing parseDiffSections)]
        -> [Classify each file]
        -> [Sort by priority: SOURCE > CONFIG > DOCS > LOW_SIGNAL > GENERATED]
        |
        -> [Allocation pass]:
        |   remaining_budget = MAX_BUDGET
        |   for each file (highest priority first):
        |     if file.diffSize <= remaining_budget:
        |       include full diff
        |       remaining_budget -= file.diffSize
        |     else:
        |       include one-line summary
        |       remaining_budget -= summary.length
        |
        -> [Build final diff string]:
        |   Full diff sections (in original order)
        |   + "--- Summarized files ---"
        |   + One-line summaries
        |
        -> [Return { summarizedDiff, stats }]
```

#### One-Line Summary Format

```
For each summarized file, generate a line like:
  "{filePath}: {action} ({lineCount} lines)"

Where action is one of:
  - "added" (new file)
  - "deleted" (removed file)
  - "modified" (changed file)
  - "renamed from {oldPath}" (rename)
  - "updated N dependencies" (lock files, parsed from diff)

Examples:
  "package-lock.json: updated 23 dependencies (4,521 lines)"
  "src/components/LargeWidget.test.tsx: added (340 lines)"
  "docs/api-reference.md: modified (85 lines)"
  "src/old-util.ts -> src/new-util.ts: renamed"
```

#### Integration Points

The summarization pipeline slots into the existing flow in `extension.ts`, between `filterSensitiveDiff()` and `provider.generateCommitMessage()`:

```
Current:
  filteredDiff -> buildPrompt(config, filteredDiff) -> provider.generate()

Proposed:
  filteredDiff -> summarizeDiff(filteredDiff, budget) -> buildPrompt(config, summarizedDiff) -> provider.generate()
```

New function signature:
```typescript
interface SummarizeResult {
  diff: string;               // The diff to send (full or summarized)
  summarized: boolean;        // Whether summarization was applied
  fullFiles: number;          // Count of files included in full
  summarizedFiles: number;    // Count of files summarized
}

function summarizeDiff(
  diff: string,
  maxChars: number
): SummarizeResult;
```

#### Prompt Adjustment

When summarization occurs, prepend a note to the user prompt so the AI knows some files were summarized:

```
Note: The diff below was summarized to fit within size limits.
Files marked under "Summarized files" show only a one-line description.
Base your commit message on the full diffs shown, and incorporate
the summarized files into scope/type if relevant.
```

### Open Questions

| Question | Owner | Blocking? |
|----------|-------|-----------|
| What character budget maps well to both Claude and VS Code LM token limits? | Engineering | No - start with 32K chars (~8K tokens), make configurable later |
| Should lock file summaries parse the actual dependency changes? | Engineering | No - "updated N dependencies" is a nice-to-have; "modified (N lines)" is sufficient for v1 |
| Should summarized files still be included in AI-suggested `files` arrays for split commits? | Product | Yes - the AI needs to know about all files to assign them to commits, even if it only sees summaries |

### Acceptance Criteria

- [ ] Diff under 32K chars: sent as-is, no classification or summarization overhead
- [ ] Diff over 32K chars: summarized to fit within budget
- [ ] Source code files are prioritized over generated/lock/doc files
- [ ] Each summarized file has a one-line description with action and line count
- [ ] User sees a warning notification when summarization occurs
- [ ] Split commit flow still works: AI can assign summarized files to commits
- [ ] Debug output channel logs classification decisions and budget allocation
- [ ] Existing tests and workflows unaffected when diff is under budget
