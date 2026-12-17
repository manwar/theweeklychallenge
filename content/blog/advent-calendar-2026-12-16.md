---
title: "Advent Calendar - December 16, 2026"
date: 2026-12-16T00:00:00+00:00
description: "Advent Calendar - December 16, 2026."
type: post
image: images/blog/2026-12-16.jpg
author: Ali Moradi
tags: ["Perl"]
---

## [**Advent Calendar 2026**](/blog/advent-calendar-2026)
### | &nbsp; [**Day 15**](/blog/advent-calendar-2026-12-15) &nbsp; | &nbsp; **Day 16** &nbsp; | &nbsp; [**Day 17**](/blog/advent-calendar-2026-12-17) &nbsp; |
***

The gift is presented by `Ali Moradi`. Today he is talking about his solution to [**The Weekly Challenge - 372**](/blog/perl-weekly-challenge-372). This is re-produced for `Advent Calendar 2026` from the original [**post**](https://deadmarshal.blogspot.com/2026/07/twc372.html).

***

## TWC372

[**Challenge Link**](https://theweeklychallenge.org/blog/perl-weekly-challenge-372)

## Task1: Rearrange Spaces

We rearrange the spaces per the given instructions:

```perl
#!/usr/bin/env perl
use strict;
use warnings;
use Test::More tests => 5;

sub rearrange_spaces{
  my $c = $_[0] =~ tr/ //;
  my @words = split ' ',$_[0];
  my $width = @words > 1 ? int($c / $#words) : 0;
  my $rest = @words > 1 ? $c % $#words : $c;
  join(' ' x $width,@words) . ' ' x $rest
}

is rearrange_spaces('  challenge  '),'challenge    ','Example 1';
is rearrange_spaces('coding  is  fun'),'coding  is  fun','Example 2';
is rearrange_spaces('a b c  d'),'a b c d ','Example 3';
is rearrange_spaces('  team      pwc  '),
  'team          pwc','Example 4';
is rearrange_spaces('   the  weekly  challenge  '),
  'the    weekly    challenge ','Example 5';
```

## Task2: Largest Substring

We find the largest substring in-between two equal characters:

```perl
#!/usr/bin/env perl
use strict;
use warnings;
use Test::More tests => 5;

sub largest_string{
  my $l = 0;
  $l < length $2 and $l = length $2 while $_[0] =~ /(.)(?=(.*)\1)/g;
  $l
}

is largest_string('aaaaa'),3,'Example 1';
is largest_string('abcdeba'),5,'Example 2';
is largest_string('abbc'),0,'Example 3';
is largest_string('abcaacbc'),4,'Example 4';
is largest_string('laptop'),2,'Example 5';
```

***

If you have any suggestion then please do share with us **<perlweeklychallenge@yahoo.com>**.

| &nbsp; [**Advent Calendar 2026**](/blog/advent-calendar-2026) &nbsp; |
