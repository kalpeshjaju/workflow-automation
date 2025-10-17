# Safeguards Added to Claude + Codex Workflows

## Overview

Added comprehensive fail-safes to prevent the 9 identified failure points in autonomous workflows.

---

## ✅ Safeguards Implemented

### 1. **Codex Timeout Protection** ⏰

**Problem**: Codex might not respond, workflow hangs forever

**Solution**:
- 10-minute timeout for Codex response
- Checks every 30 seconds with progress indicator
- Clear error message explaining possible causes
- Graceful exit with actionable recommendations

```bash
CODEX_TIMEOUT=600  # 10 minutes
# Shows: "Still waiting... (30s / 600s)"
# After timeout: "⚠️ Codex timeout - check manually or retry later"
```

### 2. **Max Iteration Limit** 🔄

**Problem**: Infinite loop if Codex keeps finding issues

**Solution**:
- Maximum 3 iterations per PR
- Tracks iteration count
- After 3 rounds: "Manual review recommended"
- Prevents wasting API calls

```bash
MAX_ITERATIONS=3
# Exits with: "Max iterations (3) reached"
```

### 3. **Approval Detection** ✅

**Problem**: Don't know when Codex approves

**Solution**:
- Pattern matching for approval keywords
- Keywords: "approved", "lgtm", "looks good", "ready to merge", "ship it"
- Case-insensitive matching
- Auto-exits workflow when approved

```bash
APPROVAL_KEYWORDS="approved|lgtm|looks good|ready to merge|ship it"
if echo "$CODEX_REVIEW" | grep -iE "$APPROVAL_KEYWORDS"; then
  # Exit with success
fi
```

### 4. **Test After Fix** 🧪

**Problem**: Fixes might break existing tests

**Solution**:
- Automatically runs tests after applying changes
- If tests fail: Reverts changes immediately
- Comments on PR explaining failure
- Safe rollback mechanism

```bash
TEST_AFTER_FIX=true
if npm test; then
  # Proceed with commit
else
  git checkout .  # Revert
  # Notify on PR
fi
```

### 5. **API Failure Retry** 🔁

**Problem**: GitHub API timeouts, network issues

**Solution**:
- Detects push failures
- 30-second wait before retry
- Second attempt with error handling
- Clear failure messages

```bash
if git push; then
  success
else
  sleep 30
  if git push; then
    success
  else
    exit with error
  fi
fi
```

### 6. **Merge Conflict Detection** 🔀

**Problem**: Main branch updated during work

**Solution**:
- Checks if branch needs rebasing
- Uses git merge-base to detect divergence
- Warns user about potential conflicts
- Prevents broken pushes

```bash
if ! git merge-base --is-ancestor origin/main HEAD; then
  echo "⚠️ Branch may need rebasing"
fi
```

### 7. **Rate Limit Handling** 🚫

**Problem**: Hit API rate limits

**Solution**:
- Automatic 30s wait on failures
- Retry mechanism
- Clear error messages identifying rate limits
- Prevents cascade failures

### 8. **Iteration Tracking** 📊

**Problem**: Lost context across iterations

**Solution**:
- Pass iteration number as parameter
- Display in all messages: "Iteration 2/3"
- Track in commit messages
- Clear progress indication to user

```bash
./claude-maker owner/repo PR iteration
# Auto-increments for next round
```

### 9. **Graceful Failures** ❌

**Problem**: Cryptic errors, unclear what failed

**Solution**:
- Color-coded output (red=error, yellow=warning, green=success)
- Specific error messages with context
- Actionable recommendations
- Exit codes for automation

```bash
echo -e "${RED}❌ Push failed (rate limit or network issue?)${NC}"
echo "Possible reasons: ..."
echo "Recommendation: ..."
```

---

## New Script Features

### **Auto-Wait for Codex**
- No manual intervention needed
- Shows wait progress: "Still waiting... (90s / 600s)"
- Smart timeout with clear next steps

### **Test Integration**
- Detects if `package.json` has test script
- Runs `npm test` after each fix
- Auto-reverts on failure
- Comments on PR about test failures

### **Robust Git Operations**
- Fetch with error handling
- Checkout with fallback
- Pull with conflict detection
- Push with retry

### **Better PR Communication**
- Shows iteration count
- Lists what was fixed
- Tags Codex for re-review
- Clear status indicators

---

## Usage with Safeguards

### **Automatic (with timeout)**:
```bash
claude-maker owner/repo PR-number

# Will:
# 1. Look for Codex review
# 2. Wait up to 10 min if not found
# 3. Apply fixes
# 4. Run tests
# 5. Push with retry
# 6. Comment and request re-review
```

### **Manual iteration**:
```bash
claude-maker owner/repo PR-number 2  # Iteration 2

# Useful when:
# - Codex already responded
# - Want to skip initial wait
# - Resuming after manual review
```

---

## Error Scenarios Handled

| Scenario | Detection | Response |
|----------|-----------|----------|
| Codex timeout | 10 min wait | Exit with explanation |
| Too many iterations | Count > 3 | Exit with "manual review" |
| Test failure | npm test fails | Revert + comment |
| Push failure | git push fails | Wait 30s + retry |
| Merge conflict | merge-base check | Warn + continue |
| API rate limit | Multiple failures | Wait + retry |
| No changes | git status clean | Skip commit |
| Approval found | Keyword match | Exit success |

---

## Configuration

All safeguards configurable at top of script:

```bash
MAX_ITERATIONS=3          # Max review cycles
CODEX_TIMEOUT=600         # Seconds to wait
TEST_AFTER_FIX=true       # Run tests after fix
APPROVAL_KEYWORDS="..."   # What counts as approval
```

---

## What's Protected

✅ **Prevents**:
- Infinite loops
- Broken tests in main
- API abuse
- Silent failures
- Lost work
- Wasted time

✅ **Ensures**:
- Clear feedback
- Safe rollbacks
- Progress tracking
- Actionable errors
- Reproducible runs

---

## Next Steps

1. ✅ Safeguards added to `claude-maker`
2. 🔄 Need to add to `claude-audit` (project audit workflow)
3. 🧪 Test with real Codex response
4. 📝 Document common failure patterns
5. 🔧 Fine-tune timeouts based on usage

---

**Installation**: Already installed to `~/bin/claude-maker`

**Test Command**: `claude-maker kalpeshjaju/agentic-brand-builder 3`
