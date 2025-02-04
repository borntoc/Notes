## 1. Expressions and linguistics of programming languages

### 1.1 Disambiguating ambiguous expressions

Programming is an expressive activity. We express our intentions to a computer using a language - a programming language. Programming language expressions, like the utterances of natural language, have syntactic structure as well.Without some care, pro-
gramming languages might be ambiguous too.

In computer science **Backus-Naur form** is a notation used to describe the syntax of programming languages. Consider the following BNF rules for simple arithmetic expressions built out of numbers and BINARY OPERATORS (operators, like `+, -, *, and /`) :

```math
〈expr〉 ::= 〈exprleft 〉 〈binop〉 〈exprright 〉
| 〈number〉
```

```math
〈binop〉 ::= + | - | * | /
```

```math
〈number〉 ::= 0 | 1 | 2 | 3 | · · ·
```

> The notation `::=` should be read as
> “can be composed from”, so that expressions of the class on the left of
> the `::=` can be composed by putting together expressions of the classes
> listed on the right of the `::=`, in the order indicated. The BNF notation allows separating
> **alternative** right-hand sides with the vertical bar `|` as we have done
> here.

Using these rules, we can build two trees for the expression `3 + 4 * 5`.

1.

![Tree1](assets/image.png)

2.

![Tree2](assets/image-1.png)

But in the case of programming languages, we don’t have the luxury of access to intonation or shared context to disambiguate expressions.

Instead, we rely on conventions and annotations to determine the structure of expressions. One key convention is the **ORDER OF OPERATIONS** which dictates the sequence in which operations are performed, or their **PRECEDENCE**. Higher precedence operators appear lower in the tree than lower precedence operators. By convention, we take the additive operators `(+ and -)` to have lower precedence than the multiplicative operators `(* and /)`. Thus, the expression

```math
3 + 4 * 5
```

has the structure shown in the second tree. For that reason, it expresses the value 23 and not 35.

Precedence is not sufficient to disambiguate, for instance, expressions with two binary operators of the same precedence. For instance,

```math
5 - 4 - 1
```

could be interpreted as

```math
(5 - 4) - 1 = 0
```

or

```math
5 - (4 - 1) = 2
```

Here, we rely on the **ASSOCIATIVITY** of an operator.

- **Left-associative operators**: (e.g., subtraction) are evaluated from left to right: `(5 - 4) - 1 = 0`.

- **Right-associative operators**: (e.g. OCaml’s exponentiation operator `**`) are evaluated from right to left: `2. ** 2. ** 3.` is disambiguated as `2. ** (2. ** 3.)`. Its value is `256.0`, not `64.0`.

To override conventional rules we can use **PARENTHESES**.

```math
(3 + 4) * 5
```

### 1.2 Abstract and concrete syntax

The right way to think of expressions, then, is as hierarchically structured objects, which we have been depicting with trees as specified by BNF grammar rules. From a practical perspective, however, when programming, we are forced to notate these expressions in an unstructured linear form as a sequence of characters, in order to enter them into a computer. We use the term **ABSTRACT SYNTAX** for expressions viewed as structured objects, and **CONCRETE SYNTAX** viewed as
unstructured linear text.
