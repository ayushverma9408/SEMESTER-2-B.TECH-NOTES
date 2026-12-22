# Lesson 27 — Fundamental Counting Principles

> **Unit III: Elementary Combinatorics**  
> **Goal:** Count outcomes systematically without listing every possibility.

## 1. Addition principle

If a task can be completed in one of two **mutually exclusive** ways, with $m$ choices in the first case and $n$ in the second, the total is:

$$m+n$$

Example: Choose one elective from 4 mathematics courses or 3 computing courses, with no overlap. Total: $4+3=7$ choices.

## 2. Multiplication principle

If a task has successive stages, and stage 1 has $m$ choices while stage 2 has $n$ choices for each first choice, then:

$$m\times n$$

For $k$ stages with $n_1,n_2,\ldots,n_k$ choices:

$$n_1n_2\cdots n_k$$

Example: One letter followed by one digit, with repetition allowed: $26\times10=260$ codes.

## 3. Repetition and restrictions

Two-character strings from digits 1, 2, 3, 4:
- Repetition allowed: $4\times4=16$.
- No repetition: $4\times3=12$.

Always check whether repetition is allowed. Also check whether a leading zero is allowed when counting numbers rather than strings.

## 4. Complementary counting

Sometimes count the unwanted outcomes and subtract them:

$$\text{Wanted}=\text{Total}-\text{Unwanted}$$

Example: Three-bit strings with at least one 1. There are $2^3=8$ strings; only 000 has no 1. Answer: $8-1=7$.

## 5. Inclusion–exclusion for two sets

If groups overlap, simply adding their sizes counts the intersection twice. Correct it using:

$$|A\cup B|=|A|+|B|-|A\cap B|$$

Example: 18 students study Python, 12 study Java and 5 study both. At least one language:

$$18+12-5=25$$

## 6. Worked examples

**Meal choices:** 3 starters, 4 mains, 2 desserts. One of each gives $3\times4\times2=24$ meals.

**Non-empty selections:** A set has 5 distinct objects. Each object is either selected or not, giving $2^5=32$ subsets. Excluding the empty set gives 31.

**Overlapping groups:** 20 like tea, 15 like coffee, 7 like both. At least one: $20+15-7=28$.

## 7. Choose the method

| Situation | Method |
|---|---|
| Either A or B, no overlap | Addition |
| One stage followed by another | Multiplication |
| At least one | Often complement |
| Two overlapping groups | Inclusion–exclusion |
| Choices change after each selection | Count stage by stage |

## 8. Common mistakes

- Multiplying alternatives that are mutually exclusive.
- Adding successive stages instead of multiplying.
- Forgetting whether repetition is allowed.
- Ignoring overlap between groups.
- Forgetting to exclude the empty set in a non-empty selection question.

## 9. Practice

1. Choose one item from 5 books or 3 notebooks.
2. A meal has 4 drinks and 3 sandwiches. How many pairs?
3. How many 3-digit strings can be formed from 0–9 if repetition is allowed?
4. How many 2-letter strings from 5 letters without repetition?
5. How many subsets does a 6-element set have? How many are non-empty?
6. In a group, 20 like tea, 15 like coffee and 7 like both. How many like at least one?
7. How many 3-bit strings contain at least one zero?

<details>
<summary><strong>Answer check</strong></summary>

1. 8. 2. 12. 3. 1000. 4. 20. 5. 64; 63. 6. 28. 7. 7 (all except 111).

</details>

## 10. Exam practice

**2 marks:** State the addition and multiplication principles.  
**3–4 marks:** Count strings with or without repetition.  
**5 marks:** Solve a problem involving overlapping groups or complementary counting, and explain why the method applies.

**Next:** Permutations and Combinations.