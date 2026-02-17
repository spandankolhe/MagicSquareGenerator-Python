# Magic Square Generator (Python)

This project is a simple Python program that generates a magic square using the Siamese method. It is built as a practice project to understand Python fundamentals, problem-solving logic, and working with 2D lists.

## What this project does

The program:

- Accepts an odd number from the user.
- Creates an empty square matrix of size n × n.
- Fills the matrix with numbers from 1 to n².
- Arranges the numbers so that the sum of every row, column, and both diagonals is the same.
- Prints the final magic square.
- Handles invalid input using basic exception handling.

## Logic behind the program

The magic square is generated using a standard algorithm for odd-sized squares known as the **Siamese method**.

The logic works as follows:

1. Start by placing number 1 in the middle of the last column.
2. Move one step up and one step right for the next number.
3. If the move goes outside the matrix:
   - Wrap around to the opposite side.
4. If the target position is already filled:
   - Move one step down and two steps left instead.
5. Repeat until all numbers are placed.

This approach guarantees that all rows, columns, and diagonals have the same sum.

## Concepts practiced

This project helps practice:

- Functions in Python
- Nested loops
- While loops
- 2D lists (matrices)
- Conditional statements
- Exception handling
- Input validation
- Algorithmic thinking

## Input rules

- The program only works with odd numbers.
- If an even number is entered, a custom exception is raised and an error message is shown.

## How to run

1. Make sure Python 3 is installed.
2. Save the file, for example:
3. Run the program:

    ```bash
    python3 magic_square.py
    ```
4. Enter an odd number when prompted.

    For input:
    ```bash
    enter odd number number which square matrix you want : 3
    ```

    Possible output:
    ```python
    2 7 6
    9 5 1
    4 3 8
    ```

## Learning purpose

This project was created while learning Python to strengthen understanding of logic building and matrix-based algorithms through practical coding.