# Experiment 5: Output

## Program 5(A): Stack Using Array

### Test Case 1: Push Operation

Stack Capacity:

    3

Operations:

    Push 10
    Push 20
    Push 30

Expected Output:

    10 pushed into the stack.
    20 pushed into the stack.
    30 pushed into the stack.

### Test Case 2: Display Operation

Expected Output:

    Stack elements (Top to Bottom):
    30
    20
    10

### Test Case 3: Peek Operation

Expected Output:

    Top element: 30

### Test Case 4: Stack Overflow

Operation:

    Push 40

Expected Output:

    Stack Overflow!

### Test Case 5: Pop Operation

Expected Output:

    30 popped from the stack.

### Test Case 6: Stack Size

Expected Output:

    Stack size: 2

### Test Case 7: Stack Underflow

Remove the remaining elements and
perform another pop operation.

Expected Output:

    20 popped from the stack.
    10 popped from the stack.
    Stack Underflow!

### Test Case 8: Empty Stack

Perform peek or display on an empty stack.

Expected Output:

    Stack is empty.

### Test Case 9: Invalid Capacity

Input:

    Enter stack capacity: 0

Expected Output:

    Invalid capacity.

## Stack Observation Table

| Operation | Stack (Bottom to Top) | Top |
|-----------|-----------------------|-----|
| Initial | [] | -1 |
| Push 10 | [10] | 0 |
| Push 20 | [10,20] | 1 |
| Push 30 | [10,20,30] | 2 |
| Peek | [10,20,30] | 2 |
| Push 40 | Overflow | 2 |
| Pop | [10,20] | 1 |
| Pop | [10] | 0 |
| Pop | [] | -1 |
| Pop | Underflow | -1 |

## Program 5(B): Infix to Postfix Conversion

### Test Case 1: Basic Expression

Input:

    A+B*C

Expected Output:

    Infix Expression: A+B*C
    Postfix Expression: A B C * +

### Test Case 2: Parentheses

Input:

    (A+B)*C

Expected Output:

    Infix Expression: (A+B)*C
    Postfix Expression: A B + C *

### Test Case 3: Complex Expression

Input:

    A+B*(C-D)/E

Expected Output:

    Infix Expression: A+B*(C-D)/E
    Postfix Expression: A B C D - * E / +

### Test Case 4: Multi-Digit Numbers

Input:

    12+3*4

Expected Output:

    Infix Expression: 12+3*4
    Postfix Expression: 12 3 4 * +

### Test Case 5: Exponentiation

Input:

    A^B^C

Expected Output:

    Infix Expression: A^B^C
    Postfix Expression: A B C ^ ^

### Test Case 6: Unbalanced Parentheses

Input:

    (A+B

Expected Output:

    Error: Unbalanced parentheses.

### Test Case 7: Missing Operand

Input:

    A++B

Expected Output:

    Error: Missing operand.

### Test Case 8: Invalid Character

Input:

    A@B

Expected Output:

    Error: Invalid character: @

## Infix to Postfix Observation Table

| Infix Expression | Expected Postfix Expression |
|------------------|-----------------------------|
| A+B | A B + |
| A+B*C | A B C * + |
| (A+B)*C | A B + C * |
| A+B*(C-D)/E | A B C D - * E / + |
| A^B^C | A B C ^ ^ |
| A-B-C | A B - C - |
| 12+3*4 | 12 3 4 * + |
| (10+20)*3 | 10 20 + 3 * |

## Program 5(C): Postfix Evaluation

### Test Case 1: Basic Expression

Input:

    2 3 4 * +

Expected Output:

    Postfix Expression: 2 3 4 * +
    Result: 14.0

### Test Case 2: Multi-Digit Operands

Input:

    12 3 4 * +

Expected Output:

    Postfix Expression: 12 3 4 * +
    Result: 24.0

### Test Case 3: Subtraction

Input:

    20 5 -

Expected Output:

    Postfix Expression: 20 5 -
    Result: 15.0

### Test Case 4: Division

Input:

    10 4 /

Expected Output:

    Postfix Expression: 10 4 /
    Result: 2.5

### Test Case 5: Exponentiation

Input:

    2 3 ^

Expected Output:

    Postfix Expression: 2 3 ^
    Result: 8.0

### Test Case 6: Negative Operand

Input:

    -5 3 +

Expected Output:

    Postfix Expression: -5 3 +
    Result: -2.0

### Test Case 7: Division by Zero

Input:

    10 0 /

Expected Output:

    Error: Division by zero.

### Test Case 8: Insufficient Operands

Input:

    5 +

Expected Output:

    Error: Insufficient operands.

### Test Case 9: Extra Operands

Input:

    5 10 20 +

Expected Output:

    Error: Invalid postfix expression.

### Test Case 10: Invalid Token

Input:

    5 X +

Expected Output:

    Error: Invalid token: X

## Postfix Evaluation Observation Table

| Postfix Expression | Expected Result |
|--------------------|-----------------|
| 2 3 + | 5.0 |
| 2 3 4 * + | 14.0 |
| 12 3 4 * + | 24.0 |
| 20 5 - | 15.0 |
| 10 4 / | 2.5 |
| 10 3 % | 1.0 |
| 2 3 ^ | 8.0 |
| 2 3 2 ^ ^ | 512.0 |
| -5 3 + | -2.0 |
| 10 20 + 3 * | 90.0 |

## Complexity Analysis

| Operation | Time Complexity |
|-----------|-----------------|
| Push | O(1) |
| Pop | O(1) |
| Peek | O(1) |
| Size | O(1) |
| Display | O(n) |
| Infix to Postfix | O(n) |
| Postfix Evaluation | O(n) |

## Observations

- Stack follows the LIFO principle.
- Push inserts an element at the top.
- Pop removes the top element.
- Peek retrieves the top element without removal.
- Stack overflow occurs when the stack is full.
- Stack underflow occurs when the stack is empty.
- Infix conversion uses operator precedence.
- Exponentiation is right-associative.
- Postfix expressions do not require parentheses.
- Operand order is important during evaluation.
- Space-separated tokens support multi-digit values.
- Invalid expressions are handled using exceptions.
- Postfix evaluation supports floating-point division.

## Result

Stack implementation, Infix to Postfix
Conversion and Postfix Expression Evaluation
have been implemented using Java.

The expected outputs demonstrate stack
operations and arithmetic expression processing.

## Verification Status

The documented outputs are expected results.

Actual compilation and execution are required
for verification.
