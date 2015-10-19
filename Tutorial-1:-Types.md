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

In the [second part](https://github.com/bvssvni/math_notation/wiki/Tutorial-2:-Paths) we will create paths from one function to another.