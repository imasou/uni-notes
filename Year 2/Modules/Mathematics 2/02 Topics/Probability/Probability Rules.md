---
tags: [maths2, probability, formula]
week: 7
aliases: [Addition rule, Multiplication rule, Complement rule, Independence]
---
# Probability rules

Part of [[Probability MOC]] · [[Maths 2 Week 07 - Probability]] (L19–L20) · handout [[Summary of Probability Relations.pdf]]

## Basics
- **Event**: a possible outcome or set of outcomes ($A$, $B$, …). $0\le P(A)\le1$; impossible = 0, certain = 1.
- Equally likely outcomes: $P(A)$ = fraction of outcomes in $A$.
- Frequency idea: $P(A)$ = long-run fraction of times $A$ occurs. Bayesian idea: degree of belief that a statement is true.

## The rules
| Rule | Formula |
|---|---|
| Complement | $P(A^c)=1-P(A)$ |
| Conditional | $P(A\mid B)=\dfrac{P(A\cap B)}{P(B)}$ |
| Multiplication | $P(A\cap B)=P(A\mid B)P(B)=P(B\mid A)P(A)$ |
| Independence | $P(A\mid B)=P(A)$ ⇔ $P(A\cap B)=P(A)P(B)$ |
| Addition | $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ |
| Mutually exclusive | $P(A\cap B)=0 \Rightarrow P(A\cup B)=P(A)+P(B)$ |
| De Morgan | $(A\cup B)^c = A^c\cap B^c$ ⇒ $P(A\cup B)=1-P(A^c\cap B^c)$ |
| "At least one" (independent) | $P(A\cup B\cup C\cdots)=1-P(A^c)P(B^c)P(C^c)\cdots$ |

> [!warning] Independent ≠ mutually exclusive
> Mutually exclusive events (with non-zero probability) are always **dependent**: if one happens the other can't.

## Lecture examples
- Fair die: $P(\text{not }6)=1-\tfrac16=\tfrac56$.
- 5 computers, 2 faulty, two inspected without replacement: $P(\text{both faulty})=\tfrac25\cdot\tfrac14=\tfrac1{10}$.
- Two hearts without replacement: $\tfrac{13}{52}\cdot\tfrac{12}{51}=\tfrac1{17}$.
- Two aces: $\tfrac4{52}\cdot\tfrac3{51}=\tfrac1{221}$.
- Not the ace of spades: $1-\tfrac1{52}=\tfrac{51}{52}$.
- Diamond or ace: $\tfrac{13}{52}+\tfrac4{52}-\tfrac1{52}=\tfrac4{13}$.

Next: [[Conditional Probability and Bayes' Theorem]]
