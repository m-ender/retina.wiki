***Under construction...***

Retina is perfectly capable of arithmetic computations, at least on integers. However, since all processing of data is string-based, the best representation of numbers is the [unary numeral system](https://en.wikipedia.org/wiki/Unary_numeral_system), where each integer `N` is represented represented as a string of `N` **1**s (or any other convenient character). Of course, this limits computations to natural numbers (i.g. non-negative integers) — we'll look into extensions to negative integers later. Since all mathematical operations have to be implemented manually on unary numbers in Retina, this article gives an overview of how various computations can be performed.

**A note of caution regarding zeros:** Zeros can be a bit tricky in unary notation, since they correspond to the empty string. When you want to support unary zeros in your input for any sort of operation, that means that your regex will be able to match an empty string. If the input string contains more than just a single number, you'll have to be careful that these empty matches only occur in positions where you expect numbers to be. Whether and how exactly you ensure this depends very strongly on your specific scenario. Therefore, all the snippets below will assume that input is always non-zero. In most cases, adapting them for zero input only requires changing some `+`s or `*`s and potentially adding a lookaround to restrict admissible match positions. Keep this in mind if you have to deal with inputs that are potentially zero.

# Converting from decimal to unary and back

Before we start processing unary numbers, we have to get those unary representations. More likely than not, we want decimal input and output, so we'll have to do some conversion. This section covers only decimal/unary. More generic base conversion will be treated later.

## Decimal to unary

You've got a decimal number (or several) in the string and want to convert them to unary. This can easily be done with Retina's repetition operator `$*`. When used in a substitution it repeats the character on the right by the first decimal number it finds in the token on the left. A simple way to turn every integer in the input into a unary representation using `1` would be:

    \d+
    $&$*1

However, if `$*` is the first or last token in the substitution pattern, `$&` and `1` will be assume as default arguments, respectively, so the above is equivalent to:

    \d+
    $*

A different unary digit can be used by giving `$*` a different right-hand operator than 1.

## Unary to decimal

You're done with your computation and you want to turn the unary representation back into a decimal number. There's a couple of ways to go about that.

If the current string only contains a single unary number and all you want the output to be is its decimal representation, you can simply count the digits using a match stage:

    M`1

If this is the last stage in the entire program, ``M` `` can even be omitted. This can also be used for multiple numbers, provided they are separated by linefeeds:

    M%`1

Here, `%` is per-line mode, which treats each line as a separate string, so the stage counts the matches in each of them, and replaces each line with that number.

Sometimes you're not so lucky though, e.g. because you've got different separators or because there's other information in the string that needs to be retained. In this case you can use the `.` and `#` token modifiers in Retina's substitution syntax. The former specifies that a tokens length should be inserted instead, and the latter counts the number of captures.

So in the simplest case you can do:

    1+
    $.&

Alternatively, you could also do something like:

    (1)+
    $#1

The latter is quite useful because it can be directly combined with various arithmetic operations. E.g. if you know your input is even, and you want to halve it before converting to decimal, you could do:

    (11)+
    $#1

Or if want to subtract 1, just don't include it in the captures:

    1(1)*
    $#1

# Basic arithmetic

This section covers the basic arithmetic operators, i.e. addition, subtraction, multiplication, division, and also modulo.

## Addition

Adding two (or more) numbers is the simplest thing in unary. Simply remove the delimiters, such that all the numbers are written back to back. E.g. if you've separated your inputs with `;`:

```
;

```

This works for an arbitrary number of inputs. Note that if you want to convert the result back to decimal using the match approach, you don't need to do anything at all: just count all the `1`s in the string.

Addition with a fixed second operand (i.e. adding a hard-coded `N` to the input) is also quite simple using the repetition operator. The only question is how to match the input. This depends a bit on your exact scenario. You just need to make sure that you get a single match per number. If you've only got the number in the string something like `^` suffices. E.g. if you want to add `15` to the input:

    ^
    15%*

If there are multiple numbers, it's usually easiest to match the entire number, and replace it with itself plus whatever you want to add:

    1+
    $&15$*

Remember that this implies a right-hand argument `1` for `$*`. Simpler solutions may be possible depending on the assumptions you can make about your input.

## Subtraction

Of course, the natural numbers aren't closed under subtraction, which means given inputs `a` and `b`, `a - b` isn't necessarily a natural number. Ideally, you'll be able to assume that `a ≥ b` so you don't have to worry about this. If `b > a` is a possibility, then there are several reasonable ways to define the result `a - b` on the natural numbers. The two most natural implementations of subtraction in Retina allow for two such extensions.

Subtracting one number from another is fairly easy with a backreference. If the input is `a;b`, we can compute `a - b` as follows:

```
(1+);\1

```

Interestingly, this code gives the same result if the input is given as `b;a`. This is because this stage actually computes `|a - b|`.

There is another way to implement this: instead of using a backreference, we only remove one pair of digits from both numbers at the same time, but do so in a loop:

    +`1;1
    ;

However, note that this leaves the separator `;` in the string which you may or may not have to remove manually. The upside is that the `;` will be on the or the right of the result, depending on whether `a > b` or `b < a`. That means, this solution can easily be adapted to compute `max(a - b, 0)`, i.e. to clamp the subtraction to the natural numbers:

```
+`1;1
;
;1*

```

We will revisit subtraction later when talking about extending the unary representation to negative integers.