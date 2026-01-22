# Refactoring Patterns

Common refactoring techniques and when to apply them.

## Extract Method

**When**: A code block does one thing and deserves a name.

**Before**:
```
function processOrder(order) {
  // validate order
  if (!order.items.length) throw new Error('Empty order')
  if (!order.customer) throw new Error('No customer')

  // calculate total
  let total = 0
  for (const item of order.items) {
    total += item.price * item.quantity
  }

  // apply discount
  if (order.customer.isPremium) {
    total *= 0.9
  }
}
```

**After**:
```
function processOrder(order) {
  validateOrder(order)
  const total = calculateTotal(order.items)
  return applyDiscount(total, order.customer)
}
```

## Extract Class

**When**: A class has multiple responsibilities.

**Sign**: You can describe the class with "and" (handles users AND sends emails).

**Action**: Create a new class for each responsibility. Original class delegates to new ones.

## Inline Method

**When**: Method body is as clear as its name.

**Before**:
```
function isAdult(age) {
  return age >= 18
}

if (isAdult(user.age)) { ... }
```

**After**:
```
if (user.age >= 18) { ... }
```

## Rename

**When**: Name doesn't reveal purpose.

**Guidelines**:
- Methods: verb phrases (`calculateTotal`, `validateUser`)
- Variables: noun phrases describing content (`userCount`, `activeOrders`)
- Booleans: question form (`isValid`, `hasPermission`, `canEdit`)

## Move Method

**When**: Method uses another class's data more than its own.

**Action**: Move the method to the class whose data it uses most.

## Introduce Parameter Object

**When**: Multiple parameters always appear together.

**Before**:
```
function createEvent(startDate, endDate, startTime, endTime) { ... }
```

**After**:
```
function createEvent(timeRange: { start: DateTime, end: DateTime }) { ... }
```

## Replace Conditional with Polymorphism

**When**: Switch/if-else chooses behavior based on type.

**Before**:
```
function getArea(shape) {
  switch (shape.type) {
    case 'circle': return Math.PI * shape.radius ** 2
    case 'rectangle': return shape.width * shape.height
  }
}
```

**After**:
```
class Circle { getArea() { return Math.PI * this.radius ** 2 } }
class Rectangle { getArea() { return this.width * this.height } }
```

## Replace Magic Number with Constant

**When**: Literal value has meaning not obvious from context.

**Before**:
```
if (response.status === 404) { ... }
```

**After**:
```
const HTTP_NOT_FOUND = 404
if (response.status === HTTP_NOT_FOUND) { ... }
```
