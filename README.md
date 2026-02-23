# Assignment 4: A Nano Interpreter (190 points)

On the previous couple of assignments, you became comfortable with the concepts of *abstract syntax trees* and *environments*.  On this assignment, you will make heavy use of those concepts by implementing an interpreter for a small functional programming language called *Nano*.

The Nano language supports data types like integers, Booleans, and lists (and operations on all of them); `if`-expressions, and `let`-expressions. Most importantly, it supports *functions*, including recursive functions.  By implementing the Nano interpreter, you will become comfortable with the concepts of *scoping*, *binding*, and *closures*.

When you complete this assignment, you will be able to interpret Nano programs, such as the following:

```
let foldr f b xs = if xs == [] 
                       then b 
                       else let h = head xs in 
                            let t = tail xs in 
                              f h (foldr f b t) 
  in
    let add x y = x + y 
      in
        let l = [1, 2, 3, 4] in
          foldr add 0 l
```

This program defines a recursive `foldr` function in Nano (using an `if`-expression and various operations on lists), defines an `add` function in Nano, defines a list, and then calls `foldr` with `add`, `0`, and the list as arguments.  Your job will be to implement all the pieces that make the interpreter handle programs like this and produce a value (in this case, `10`).

Let's dive in! 

## Submission Instructions

**This assignment may be done either individually, or as a team of two.**

