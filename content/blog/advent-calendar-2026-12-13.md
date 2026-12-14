---
title: "Advent Calendar - December 13, 2026"
date: 2026-12-13T00:00:00+00:00
description: "Advent Calendar - December 13, 2026."
type: post
image: images/blog/2026-12-13.jpg
author: Abigail
tags: ["Perl"]
---

## [**Advent Calendar 2026**](/blog/advent-calendar-2026)
### | &nbsp; [**Day 12**](/blog/advent-calendar-2026-12-12) &nbsp; | &nbsp; **Day 13** &nbsp; | &nbsp; [**Day 14**](/blog/advent-calendar-2026-12-14) &nbsp; |
***

The gift is presented by `Robbie Hatley`. Today he is talking about his solution to [**The Weekly Challenge - 369**](/blog/perl-weekly-challenge-369). This is re-produced for `Advent Calendar 2026` from the original [**post**](https://hatley-software.blogspot.com/2026/04/robbie-hatleys-solutions-in-perl-for_16.html).

***

For those not familiar with **"The Weekly Challenge"**, it is a weekly programming puzzle with two parts, with a new pair of tasks each Monday. You can find it here: [**The Weekly Challenge**](https://theweeklychallenge.org)

The Weekly Challenge for the week of 2026-04-13 through 2026-04-19 is #369. The tasks for challenge #369 are as follows:

## Task 369-1: Valid Tag

> You are given a given a string caption for a video. Write a script to generate tag for the given string caption in three steps as mentioned below:

    1. Format as camelCase
       Starting with a lower-case letter and capitalising the first letter of each subsequent word.
       Merge all words in the caption into a single string starting with a #.

    2. Sanitise the String
       Strip out all characters that are not English letters (a-z or A-Z).

    3. Enforce Length
       If the resulting string exceeds 100 characters, truncate it so it is exactly 100 characters long.

Example #1:

    Input: $caption = "Cooking with 5 ingredients!"
    Output: "#cookingWithIngredients"

Example #2:

    Input: $caption = "the-last-of-the-mohicans"
    Output: "#thelastofthemohicans"

Example #3:

    Input: $caption = "  extra spaces here"
    Output: "#extraSpacesHere"

Example #4:

    Input: $caption = "iPhone 15 Pro Max Review"
    Output: "#iphoneProMaxReview"

Example #5:

    Input: $caption = "Ultimate 24-Hour Challenge: Living in a Smart
    Home controlled entirely by Artificial Intelligence and Voice
    Commands in the year 2026!"
    Output: "#ultimateHourChallengeLivingInASmartHomeControlledEntirelyByArtificialIntelligenceAndVoiceCommandsIn"

The answer given for **Example 2** by the `"theweeklychallenge.org"` web site seems wrong to me. However, let us not be hasty. If we construe **"largely-intact"** as being **"one hyphenated compound word"**, then it's one word. So I'll construe **"word characters"** as being `"[a-zA-Z-]"`, then strip-out the hyphens later, AFTER adjusting case.

```perl
use v5.36;
use utf8::all;

# Convert a string to a camel-case hashtag:
sub camel ( $x ) {
    # Remove leading and trailing non-word chars:
    $x =~ s/^[^a-zA-Z-]*(.+)[^a-zA-Z-]*$/$1/;
    # Split into (possibly-hyphenated) words:
    my @words = split /[^a-zA-Z-]+/, $x;
    # Remove all non-letter characters:
    s/[^a-zA-Z]//g for @words;
    # Convert all words to all-lower-case:
    s/^(.+)$/\L$1\E/ for @words;
    # UC first letter of all but first word:
    s/^(.)(.+)$/\u$1$2/ for @words[1..$#words];
    # Join words and tack '#' on left:
    my $out = '#'.join '', @words;
    # Force length <= 100:
    $out =~ s/^(.{1,100}).*$/$1/;
    # Return result:
    return $out;
}
```

## Task 369-2: Group Division

> You are given a string, group size and filler character. Write a script to divide the string into groups of given size. In the last group if the string doesn’t have enough characters remaining fill with the given filler character.

Example 1

    Input: $str = "RakuPerl", $size = 4, $filler = "*"
    Output: ("Raku", "Perl")

Example 2

    Input: $str = "Python", $size = 5, $filler = "0"
    Output: ("Pytho", "n0000")

Example 3

    Input: $str = "12345", $size = 3, $filler = "x"
    Output: ("123", "45x")

Example 4

    Input: $str = "HelloWorld", $size = 3, $filler = "_"
    Output: ("Hel", "loW", "orl", "d__")

Example 5

    Input: $str = "AI", $size = 5, $filler = "!"
    Output: "AI!!!"

**Chop** and **fill**. The replacement version of Perl's `"substr"` function will be very useful here.

```perl
use v5.36;
use utf8::all;

# Divide a given string into groups of a given size
# And right-fill final group with a given filler:
sub divide ( $str , $siz , $fil ) {
    my @groups = ();
    while ( length($str) > 0 ) {
        push @groups, substr($str, 0, $siz, '');
    }
    my $ll = length $groups[-1];
    if ($ll < $siz) {
        $groups[-1] .= $fil x ($siz - $ll);
    }
    return @groups;
}
```

That's it for **challenge 369**; see you on **challenge 370!**

***

If you have any suggestion then please do share with us **<perlweeklychallenge@yahoo.com>**.

| &nbsp; [**Advent Calendar 2026**](/blog/advent-calendar-2026) &nbsp; |
