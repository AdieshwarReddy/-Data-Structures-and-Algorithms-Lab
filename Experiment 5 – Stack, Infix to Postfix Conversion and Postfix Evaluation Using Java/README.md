# Experiment 5: Stack and Expression Evaluation

## Aim

### Experiment 5(A)

To write a Java program to implement a stack
using an array and perform push, pop, peek
and display operations.

### Experiment 5(B)

To write a Java program to convert an infix
expression into a postfix expression using
a stack.

### Experiment 5(C)

To write a Java program to evaluate a postfix
expression using a stack.

## Software Requirements

- Java Development Kit (JDK)
- Visual Studio Code or any Java IDE
- Command Prompt or Terminal

## Theory

### Stack

A stack is a linear data structure that
follows the Last In First Out (LIFO)
principle.

The element inserted most recently is
the first element to be removed.

Insertion and deletion are performed
at one end called the top of the stack.

## Stack Operations

### Push

Inserts an element at the top of the stack.

### Pop

Removes and returns the top element
of the stack.

### Peek

Returns the top element without removing it.

### isEmpty

Checks whether the stack contains no elements.

### isFull

Checks whether an array-based stack has
reached its maximum capacity.

### Display

Displays all elements from the top
to the bottom of the stack.

## Stack Overflow

Stack overflow occurs when an attempt
is made to insert an element into a
full fixed-capacity stack.

## Stack Underflow

Stack underflow occurs when an attempt
is made to remove or access an element
from an empty stack.

## Array Implementation of Stack

A stack can be implemented using an array
and an integer variable called top.

Initially:

    top = -1

When an element is inserted:

    top = top + 1
    stack[top] = value

When an element is removed:

    value = stack[top]
    top = top - 1

## Algorithm: Push

1. Start.
2. Check whether top equals capacity - 1.
3. If true, report stack overflow.
4. Otherwise, increment top.
5. Insert the element at stack[top].
6. Stop.

## Algorithm: Pop

1. Start.
2. Check whether top equals -1.
3. If true, report stack underflow.
4. Otherwise, retrieve stack[top].
5. Decrement top.
6. Display the removed element.
7. Stop.

## Algorithm: Peek

1. Start.
2. Check whether the stack is empty.
3. If empty, display an error message.
4. Otherwise, display stack[top].
5. Stop.

## Algorithm: Display

1. Start.
2. Check whether the stack is empty.
3. Traverse from top to index 0.
4. Display each element.
5. Stop.

## Expression Notations

Arithmetic expressions can be represented
using three different notations.

### Infix Expression

The operator is placed between operands.

Example:

    A + B

### Prefix Expression

The operator is placed before operands.

Example:

    + A B

### Postfix Expression

The operator is placed after operands.

Example:

    A B +

Postfix notation is also known as Reverse
Polish Notation.

## Expression Comparison

| Infix | Prefix | Postfix |
|-------|--------|---------|
| A+B | +AB | AB+ |
| A-B | -AB | AB- |
| A*B | *AB | AB* |
| A+B*C | +A*BC | ABC*+ |
| (A+B)*C | *+ABC | AB+C* |

## Operator Precedence

| Operator | Description | Precedence |
|----------|-------------|------------|
| ^ | Exponentiation | Highest |
| *, /, % | Multiplication, Division, Modulus | Medium |
| +, - | Addition, Subtraction | Lowest |

Parentheses control the order of evaluation.

## Operator Associativity

Associativity determines the evaluation
order when operators have equal precedence.

- Addition: Left to right.
- Subtraction: Left to right.
- Multiplication: Left to right.
- Division: Left to right.
- Modulus: Left to right.
- Exponentiation: Right to left.

In this experiment, the ^ symbol represents
exponentiation in arithmetic expressions.

In Java itself, ^ is the bitwise XOR operator.

## Infix to Postfix Conversion

A stack is used to temporarily store
operators and parentheses.

Operands are directly added to the
postfix expression.

Operators are processed according to
their precedence and associativity.

## Algorithm: Infix to Postfix

