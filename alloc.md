<h1><img src="https://raw.githubusercontent.com/wiki/PUtils/Fahr/logo/fahr-mark.svg" alt="" height="32"> <code>alloc()</code></h1>

*Built in.*

## Synopsis

```
T[] * p = alloc<T>(n);
```

## Description

`alloc<T>(n)` reserves room for an array of `n` values of type `T` and gives a pointer to it, a `T[] *`. The allocation can fail, so the result is `Undefined` when it does, and is tested before it is used. Its elements are read and written as `p[i]`.

In a [`gc`](gc-ngc) function the collector reclaims the memory when nothing refers to it. In an [`ngc`](gc-ngc) function you release it yourself with [`free`](free). `alloc` can also draw from an arena the caller gives; see [memory](design#memory).

## Example

Reserve four `i64`, write one and read it back. Under `gc` the memory is collected, so there is no `free`.

```fahr
gc panic i64 main() {
    panic i64[] * p = alloc<panic i64>(4);
    if (p is Undefined) { ret 0; }
    p[0] = 5;
    panic i64 v = p[0];
    if (v is Undefined) { ret 0; }
    ret v;
}
```

Result:

```text
exit 5
```

## In HOL4

The `fahr` theory does not yet cover `alloc`: reserving memory is the runtime's work, not part of the theory's `value` or `kind`. The page will state a theory fact once the definition reaches it.

## See also

[`free`](free), [`gc`, `ngc`](gc-ngc), [arrays](array), [memory](design#memory)
