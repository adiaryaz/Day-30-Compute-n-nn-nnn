# Day-30-Compute-n-nn-nnn
Day 30/100 - Python Program to Read a Number n and Compute n+nn+nnn

# Compute n + nn + nnn

A program to read an integer and compute the value of the mathematical series $n + nn + nnn$ by leveraging Python's string manipulation features.

## 📝 Description

This program takes a user-inputted number and calculates the sum of that number, the number repeated twice, and the number repeated three times.

Instead of doing complex math to calculate the place values, this script takes a clever "Pythonic" approach. By initially keeping the input as a `string`, Python allows you to repeat the characters using the multiplication operator (`*`). For instance, if the input is `"5"`, then `"5" * 2` naturally becomes `"55"`. The program generates these repeated strings, converts them all into integers using `int()`, and finally adds them together mathematically.

---

## 🎯 Problem Statement

### Input:

* **Input 1:** A single number inputted by the user (read initially as a string).

### Output:

* A string stating: "Result: [result]" where `[result]` is the final calculated sum.

### Rules:

1. The program must accept input from the user without immediately casting it to an integer.
2. The program must generate the `"nn"` component by multiplying the string by 2 (`n * 2`).
3. The program must generate the `"nnn"` component by multiplying the string by 3 (`n * 3`).
4. Cast the original string `"n"`, the `"nn"` string, and the `"nnn"` string into integers.
5. Add the three resulting integers together and print the final result.

---

## 💡 Examples

### Example 1 (Single Digit)

**Input:**

```
5


```

**Output:**

```
Result: 615


```

**Explanation:** The input string is `"5"`.
The program calculates: `int("5") + int("55") + int("555")`.
$5 + 55 + 555 = 615$.

### Example 2 (Another Single Digit)

**Input:**

```
9


```

**Output:**

```
Result: 1107


```

**Explanation:** The input string is `"9"`.
The program calculates: `int("9") + int("99") + int("999")`.
$9 + 99 + 999 = 1107$.

### Example 3 (Multi-Digit Input)

**Input:**

```
12


```

**Output:**

```
Result: 122436


```

**Explanation:** Because the program relies on string concatenation, it works seamlessly with multi-digit numbers.
The input string is `"12"`.
It calculates: `int("12") + int("1212") + int("121212")`.
$12 + 1212 + 121212 = 122436$.

### Example 4 (Zero)

**Input:**

```
0


```

**Output:**

```
Result: 0


```

**Explanation:** The input string is `"0"`.
It calculates: `int("0") + int("00") + int("000")`. Python parses `"00"` and `"000"` as the integer $0$.
$0 + 0 + 0 = 0$.

---

## 🚀 How to Use

1. **Clone this repository** (or save the script)

```bash
git clone https://github.com/adiaryaz/Day-30-Compute-n-nn-nnn.git
cd compute-n-nn-nnn


```

2. **Run the program**:

```bash
python main.py


```

Enter a number when prompted to see the resulting calculation of $n + nn + nnn$.
