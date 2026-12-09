---
title: "Advent Calendar - December 8, 2026"
date: 2026-12-08T00:00:00+00:00
description: "Advent Calendar - December 8, 2026."
type: post
image: images/blog/2026-12-08.jpg
author: Peter Campbell Smith
tags: ["Perl"]
---

## [**Advent Calendar 2026**](/blog/advent-calendar-2026)
### | &nbsp; [**Day 7**](/blog/advent-calendar-2026-12-07) &nbsp; | &nbsp; **Day 8** &nbsp; | &nbsp; [**Day 9**](/blog/advent-calendar-2026-12-09) &nbsp; |
***

The gift is presented by `Peter Campbell Smith`. Today he is talking about his solution to [**The Weekly Challenge - 364**](/blog/perl-weekly-challenge-364). This is re-produced for `Advent Calendar 2026` from the original [**post**](http://campbellsmiths.f9.co.uk:55503/challenge/364).

***

## Weird Encodings

### Task #1: Decrypt string

> You are given a string formed by digits and '#'. Write a script to map the given string to English lowercase characters following the given rules:

* Characters 'a' to 'i' are represented by '1' to '9' respectively.
* Characters 'j' to 'z' are represented by '10#' to '26#' respectively.

### Examples

Example 1

    Input: $str = "10#11#12"
    Output: "jkab"
    10# -> j
    11# -> k
    1   -> a
    2   -> b

Example 2

    Input: $str = "1326#"
    Output: "acz"
    1   -> a
    3   -> c
    26# -> z

Example 3

    Input: $str = "25#24#123"
    Output: "yxabc"
    25# -> y
    24# -> x
    1   -> a
    2   -> b
    3   -> c

Example 4

    Input: $str = "20#5"
    Output: "te"
    20# -> t
    5   -> e

Example 5

    Input: $str = "1910#26#"
    Output: "aijz"
    1   -> a
    9   -> i
    10# -> j
    26# -> z

### Analysis

This is easily done with two regexes. The `'e'` modifier - like `s|x|$y|e` - is slower than a fixed regex as it has to be parsed at run time each time it's encountered, but for a task like this I doubt that is significant.

Equally, I'd avoid using this if you're working for **MI5**, but I expect you knew that.

```perl
#!/usr/bin/perl

# Blog: http://ccgi.campbellsmiths.force9.co.uk/challenge

use v5.26;    # The Weekly Challenge - 2026-03-09
use utf8;     # Week 364 - task 1 - Decrypt string
use warnings; # Peter Campbell Smith
binmode STDOUT, ':utf8';
use Encode;

decrypt_string('10#11#12');
decrypt_string('1326#');
decrypt_string('25#24#123');
decrypt_string('20#5');
decrypt_string('1910#26#');

sub decrypt_string {

    my ($string, $base);

    # initialise
    $string = $_[0];
    say qq[\nInput:  '$string'];
    $base = ord('a') - 1;

    # apply rules
    $string =~ s|([12][0-9])#|chr($base + $1)|ge;
    $string =~ s|([1-9])|chr($base + $1)|ge;

    say qq[Output: '$string'];
}
```

### Output from script

```bash
Input:  '10#11#12'
Output: 'jkab'

Input:  '1326#'
Output: 'acz'

Input:  '25#24#123'
Output: 'yxabc'

Input:  '20#5'
Output: 'te'

Input:  '1910#26#'
Output: 'aijz'
```

### Task #2: Goal parser

> You are given a string, $str. Write a script to interpret the given string using Goal Parser. The Goal Parser interprets “G” as the string “G”, “()” as the string “o”, and “(al)” as the string “al”. The interpreted strings are then concatenated in the original order.

### Examples

Example 1

    Input: $str = "G()(al)"
    Output: "Goal"
    G    -> "G"
    ()   -> "o"
    (al) -> "al"

Example 2

    Input: $str = "G()()()()(al)"
    Output: "Gooooal"
    G       -> "G"
    four () -> "oooo"
    (al)    -> "al"

Example 3

    Input: $str = "(al)G(al)()()"
    Output: "alGaloo"
    (al) -> "al"
    G    -> "G"
    (al) -> "al"
    ()   -> "o"
    ()   -> "o"

Example 4

    Input: $str = "()G()G"
    Output: "oGoG"
    () -> "o"
    G  -> "G"
    () -> "o"
    G  -> "G"

Example 5

    Input: $str = "(al)(al)G()()"
    Output: "alalGoo"
    (al) -> "al"
    (al) -> "al"
    G    -> "G"
    ()   -> "o"
    ()   -> "o"

### Analysis

This is even simpler than **task 1** in that no executed `s|||` is required.

I'm struggling to think of a use case for this!

```perl
#!/usr/bin/perl

# Blog: http://ccgi.campbellsmiths.force9.co.uk/challenge

use v5.26;    # The Weekly Challenge - 2026-03-09
use utf8;     # Week 364 - task 2 - Goal parser
use warnings; # Peter Campbell Smith
binmode STDOUT, ':utf8';
use Encode;

goal_parser('G()(al)');
goal_parser('G()()()()(al)');
goal_parser('(al)G(al)()()');
goal_parser('()G()G');
goal_parser('al)(al)G()()');

sub goal_parser {

    my ($string, $base);

    # initialise
    $string = $_[0];
    say qq[\nInput:  '$string'];
    $base = ord('a') - 1;

    # apply rules
    $string =~ s|\(\)|o|g;
    $string =~ s|[\(\)]||g;

    say qq[Output: '$string'];
}
```

### Output from script

```bash
Input:  'G()(al)'
Output: 'Goal'

Input:  'G()()()()(al)'
Output: 'Gooooal'

Input:  '(al)G(al)()()'
Output: 'alGaloo'

Input:  '()G()G'
Output: 'oGoG'

Input:  'al)(al)G()()'
Output: 'alalGoo'
```

***

If you have any suggestion then please do share with us **<perlweeklychallenge@yahoo.com>**.

| &nbsp; [**Advent Calendar 2026**](/blog/advent-calendar-2026) &nbsp; |
