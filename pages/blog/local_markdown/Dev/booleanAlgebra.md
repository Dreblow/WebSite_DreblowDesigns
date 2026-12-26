
---
title: Boolean Algebra – A Developer's Cheat Sheet
description: A practical reference for Boolean algebra, logical operators, bitwise operations, and simplifying expressions.
keywords: Boolean Algebra, Logic, Bitwise Operations, Swift, LeetCode, Computer Science
author: Derek Dreblow
version: 2026-12-25
categories:
  - Computer Science
tags:
  - Boolean Algebra
  - Swift
  - Logic
  - Bitwise Operations
  - Cheat Sheet
---

# Boolean Algebra – A Developer's Cheat Sheet

Boolean algebra is a branch of mathematics that operates on two values: true and false, commonly represented as 1 and 0.

In software engineering, Boolean algebra is useful for simplifying conditional statements, manipulating binary data, and developing efficient algorithms.

## Logical Operators

| Operation | Notation | Swift |
|---|---|---|
| AND | A · B | `a && b` |
| OR | A + B | `a \|\| b` |
| NOT | ¬A | `!a` |
| XOR | A ⊕ B | `a != b` |

## Truth Table

| A | B | AND | OR | XOR | NAND | NOR |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |

## Fundamental Laws

| Law | AND | OR |
|---|---|---|
| Identity | A · 1 = A | A + 0 = A |
| Domination | A · 0 = 0 | A + 1 = 1 |
| Idempotent | A · A = A | A + A = A |
| Complement | A · ¬A = 0 | A + ¬A = 1 |
| Commutative | A · B = B · A | A + B = B + A |
| Absorption | A · (A + B) = A | A + (A · B) = A |

### Double Negation

```text
¬(¬A) = A
```

### Associative Laws

```text
(A · B) · C = A · (B · C)
(A + B) + C = A + (B + C)
```

### Distributive Laws

```text
A · (B + C) = (A · B) + (A · C)
A + (B · C) = (A + B) · (A + C)
```

## De Morgan's Laws

De Morgan's laws allow logical expressions to be rewritten by distributing negation and reversing the operator.

```text
¬(A · B) = ¬A + ¬B
¬(A + B) = ¬A · ¬B
```

In Swift:

```swift
!(a && b) == (!a || !b)
!(a || b) == (!a && !b)
```

## Simplifying Conditional Statements

Before:

```swift
if a || (a && b) {
    // Perform operation
}
```

After applying the absorption law:

```swift
if a {
    // Perform operation
}
```

Both expressions produce the same Boolean result.

## Bitwise Operators in Swift

Unlike logical operators, bitwise operators operate on individual bits within an integer.

| Operator | Description |
|---|---|
| `&` | AND |
| `\|` | OR |
| `^` | XOR |
| `~` | NOT |
| `<<` | Left shift |
| `>>` | Right shift |

### Binary Example

```text
A       = 1100
B       = 1010
----------------
A AND B = 1000
A OR  B = 1110
A XOR B = 0110
```

## XOR Properties

XOR has several useful properties when developing algorithms.

```text
A ⊕ 0 = A
A ⊕ A = 0
A ⊕ B = B ⊕ A
(A ⊕ B) ⊕ B = A
```

XOR can be used to cancel duplicate values, toggle bits, and identify differences between binary values.

## Common Bitwise Operations

| Expression | Description |
|---|---|
| `n & 1` | Check the least significant bit |
| `n & (n - 1)` | Clear the lowest set bit |
| `n & (1 << i)` | Check bit at position i |
| `n \| (1 << i)` | Set bit at position i |
| `n & ~(1 << i)` | Clear bit at position i |
| `n ^ (1 << i)` | Toggle bit at position i |

## Common Algorithm Applications

### Determine Whether a Number Is Odd

```swift
(n & 1) == 1
```

### Determine Whether a Number Is a Power of Two

