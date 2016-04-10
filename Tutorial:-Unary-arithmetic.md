Retina is perfectly capable of arithmetic computations, at least on integers. However, since all processing of data is string-based, the best representation of numbers is the [unary numeral system](https://en.wikipedia.org/wiki/Unary_numeral_system), where each integer `N` is represented represented as a string of `N` **1**s (or any other convenient character). Of course, this limits computations to natural numbers (i.g. non-negative integers) — we'll look into extensions to negative integers later. Since all mathematical operations have to be implemented manually on unary numbers in Retina, this article gives an overview of how various computations can be performed.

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

**A note of caution regarding zeros:** Zero outputs can be a bit tricky for both `$.&` and `$#1`. A zero in unary representation is just an empty string. The `.` and `#` modifiers are perfectly capable of working with those and correctly inserting `0`, but there's a fair chance, that you might get additional empty matches if your regex allows for them, so you might end up with zeroes all over the place (especially unexpected trailing zeroes after all non-zero numbers are a common issue). If your regex allows for empty matches, make sure to constrain it sufficiently that it only matches in those places where you expected the unary representation to be.