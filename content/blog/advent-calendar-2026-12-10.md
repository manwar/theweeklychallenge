---
title: "Advent Calendar - December 10, 2026"
date: 2026-12-10T00:00:00+00:00
description: "Advent Calendar - December 10, 2026."
type: post
image: images/blog/2026-12-10.jpg
author: Reinier Maliepaard
tags: ["Perl"]
---

## [**Advent Calendar 2026**](/blog/advent-calendar-2026)
### | &nbsp; [**Day 9**](/blog/advent-calendar-2026-12-09) &nbsp; | &nbsp; **Day 10** &nbsp; | &nbsp; [**Day 11**](/blog/advent-calendar-2026-12-11) &nbsp; |
***

The gift is presented by `Reinier Maliepaard`. Today he is talking about his solution to [**The Weekly Challenge - 366**](/blog/perl-weekly-challenge-366). This is re-produced for `Advent Calendar 2026` from the original [**post 1**](https://reiniermaliepaard.nl/pwc/index.php?id=pwc366-1) and [**post 2**](https://reiniermaliepaard.nl/pwc/index.php?id=pwc366-2).

***

## TASK #1: Count Prefixes

> You are given an array of words and a string (contains only lowercase English letters).

> Write a script to return the number of words in the given array that are a prefix of the given string.

```perl
#!/usr/bin/perl
use strict;
use warnings;

sub count_prefixes {
    my ($arr, $str) = @_;
    my $count = 0;

    # Store a computed value in a variable so you don’t recompute it
    # For large arrays (e.g. 100k+ elements, tight loops),
    # you may get measurable speed improvements.

    for my $prefix (@$arr) {
        # empty string is technically a prefix
        # the next line not necessary:
        # next if $prefix eq '';

        my $len = length($prefix);
        # a longer string can never be a prefix:
        next if $len > length($str);

        $count++ if $prefix eq substr($str, 0, $len);
    }

    return $count;
}

# Tests

my @arr;
my $str;

# Example 1
@arr = ("a", "ap", "app", "apple", "banana");
$str = "apple";
printf "%d\n", count_prefixes(\@arr, $str); # Output: 4

# Example 2
@arr = ("cat", "dog", "fish");
$str = "bird";
printf "%d\n", count_prefixes(\@arr, $str); # Output:  0

# Example 3
@arr = ("hello", "he", "hell", "heaven", "he");
$str = "hello";
printf "%d\n", count_prefixes(\@arr, $str); # Output: 4

# Example 4
@arr = ("", "code", "coding", "cod");
$str = "coding";
printf "%d\n", count_prefixes(\@arr, $str); # Output: 3

# Example 5
@arr = ("p", "pr", "pro", "prog", "progr", "progra", "program");
$str = "program";
printf "%d\n", count_prefixes(\@arr, $str); # Output: 7
```

## TASK #2: Valid Times

> You are given a time in the form ‘HH:MM’. The earliest possible time is ‘00:00’ and the latest possible time is ‘23:59’. In the string time, the digits represented by the ‘?’ symbol are unknown, and must be replaced with a digit from 0 to 9.

> Write a script to return the count different ways we can make it a valid time.

```perl
#!/usr/bin/perl
use strict;
use warnings;

# For this Challenge, I choose for combining C-style thinking with Perl-style
# expressiveness - and that’s a powerful mix.
#
# The C-style approach brings structure and clarity. By writing explicit cases
# with simple, top-down logic with its if-else blocks, code closely mirrors the
# problem: each condition is visible, understandable, and easy to verify.
# This makes debugging straightforward and builds confidence that all edge cases
# are handled. This style is reassuring because nothing feels “hidden” or magical.
#
# At the same time, I use Perl’s postfix if, which adds elegance and conciseness.
# Instead of wrapping everything in blocks, you can write clear one-liners like
# return 10 if ...;. This reduces visual clutter and keeps the focus on the logic
# itself. It’s a perfect example of Perl helping you say more with less - without
# sacrificing readability.
#
# Another point is the use of helper functions like count_hours and count_minutes.
# This separation keeps each piece small, focused, and easy to test. It also makes
# the main function (count_times) beautifully simple: it reads almost like plain English.

# Implementation

sub count_minutes {
    my ($M) = @_;

    return 1  if($M =~ /^[0-5][0-9]$/); # fully specified
    return 10 if($M =~ /^[0-5]\?$/); # d?
    return 6  if($M =~ /^\?[0-9]$/); # ?d
    return 60 if($M eq "??"); # ??
    return 0;
}

sub count_hours {
    my ($H) = @_;

    return 1  if($H =~ /^(?:[01][0-9]|2[0-3])$/); # fully specified
    return 24 if($H eq "??"); # ??
    return 10 if($H =~ /^[0-1]\?$/); # d?
    return 4  if($H =~ /^[2]\?$/); # d?
    return 2  if($H =~ /^\?[4-9]$/); # ?d
    return 3  if($H =~ /^\?[0-3]$/); # ?d
    return 0;
}

sub count_times {
    my ($time) = @_;
    # separate hours and minutes
    my ($H, $M) = split /:/, $time;

    return (count_hours($H) * count_minutes($M) );
}


# Tests

# Testcases Challenge 366

printf "%d\n", count_times('?2:34'); # 3
printf "%d\n", count_times('?4:?0'); # 12
printf "%d\n", count_times('??:??'); # 1440
printf "%d\n", count_times('?3:45'); # 3
printf "%d\n", count_times('2?:15'); # 4

# Testcases Niels van Dijke

printf "%d\n", count_times('00:00'); # 1
printf "%d\n", count_times('00:0?'); # 10
printf "%d\n", count_times('00:?0'); # 6
printf "%d\n", count_times('00:??'); # 6 * 10

printf "%d\n", count_times('0?:00'); # 10
printf "%d\n", count_times('0?:0?'); # 10 * 10
printf "%d\n", count_times('0?:?0'); # 10 * 6
printf "%d\n", count_times('0?:??'); # 10 * 6 * 10

printf "%d\n", count_times('1?:00'); # 10
printf "%d\n", count_times('1?:0?'); # 10 * 10
printf "%d\n", count_times('1?:?0'); # 10 * 6
printf "%d\n", count_times('1?:??'); # 10 * 6 * 10

printf "%d\n", count_times('2?:00'); # 4
printf "%d\n", count_times('2?:0?'); # 4 * 10
printf "%d\n", count_times('2?:?0'); # 4 * 6
printf "%d\n", count_times('2?:??'); # 4 * 6 * 10

printf "%d\n", count_times('?0:00'); # 3
printf "%d\n", count_times('?0:0?'); # 3 * 10
printf "%d\n", count_times('?0:?0'); # 3 * 6
printf "%d\n", count_times('?0:??'); # 3 * 6 * 10

printf "%d\n", count_times('??:00'); # 24
printf "%d\n", count_times('??:0?'); # 24 * 10
printf "%d\n", count_times('??:?0'); # 24 * 6
printf "%d\n", count_times('??:??'); # 24
```

***

If you have any suggestion then please do share with us **<perlweeklychallenge@yahoo.com>**.

| &nbsp; [**Advent Calendar 2026**](/blog/advent-calendar-2026) &nbsp; |
