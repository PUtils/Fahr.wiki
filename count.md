<h1><img src="https://raw.githubusercontent.com/wiki/PUtils/Fahr/logo/fahr-mark.svg" alt="" height="32"> <code>count()</code></h1>

*Built in.*

## Synopsis

```
s.count()
```

## Description

`count()` gives the length of a [`str`](str) in code points, the number of characters a reader sees. It stands beside `s.len`, which is the length in bytes. The two are equal while every character is ASCII, and differ once a character takes more than one byte, since UTF-8 spends two to four bytes on those.

Positions in the string, as used by [`at`](slice), [`slice`](slice) and [`indexOf`](index-of), count code points too, so `count()` is the right bound when proving an index is inside the string.

## Example

```fahr
host void print(read str text) = 1;
ngc panic i64 main() {
    str s = "héllo";
    print(s.count().toStr() + " " + s.len.toStr() + "\n");
    ret 0;
}
```

Result:

```text
exit 0
stdout:
5 6
```

## In HOL4

A `str` is its list of code points in the `fahrStr` theory, so `count()` is the list's length, while `s.len` is `bytes s`, the sum of each code point's `utf8_len`: see the `fahrStr` theory in [hol/](https://github.com/PUtils/Fahr/tree/main/hol).

## See also

[`str`](str), [`at`, `slice`](slice), [`indexOf`](index-of), [`for` each](for-each)