```swift
n > 0 && (n & (n - 1)) == 0
```

### Count Set Bits

Brian Kernighan's algorithm removes the lowest set bit during each iteration.

```swift
var count = 0
var value = n

while value != 0 {
    value &= (value - 1)
    count += 1
}
```

This implementation assumes a nonnegative integer input.

Time complexity: O(k), where k is the number of set bits.

Space complexity: O(1).

## Summary

Understanding Boolean algebra and bitwise operations can help simplify conditional logic, reduce unnecessary operations, and develop more efficient algorithms.

---
---

## LeetCode Applications

This section contains practical examples of Boolean algebra
and bitwise manipulation encountered throughout my LeetCode
journey.

Each example demonstrates how mathematical properties can
be applied to solve programming problems efficiently.

---

### 190. Reverse Bits

[LeetCode – Reverse Bits](https://leetcode.com/problems/reverse-bits/)

**Intuition**

Extract each bit from the input integer, starting with the least significant bit, and reconstruct the integer in reverse order.

**Approach**

1. Left-shift the result to make room for the next bit.
2. Use bitwise AND (`& 1`) to check the least significant bit.
3. Use bitwise OR (`| 1`) to set the bit in the result if needed.
4. Right-shift the input to advance to the next bit.
5. Repeat for all 32 bits.

```swift
class Solution {
    func reverseBits(_ n: Int) -> Int {
        var sol: Int = 0
        var val: Int = n

        // Iterate through all 32 bits - signed
        for _ in 0..<32 {

            // Shift left to make room for the next bit
            sol <<= 1

            // Check if the least significant bit is set
            if (val & 1) == 1 {

                // Set the least significant bit of the result
                sol |= 1
            }

            // Shift right to process the next bit
            val >>= 1
        }

        return sol
    }
}
```

**Complexity**

- Time: O(1) — exactly 32 iterations.
- Space: O(1) — constant auxiliary memory.

**Takeaway**

Bitwise AND extracts bits, bitwise OR sets bits, and bit shifting allows us to reposition them without converting integers into strings or arrays.

---

### 191. Number of 1 Bits

[LeetCode – Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/)

**Intuition**

Count the number of set bits (1s) in an integer's binary representation using two different approaches.

**Approach 1 – Brute Force**

1. Use bitwise AND (`& 1`) to check the least significant bit.
2. Increment the counter if the bit is set.
3. Right-shift the integer to process the next bit.
4. Repeat for all 32 bits.

**Approach 2 – Brian Kernighan's Algorithm**

1. Clear the lowest set bit using `n & (n - 1)`.
2. Increment the counter.
3. Repeat until the integer becomes zero.

```swift
class Solution {
    func hammingWeight(_ n: Int) -> Int {
        // return bruteForce(n)
        return brianKernighanAlgorithm(n)
    }

    private func bruteForce(_ n: Int) -> Int {
        var sol: Int = 0
        var val: Int = n

        // Iterate through all 32 bits
        for _ in 0..<32 {

            // Check if the least significant bit is set
            if (val & 1) == 1 {
                sol += 1
            }

            // Shift right to process the next bit
            val >>= 1
        }

        return sol
    }

    private func brianKernighanAlgorithm(_ n: Int) -> Int {
        var sol: Int = 0
        var val: Int = n

        // Continue until all set bits are cleared
        while val != 0 {

            // Clear the lowest set bit
            val &= (val - 1)

            // Count the removed bit
            sol += 1
        }

        return sol
    }
}
```

**Complexity**

| Approach | Time | Space |
|---|---|---|
| Brute Force | O(32) = O(1) | O(1) |
| Brian Kernighan | O(k) | O(1) |

Where k is the number of set bits, bounded by 32.

**Takeaway**

Using `n & (n - 1)` clears the lowest set bit, allowing Brian Kernighan's algorithm to iterate only through set bits rather than examining every bit individually.

---

