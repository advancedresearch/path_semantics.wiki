Path semantics is a way of re-interpreting functions to express mathematical ideas.

What makes path semantics special is that type membership is replaced by a "path" mechanism.
This mechanism allows for expressing more flexible relationships between functions.
The meaning, or semantics, is such that many mathematical statements can be expressed in a short and concise form.

This tutorial introduces a notation using path semantics, showing how to describe type membership,
logical gates and equivalence.

A `bool` type has two members, `true` and `false`:

```
bool = { true, false }
```

What does it mean that a type has members?

Path semantics defines this meaning as each member being a function taking the type as argument returning itself:

```
true(bool) -> true

false(bool) -> false
```

When there is only one possible input value, a function is called "atomic".  
Type members are atomic functions, because there can only be only one type per member.

An alternative way is to write:

```
true: bool
false: bool
```

If I tell you `X: bool` then you know that `X` must be either `true` or `false`.

After all, `true` and `false` are the only functions that take `bool` and return themselves.

Given `true`, it is known that `true` has the form `(bool) -> true`.

In the [second part](https://github.com/bvssvni/math_notation/wiki/Tutorial-2:-Paths) we will create paths from one function to another.