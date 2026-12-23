<h1><img src="https://raw.githubusercontent.com/wiki/PUtils/Fahr/logo/fahr-mark.svg" alt="" height="32"> <code>*</code> multiplication</h1>

*Operators.*

## Synopsis

```
a * b
```

## Description

Multiplies two numbers of the same type. Like [`+`](add), it carries no overflow mode of its own and follows the [overflow mode](design#overflow-modes) of where it is written. A product past the type's range is handled by that mode, and `panic` on an unsigned type is refused unless the product is proved to fit. Both sides must be proved to hold a value.

## Example

```fahr
ngc panic i64 main() {
    panic i64 p = 6 * 7;
    ret 0;
}
```

Result:

```text
exit 0
```

Under `clamp`, a product past the type's top stays there.

```fahr
ngc panic i64 main() {
    clamp u8 a = 250;
    clamp u8 b = a * 2;
    ret 0;
}
```

Result:

```text
exit 0
```

A product `panic` on an unsigned type cannot prove in range is refused.

```fahr-refused
ngc panic i64 main() {
    panic u8 p = 200 * 2;
    ret 0;
}
```

## In HOL4

The expression is `Bin Times a b`, and `arith Times a b = SOME (a * b)`; the product is then fitted to the destination of where it is written, by that destination's mode: see the `fahr` theory in [hol/](https://github.com/PUtils/Fahr/tree/main/hol).

## See also

[`+` addition](add), [`/` division](divide), [overflow modes](modulo)
