# Workflow Automation Scripts

Autonomous workflows for Claude + Codex maker-checker pattern with v6.0.0 compliance.

## Scripts

### `claude-maker-v2.sh`
Autonomous PR review workflow with 9 safeguards and v6.0.0 compliance.

**Features**:
- 3-checkpoint system (BEFORE/AFTER/OUTPUT)
- Confidence scoring (0.80-0.95)
- Learning journal auto-logging
- GitHub-first verification
- 9 safeguards: timeout, max iterations, approval detection, test-after-fix, retry, conflict detection, rate limiting, iteration tracking, graceful failures

**Usage**:
```bash
claude-maker owner/repo PR-number [iteration]
```

**Example**:
```bash
claude-maker kalpeshjaju/agentic-brand-builder 3
```

**v6.0.0 Compliance**:
- ✅ 3-checkpoint system
- ✅ GitHub-first workflow
- ✅ Confidence scores
- ✅ Learning logged to `~/.claude/learning/journal.md`

## Installation

```bash
cp claude-maker-v2.sh ~/bin/claude-maker
chmod +x ~/bin/claude-maker
```

## Documentation

- `SAFEGUARDS-ADDED.md` - Details on all 9 safeguards
- Learning journal: `~/.claude/learning/journal.md`

## Testing

Successfully tested on:
- PR #3: https://github.com/kalpeshjaju/agentic-brand-builder/pull/3
- 12/12 tests passed
- 3 critical bugs fixed in rate-limiter.ts
- Full autonomous workflow demonstration

## License

MIT