If you choose to work as a team of two, **both teammates will be expected to be able to understand and explain all of the submitted code**. So you need to work on all the problems collaboratively (e.g., Alice and Bob pair program on all problems), rather than splitting it up (e.g., Alice does problem 1, Bob does problem 2, ...). As a result, working on a team may actually be harder than working alone (e.g., if your teammate isn't great at communication and collaboration). We recommend working alone unless you have already identified a teammate who you know well and are confident that you can communicate and collaborate with well.

When you accept the assignment on GitHub Classroom, you'll be asked to create a team or join an existing team.

* If you want to work individually, just create a new team for yourself (and name your team however you like).
* If you want to work together with another student, then decide which person will create the team, and then have the other person join the newly created team.  Both of you will need to accept the assignment on GitHub Classroom, but the first person will create the team and the second person will join the team.  The team will then work together in a single repository. **Do not join someone's team without getting their permission first!**

Even if you work on a team, **each teammate still needs to individually submit the assignment to the autograder** and will individually receive a grade.

When you are ready to submit your solutions to the autograder, follow these instructions step-by-step:

1. You **must** create a file `INTEGRITY.md` at the top level of your assignment repository in which you give credit to all sources you used while working on the assignment. Thorough citation is the way to avoid running afoul of accusations of misconduct.
    - **If you work as a team, then your team's INTEGRITY.md file should include the names of both teammates, and should explain how you collaborated on all the assignment problems.**
    - So that you have an idea of the level of detail that is expected, there is an [example `INTEGRITY.md` file](https://ucsc-cse-114a.github.io/spring25/static_files/INTEGRITY.example.md) that you can reference.
    - If you didn't reference any external sources, just say so in `INTEGRITY.md`.
2. Commit and push your changes to your private repository on the CSE114A GitHub organization. (You should be doing this incrementally as you work on the assignment anyway.)
3. Submit your solutions using the autograder client:
    ```shell
    python3 -m autograder.run.submit \
        INTEGRITY.md \
        src/Language/Nano/Eval.hs \
        --user <email> \
        --pass <password> \
        --course <course>
    ```
    where `<email>` is your UCSC email address, `<password>` is your autograder password, and `<course>` is an identifier specific to this course and section, which you can find on the Canvas assignment description for this assignment.

Running the `autograder.run.submit` command will submit your code to the autograder for evaluation and print out the results. Have patience -- it might take a minute or two to see output from the autograder. You can submit as many times as you like before the deadline, and only the last submission will be counted.

The autograder client has other commands that you can use to interact with the autograder. In particular, you can run `python3 -m autograder.run.peek` to see the results of your last submission, and `python3 -m autograder.run.history` to see the results of all your submissions. Refer to the [autograder client documentation](https://github.com/edulinq/autograder-py/blob/main/README.md#commands-for-students) for more information.

If you cannot get your implementation of a function to compile by the time you submit your solutions, leave the broken function defined as `error ...`, with your partial solution enclosed below as a comment. Since all of your solutions are are compiled together, a compile-time error with one solution would prevent **all** of them from being graded!

## Solving the Problems

In this assignment, you will edit the [src/Language/Nano/Eval.hs](../blob/main/src/Language/Nano/Eval.hs) file. This file contains a set of functions with bodies that simply throw an error (`error "TBD: "`); your mission is to complete those functions according to the problem descriptions below. You should only need to modify the parts of the files that say `error "TBD: ..."` with suitable Haskell implementations. However, you may define your own helper functions if it helps you; and if you're asked to fill in a function definition, such as:

```haskell
f xs = error "TBD: ..."
```

you are also allowed to split this definition into multiple equations, like so:

```haskell
f []     = ...
f (x:xs) = ...
```

All the problems require relatively little code. If you find yourself writing something especially long, you can be sure that you need to rethink your solution.

## Checking your Solutions

As you complete each problem, you should run `stack test` to check for various possible issues with your solution. If any tests fail, you will not get full credit. Conversely, you should assume that the autograder may run some additional tests that are not included with the assignment; so having a clean `stack test` does not necessarily mean that your assignment will get full points. You should only trust the numbers reported by the autograder when you [submit your assignment](https://github.com/UCSC-CSE-114A/04-nano/wiki/README/_edit#submission-instructions).

When you run `stack test`, the end of the output should include the lines

```
All N tests passed (...)
OVERALL SCORE = ... / ...
```

**or**

```
K out of N tests failed
OVERALL SCORE = ... / ...
```

**If your output does not have one of the above, your code will receive a zero.**

The other lines will give you a readout for each test. You are encouraged to try to understand the testing code, but you will not be graded on this.

You may also find it useful to use the Haskell interpreter, GHCi, to test your code by hand. To do this, run the `stack ghci` command, which should wait for further input on a `ghci> ` prompt. You can enter Haskell expressions at this prompt to evaluate them, including expressions that use functions defined in the assignment. The [`ghci` documentation](https://downloads.haskell.org/ghc/latest/docs/users_guide/ghci.html) has a fuller introduction to GHCi.

**We strongly recommend** reading the [development and debugging tips](#development-and-debugging-tips) below, for a list of provided functions that you can use to test out your code in GHCi as you're working on it.

# Problem Descriptions

## Data Types and Overview

In this assignment, you will build an interpreter
for a subset of Haskell called *Nano*. The following
data types (defined in [src/Language/Nano/Types.hs](../blob/main/src/Language/Nano/Types.hs)) are used to represent the
different elements of the language.

We strongly recommend reading the data type definitions in `src/Language/Nano/Types.hs` before you start working on the interpreter.

### Binary Operators

Nano uses the following **binary** operators encoded
within the interpreter as values of type `Binop`.

```haskell
data Binop
  = Plus
  | Minus
  | Mul
  | Eq
  | Ne
  | Lt
  | Le
  | And
  | Or
  | Cons
```

### Expressions

All Nano programs correspond to **expressions**,
each of which will be represented within your
interpreter by Haskell values of type `Expr`:

```haskell
data Expr
  = EInt  Int
  | EBool Bool
  | ENil
  | EVar Id
  | EBin Binop Expr Expr
  | EIf  Expr Expr  Expr
  | ELet Id   Expr  Expr
  | EApp Expr Expr
  | ELam Id   Expr
  deriving (Eq)
```

where `Id` is just a type alias for `String` used to represent
variable names:

```haskell
type Id = String
```

The following lists what each constructor of `Expr` represents.

#### Primitives

Nano has three kinds of primitive expressions: integers, Booleans, and nil.

- The `EInt` constructor is used to represent integer values.
  + For example, the integer `3` is represented as `EInt 3`.
- The `EBool` constructor is used to represent Boolean values.
  + For example, the Boolean `True` is represented as `EBool True`.
- The `ENil` constructor is used to represent the empty list.
  + For example, the empty list is represented as `ENil`.
  + We will discuss how to construct lists using the `Cons` operator later.

#### Variables

Nano has variables, which are represented by the `EVar` constructor. It takes a single argument of type `Id`, which is the name of the variable. For example, the variable `x` is represented as `EVar "x"`.

#### Binary Operators

Binary operators are special built-in functions that take two expressions and return a new expression. The `EBin` constructor is used to represent binary operators. It takes three arguments: a kind of operator (a value of type `Binop`), and two expressions to which the operator is applied. For example, the expression `x + y` is represented as `EBin Plus (EVar "x") (EVar "y")`. The detailed specification of the binary operators are discussed in the later sections.

#### `If`-expressions

The `If` expression is used to conditionally evaluate one of two expressions. It is represented by the `EIf` constructor, which takes three arguments: the condition expression, and the two expressions to evaluate based on the condition. For example, the expression

```haskell
if True then 1 else 2
```

is represented as

```haskell
EIf (EBool True) (EInt 1) (EInt 2)
```

#### `Let`-expressions

In Haskell, `let` expressions are used to bind variables to expressions locally within another expression. The syntax is

```haskell
let <var> = <expr> in <body>
```

The `let` expression binds the variable `<var>` to the value of `<expr>`, and then evaluates `<body>` in the context of that binding.

For example, the expression

```haskell
let x = 3 in x + x
```

binds the variable `x` to the value `3`, and then evaluates the expression `x + x` in the context of that binding (which is `6`).

In Nano, `let`-expressions are represented by the `ELet` constructor. It takes three arguments: the name of the variable being bound, the expression to which it is bound, and the expression representing the body which the variable is bound. For instance, the above expression would be represented in Nano as

```haskell
ELet "x" (EInt 3)
  (EBin Plus (EVar "x") (EVar "x"))
```

#### Anonymous function definitions

Functions in Nano are represented by the `ELam` constructor. It takes two arguments: the name of the formal parameter of the function, and the body of the function. For example, the function

```haskell
\x -> x + 1
```

is represented by

```haskell
ELam "x" (EBin Plus (EVar "x") (EInt 1))
```

#### Function applications (also known as "function calls")

The function application

```haskell
f x                 
```

is represented by

```haskell
EApp (EVar "f") (EVar "x")
```

#### (Recursive) named function definitions

By combining `let`-expressions and anonymous functions, we can define named functions in Nano. For example, in the following expression, we give the anonymous function `\x -> x + 1` the name `f` and then apply it to `5`:

```haskell
let f = \x -> x + 1 in
  f 5
```

The complete version of Nano will also support recursive functions. That is, when defining a named function with `let` and lambda, the function body can refer to the function itself. For example, the following expression defines a recursive function `fact` that computes the factorial of a number and then applies it to `5`:

```haskell
let fact = \x -> if x == 0 then 1 else x * fact (x - 1) in
  fact 5
```

Notice that the definition of `fact` refers to `fact` itself in the body of the function. This allows us to define recursive functions in Nano without needing to use a fixed-point combinator (e.g., the Y combinator).

The above expression is represented in Nano as

```haskell
ELet "f"
  (ELam "x"
    (EIf (EBin Eq (EVar "x") (EInt 0))
      (EInt 1)
      (EBin Mul (EVar "x") (EApp (EVar "f") (EBin Minus (EVar "x") (EInt 1)))))
  (EApp (EVar "f") (EInt 5))
```

### Values

We will represent Nano **values**, i.e., the results
of evaluation, using the following datatype:

```haskell
data Value
  = VInt  Int
  | VBool Bool
  | VClos Env Id Expr
  | VNil
  | VPair Value Value
  | VPrim (Value -> Value)
```

where an `Env` is simply a *dictionary* -- a list of pairs
of variable names and the values they are bound to:

```haskell
type Env = [(Id, Value)]
```

(This is the same as the list representation of environments (`ListEnv`) from the previous assignment.)

#### Integers and Booleans

Integers and Booleans are represented as `VInt` and `VBool` values, respectively. Intuitively, the Nano integer value `4` and Boolean value `True` are represented respectively as `VInt 4` and `VBool True`.

#### Closures

Functions are represented as `VClos env x e` where `env` is the environment at the point where that function was declared, `x` is the argument, and `e` is the body expression of the function. 

#### Lists

Lists are represented as nested pairs of values. `VPair` is used to represent a pair of values, and `VNil` is used to represent the empty list. For example, the list `[1, 2, 3]` is represented as

```haskell
VPair (VInt 1) (VPair (VInt 2) (VPair (VInt 3) VNil))
```

#### Primitive functions

You will implement a few primitive functions in Nano. These are represented as `VPrim` values. The `VPrim` constructor takes a function of type `Value -> Value` that directly operates on values. When a primitive function is applied to a value, it will call the function with the value as an argument and return the result.

## Part 1: Arithmetic Expressions and Variables

In each part, you will build the Nano interpreter incrementally, adding support for new data types and operations. When you are done, your interpreter will be able to evaluate any Nano expression and return the correct result.

In this part, consider the (restricted subsets of) types described below:

```haskell
data Binop = Plus | Minus | Mul

data Expr  = EInt Int     
           | EVar Id
           | EBin Binop Expr Expr

data Value = VInt Int
```

- An *expression* is either an `Int` constant,
  a variable, or a binary operator applied
  to two sub-expressions.
  + A binary operator is one of `Plus`, `Minus`, or `Mul` and performs the corresponding arithmetic operation on the two sub-expressions.
- A *value* is an integer, and an *environment*
  is a list of pairs of variable names and values.

### Problem 1(a): Lookup and Extend Environments

First, let us define two helper functions, `lookupId` and `extend`, to work with environments.

`lookupId :: Id -> Env -> Value` takes a variable name and an environment and returns the most recent binding for the variable in the environment. Unlike the `lookup` function from the previous assignment, `lookupId` returns `Value` instead of `Maybe Value`. If no such value is found, the function should throw an error using the `throw` function.  The error message can be anything that includes `"bound"` as a substring.  For example, if the name of the `Id` argument is `id` in your code, then you could write:

```haskell
throw (Error ("unbound variable: " ++ id))
```

to get a useful error message in the situation where `id` is not bound in the environment.

The `Eval.hs` file contains a pre-defined environment `env0` containing a few bindings:

```haskell
env0 :: Env
env0 =  [ ("z1", VInt 0)
        , ("x" , VInt 1)
        , ("y" , VInt 2)
        , ("z" , VInt 3)
        , ("z1", VInt 4)
        ]
```

When you are done implementing `lookupId`, you should get the following behavior:

```haskell
>>> lookupId "z1" env0
0

>>> lookupId "x" env0
1

>>> lookupId "y" env0
2

>>> lookupId "mickey" env0
*** Exception: Error {errMsg = "unbound variable: mickey"}
```

`extendEnv :: Id -> Value -> Env -> Env` takes a variable name, a value, and an environment, and returns a new environment that extends the old one with the new binding. The new binding should be added to the front of the list, so that it is the most recent binding.

```haskell
>>> lookupId "x" (extendEnv "x" (VInt 3) env0)
3

>>> lookupId "mickey" (extendEnv "mickey" (VInt 5) env0)
5
```

### Problem 1(b): Binary Arithmetic Operators

Recall that we represent programs as expressions (of type `Expr`) and their results of evaluation as values (of type `Value`). When evaluating a binary operator expression (such as `1 + 2`), we evaluate the two sub-expressions, obtain their values, and then apply the operator to get the new value.

To handle binary arithmetic operators, implement the `evalOp :: Binop -> Value -> Value -> Value`. This function takes a binary operator and two values, and returns the result of applying the operator to the two values. You only need to implement the cases for `Plus`, `Minus`, and `Mul` at this point -- the other cases will be added later.

```haskell
>>> evalOp Plus (VInt 1) (VInt 2)
3

>>> evalOp Minus (VInt 3) (VInt 2)
1

>>> evalOp Mul (VInt 2) (VInt 3)
6
```

### Problem 1(c): Evaluating Arithmetic Expressions

Now, we get to the heart of the interpreter: evaluating expressions. `eval :: Env -> Expr -> Value` takes an environment and an expression, and returns the value of the expression in the environment. You should implement the cases for `EInt`, `EVar`, and `EBin`. You should use the `lookupId` and `evalOp` functions you implemented earlier. The function should throw an error if the expression contains a free variable that is not bound in the environment. 

```haskell
>>> eval env0 (EBin Minus (EBin Plus "x" "y") (EBin Plus "z" "z1"))
0

>>> eval env0 "p"
*** Exception: Error {errMsg = "unbound variable: p"}
```

## Part 2: Boolean Expressions and Conditionals

Next, we add support for Boolean expressions and conditionals. The types are extended as follows:

```haskell
data Binop = ...
           | Eq | Ne | Lt | Le | And | Or

data Expr  = ...
            | EBool Bool
            | EIf  Expr Expr Expr

data Value = ...
            | VBool Bool
```

### Problem 2(a): Binary Boolean Operators

Implement the `evalOp` function to handle the new binary operators. 

`Eq` and `Ne` compare two values for equality and inequality, respectively. These two operators should work for any pair of values regardless of their types. If the two values are equal (both in value and type), the result should be `VBool True`; otherwise, the result should be `VBool False`. The `Value` type is an instance of the `Eq` type class, so you can use the `==` and `/=` operators to compare values.

`Lt` and `Le` compare two integer values for less than and less than or equal, respectively. If the first value is less than the second, the result should be `VBool True`; otherwise, the result should be `VBool False`. If either value is not an integer, the function should throw an error using `throw (Error "type error")`.

`And` and `Or` are logical operators that take two Boolean values and return a new Boolean value. If either value is not a Boolean, the function should throw an error using `throw (Error "type error")`.

For type errors, you will receive points as long as the error message contains the substring "type error". But it is a good idea to include a more descriptive error message, such as the name of the operator that caused the error, to help with debugging -- so feel free to customize your error messages.

When you are done, you should get the following behavior:

```haskell
>>> evalOp Eq (VInt 1) (VInt 1)
True

>>> evalOp Eq (VInt 1) (VInt 2)
False

>>> evalOp Eq (VBool True) (VBool True)
True

>>> evalOp Eq (VBool True) (VInt 1)
False

>>> evalOp Lt (VInt 1) (VInt 2)
True

>>> evalOp Le (VInt 2) (VInt 1)
False

>>> evalOp Le (VBool True) (VBool False)
*** Exception: Error {errMsg = "type error"}

>>> evalOp And (VBool True) (VBool False)
False

>>> evalOp Or (VBool True) (VBool False)
True

>>> evalOp And (VBool True) (VInt 1)
*** Exception: Error {errMsg = "type error"}
```

Three operators from the previous part (`Plus`, `Minus`, and `Mul`) only work on integers, so you should throw an error using `throw (Error "type error")` (or a customized error message, as long as the string `"type error"` is in there) if they are applied to non-integer values.

```haskell
>>> evalOp Plus (VBool True) (VInt 2)
*** Exception: Error {errMsg = "type error"}
```

### Problem 2(b): Evaluating Boolean Expressions

Modify the `eval` function to handle Boolean expressions. You should implement the cases for `EBool` and `EIf`. 

`EBool` simply evaluates to the `VBool` value it contains.

`EIf` evaluates the first expression as a Boolean value. If it is `True`, the second expression is evaluated and returned. If it is `False`, the third expression is evaluated and returned. If the first expression is not a Boolean, the function should throw an error using `throw (Error "type error")` (or a customized error message, as long as the string `"type error"` is in there).

```haskell
>>> eval [] (EBool True)
True

>>> let e1 = EIf (EBool True) (EInt 2) (EBool True)
>>> eval [] e1
2

>>> let e2 = EIf (EBool False) (EInt 2) (EBool True)
>>> eval [] e2
True

>>> eval env0 (EIf (EInt 1) (EInt 2) (EInt 3))
*** Exception: Error {errMsg = "type error"}
```

You should also be able to use the new binary operators.

```haskell
>>> eval [] (EBin And (EBool True) (EBool False))
False
```

## Part 3: `Let`-expressions and Functions

Next, we add support for `let`-expressions and functions. The types are extended as follows:

```haskell
data Expr = ...
          | ELet Id   Expr  Expr
          | ELam Id   Expr
          | EApp Expr Expr

data Value = ...
           | VClos Env Id Expr
```

### Problem 3(a): Evaluating `Let`-expressions

Modify the `eval` function to handle `let`-expressions. You should implement the case for `ELet`.

`ELet` evaluates the first expression in the current environment, and then extends the environment with the variable name and the value of the first expression. The second expression is then evaluated in the extended environment.

Once you have implemented this functionality and
recompiled, you should get the following behavior:

```haskell
>>> let e1 = EBin Plus (EVar "x") (EVar "y")
>>> let e2 = ELet "x" (EInt 1) (ELet "y" (EInt 2) e1)
>>> eval [] e2
3
```

### Problem 3(b): Evaluating Functions

Next, extend the `eval` function to handle lambda expressions and function applications. You should implement the cases for `ELam` and `EApp`.

`ELam` evaluates to a closure value that captures the current environment, the formal parameter, and the body expression of the function.

When evaluating a function application `EApp e1 e2`, we first evaluate the two sub-expressions. If `e1` evaluates to a closure value, we extend the closure's environment with the formal parameter and the value of `e2`, and then evaluate the body expression in the extended environment. If `e1` is not a closure value, the function should throw an error using `throw (Error "type error")` (or a customized error message, as long as the string `"type error"` is in there).

Once you have implemented this functionality and
recompiled, you should get the following behavior:

```haskell
>>> eval [] (EApp (ELam "x" (EBin Plus (EVar "x") (EVar "x"))) (EInt 3))
6
```

### Problem 3(c): Recursive Functions

Make the above work for recursively defined functions. That is, when evaluating a `let`-expression, the binder should be able to refer to itself in the body expression. For example, the AST 

```haskell
ELet "fac" (ELam "n" (EIf (EBin Eq "n" (EInt 0)) 
                           (EInt 1)
                           (EBin Mul "n" (EApp "fac" (EBin Minus "n" (EInt 1))))))
     (EApp "fac" (EInt 10))
```

represents a program that defines a recursive function `fac` that computes the factorial of a number and then applies it to `10`:

```haskell
>>> eval [] (ELet "fac" (ELam "n" (EIf (EBin Eq "n" (EInt 0)) (EInt 1) (EBin Mul "n" (EApp "fac" (EBin Minus "n" (EInt 1)))))) (EApp "fac" (EInt 10)))
3628800
```

<details>
  <summary>Hint</summary>

  Haskell is a lazy language, so you can define an expression that refers to itself. For example, the following expression defines a list of integers that starts with `1` and then appends the rest of the list to itself:

  ```haskell
  let l = 1 : l in l
  ```

  The `let`-expression binds the variable `l` to the list `1 : l`, where `l` refers to the list itself, creating an infinite list of `1`s. When evaluating the expression, Haskell will only evaluate the part of the list that is needed, so it will not be an infinite loop.

  You can use a similar technique to enable recursive functions in Nano. When evaluating `let f = e1 in e2`, we want to evaluate `e1` in an environment where `f` is bound to the value of `e1` so that `e1` can refer to `f` in its body. How can you modify the `ELet` case in the `eval` function to achieve this?
</details>

## Part 4: Lists

Finally, we add support for lists. The types are extended as follows:

```haskell
data Binop = ...
           | Cons

data Expr = ...
          | ENil

data Value = ...
           | VNil
           | VPair Value Value
```

### Problem 4(a): `Cons` Operator and `ENil` Expression

Modify the `evalOp` function to handle the `Cons` operator. The `Cons` operator takes two values and returns a pair (a `VPair` value) of the two values.

```haskell
>>> evalOp Cons (VInt 1) (VInt 2)
(1 : 2)
```

Also, update the `eval` function to handle the `ENil` expression. `ENil` should evaluate to `VNil`.

```haskell
>>> eval [] ENil
[]
```

### Problem 4(b): `head` and `tail` Functions

Finally, let us add support for two functions `head` and `tail` that operate on lists.

These two functions are different from regular functions in that they are not defined in the Nano program. This is because they need to operate on values directly, rather than expressions. To handle this, we will define them as primitive functions and add them to the environment when evaluating expressions.

`VPrim` is used to represent primitive functions. It takes a function of type `Value -> Value` that directly operates on values. When a primitive function is applied to a value, it will call the function with the value as an argument and return the result.

Modify the `eval` function so that when a `VPrim` is applied to a value, the function is called on the value and returns the new value.

Then, implement the `head` and `tail` functions and add them to `prelude`. The `head` function should take a pair and return the first element, and the `tail` function should take a pair and return the second element. If the value is not a pair, the function should throw a type error using `throw (Error "type error")` (or a customized error message, as long as the string `"type error"` is in there).

`prelude` is the default environment that is used when evaluating expressions. Add the `head` and `tail` functions to the `prelude` environment so they will be available when evaluating expressions.

If `head` or `tail` is applied to a non-list value or the empty list, the function should throw an error.  Feel free to customize the error message as you see fit.  Applying `head` or `tail` to an empty list would be an error, but not a type error.  Applying them to a non-list value would be a type error.

```haskell
>>> let el = EBin Cons (EInt 1) (EBin Cons (EInt 2) ENil)

>>> execExpr el
(1 : (2 : []))

>>> execExpr (EApp "head" el)
1

>>> execExpr (EApp "tail" el)
(2 : [])
```

##  Development and Debugging Tips

As with the previous assignments, you can use the `stack ghci` command to start the GHCi interpreter with your code loaded.  We very strongly recommend using GHCi to develop and debug your code.

Before the *first* time you run `stack ghci`, you should run either `stack build` or `stack test`.  If you don't run either `stack build` or `stack test` first*, you'll see an error:

```
Could not find module ‘Language.Nano.Parser’
```

To explain what's happening here: notice that there are files called `Lexer.x` and `Parser.y` in the `Language/Nano/` directory. Those aren't quite ready to go as-is: `Lexer.x` needs to be run through a tool called `alex` that *generates* a lexer, and `Parser.y` needs to be run through a tool called `happy` that *generates* a parser. This is all set up for you already, and will happen when you run `stack build` or `stack test`.  However, `stack ghci` is merely an interface to GHCi, and doesn't know enough to run the `alex` and `happy`.  So if you get a `Could not find module ‘Language.Nano.Parser’` error, it's probably because `Language.Nano.Parser` *does not exist* yet, because that extra parser generation step still needs to happen, and you can make it happen by running `stack build` or `stack test`.

In GHCi, we recommend using the following provided functions to develop and debug your code as you work on the assignment:

### `execExpr`

The `execExpr` function takes an expression, represented as a Nano AST of type `Expr`, and evaluates the AST using `eval`, passing the `prelude` environment. We used this function to test the examples in the problem descriptions above, and you can use it to test your code as well.

```haskell
>>> execExpr (EBin Plus (EInt 1) (EInt 2))
1
```

### `parse`

The project comes with a parser that can parse a string into a Nano AST of type `Expr`. You can use  `parse :: String -> Expr` to obtain an expression from a string. 

```haskell
>>> parse "1 + 2"
EBin Plus (EInt 1) (EInt 2)

>>> parse "let x = 1 in x + 2"
ELet "x" (EInt 1) (EBin Plus (EVar "x") (EInt 2))
```

Note that backslashes (`\`) are escape characters in Haskell strings, so you need to escape them with another backslash to write lambda expressions. For example, the lambda expression `\x -> x + 1` should be written as `"\\x -> x + 1"`.

```haskell
>>> parse "\\x -> x + 1"
ELam "x" (EBin Plus (EVar "x") (EInt 1))
```

### `execString`

The `execString` function combines parsing and evaluation: it takes a string, parses the string into a Nano AST, and evaluates the AST usign `eval`, passing the `prelude` environment. This function is useful for testing your code with strings.

```haskell
>>> execString "1 + 2"
3

>>> execString "let x = 1 in x + 2"
3

>>> execString "(\\x -> x + 1) 3"
4
```

### `execFile`

The `execFile` function takes a file path, reads the file's contents as a string, parses the string into a Nano AST, and evaluates the AST using `eval`, passing the `prelude` environment. This function is useful for testing your code with files.

```haskell
>>> execFile "tests/input/t1.hs"
45
```

You can write your own Nano programs, save them in files, and call `execFile` to evaluate them.
