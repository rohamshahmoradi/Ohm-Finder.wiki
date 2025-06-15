# How it Works

This page provides a technical overview of the core logic and algorithms used in the **Ohm Finder** application.

---

## 1. Standard Resistor Values (E12 Series)

The calculator does not use every possible resistance value. Instead, it relies on the **E12 series**, which is a set of standardized, preferred values for resistors. The E12 series provides 12 standard values (or "steps") per decade.

The base values are: **10, 12, 15, 18, 22, 27, 33, 39, 47, 56, 68, 82**.

The application generates a comprehensive list of available real-world resistors by multiplying these base values by powers of 10 (from 1Ω up to 82 MΩ). This list forms the search space for finding combinations.

```python
E12_VALUES = [10, 12, 15, 18, 22, 27, 33, 39, 47, 56, 68, 82]
STANDARD_RESISTORS = [j * 10**i for i in range(7) for j in E12_VALUES]
```

---

## 2. Combination Formulas

The application calculates the total resistance for two types of configurations:

### Series Combination
When resistors are connected in series, their total resistance is the sum of their individual resistances.

$R_{total} = R_1 + R_2 + R_3 + \dots + R_n$

### Parallel Combination
When resistors are connected in parallel, the reciprocal of the total resistance is the sum of the reciprocals of the individual resistances.

$1/R_{total} = 1/R_1 + 1/R_2 + 1/R_3 + \dots + 1/R_n$

The application calculates this as:

$R_{total} = 1 / \sum_{i=1}^{n} (1/R_i)$

---

## 3. The Combination Finding Algorithm

To find all possible combinations, the application uses Python's built-in `itertools` library, which is highly optimized for this kind of task.

- **Function:** `itertools.combinations_with_replacement()`
- **Logic:** This function generates all possible unique combinations of a specified length from the list of `STANDARD_RESISTORS`. "With replacement" means that a single resistor value (e.g., 10kΩ) can be used multiple times in the same combination.
- **Filtering:** For each generated combination, the application calculates its total resistance (series or parallel) and checks if the value falls within the user-defined `tolerance` range.
    - `|calculated_value - target_value| / target_value <= tolerance`
- **Efficiency:** To avoid redundant calculations, the search space for series combinations is intelligently pruned. Only resistors with a value less than or equal to the target are considered, as any larger value would immediately exceed the target.

---

## 4. Result Sorting

After all valid combinations are found, they are sorted to display the most useful results first. The sorting is based on two criteria, in order of priority:

1.  **Lowest Error:** Combinations with a smaller percentage error are ranked higher.
2.  **Fewer Components:** If two combinations have the exact same error, the one with fewer resistors is considered better.

This ensures that the "Best Match" is always the most accurate and, ideally, the simplest solution.

---

## 5. Resistor Color Code Generation

The application includes a function to determine the 3-band color code for any given E12 resistor value. It works by converting the resistance value into scientific notation to extract the first two significant digits and the multiplier.

- **Example:** For a **4700 Ω** resistor:
    1.  Scientific Notation: $4.7 \times 10^3$
    2.  First Digit: **4** (Yellow)
    3.  Second Digit: **7** (Violet)
    4.  Multiplier: $10^2$ (The number of zeros after the first two digits, which is 2). The code for 2 is **Red**.
    5.  Resulting Colors: **Yellow, Violet, Red**.
