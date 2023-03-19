# List of Contributions to Mathematics

This page lists contributions that the Path Semantics project has to mathematics.

### 1. Counter-example to Leibniz' law "Indiscernibility of Identicals"

See entry about Leibniz' law on [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/identity-indiscernible/).
The [wikipedia](https://en.wikipedia.org/wiki/Identity_of_indiscernibles) article is also informative.

Leibniz' "Indiscernibility of Identicals" is generally considered as an a priori logical truth.

```
∀ x, y { (x == y) => ∀ F { F(x) == F(y) } }
```

However, in the constructive model of Path Semantical Quantum Propositional Logic (PSQ), the qubit operator requires tautological congruence, using Higher Order Operator Overloading Exponential Propositions (HOOO EP):

```
∀ x, y { (x == y)^true => (~x == ~y) }
```

It means, `x == y` is not strong enough as it can capture variables from the environment, as propositional equality in constructive logic consists of two maps `x => y` and `y => x`, which are lambdas. On the other hand, `(x == y)^true` are two function pointers `x -> y` and `y -> x`, also written `x^y` and `y^x`. Function pointers can not capture variables from the environment, so they provide stronger mechanisms to express tautological propositional equality.

In the classical model of PSQ, the qubit operator `~` depends on the entire bit vector (theoretically) while the practical implementations uses a trick to work around undecidability, which works since the output bit vector is randomized. Tautological congruence, which is the same as a modified principle using tautological propositional equality, can be interpreted that two propositions have the same bit vector if and only if they can be proved to be equal without making any assumptions.

Therefore, the first principle has a counter-example and hence is logically false. Also, as a consequence, First Order Logic with this principle is not suitable for modelling mathematics in general. For this reason the qubit operator in PSQ is generally not considered by path semanticists to be a predicate.
