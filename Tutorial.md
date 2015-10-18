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

Given `true`, it is known that `true` has the form `(bool) -> true`.

We can also write this as:

```
true: fn(bool) -> true
```

`fn` is a keyword that distinguishes the closure form from the types.