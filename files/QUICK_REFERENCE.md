# Refactoring Quick Reference

## The Golden Rule

**Tests pass before = Tests pass after**

## Workflow (Every Time)

1. Verify tests exist and pass
2. Make ONE small change
3. Run tests
4. Commit if green
5. Repeat

## Common Code Smells

| Smell | Indicator | Fix |
|-------|-----------|-----|
| Long Method | >20 lines | Extract Method |
| God Class | >5 responsibilities | Extract Class |
| Duplicate Code | Same logic in 2+ places | Extract Method/Class |
| Long Parameter List | >3 parameters | Introduce Parameter Object |
| Feature Envy | Method uses other class more | Move Method |
| Primitive Obsession | String/int for domain concepts | Introduce Value Object |
| Complex Conditional | Nested if/else chains | Replace with Polymorphism |
| Dead Code | Unused code | Delete it |

## Common Refactorings

| Pattern | When to Use |
|---------|-------------|
| Extract Method | Code block does one thing, needs a name |
| Inline Method | Method body is as clear as the name |
| Rename | Name doesn't explain purpose |
| Move | Code is in the wrong place |
| Extract Class | Class has multiple responsibilities |
| Introduce Parameter Object | Multiple params always travel together |

## Anti-Patterns

- Refactoring without tests
- Changing behavior while refactoring
- Big-bang refactoring (too many changes)
- Refactoring code you don't understand
