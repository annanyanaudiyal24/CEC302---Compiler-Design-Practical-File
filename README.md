# Compiler Design Practicals

A collection of beginner-friendly Python implementations for Compiler Design laboratory practicals covering grammar analysis, top-down parsing, and bottom-up parsing techniques.

## Practical List

| No. | Practical | File | Description |
|---|---|---|---|
| 1 | FIRST and FOLLOW | [first_follow.py](first_follow.py) | Computes `FIRST` and `FOLLOW` sets for a given context-free grammar. |
| 2 | Recursive Descent Parser | [recursive_descent.py](recursive_descent.py) | Top-down parser using one recursive function per non-terminal. The grammar is hardcoded. |
| 3 | Predictive Parser (LL(1)) | [ll1_parser.py](ll1_parser.py) | Constructs `FIRST`, `FOLLOW`, and the LL(1) parsing table to parse strings without backtracking. |
| 4 | Backtracking Parser | [backtracking.py](backtracking.py) | Top-down recursive parser that tries every alternative and backtracks when a production choice fails. |
| 5 | Shift-Reduce Parser | [shift_reduce.py](shift_reduce.py) | Simple bottom-up parser performing shift and reduce operations using a stack. |
| 6 | LR(0) Parser | [lr0.py](lr0.py) | Builds canonical LR(0) item sets, closure, `GOTO`, and ACTION/GOTO tables. |
| 7 | Operator Precedence Parser | [operator_precedence.py](operator_precedence.py) | Computes `FIRSTVT` and `LASTVT`, constructs precedence relations, and parses expressions. |
| 8 | SLR(1) Parser | [slr1.py](slr1.py) | Simple LR parser using LR(0) items and `FOLLOW` sets for reduce actions. |
| 9 | CLR(1) Parser | [clr1.py](clr1.py) | Canonical LR(1) parser constructing LR(1) item sets with lookahead symbols. |
| 10 | LALR(1) Parser | [lalr1.py](lalr1.py) | Look-Ahead LR parser formed by merging CLR(1) states that share identical LR(0) cores. |

## Repository Structure

```text
Compiler-Design-Practicals/
├── first_follow.py
├── recursive_descent.py
├── ll1_parser.py
├── backtracking.py
├── shift_reduce.py
├── lr0.py
├── operator_precedence.py
├── slr1.py
├── clr1.py
├── lalr1.py
└── README.md
```

## Requirements

- Python 3.8 or higher (no external libraries required)

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/DivyankBaluni/Compiler-Design-Practicals.git
   cd Compiler-Design-Practicals
   ```

2. Run any practical from the terminal:

   ```bash
   python first_follow.py
   ```

## Grammar Input Conventions

All practicals except the Recursive Descent Parser (whose grammar is hardcoded) read the grammar from the terminal in the same format:

- First enter the number of production lines.
- Enter one production per line using `->` to separate the left-hand side and right-hand side, and `|` to separate alternatives.
- Every grammar symbol is a **single character**.
- The left-hand side of the first production is the **start symbol**.
- Use `#` to represent epsilon (empty string).
- `$` is used automatically as the end-of-input marker.
- Any symbol that never appears on a left-hand side is treated as a terminal.
- Spaces are ignored.
- Avoid using `$`, `#` and `@` as ordinary grammar symbols. `@` is used internally for the augmented start symbol in the LR parsers.

Example:

```text
Enter number of productions: 3
Enter productions (example: E -> TR | #):
E -> TR
R -> +TR | #
T -> i
```

## Sample Inputs

### Classic LR grammar

```text
2
S -> CC
C -> cC | d
```

Accepted: `dd`, `cdd`, `ccdcd`. Rejected: `cd`, `ddd`.

### Expression grammar (left-recursive)

```text
3
E -> E+T | T
T -> T*F | F
F -> (E) | i
```

Accepted: `i+i*i`, `(i+i)*i`. Rejected: `i+`, `(i`, `i)`.

### Expression grammar (LL(1) form)

```text
5
E -> TR
R -> +TR | #
T -> FY
Y -> *FY | #
F -> (E) | i
```

Accepted: `i`, `i+i*i`, `(i+i)*i`. Rejected: `i+`, `+i`, `(i`.

### Grammar that separates CLR(1) from LALR(1)

```text
3
S -> aAd | bBd | aBe | bAe
A -> c
B -> c
```

CLR(1) accepts this grammar. LALR(1) reports a conflict.

## Which Parser Accepts Which Grammar

| Grammar | LR(0) | SLR(1) | LALR(1) | CLR(1) |
|---|---|---|---|---|
| `S -> CC`, `C -> cC \| d` | Yes | Yes | Yes | Yes |
| `E -> E+T \| T`, `T -> T*F \| F`, `F -> (E) \| i` | No | Yes | Yes | Yes |
| `S -> aSb \| #` | No | Yes | Yes | Yes |
| `S -> L=R \| R`, `L -> *R \| i`, `R -> L` | No | No | Yes | Yes |
| `S -> aAd \| bBd \| aBe \| bAe`, `A -> c`, `B -> c` | No | No | No | Yes |
| `E -> E+E \| i` (ambiguous) | No | No | No | No |

## Known Limitations

- **Recursive Descent:** The grammar is fixed in the code. Very deep nesting (hundreds of levels) can hit Python's recursion limit.
- **Backtracking:** Left-recursive grammars do not loop forever because of a depth guard of 100, but they produce very long traces. Ambiguous and left-recursive grammars together can be very slow.
- **Shift-Reduce:** This is a naive parser with no table or lookahead. It reduces as soon as the stack ends with a right-hand side, so the result depends on production order, and it ignores `#` productions. It can reject valid strings for grammars such as the E/T/F expression grammar.
- **Operator Precedence:** It works for operator grammars with no `#` and no two adjacent non-terminals. It matches handles literally, so grammars with unit productions such as `E -> T` are not handled.
- **LL(1):** Left-recursive and non-left-factored grammars are reported as conflicts instead of being transformed automatically.

## Learning Objectives

- Understand context-free grammars and their properties.
- Compute `FIRST`, `FOLLOW`, `FIRSTVT`, and `LASTVT` sets.
- Implement top-down parsing techniques (Recursive Descent, Backtracking, LL(1)).
- Implement bottom-up parsing techniques (Shift-Reduce, Operator Precedence, LR(0), SLR(1), CLR(1), LALR(1)).
- Construct and interpret parsing tables and item collections.
- Compare the power of LR(0), SLR(1), LALR(1) and CLR(1) on the same grammar.

## Note

These practicals are written in plain, readable Python for academic learning and Compiler Design laboratory examinations.
