# Code Smells

Indicators that code may need refactoring.

## Method-Level Smells

### Long Method
- **Sign**: Method exceeds 20 lines
- **Problem**: Hard to understand, test, and maintain
- **Fix**: Extract Method

### Long Parameter List
- **Sign**: More than 3-4 parameters
- **Problem**: Hard to call correctly, often indicates missing abstraction
- **Fix**: Introduce Parameter Object or Extract Class

### Complex Conditional
- **Sign**: Nested if/else, switch with many cases
- **Problem**: Hard to follow logic, easy to miss cases
- **Fix**: Replace Conditional with Polymorphism, Extract Method

## Class-Level Smells

### God Class
- **Sign**: Class has 5+ distinct responsibilities
- **Problem**: Changes for unrelated reasons, hard to test
- **Fix**: Extract Class for each responsibility

### Feature Envy
- **Sign**: Method uses another class's data more than its own
- **Problem**: Logic is in the wrong place
- **Fix**: Move Method to the class it envies

### Data Class
- **Sign**: Class has only getters/setters, no behavior
- **Problem**: Logic using this data is scattered elsewhere
- **Fix**: Move related behavior into the class

## Codebase-Level Smells

### Duplicate Code
- **Sign**: Same logic appears in 2+ places
- **Problem**: Bug fixes must be applied multiple times
- **Fix**: Extract Method or Extract Class

### Dead Code
- **Sign**: Unreachable or unused code
- **Problem**: Confuses readers, maintenance burden
- **Fix**: Delete it (version control has history)

### Primitive Obsession
- **Sign**: Using strings/ints for domain concepts (email, money, userId)
- **Problem**: Validation scattered, no type safety
- **Fix**: Introduce Value Object

## When NOT to Refactor

- Code is working and rarely changes
- You don't have tests covering the code
- You don't understand what the code does yet
- You're in the middle of a different task
