## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
<img width="745" height="370" alt="image" src="https://github.com/user-attachments/assets/c8b76bb4-7150-4af9-bbbf-c0ddb30e036c" />

## Output
<img width="854" height="89" alt="image" src="https://github.com/user-attachments/assets/0cfcf762-64f1-4ada-a56a-570711ca779b" />

## Result
Thus, the Python program to check whether a given number is a palindrome using a loop was executed successfully.
