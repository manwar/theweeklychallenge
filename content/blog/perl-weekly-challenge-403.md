---
title: "The Weekly Challenge - 403"
date: 2026-12-07T00:00:00+00:00
description: "The Weekly Challenge - 403"
type: post
author: Mohammad Sajid Anwar
tags: ["Perl", "Raku", "Challenge"]
---

## TABLE OF CONTENTS
***

### &nbsp;&nbsp;1. [HEADLINES](#HEADLINES)
### &nbsp;&nbsp;2. [SPONSOR](#SPONSOR)
### &nbsp;&nbsp;3. [RECAP](#RECAP)
### &nbsp;&nbsp;4. [PERL REVIEW](#PERLREVIEW)
### &nbsp;&nbsp;5. [RAKU REVIEW](#RAKUREVIEW)
### &nbsp;&nbsp;6. [CHART](#CHART)
### &nbsp;&nbsp;7. [NEW MEMBERS](#NEWMEMBERS)
### &nbsp;&nbsp;8. [GUESTS](#GUESTS)
### &nbsp;&nbsp;9. [TASK #1: Odd Letters](#TASK1)
### 10. [TASK #2: Balanced Number](#TASK2)

## HEADLINES {#HEADLINES}
***
Welcome to the `Week #403` of `The Weekly Challenge`.

