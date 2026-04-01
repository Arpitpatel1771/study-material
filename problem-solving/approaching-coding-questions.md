# Approaching Coding Questions

> A strategic framework to turn a blank screen into a working, optimized solution.

## Prerequisites
- [DSA Fundamentals](../problem-solving/dsa-fundamentals.md) — the tools you'll use to solve the problems.

## The Problem
Many smart developers fail interviews not because they can't code, but because they jump into implementation too fast, miss edge cases, or fail to communicate their thought process.

## The Framework: REACT
Use this acronym to guide your interview:

1.  **R**ead & Repeat: Read the prompt out loud. Rephrase it to the interviewer to ensure you understand. Ask: "Can I assume the input is always integers?" or "What are the constraints on `n`?"
2.  **E**xamples: Write 2-3 small test cases. One normal, one empty/small, one with negative/duplicate values.
3.  **A**pproach: Discuss the **Brute Force** solution first. Then optimize it. Explain the Big O of both. *Do not write code yet.*
4.  **C**ode: Once the interviewer agrees on the approach, write clean, modular code. Use descriptive variable names.
5.  **T**est: Manually trace your code with one of your test cases. Walk through the loop and show how the variables change.

## Key Strategies
- **The "Silver Bullet"**: If you're stuck, ask: "Can a Hash Map help here?" (It often can).
- **Tradeoffs**: Proactively mention: "I'm using extra space to get O(n) time instead of O(n²)."
- **DRY during interviews**: If a piece of logic is repetitive, say: "I'll abstract this into a helper function later if we have time."

## Common Patterns
- **Two Pointers**: For sorted arrays or linked lists.
- **Sliding Window**: For contiguous subarrays/substrings.
- **Slow/Fast Pointers**: For finding cycles in linked lists.
- **Backtracking**: For permutations/combinations.

## Interview Angles
- **Clarification is Key**: If you start coding immediately without asking questions, it's a red flag. It shows you don't consider requirements before building.
- **Communicating Complexity**: Always state the Time and Space complexity before you start coding.
- **Handling "Stuck" Moments**: Don't stay silent. Say: "I'm thinking about how to optimize the lookup; maybe a hash map could work, but I'm worried about the space..." This allows the interviewer to give you a hint.

## Further Reading
- [Cracking the Coding Interview (The Bible)](https://www.crackingthecodinginterview.com/)
- [Tech Interview Handbook](https://www.techinterviewhandbook.org/coding-interview-cheatsheet/)
