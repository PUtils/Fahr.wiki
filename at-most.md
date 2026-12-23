<h1><img src="https://raw.githubusercontent.com/wiki/PUtils/Fahr/logo/fahr-mark.svg" alt="" height="32"> <code>&lt;=</code> at most</h1>

*Operators.*

## Synopsis

```
a <= b
```

## Description

Gives `true` when `a` is below `b` or equal to it, as a [`bool`](bool). Both sides are the same type and must be proved to hold a value, since comparing with `Undefined` has no answer. Comparisons do not chain, so `a <= b <= c` is a compile error. It is the companion of [`<`](less): `a <= b` holds exactly when `a < b` or `a == b`.

## Example

```fahr
ngc bool f() {
    ret 2 <= 2;
}
ngc panic i64 main() {
    ret 0;
}
```

Result:

```text
exit 0
```

Chaining is refused.

```fahr-refused
ngc void f() {
    bool b = 1 <= 2 <= 3;
}
ngc panic i64 main() {
    ret 0;
}
```

## In HOL4

The expression is `Compare AtMost`, whose value is `Bool (a <= b)`: see the `fahr` theory in [hol/](https://github.com/PUtils/Fahr/tree/main/hol).

## See also

[less than](less), [at least](at-least), [equal to](equal), [if, else](if)