1. Start.
2. Create an empty operator stack.
3. Initialize an empty postfix expression.
4. Scan the infix expression from left to right.
5. If the token is an operand, append it
   to the postfix expression.
6. If the token is an opening parenthesis,
   push it onto the stack.
7. If the token is a closing parenthesis,
   pop operators until an opening
   parenthesis is encountered.
8. Remove the opening parenthesis.
9. If the token is an operator, pop operators
   having higher precedence.
10. Also pop equal-precedence operators
    when the incoming operator is
    left-associative.
11. Push the incoming operator.
12. After scanning the expression, pop
    all remaining operators.
13. Display the postfix expression.
14. Stop.

## Example: Infix to Postfix

Infix Expression:

    A+B*C

| Symbol | Stack | Postfix |
|--------|-------|---------|
| A | Empty | A |
| + | + | A |
| B | + | AB |
| * | + * | AB |
| C | + * | ABC |
| End | Empty | ABC*+ |

Postfix Expression:

    ABC*+

## Postfix Expression Evaluation

Postfix expressions can be evaluated
without parentheses or explicit
operator-precedence rules.

A stack is used to store operands and
intermediate results.

## Algorithm: Postfix Evaluation

1. Start.
2. Create an empty operand stack.
3. Scan the postfix expression from left to right.
4. If the token is a number, push it
   onto the stack.
5. If the token is an operator:
   - Pop the second operand.
   - Pop the first operand.
   - Perform the operation.
   - Push the result onto the stack.
6. Repeat until all tokens are processed.
7. Verify that exactly one value remains.
8. Pop and display the final result.
9. Stop.

## Example: Postfix Evaluation

Postfix Expression:

    2 3 4 * +

| Token | Operation | Stack |
|-------|-----------|-------|
| 2 | Push 2 | [2] |
| 3 | Push 3 | [2,3] |
| 4 | Push 4 | [2,3,4] |
| * | 3*4 = 12 | [2,12] |
| + | 2+12 = 14 | [14] |

Final Result:

    14

## Complexity Analysis

| Operation | Time Complexity | Auxiliary Space |
|-----------|-----------------|-----------------|
| Push | O(1) | O(1) |
| Pop | O(1) | O(1) |
| Peek | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| isFull | O(1) | O(1) |
| Display | O(n) | O(1) |
| Infix to Postfix | O(n) | O(n) |
| Postfix Evaluation | O(n) | O(n) |

The array-based stack requires O(capacity)
storage for its elements.

## Advantages of Stack

- Simple implementation.
- Efficient insertion and deletion.
- Supports recursion and backtracking.
- Useful for expression processing.
- Constant-time access to the top element.

## Disadvantages of Stack

- Only the top element is directly accessible.
- Fixed-size array stacks have limited capacity.
- Overflow and underflow must be handled.
- Searching for arbitrary elements is inefficient.

## Applications

- Function call management.
- Recursion.
- Undo and redo operations.
- Browser history navigation.
- Expression conversion.
- Expression evaluation.
- Parentheses matching.
- Syntax parsing in compilers.
- Depth First Search.
- Backtracking algorithms.
- Reversing strings.

## Edge Cases

- Empty stack.
- Full stack.
- Single-element stack.
- Invalid menu choice.
- Unbalanced parentheses.
- Invalid expression.
- Missing operands.
- Division by zero.
- Negative numeric operands.
- Multi-digit operands.

## Implementation Notes

The array stack stores integer values.

The infix conversion program supports
identifiers, numbers, parentheses and
the operators +, -, *, /, %, and ^.

Infix operators are binary operators.
Unary minus is not supported by the
conversion program.

Postfix expressions use space-separated
tokens to support multi-digit numbers.

Postfix evaluation uses double values
and supports negative numeric operands.

## Result

Java programs for array-based Stack,
Infix to Postfix Conversion and Postfix
Expression Evaluation have been implemented.

The programs demonstrate the LIFO principle,
stack operations, operator precedence,
associativity and arithmetic expression
evaluation.

## Verification

Compile and execute all three programs
locally to verify their actual behavior.
