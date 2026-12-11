# GAUSS Language Traps

Short rules that code writers and reviewers get wrong most often. Each was
checked in GAUSS 26.1.4. Read this file before writing, changing or reviewing
GAUSS code, together with the other files in `gotchas/`.

## `and` and `or` evaluate both sides

GAUSS does not short-circuit. A guard on the left does not protect the right.

```gauss
s = "abc";

// WRONG: s > 0 still runs when s is a string: G0071 Type mismatch
if type(s) == 6 and s > 0;

// RIGHT: nest the test
if type(s) == 6;
    if s > 0;
        ...
    endif;
endif;
```

## `==` and `!=` on matrices return one scalar

`a == b` is 1 only when every element is equal. `a != b` (also `/=`) is 1 only
when **every** element differs, so it misses a change in one element.

```gauss
a = { 1, 2, 3 };
b = { 1, 2, 4 };
a == b;            // 0
a != b;            // 0  -- not "they differ"
not (a == b);      // 1  -- RIGHT test for "a and b differ"
a .!= b;           // { 0, 0, 1 }  element-wise mask
```

In tests, write a difference check as `if not (a == b);` (strings:
`not (a $== b)`), never `if a != b;`.

## `not` binds weaker than `+`

`not a + b` means `not (a + b)`.

```gauss
not 1 + 1;         // 0, because not (1 + 1)
(not 1) + 1;       // 1
```

So `not (n == 8) + differs` is `not ((n == 8) + differs)`, which is 0 whenever
`differs` is 1: a failure check that can never fire. Parenthesize each term:
`(not (n == 8)) + differs`.

## `if` needs a scalar

`if x;` with a vector `x` stops with G0041 "Argument must be scalar". Reduce
the vector first:

```gauss
x = { 1, 0, 1 };
if x > 0;              // non-dot comparison: 1 only if ALL elements > 0
if sumc(x .> 0) > 0;   // any element > 0
```

## Dot operators are element-wise; plain ones reduce

`.==`, `.!=`, `.>`, `.and`, `.or` return a matrix of 0/1 (use these for
`selif`/`delif` masks). `==`, `!=`, `>`, `and`, `or` return one scalar.

```gauss
x = { 1, 0, 1 };
x .and 1;          // { 1, 0, 1 }
x > 0;             // 0
```

## Missing values compare equal

Unlike IEEE NaN, a GAUSS missing value equals itself with `==`.

```gauss
m = miss();
m == m;            // 1
ismiss(m);         // 1  -- use ismiss/packr/missrv to handle missing values
```

See `missing-values.md` for detection and removal.

## Error codes travel in the missing value

`error(n)` returns a missing value that carries code `n`; `scalerr()` reads it
back. Arithmetic on two error codes keeps only one of them:

```gauss
scalerr(error(1) + error(2));   // 2
scalerr(error(2) + error(1));   // 1
```

Check for an error code right where it is returned, before combining it with
other values.

## String comparison uses `$` operators

`$==`, `$!=`, `$+` (join), `$|` and `$~` (concatenate string arrays). Plain `==`
and `+` do not compare or join strings.

```gauss
s = "abc";
s $== "abc";       // 1
```

## String slice assignment needs the selected shape

Assigning one string to several selected rows does not broadcast (G0047,
checked in GAUSS 27). Build the replacement string array explicitly:

```gauss
x = "a" $| "b" $| "c";
idx = 1 | 3;
x[idx] = reshape("", rows(idx), 1);  // RIGHT
// x[idx] = "";                     // WRONG: Rows don't match
```

## `counts` is a reserved word

Do not use `counts` as a variable name; it produces G0276. Use a descriptive
name such as `fit_counts` (checked in GAUSS 27).

## Date formats inside load formulas use single quotes

The formula parser strips single quotes around the format, not escaped double
quotes. The latter can turn every date into missing (checked in GAUSS 27).

```gauss
x = loadd("dates.csv", "date($when, '%d/%m/%Y')");       // RIGHT
// loadd("dates.csv", "date($when, \"%d/%m/%Y\")");     // WRONG
```

A column name containing spaces can remain bare inside the date expression:
`"date($my when, '%d/%m/%Y')"` works for a column named `my when`.

## Keyword names in a library proc must be written out

Write a keyword parameter's name literally in the `proc` line. A `#define`
name works when the file is compiled directly, but the library scanner that
autoloads procedures reads the `proc` line without expanding macros, so the
keyword is registered under the macro's name. Checked in GAUSS 27 (build 70).

```gauss
// WRONG in a library .src file: a call that autoloads minimize fails
// with G0739 Unknown keyword argument 'gradCheck'
#define GRADCHECK_KW gradCheck
proc (1) = minimize(fct, x0, method="", GRADCHECK_KW=0, ...);

// RIGHT
proc (1) = minimize(fct, x0, method="", gradCheck=0, ...);
```

## A proc returning a struct must declare its type to be assigned freely

A procedure declared `proc (struct T) = f(...)` can be assigned to an
undeclared variable: `r = f(x);` then `r.field` works. A procedure declared
`proc (1)` that returns a struct (or may return one of several struct types)
cannot: the assignment stops with G0181 "Illegal assignment - type mismatch".
The caller must declare the variable first, and the declared type must match
at run time (G0506 otherwise). Passing the call straight to another procedure,
`g(f(x))`, works either way. Checked in GAUSS 26 and GAUSS 27, 9 Dec 2026.

```gauss
proc (1) = fcomp(k);                // may return struct ra or struct rb
    ...
endp;

r = fcomp(1);                       // WRONG: G0181
struct ra r;  r = fcomp(1);         // RIGHT, if fcomp(1) returns struct ra
usea(fcomp(1));                     // works: passed directly
```

So a procedure that returns a struct should return one declared type; a
procedure that could return several types needs one result type first.
`show` is a GAUSS command: a procedure named `show` fails to compile (G0158).

## A keyword or argument must not share a built-in function's name

Inside a procedure, a parameter named like a kernel built-in function
(for example `date`) is silently ignored: the body
sees the built-in, and the value the caller passed is dropped with no message.
A parameter named like a procedure (not a built-in) does take the caller's
value. Checked in GAUSS 26 and GAUSS 27, 10 Dec 2026.

```gauss
proc (1) = byintrinsic(x, date="given");
    retp(date);
endp;

print byintrinsic(1, date="1975");   // WRONG: prints today's date, 4x1
```

Pick a name that is not a built-in (`fit_date`, not `date`). `varget` cannot
read the parameter either, so there is no way to recover the passed value.

## `type({})` is 0, not 6

The empty matrix `{}` has type 0, so a test for a numeric value with
`type(x) == 6` is false for `{}`, also when it arrives as a keyword's value.
Test for "not given" with `isempty`, before or alongside the type test.
Checked in GAUSS 27, 10 Dec 2026.

```gauss
proc (1) = levels_or_default(level={});
    if type(level) == 6 and isempty(level); retp(0.68); endif;   // WRONG: never true for {}
    if isempty(level); retp(0.68); endif;                          // works
    retp(level);
endp;
```
