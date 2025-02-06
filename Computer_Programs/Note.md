# 1. Expressions and linguistics of programming languages

### Syntax

Programming is an expressive activity. We express our intentions to a computer using a language - a programming language. Programming language expressions, like the utterances of natural language, have syntactic structure as well.Without some care, pro-
gramming languages might be ambiguous too.

In computer science **Backus-Naur form** is a notation used to describe the syntax of programming languages. Consider the following BNF rules for simple arithmetic expressions built out of numbers and BINARY OPERATORS (operators, like `+, -, *, and /`) :

```math
〈expr〉::=〈exprleft〉〈binop〉〈exprright〉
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

The right way to think of expressions, then, is as hierarchically structured objects, which we have been depicting with trees as specified by BNF grammar rules. From a practical perspective, however, when programming, we are forced to notate these expressions in an unstructured linear form as a sequence of characters, in order to enter them into a computer. We use the term **ABSTRACT SYNTAX** for expressions viewed as structured objects, and **CONCRETE SYNTAX** viewed as
unstructured linear text.

<br>
<br>

### Semantics

The **semantics of a programming language** refers to the **meaning** of the language—how programs written in that language behave when executed. It defines what happens when you run a program, including how expressions are evaluated, how statements are executed, and how the program interacts with its environment.

There are two main ways to describe semantics:

#### 1. **Formal Semantics**

This is a mathematically precise way of defining the meaning of a programming language. It uses rules and logic to describe how programs execute. Formal semantics is often used for reasoning about programs, proving their correctness, or designing compilers and interpreters. There are several types of formal semantics:

- **Operational Semantics**: Describes how a program executes step-by-step. It’s like a "simulation" of the program.
  - **Small-step semantics**: Shows every tiny step of execution.
  - **Large-step semantics**: Skips to the final result of execution.
- **Denotational Semantics**: Maps programs to mathematical objects (like functions or sets) that represent their meaning. It focuses on **what** a program computes, not **how** it computes it.

- **Axiomatic Semantics**: Uses logical rules (like preconditions and postconditions) to describe the behavior of programs. It’s often used for proving program correctness.

#### 2. **Informal Semantics**

This is a less precise, human-readable explanation of how a language works. It’s often found in documentation or tutorials. For example:

- "The `if` statement checks a condition and executes a block of code if the condition is true."
- "The `+` operator adds two numbers together."

While informal semantics is easier to understand, it can sometimes be ambiguous or incomplete.

#### Why is Semantics Important?

- **Understanding Programs**: Semantics helps programmers predict how their code will behave.
- **Language Design**: It ensures a programming language is well-defined and consistent.
- **Compiler/Interpreter Development**: Semantics guides how programs are translated into machine code or executed.
- **Program Verification**: Formal semantics allows mathematicians and computer scientists to prove that programs work correctly.

#### Example: Semantics of a Simple Expression

Consider the expression `2 + 3 * 4`:

- **Syntax**: The structure of the expression (e.g., numbers, operators, and their arrangement).
- **Semantics**: The meaning of the expression—how it evaluates to `14` (not `20`, because multiplication has higher precedence than addition).

---

In short, semantics is the **"what does it mean?"** part of a programming language, while syntax is the **"how do you write it?"** part. Together, they define how a language works.

<br>
<br>

### Lexical analysis

A **lexical analyser** (**lexer** or **tokenizer**) is a component of a compiler or interpreter that takes the raw source code as input and breaks it down into a sequence of **tokens**. Tokens are the smallest meaningful units of the language, such as keywords, identifiers, operators, and literals.

> A **literal** is a notation in source code that represents a fixed value directly. It is a way to express a specific value of a type explicitly in the program. Literals are "as written" values and do not require computation or referencing variables. Examples of literals: `42, "Hello, World!", 0b1010, '\n'...`

**What a Lexer Does**:

1. **Reads the source code** character by character.
2. **Groups characters into tokens** based on predefined rules (e.g., numbers, symbols, keywords).
3. **Ignores whitespace and comments** (unless they are significant in the language).
4. **Outputs a stream of tokens** for the parser to use.

**Example**:

For the input `3 + 5 * 2`, the lexer produces the following tokens:

```
[NUMBER(3), PLUS(+), NUMBER(5), ASTERISK(*), NUMBER(2)]
```

In short, the lexer transforms raw text into structured, meaningful tokens that the parser can process.

<br>
<br>

### Parsing

Parsing is the process of analyzing a sequence of tokens (generated by the lexer) to determine its grammatical structure according to a given grammar. The output of parsing is typically an **Abstract Syntax Tree (AST)**, which represents the syntactic structure of the input.

<br>

**Example in Go**:

Consider the expression `3 + 5 * 2`. The parser will:

1. Break it into tokens: `[3, +, 5, *, 2]`.
2. Apply grammar rules to group tokens into a tree structure:
   ```
       +
      / \
     3   *
        / \
       5   2
   ```

<br>
<br>

**Types of Parsers:**

Parsers can be classified into two main types:

1. **Top-Down Parsers**:
   - Start from the root of the grammar and work their way down to the leaves.
   - Example: Recursive Descent Parsing.
2. **Bottom-Up Parsers**:
   - Start from the leaves and work their way up to the root.
   - Example: Shift-Reduce Parsing.

<br>
<br>

> **Interpretation** is the process of executing or evaluating the parsed expression. An interpreter reads and executes the source code line by line (or statement by statement). It is platform-specific, but the source code can run on any platform with a compatible interpreter.

<br>

> **Compilation** is the process of translating the entire source code into machine code (or another low-level language) before execution. The resulting machine code is executed directly by the hardware. The compiled machine code is specific to the target platform.

<br>

> **Just-in-time compilation** is a hybrid approach used by languages like Java, Javascript with V8... The source code is initially interpreted or compiled to an intermediate representation (e.g., bytecode). At runtime, a JIT compiler translates frequently executed parts of the code into machine code for faster execution.

<br>
<br>
<br>

# 2. The Environment Model of Evaluation

###
