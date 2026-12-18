---
title: "Advent Calendar - December 17, 2026"
date: 2026-12-17T00:00:00+00:00
description: "Advent Calendar - December 17, 2026."
type: post
image: images/blog/2026-12-17.jpg
author: Thomas Kohler
tags: ["Perl"]
---

## [**Advent Calendar 2026**](/blog/advent-calendar-2026)
### | &nbsp; [**Day 16**](/blog/advent-calendar-2026-12-16) &nbsp; | &nbsp; **Day 17** &nbsp; | &nbsp; [**Day 18**](/blog/advent-calendar-2026-12-18) &nbsp; |
***

The gift is presented by `Thomas Kohler`. Today he is talking about his solution to [**The Weekly Challenge - 373**](/blog/perl-weekly-challenge-373). This is re-produced for `Advent Calendar 2026` from the original [**post 1**](http://gott-gehabt.de/800_wer_wir_sind/thomas/Homepage/Computer/perl/theweeklychallenge-373-1.html) and [**post 2**](http://gott-gehabt.de/800_wer_wir_sind/thomas/Homepage/Computer/perl/theweeklychallenge-373-2.html).

***

## Task 1: Equal List

> You are given two arrays of strings.

> Write a script to return true if the two given array represent the same strings otherwise false.

Example 1

    Input: @arr1 = ("a", "bc")
           @arr2 = ("ab", "c")
    Output: true

    Array 1: "a" + "bc" = "abc"
    Array 2: "ab" + "c" = "abc"

Example 2

    Input: @arr1 = ("a", "b", "c")
           @arr2 = ("a", "bc")
    Output: true

    Array 1: "a" + "b" + "c" = "abc"
    Array 2: "a" + "bc" = "abc"

Example 3

    Input: @arr1 = ("a", "bc")
           @arr2 = ("a", "c", "b")
    Output: false

    Array 1: "a" + "bc" = "abc"
    Array 2: "a" + "c" + "b" = "acb"

Example 4

    Input: @arr1 = ("ab", "c", "")
           @arr2 = ("", "a", "bc")
    Output: true

    Array 1: "ab" + "c" + "" = "abc"
    Array 2: ""  + "a" + "bc" = "abc"

Example 5

    Input: @arr1 = ("p", "e", "r", "l")
           @arr2 = ("perl")
    Output: true

    Array 1: "p" + "e" + "r" + "l" = "perl"
    Array 2: "perl"

## Discussion

We just need to join the elements of each array into a string. Then we compare the strings to see whether they are the same.

```perl
#!/usr/bin/env perl

use v5.36;

equal_list(["a", "bc"], ["ab", "c"]);
equal_list(["a", "b", "c"], ["a", "bc"]);
equal_list(["a", "bc"], ["a", "c", "b"]);
equal_list(["ab", "c", ""], ["", "a", "bc"]);
equal_list(["p", "e", "r", "l"], ["perl"]);

sub equal_list($arr1, $arr2) {
    say "Input: (\"" . join("\", \"", @$arr1) . "\"), (\"" . join("\", \"", @$arr2) . "\")";
    my $str1 = join("", @$arr1);
    my $str2 = join("", @$arr2);
    if($str1 eq $str2) {
        say "Output: true";
    } else {
        say "Output: false";
    }
}
```

## Task 2: List Division

> You are given a list and a non-negative integer.

> Write a script to divide the given list into given non-negative integer equal parts. Return -1 if the integer is more than the size of the list.

Example 1

    Input: @list = (1,2,3,4,5), $n = 2
    Output: ((1,2,3), (4,5))

    5 / 2 = 2 remainder 1.
    The extra element goes into the first chunk.

Example 2

    Input: @list = (1,2,3,4,5,6), $n = 3
    Output: ((1,2), (3,4), (5,6))

    6 / 3 = 2 remainder 0.

Example 3

    Input: @list = (1,2,3), $n = 2
    Output: ((1,2), (3))

Example 4

    Input: @list = (1,2,3,4,5,6,7,8,9,10), $n = 5
    Output: ((1,2), (3,4), (5,6), (7,8), (9,10))

Example 5

    Input: @list = (1,2,3), $n = 4
    Output: -1

Example 6

    Input: @list = (72,57,89,55,36,84,10,95,99,35), $n = 7;
    Output: ((72,57), (89,55), (36,84), (10), (95), (99), (35))

## Discussion

First we handle the case that `$n` is bigger than the amount of elements in the list. Then we calculate the amount of elements per part and the remainder for the division. We then run from `0` to `$n - 1`, calculating the correct sublist that we need to collect this time, considering whether we are still below the calculated remainder or not. If we are below that threshold, we collect the elements from index `$i * ($m + 1)`, with `$m` being the number of elements for each sublist, up to `($i+1) * ($m + 1) - 1` - right before the next sublist's beginning. After the threshold, this becomes a sublist starting at index `$i * $m + $r` until `($i+1) * $m + $r - 1`, So we calculate the sublists and add them to the result.

```perl
#!/usr/bin/env perl

use v5.36;

list_division([1,2,3,4,5], 2);
list_division([1,2,3,4,5,6], 3);
list_division([1,2,3], 2);
list_division([1,2,3,4,5,6,7,8,9,10], 5);
list_division([1,2,3], 4);
list_division([72,57,89,55,36,84,10,95,99,35], 7);

sub list_division($list, $n) {
    say "Input: (" . join(", ", @$list) . "), $n";
    my @tmp = @$list;
    if($n > scalar(@tmp)) {
       return say "Output: -1";
    }
    my $m = int( scalar(@tmp) / $n);  # how many elements we will see in each part
    my $r = scalar(@tmp) - ($m * $n); # how many elements to distribute extra
    my @result = ();
    foreach my $i (0..$n-1) {
        if($i < $r) {
            my @t = @tmp[ $i * ($m + 1).. ($i+1) * ($m + 1) - 1 ];
            push @result, [ @t ];
        } else {
            my @t = @tmp[ $i * $m + $r .. ($i+1) * $m + $r - 1];
            push @result, [ @t ];
        }
    }
    print "Output: (";
    foreach my $elem (@result) {
       print "(" . join(", ", @$elem) . "), ";
    }
    say "^H^H)";
}
```

***

If you have any suggestion then please do share with us **<perlweeklychallenge@yahoo.com>**.

| &nbsp; [**Advent Calendar 2026**](/blog/advent-calendar-2026) &nbsp; |
