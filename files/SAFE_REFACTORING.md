# Safe Refactoring Workflow

A systematic approach to refactoring without breaking things.

## The Core Loop

```
1. Verify tests pass
2. Make ONE small change
3. Run tests
4. Commit if green
5. Repeat
```

## Before You Start

### Verify Test Coverage

- [ ] Tests exist for the code you're changing
- [ ] Tests currently pass
- [ ] Tests cover the behavior (not just lines)

**No tests?** Write them first. Refactoring without tests is rewriting blind.

### Understand the Code

- [ ] You know what the code does
- [ ] You know why it exists
- [ ] You've traced through the call sites

**Don't understand it?** Read it first. Add comments. Then refactor.

## During Refactoring

### Keep Changes Small

Each commit should be:
- One type of change (rename OR extract OR move, not all three)
- Easy to review in under 2 minutes
- Easy to revert if something breaks

### Behavior Must Not Change

- Same inputs produce same outputs
- Side effects remain identical
- Error conditions stay the same

**If you need to change behavior, that's a separate task.** Do it before or after, not during.

### Run Tests Frequently

After every change:
1. Run the tests
2. If green: commit
3. If red: revert and try smaller step

## Common Mistakes

### Big-Bang Refactoring

**Wrong**: Change 15 files, hope tests pass.

**Right**: Change 1 thing, verify, commit. Repeat 15 times.

### Refactoring + Feature

**Wrong**: "While I'm here, I'll also add this feature."

**Right**: Refactor first (commit). Add feature second (separate commit).

### Skipping Tests

**Wrong**: "I'll run tests when I'm done."

**Right**: Run tests after every change. Find breaks immediately.

### Premature Abstraction

**Wrong**: Extract shared code after seeing it once.

**Right**: Wait for 2-3 duplicates before extracting. The right abstraction will be clearer.

## Refactoring Safely Checklist

- [ ] Tests exist and pass
- [ ] I understand the code
- [ ] I'm making one small change
- [ ] I'm not changing behavior
- [ ] I'll run tests immediately after
- [ ] I'll commit before moving on
