# Quiz Management System

A C console program for taking a 10-question multiple-choice quiz
on C programming. **Built as a first-semester mini project**.

## Features
- Instructions shown first; the user must type "I agree" to continue
- Main menu with Start Quiz and Exit options
- Student name and USN entry, with one attempt allowed per USN
- Two question sets (Set A and Set B), 10 questions each, 4 options per question
- Questions are shuffled every time using the Fisher-Yates method
- Enter 0 to skip a question; no negative marking
- Result card showing score, percentage, score bar, correct/wrong/skipped
  count, grade, time taken and a remark
- Review of wrong and skipped questions with the correct answers

## How to Run
1. Install a C compiler (such as GCC).
2. Compile:

       gcc quiz_management_system.c -o quiz

3. Run:

       ./quiz          (on Windows: quiz.exe)

## Grading
| Score | Grade |
|-------|-------|
| 10    | A+    |
| 8-9   | A     |
| 6-7   | B     |
| 4-5   | C     |
| 0-3   | D     |

## C Concepts Used
for, if / else if / else, switch-case, do-while, break, continue,
pointers, arrays, functions, scanf / printf, string handling

## About
Designed by Varshitha D as a C mini project.
Code developed with AI assistance (Claude).