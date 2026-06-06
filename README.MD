## Polyglot Calculator
A specialized calculator designed to streamline the process of grading English language tests for the Polyglot language school. It automates the frustrating task of calculating scores based on different levels and test types.

### Features
*   Calculates final scores for two test types: "review" and "end of year".
*   Implements unique grading formulas for different English proficiency levels (A1, A1+, A2, B1, B1+, B2).
*   Processes individual student scores and calculates the overall class average for a session.
*   Saves the results, including the teacher's name, group level, and class average, to `review.csv` or `end.csv`.
*   An `average` command calculates a teacher's overall average across all recorded tests.

### Usage
-   **Calculate a review test:**
    ```sh
    python calc.py review
    ```
-   **Calculate an end-of-year test:**
    ```sh
    python calc.py end
    ```
-   **Calculate a teacher's overall average:**
    ```sh
    python calc.py average
    ```
-   **View all commands:**
    ```sh
    python calc.py -h
    ```