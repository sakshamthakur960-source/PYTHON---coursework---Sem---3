# Practical 4 – Conditions and Branching

## Overview

This practical covers conditional statements, logical operators, `for` and `while` loops, the `range()` function, and basic number checks. The examples use a player list, numeric input, colours, and animal names.

## Objectives

- Use `if` and `else` to make decisions.
- Combine conditions using `and` and `or`.
- Use `!=` to test that two values are different.
- Iterate through a list with a `for` loop.
- Use `range()` to generate a sequence of integers.
- Use `break` to exit a loop.
- Use a `while` loop and a counter.
- Check parity, palindromes, digit sums, and divisibility.

## Exercises explained

### Q1. Check whether Lionel Messi has more than 10 achievements

The code loops through a list of players. It first finds the row whose name is Lionel Messi and then checks whether the third value (achievements) is greater than 10. The supplied data gives Messi 7 achievements, so the `else` message is printed.

### Q2. Tennis player or exactly 20 achievements

The `or` operator means that either condition is sufficient: the player must play Tennis **or** have exactly 20 achievements. With the supplied data, Serena Williams and Roger Federer satisfy the condition.

### Q3. Fewer than 10 achievements and not Tennis

The `and` operator requires both conditions to be true: achievements must be below 10, and the sport must not be Tennis. The code prints the matching player's name, sport, and achievements.

### Q4. Number checks

The notebook asks for an integer and then:

- Checks whether it is even or odd using the remainder operator `%`.
- Checks whether its text representation is the same forward and backward, which identifies a palindrome.
- Calculates the sum of its digits using `% 10` to obtain the last digit and `// 10` to remove that digit.
- Checks whether the number is divisible by its digit sum, while avoiding division by zero.

The prompt says to enter a number between 1 and 9999, but the current code does not enforce that range. The digit-summing loop is designed for positive integers.

### Q5. Print values from -5 to 5

`range(-5, 6)` produces integers beginning at -5 and stopping before 6, so 5 is included.

### Q6. Print each colour

A `for` loop visits each item in the `squares` list and prints it.

### Q7. Copy values until the value is not `orange`

The loop appends a value only when it equals `orange`; otherwise, `break` stops the loop. **With the current list, the first value is `red`, so the loop stops immediately and `new_squares` remains empty.** This is the actual result of the supplied data and condition.

### Q8. Find seven-letter animal names

A `while` loop checks each animal's name length and appends names with exactly seven characters. The index `i` is increased on every pass so the loop eventually reaches the end of the list.

## Requirements

- Python 3.
- Jupyter Notebook or JupyterLab, or another Python environment.
- No third-party libraries are required.
- Q4 requires keyboard input when its cell runs.

## How to run

1. Open `PRACTICAL_4(1).ipynb`.
2. Run the cells in order.
3. When Q4 prompts for a number, enter a positive integer in the stated range.
4. Review the printed results for each exercise.

## Key concepts to remember

`if`, `else`, `and`, `or`, `!=`, `%`, `//`, `for`, `while`, `range()`, `break`, list indexing, and string slicing (`[::-1]`).
