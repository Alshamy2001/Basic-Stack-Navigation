# Exercise 01: Basic Stack Navigation

## Student Information
- **Name:** Omar Ahmed Humaid Al-Buraihi
- **Specialization:** Software Engineering

## Assignment Objective
Demonstrate how Flutter handles routing using a Stack data structure with `Navigator.push()` and `Navigator.pop()`.

## Stack State Explanation

1. **Initial State (App Launch):**
   - The stack is initialized.
   - **Stack Content:** `[HomeScreen]`
   - `HomeScreen` is at the **BOTTOM** of the stack.

2. **After pressing "Push to Detail Screen" button:**
   - `Navigator.push()` is called.
   - **Stack Content:** `[HomeScreen, DetailScreen]`
   - `DetailScreen` is added to the **TOP** of the stack.

3. **After pressing "Pop back to Home" button:**
   - `Navigator.pop()` is called.
   - **Stack Content:** `[HomeScreen]`
   - `DetailScreen` is removed from the top of the stack.

## Output Screenshots

### Home Screen (Bottom of Stack)

<img width="2560" height="1516" alt="Screenshot 2026-04-29 064107" src="https://github.com/user-attachments/assets/f2c0098d-2660-4560-b578-5d6c3c1028c4" />
### Detail Screen (Top of Stack)

<img width="2560" height="1516" alt="Screenshot 2026-04-29 064111" src="https://github.com/user-attachments/assets/184aabd8-d135-4261-9acf-e08bc7a2a698" />

# Basic-Stack-Navigation
