---
title: "The Weekly Challenge - 404"
date: 2026-12-14T00:00:00+00:00
description: "The Weekly Challenge - 404"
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
### &nbsp;&nbsp;9. [TASK #1: Vowel Extractor](#TASK1)
### 10. [TASK #2: Total Distance](#TASK2)

## HEADLINES {#HEADLINES}
***
Welcome to the `Week #404` of `The Weekly Challenge`.

Welcome aboard, [**Ronald Schmidt**](https://github.com/ronaldws345) and thanks for your first contributions in [**Perl**](https://github.com/manwar/perlweeklychallenge-club/tree/master/challenge-402/ronaldws345/perl) and [**JavaScript**](https://github.com/manwar/perlweeklychallenge-club/tree/master/challenge-402/ronaldws345/javascript).

For second week in a row, guest contributions is higher than regular contributions. Two members, **Abigail** and **Roger Bell_West**, are the top contributors. Well done and keep it up.

For **Advent Calendar 2026**, I am going through past blog post in the year so far, the collection is priceless. So far, I got **20** blog posts for the calendar and still need **4** more, ideally from someone who never blogged before. I want to keep `one-member one-post` policy ideally. If I don't find any then I might relax this rule.

I hope and wish you are enjoying quality time with your loved ones. Make every minute worth it with your family in the festive season.

Below is my contributions to the `Week #403`.

### Task #1: Odd Letters

[**Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-403/mohammad-anwar/perl/ch-1.pl)
***
```perl
sub odd_letter_count($int) {
    my @words = qw(zero one two three four five six seven eight nine);
    my $text  = join '', map { $words[$_] } split //, $int;

    my %freq;
    $freq{$_}++ for split //, $text;

    return scalar grep { $_ % 2 == 1 } values %freq;
}
```

[**Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-403/mohammad-anwar/raku/ch-1.raku)
***
```raku
sub odd-letter-count($int) {
    my @words = <zero one two three four five six seven eight nine>;
    my $text  = ($int.comb.map({ @words[$_] })).join;

    my %freq;
    %freq{$_}++ for $text.comb;

    return +(%freq.values.grep(* % 2 == 1));
}
```

[**Python**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-403/mohammad-anwar/python/ch-1.py)
***
```python
def odd_letter_count(n: int) -> int:
    words = [
        "zero",
        "one",
        "two",
        "three",
        "four",
        "five",
        "six",
        "seven",
        "eight",
        "nine",
    ]
    text = "".join(words[int(ch)] for ch in str(n))

    freq: dict[str, int] = {}
    for ch in text:
        freq[ch] = freq.get(ch, 0) + 1

    return sum(1 for count in freq.values() if count % 2 == 1)
```

### Task #2: Balanced Numbers

[**Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-403/mohammad-anwar/perl/ch-2.pl)
***
```perl
sub balanced_number($num) {
    my @d = split //, $num;
    my ($even, $odd) = (0, 0);

    for my $i (0 .. $#d) {
        $i % 2 == 0 ? ($even += $d[$i]) : ($odd += $d[$i]);
    }

    return ($even == $odd)?("true"):("false");
}
```

[**Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-403/mohammad-anwar/raku/ch-2.raku)
***
```raku
sub balanced-number($num) {
    my @d = $num.comb;
    my ($even, $odd) = (0, 0);

    for 0 ..^ @d.elems -> $i {
        $i % 2 == 0 ?? ($even += @d[$i]) !! ($odd += @d[$i]);
    }

    return ($even == $odd) ?? "true" !! "false";
}
```

[**Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-403/mohammad-anwar/python/ch-2.py)
***
```python
def balanced_number(num: str) -> str:
    d    = list(num)
    even = 0
    odd  = 0

    for i in range(len(d)):
        if i % 2 == 0:
            even += int(d[i])
        else:
            odd += int(d[i])

    return "true" if even == odd else "false"
```

Thank you `Team PWC`, once again.

`Happy Hacking!!`
***

### Advent Calendar 2026
***

Contributions to the `Advent Calendar` so far by fellow members.

#### Day 1: [Thousand Seperator/Mountain Array](/blog/advent-calendar-2026-12-01) by `Jaldhar H. Vyas`.
#### Day 2: [Kolakoski Wins](/blog/advent-calendar-2026-12-02) by `Roger Bell_West`.
#### Day 3: [Stringed Max](/blog/advent-calendar-2026-12-03) by `Arne Sommer`.
#### Day 4: [Justified Order](/blog/advent-calendar-2026-12-04) by `Jorg Sommrey`.
#### Day 5: [Zeckendorf Representation/Find Celebrity](/blog/advent-calendar-2026-12-05) by `Lubos Kolouch`.
#### Day 6: [Echo Chamber](/blog/advent-calendar-2026-12-06) by `Bob Lied`.
#### Day 7: [I Don't Lie, Sheriff!](/blog/advent-calendar-2026-12-07) by `Matthias Muth`.
#### Day 8: [Weird encodings](/blog/advent-calendar-2026-12-08) by `Peter Campbell Smith`.
#### Day 9: [Are Post Alphabits a Token Breakfast Cereal?](/blog/advent-calendar-2026-12-09) by `Marc Perry`.
#### Day 10: [Count Prefixes/ Valid Times](/blog/advent-calendar-2026-12-10) by `Reinier Maliepaard`.
#### Day 11: [Odd Binary/Conflict Events](/blog/advent-calendar-2026-12-11) by `W. Luis Mochan`.
#### Day 12: [Make It Bigger/Small and Big Omega](/blog/advent-calendar-2026-12-12) by `Abigail`.
#### Day 13: [Valid Tag/Group Division](/blog/advent-calendar-2026-12-13) by `Robbie Hatley`.
#### Day 14: [Random Scrambles](/blog/advent-calendar-2026-12-14) by `David Ferrone`.
<br>

Last `5 weeks` mainstream contribution stats. Thank you `Team PWC`  for your support and encouragements.

| | | | |
| :---: | :---: | :---: | :---: |
|&nbsp;&nbsp;`Week`&nbsp;&nbsp;|&nbsp;&nbsp; `Perl` &nbsp;&nbsp;|&nbsp;&nbsp; `Raku` &nbsp;&nbsp; |&nbsp;&nbsp; `Blog` &nbsp;&nbsp; |
|&nbsp;&nbsp; `399` &nbsp;&nbsp;|&nbsp;&nbsp; 33 &nbsp;&nbsp;|&nbsp;&nbsp; 16 &nbsp;&nbsp;|&nbsp;&nbsp; 11 &nbsp;&nbsp;|
|&nbsp;&nbsp; `400` &nbsp;&nbsp;|&nbsp;&nbsp; 36 &nbsp;&nbsp;|&nbsp;&nbsp; 20 &nbsp;&nbsp;|&nbsp;&nbsp; 11 &nbsp;&nbsp;|
|&nbsp;&nbsp; `401` &nbsp;&nbsp;|&nbsp;&nbsp; 33 &nbsp;&nbsp;|&nbsp;&nbsp; 18 &nbsp;&nbsp;|&nbsp;&nbsp; 11 &nbsp;&nbsp;|
|&nbsp;&nbsp; `402` &nbsp;&nbsp;|&nbsp;&nbsp; 36 &nbsp;&nbsp;|&nbsp;&nbsp; 18 &nbsp;&nbsp;|&nbsp;&nbsp; 10 &nbsp;&nbsp;|
|&nbsp;&nbsp; `403` &nbsp;&nbsp;|&nbsp;&nbsp; 38 &nbsp;&nbsp;|&nbsp;&nbsp; 18 &nbsp;&nbsp;|&nbsp;&nbsp; 12 &nbsp;&nbsp;|
***

<br>

Last `5 weeks` guest contribution stats. Thank you each and every guest contributors for your time and efforts.

| | | | |
| :---: | :---: | :---: | :---: |
|&nbsp;&nbsp;`Week`&nbsp;&nbsp;|&nbsp;&nbsp; `Guests` &nbsp;&nbsp;|&nbsp;&nbsp; `Contributions` &nbsp;&nbsp; |&nbsp;&nbsp; `Languages` &nbsp;&nbsp; |
|&nbsp;&nbsp; `399` &nbsp;&nbsp;|&nbsp;&nbsp; 10 &nbsp;&nbsp;|&nbsp;&nbsp; 40 &nbsp;&nbsp;|&nbsp;&nbsp; 15 &nbsp;&nbsp;|
|&nbsp;&nbsp; `400` &nbsp;&nbsp;|&nbsp;&nbsp; 13 &nbsp;&nbsp;|&nbsp;&nbsp; 51 &nbsp;&nbsp;|&nbsp;&nbsp; 20 &nbsp;&nbsp;|
|&nbsp;&nbsp; `401` &nbsp;&nbsp;|&nbsp;&nbsp; 8 &nbsp;&nbsp;|&nbsp;&nbsp; 28 &nbsp;&nbsp;|&nbsp;&nbsp; 12 &nbsp;&nbsp;|
|&nbsp;&nbsp; `402` &nbsp;&nbsp;|&nbsp;&nbsp; 13 &nbsp;&nbsp;|&nbsp;&nbsp; 67 &nbsp;&nbsp;|&nbsp;&nbsp; 27 &nbsp;&nbsp;|
|&nbsp;&nbsp; `403` &nbsp;&nbsp;|&nbsp;&nbsp; 12 &nbsp;&nbsp;|&nbsp;&nbsp; 74 &nbsp;&nbsp;|&nbsp;&nbsp; 27 &nbsp;&nbsp;|
***

### TOP 10 Guest Languages
***

Do you see your favourite language in the `Top #10`? If not then why not contribute regularly and make it to the top.

     1. Python     (4786)
     2. Rust       (1273)
     3. C          (1094)
     4. Haskell    (981)
     5. Ruby       (979)
     6. Lua        (957)
     7. C++        (770)
     8. Go         (745)
     9. JavaScript (670)
    10. Postscript (541)

### Blogs with Creative Title
***

#### 1. [Oddly Balanced](https://raku-musings.com/oddly-balanced.html) by Arne Sommer.
#### 2. [Balanced Odds](https://github.sommrey.de/the-bears-den/2026/12/11/ch-403.html) by Jorg Sommrey.
#### 3. [Flipping Bits for Odds and Balances for Numbers](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-403/matthias-muth/README.md) by Matthias Muth.
#### 4. [And you could have a change of heart…](https://packy.dardan.com/b/16W) by Packy Anderson.
#### 5. [The Odd Balancer](https://blog.firedrake.org/archive/2026/12/The_Weekly_Challenge_403__The_Odd_Balancer.html) by Roger Bell_West.
#### 6. [Oddly balanced](https://dev.to/simongreennet/weekly-challenge-oddly-balanced-286a) by Simon Green.

### [GitHub](https://github.com/manwar/perlweeklychallenge-club) Repository Stats
***
#### 1. Commits: 52,440 (`+81`)
#### 2. Pull Requests: 15,076 (`+26`)
#### 3. Contributors: 281
#### 4. Fork: 353 (`+1`)
#### 5. Stars: 221

## SPONSOR {#SPONSOR}
***
With start of `Week #355`, we have a new sponsor `Marc Perry` until the end of year `2026`. Having said we are looking for more sponsors so that we can go back to weekly winner. If anyone interested please get in touch with us at `perlweeklychallenge@yahoo.com`. Thanks for your support in advance. You can find more informations [**here**](/sponsors).

## RECAP {#RECAP}
***
Quick recap of **[The Weekly Challenge - 403](/blog/recap-challenge-403)** by `Mohammad Sajid Anwar`.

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

**Ronald Schmidt**, an experienced **Perl** hacker joined **Team PWC**.

Please find out [**How to contribute?**](/blog/how-to-contribute), if you have any doubts.

Please try the excellent tool [**EZPWC**](https://github.com/saiftynet/EZPWC) created by respected member `Saif Ahmed` of **Team PWC**.

## GUESTS {#GUESTS}
***
Please check out the guest contributions for the [**Week #403**](/blog/guest-contribution/#403).

Please find [**past solutions**](/blog/guest-contribution) by respected **guests**. Please share your creative solutions in other languages.

## Task 1: Vowel Extractor {#TASK1}
##### **Submitted by:** [Mohammad Sajid Anwar](https://manwar.org)
***

You are given a string of lowercase English letters.

Write a script to filter out every vowel `(a, e, i, o, u)` while preserving the relative order of all remaining characters and return the resulting string, or an empty string if no non-vowel characters remain.

#### Example 1

    Input: $str = "algorithm"
    Output: "lgrthm"

    The vowels 'a' and 'o' are removed, leaving 'l', 'g', 'r', 't', 'h', 'm' in order.

#### Example 2

    Input: $str = "uoiea"
    Output: ""

    Every character in the input is one of the five vowels, so all characters are dropped.

#### Example 3

    Input: $str = "rhythms"
    Output: "rhythms"

#### Example 4

    Input: $str = "baaabaa"
    Output: "bb"

#### Example 5

    Input: $str = "z"
    Output: "z"

## Task 2: Total Distance {#TASK2}
##### **Submitted by:** [Mohammad Sajid Anwar](https://manwar.org)
***

You are given a string of lowercase English letters.

Write a script to compute the total distance a single pointer travels from `index 0` to type each character sequentially. At each step, the move cost is the absolute difference between the current position and the next character's position, assuming the keyboard layout `'qwertyuiopasdfghjklzxcvbnm'`.

#### Example 1

    Input: $str = "top"
    Output: 9

    't' (index 4) = | 0 - 4 | = 4
    'o' (index 8) = | 4 - 8 | = 4
    'p' (index 9) = | 9 - 8 | = 1
    Total distance = 4 + 5 + 1 = 9

#### Example 2

    Input: $str = "reed"
    Output: 14

    'r' (index 3)  = | 0 - 3  | = 3
    'e' (index 2)  = | 3 - 2  | = 1
    'e' (index 2)  = | 2 - 2  | = 0
    'd' (index 12) = | 2 - 12 | = 10
    Total distance = 3 + 1 + 0 + 10 = 14

#### Example 3

    Input: $str = "zap"
    Output: 29

    'z' (index 19) = | 0 - 19| = 19
    'a' (index 10) = |19 - 10| = 9
    'p' (index 9)  = |10 - 9 | = 1
    Total distance = 19 + 9 + 1 = 29

#### Example 4

    Input: $str = "qqq"
    Output: 0

    'q' (index 0). Each 'q' in "qqq" is already at index 0, giving costs |0 - 0| = 0 for each step.
    Total distance = 0 + 0 + 0 = 0

#### Example 5

    Input: $str = "wer"
    Output: 3

    'w' (index 1) = |0 - 1| = 1
    'e' (index 2) = |1 - 2| = 1
    'r' (index 3) = |2 - 3| = 1
    Total distance = 1 + 1 + 1 = 3

***
By submitting a response to the challenge you agree that your name or pseudonym, any photograph you supply and any other personal information contained in your submission may be published on this website and the associated mobile app. Last date to submit the solution `23:59 (UK Time) Sunday 20th December 2026`.