Welcome aboard, **Kaito**, and thanks for your first contributions in [**Perl**](https://github.com/manwar/perlweeklychallenge-club/tree/master/challenge-402/kaito).

Today is the first **Monday** of the month and time to declare the next champion. With great pride, I announce **Abigail** as the next **"Champion of the Month"**. He was last declared champion in **June 2021**. He is currently **rank #38** in the **Team Leaders** board and **rank #2** in the **Guest Leaders** board.

Once again, guest contributions (**66**) overpowered regular contributions (**63**). It doesn't happen often though. So many congratulation to all guest contributors.

As the year **2026** is close to end, I am looking for sponsor for the next year **2027**. The bare minimum we are looking for is monthly prize sponsor of **USD 50** for one whole year. The total amount around, **12x50 = USD 600 plus USD 60** transfer fee approximately. I would like to take this opportunity to thank the current sponsor and a very good friend of mine, **Marc Perry**.

Below is my contributions to the `Week #402`.

### [Task #1 - Perl]: [source code](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-402/mohammad-anwar/perl/ch-1.pl)
***
```perl
sub letter_only_hex($expr) {
    my $hex = uc sprintf '%x', $expr;
    return "" if $hex =~ /[2-9]/;
    $hex =~ tr/01/OI/;
    return $hex;
}
```

### [Task #2 - Perl]: [source code](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-402/mohammad-anwar/perl/ch-2.pl)
***
```perl
sub rotate_string($str, @directions) {
    my $len = length $str;
    return $str if $len == 0;

    my $net_left = 0;
    for my $op (@directions) {
        my ($dir, $amt) = @$op;
        $net_left += ($dir == 0) ? $amt : -$amt;
    }

    my $shift = $net_left % $len;
    return substr($str, $shift) . substr($str, 0, $shift);
}
```

### [Task #1 - Raku]: [source code](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-402/mohammad-anwar/raku/ch-1.raku)
***
```raku
sub letter-only-hex(Str $expr --> Str) {
    my $hex = $expr.Int.base(16).uc;
    return "" if $hex ~~ /<[2..9]>/;
    $hex ~~ tr/01/OI/;
    return $hex;
}
```

### [Task #2 - Raku]: [source code](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-402/mohammad-anwar/raku/ch-2.raku)
***
```raku
sub rotate-string(Str $str, **@directions --> Str) {
    my $len = $str.chars;
    return $str if $len == 0;

    my $net-left = 0;
    for @directions -> ($dir, $amt) {
        $net-left += $dir == 0 ?? $amt !! -$amt;
    }

    my $shift = $net-left % $len;
    return $str.substr($shift) ~ $str.substr(0, $shift);
}
```

### [Task #1 - Python]: [source code](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-402/mohammad-anwar/python/ch-1.py)
***
```python
def letter_only_hex(expr: str) -> str:
    hex_str = f"{int(expr):X}"
    if any(ch in "23456789" for ch in hex_str):
        return ""
    return hex_str.translate(str.maketrans({"0": "O", "1": "I"}))
```

### [Task #2 - Python]: [source code](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-402/mohammad-anwar/python/ch-2.py)
***
```python
def rotate_string(s: str, *directions: list[int]) -> str:
    length = len(s)
    if length == 0:
        return s

    net_left = 0
    for dir_, amt in directions:
        net_left += amt if dir_ == 0 else -amt

    shift = net_left % length
    return s[shift:] + s[:shift]
```

Thank you `Team PWC`, once again.

`Happy Hacking!!`
***

<br>

### Advent Calendar 2026
***

Contributions to the `Advent Calendar` so far by fellow members.

<br>

#### Day 1: [Thousand Seperator/Mountain Array](/blog/advent-calendar-2026-12-01) by `Jaldhar H. Vyas`.
#### Day 2: [Kolakoski Wins](/blog/advent-calendar-2026-12-02) by `Roger Bell_West`.
#### Day 3: [Stringed Max](/blog/advent-calendar-2026-12-03) by `Arne Sommer`.
#### Day 4: [Justified Order](/blog/advent-calendar-2026-12-04) by `Jorg Sommrey`.
#### Day 5: [Zeckendorf Representation/Find Celebrity](/blog/advent-calendar-2026-12-05) by `Lubos Kolouch`.
#### Day 6: [Echo Chamber](/blog/advent-calendar-2026-12-06) by `Bob Lied`.
#### Day 7: [I Don't Lie, Sheriff!](/blog/advent-calendar-2026-12-07) by `Matthias Muth`.

<br>

Last `5 weeks` mainstream contribution stats. Thank you `Team PWC`  for your support and encouragements.

| | | | |
| :---: | :---: | :---: | :---: |
|&nbsp;&nbsp;`Week`&nbsp;&nbsp;|&nbsp;&nbsp; `Perl` &nbsp;&nbsp;|&nbsp;&nbsp; `Raku` &nbsp;&nbsp; |&nbsp;&nbsp; `Blog` &nbsp;&nbsp; |
|&nbsp;&nbsp; `398` &nbsp;&nbsp;|&nbsp;&nbsp; 44 &nbsp;&nbsp;|&nbsp;&nbsp; 22 &nbsp;&nbsp;|&nbsp;&nbsp; 16 &nbsp;&nbsp;|
|&nbsp;&nbsp; `399` &nbsp;&nbsp;|&nbsp;&nbsp; 33 &nbsp;&nbsp;|&nbsp;&nbsp; 16 &nbsp;&nbsp;|&nbsp;&nbsp; 11 &nbsp;&nbsp;|
|&nbsp;&nbsp; `400` &nbsp;&nbsp;|&nbsp;&nbsp; 36 &nbsp;&nbsp;|&nbsp;&nbsp; 20 &nbsp;&nbsp;|&nbsp;&nbsp; 11 &nbsp;&nbsp;|
|&nbsp;&nbsp; `401` &nbsp;&nbsp;|&nbsp;&nbsp; 32 &nbsp;&nbsp;|&nbsp;&nbsp; 17 &nbsp;&nbsp;|&nbsp;&nbsp; 11 &nbsp;&nbsp;|
|&nbsp;&nbsp; `402` &nbsp;&nbsp;|&nbsp;&nbsp; 35 &nbsp;&nbsp;|&nbsp;&nbsp; 18 &nbsp;&nbsp;|&nbsp;&nbsp; 10 &nbsp;&nbsp;|
***

<br>

Last `5 weeks` guest contribution stats. Thank you each and every guest contributors for your time and efforts.

| | | | |
| :---: | :---: | :---: | :---: |
|&nbsp;&nbsp;`Week`&nbsp;&nbsp;|&nbsp;&nbsp; `Guests` &nbsp;&nbsp;|&nbsp;&nbsp; `Contributions` &nbsp;&nbsp; |&nbsp;&nbsp; `Languages` &nbsp;&nbsp; |
|&nbsp;&nbsp; `398` &nbsp;&nbsp;|&nbsp;&nbsp; 15 &nbsp;&nbsp;|&nbsp;&nbsp; 82 &nbsp;&nbsp;|&nbsp;&nbsp; 27 &nbsp;&nbsp;|
|&nbsp;&nbsp; `399` &nbsp;&nbsp;|&nbsp;&nbsp; 10 &nbsp;&nbsp;|&nbsp;&nbsp; 40 &nbsp;&nbsp;|&nbsp;&nbsp; 15 &nbsp;&nbsp;|
|&nbsp;&nbsp; `400` &nbsp;&nbsp;|&nbsp;&nbsp; 13 &nbsp;&nbsp;|&nbsp;&nbsp; 51 &nbsp;&nbsp;|&nbsp;&nbsp; 20 &nbsp;&nbsp;|
|&nbsp;&nbsp; `401` &nbsp;&nbsp;|&nbsp;&nbsp; 7 &nbsp;&nbsp;|&nbsp;&nbsp; 26 &nbsp;&nbsp;|&nbsp;&nbsp; 12 &nbsp;&nbsp;|
|&nbsp;&nbsp; `402` &nbsp;&nbsp;|&nbsp;&nbsp; 12 &nbsp;&nbsp;|&nbsp;&nbsp; 66 &nbsp;&nbsp;|&nbsp;&nbsp; 27 &nbsp;&nbsp;|
***

### TOP 10 Guest Languages
***

Do you see your favourite language in the `Top #10`? If not then why not contribute regularly and make it to the top.

     1. Python     (4772)
     2. Rust       (1270)
     3. C          (1090)
     4. Haskell    (981)
     5. Ruby       (975)
     6. Lua        (953)
     7. C++        (769)
     8. Go         (743)
     9. JavaScript (667)
    10. Postscript (539)

### Blogs with Creative Title
***

#### 1. [Hexular Rotations](https://raku-musings.com/hexular-rotations.html) by Arne Sommer.
#### 2. [Hexenringe](https://github.sommrey.de/the-bears-den/2026/12/04/ch-402.html) by Jorg Sommrey.
#### 3. [IO in Hex and Strings in Circles](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-402/matthias-muth/README.md) by Matthias Muth.
#### 4. [Where it stops, nobody knows!](https://packy.dardan.com/b/15H) by Packy Anderson.
#### 5. [Circular Hexes](https://blog.firedrake.org/archive/2026/12/The_Weekly_Challenge_402__Circular_Hexes.html) by Roger Bell_West.
#### 6. [Rotating the hex](https://dev.to/simongreennet/weekly-challenge-rotating-the-hex-2f67) by Simon Green.

### [GitHub](https://github.com/manwar/perlweeklychallenge-club) Repository Stats
***
#### 1. Commits: 52,359 (`+91`)
#### 2. Pull Requests: 15,050 (`+33`)
#### 3. Contributors: 281
#### 4. Fork: 352
#### 5. Stars: 221

## SPONSOR {#SPONSOR}
***
With start of `Week #355`, we have a new sponsor `Marc Perry` until the end of year `2026`. Having said we are looking for more sponsors so that we can go back to weekly winner. If anyone interested please get in touch with us at `perlweeklychallenge@yahoo.com`. Thanks for your support in advance. You can find more informations [**here**](/sponsors).

## RECAP {#RECAP}
***
Quick recap of **[The Weekly Challenge - 402](/blog/recap-challenge-402)** by `Mohammad Sajid Anwar`.

## PERL REVIEW {#PERLREVIEW}
***
If you missed any past reviews then please check out the [**collection**](/p5-reviews).

## RAKU REVIEW {#RAKUREVIEW}
***
If you missed any past reviews then please check out the [**collection**](/p6-reviews).

## CHART {#CHART}
***
Please take a look at the [**charts**](/chart) showing interesting data.

I would like to `THANK` every member of the team for their valuable suggestions. Please do share your experience with us.

## NEW MEMBERS {#NEWMEMBERS}
***

**Kaito**, an experienced **Perl** hacker joined **Team PWC**.

Please find out [**How to contribute?**](/blog/how-to-contribute), if you have any doubts.

Please try the excellent tool [**EZPWC**](https://github.com/saiftynet/EZPWC) created by respected member `Saif Ahmed` of **Team PWC**.

## GUESTS {#GUESTS}
***
Please check out the guest contributions for the [**Week #402**](/blog/guest-contribution/#402).

Please find [**past solutions**](/blog/guest-contribution) by respected **guests**. Please share your creative solutions in other languages.

## Task 1: Odd Letters {#TASK1}
##### **Submitted by:** [Mohammad Sajid Anwar](https://manwar.org)
***

You are given a positive integer.

Write a script to convert each digit in the given integer into its equivalent lowercase English word ('zero' to 'nine') and return count of letters that appear odd number of times.

#### Example 1

    Input: $int = 5
    Output: 4

    Word: "five"
    Each letter (f,i,v,e) appears once, 4 odds.

#### Example 2

    Input: $int = 33
    Output: 0

    Word: "threethree"
    t,t,r: 2 times
    e: 4 times

    None odd times.

#### Example 3

    Input: $int = 12
    Output: 4

    Word: "onetwo"
    o: 2 times
    n,e,t,w: 1 time

    4 odds.

#### Example 4

    Input: $int = 204
    Output: 7

    Word: "twozerofour"

    o: 3 times
    r: 2 times
    t,w,z,e,f,u: 1 time

#### Example 5

    Input: $int = 123
    Output: 5

    Word: "onetwothree"

    o,t: 2 times
    e: 3 times
    n,w,h,r: 1 time

## Task 2: Balanced Number {#TASK2}
##### **Submitted by:** [Mohammad Sajid Anwar](https://manwar.org)
***

You are given a string containing only digits.

Write a script to find out if the given number is balanced. A string of digits is balanced if the sum of the digits at even indices is equal to the sum of digits at odd indices.

#### Example 1

    Input: $num = "11"
    Output: true

    Odd: 1
    Even: 1

#### Example 2

    Input: $num = "4202"
    Output: true

    Odd:  4,0 => 4 + 0 => 4
    Even: 2,2 => 2 + 2 => 4

#### Example 3

    Input: $num = "25"
    Output: false

#### Example 4

    Input: $num = "937186"
    Output: false

    Odd: 9,7,8 => 9 + 7 + 8 => 24
    Even: 3,1,6 => 3 + 1 + 6 => 10

#### Example 5

    Input: $num = "998877"
    Output: true

***
By submitting a response to the challenge you agree that your name or pseudonym, any photograph you supply and any other personal information contained in your submission may be published on this website and the associated mobile app. Last date to submit the solution `23:59 (UK Time) Sunday 13th December 2026`.
