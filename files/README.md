# Refactoring Guide

Guidance for safe, systematic code refactoring.

## Documentation

| Document | Purpose |
|----------|---------|
| [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) | One-page cheat sheet |
| [CODE_SMELLS.md](./CODE_SMELLS.md) | Identify refactoring opportunities |
| [REFACTORING_PATTERNS.md](./REFACTORING_PATTERNS.md) | Common refactoring techniques |
| [SAFE_REFACTORING.md](./SAFE_REFACTORING.md) | Step-by-step workflow |

## Quick Start

1. Read [CODE_SMELLS.md](./CODE_SMELLS.md) to identify what needs refactoring
2. Follow [SAFE_REFACTORING.md](./SAFE_REFACTORING.md) workflow
3. Apply patterns from [REFACTORING_PATTERNS.md](./REFACTORING_PATTERNS.md)

## Core Principle

**Refactoring changes structure, not behavior.** If tests pass before, they must pass after.
