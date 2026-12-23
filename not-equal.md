<h1><img src="https://raw.githubusercontent.com/wiki/PUtils/Fahr/logo/fahr-mark.svg" alt="" height="32"> <code>!=</code> not equal to</h1>

*Operators.*

## Synopsis

```
a != b
```

## Description

The opposite of [`==`](equal): it gives `true` exactly when `==` gives `false`. Both sides have to be the same type and proved to hold a value, and comparisons do not chain.

## Example

```fahr
ngc bool f() {
    ret 3 != 4;
}
ngc panic i64 main() {
    ret 0;
}
```

Result:

```text
exit 0
```

## In HOL4

The expression is `Not (Compare Equal ...)`, the negation of `==`: see the `fahr` theory in [hol/](https://github.com/PUtils/Fahr/tree/main/hol).

## See also

[equal to](equal), [less than](less)
