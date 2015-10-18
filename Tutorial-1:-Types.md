A `bool` type has two members, `true` and `false`:

```
bool = { true, false }
```

What does it mean that a type has members?

Path semantics define this meaning as each member being a function taking the type as argument returning itself:

```
true(bool) -> true

false(bool) -> false
```

An alternative way is to write:

```
true: bool
false: bool
```

If I tell you `X: bool` then you know that `X` must be either `true` or `false`.

After all, `true` and `false` are the only functions that take `bool` and return themselves.

Given `true`, it is known that `true` has the form `(bool) -> true`.

We can also write this as:

```
true: \(bool) -> true
```

`\` distinguishes the anonymous lambda form from the types.

If I tell you `X: bool` then it is the same as telling:

```
X: \(bool) -> X
```

Notice that when `X` appears twice in the same sentence. Because we use the same symbol, we express that the first `X` is equivalent to the second `X`.

All variables start with an upper character to distinguish them from types and terms, which starts with lower capital. For example, `X` (variable) vs `x` (term).

In general, a member of a type has the following equivalent forms:

```
( X(Y) -> X ) = ( X: \(Y) -> X ) = ( X: Y )
```

In the [second part](https://github.com/bvssvni/math_notation/wiki/Tutorial-2:-Paths) we will create paths from one function to another.