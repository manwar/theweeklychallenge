---
title: "Advent Calendar - December 23, 2026"
date: 2026-12-23T00:00:00+00:00
description: "Advent Calendar - December 23, 2026."
type: post
image: images/blog/2026-12-23.jpg
author: Roger Bell_West
tags: ["Raku", "PostScript"]
---

## [**Advent Calendar 2026**](/blog/advent-calendar-2026)
### | &nbsp; [**Day 22**](/blog/advent-calendar-2026-12-22) &nbsp; | &nbsp; **Day 23** &nbsp; | &nbsp; [**Day 24**](/blog/advent-calendar-2026-12-24) &nbsp; |
***

The gift is presented by `Roger Bell_West`. Today he is talking about his solution to [**The Weekly Challenge - 381**](/blog/perl-weekly-challenge-381). This is re-produced for `Advent Calendar 2026` from the original [**post**](https://blog.firedrake.org/archive/2026/07/The_Weekly_Challenge_381__Same_Element__Different_Column.html).
***

## Same Element, Different Column

I’ve been doing the [**Weekly Challenges**](http://theweeklychallenge.org). [**The latest**](https://theweeklychallenge.org/blog/perl-weekly-challenge-381) involved finding properties of arrays. (Note that this ends today.)

### Task 1: Same Row Column

> You are given a n x n matrix containing integers from 1 to n.

> Write a script to find if every row and every column contains all the integers from 1 to n.

This is a traversal in two stages, and it's easier if one can return from the function early (PostScript can't, Typst doesn't like to, and Scala is so purist that it can't even break out of a loop).

But in PostScript:

```postscript
/samerowcolumn {
    0 dict begin
    /a exch def
```

By default return true if no reason is found to change that.

```postscript
    true
```

Row by row first:

```postscript
    a {
        /row exch def
```

Build a set of all required numbers.

```postscript
        /notfound [ 1 1 row length { } for ] toset def
```

Remove each number in the row from that set.

```postscript
        row {
            notfound exch undef
        } forall
```

If there's anything left, the return will be false.

```postscript
        notfound length 0 gt {
            pop false
            exit
        } if
    } forall
```

If the return is still true, check the columns.

```postscript
    dup {
```

Iterate over column numbers.

```postscript
        0 1 a 0 get length 1 sub {
            /coln exch def
```

Again, build the set of required numbers.

```postscript
            /notfound [ 1 1 a length { } for ] toset def
```

But iterate over the array, picking out the correct column entry from each row.

```postscript
            a {
                coln get notfound exch undef
            } forall
            notfound length 0 gt {
                pop false
                exit
            } if
        } for
    } if
    end
} bind def
```

### Task 2: Smaller Greater Element

> You are given an array of integers.

> Write a script to find the number of elements that have both a strictly smaller and greater element in the given array.

This is very similar to challenge 231 task 1 "Min Max" - except that here we want the length of the list of matching elements, not the list itself. So I recycled my existing code, except for Crystal, Scala and Typst, which I wasn't writing at the time.

In Raku:

```rau
sub smallergreaterelement(@a) {
    my $mn = min(@a);
    my $mx = max(@a);
    @a.grep({$_ != $mn && $_ != $mx}).elems;
}
```

Full code [**on codeberg**](https://codeberg.org/Firedrake/theweeklychallenge/src/branch/main/381).

***

If you have any suggestion then please do share with us **<perlweeklychallenge@yahoo.com>**.

| &nbsp; [**Advent Calendar 2026**](/blog/advent-calendar-2026) &nbsp; |
