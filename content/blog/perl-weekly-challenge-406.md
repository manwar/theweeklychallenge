---
title: "The Weekly Challenge - 406"
date: 2026-12-28T00:00:00+00:00
description: "The Weekly Challenge - 406"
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
### &nbsp;&nbsp;9. [TASK #1: Abbreviation Magic](#TASK1)
### 10. [TASK #2: Equal Score](#TASK2)

## HEADLINES {#HEADLINES}
***
Welcome to the `Week #406` of `The Weekly Challenge`.

Finally, we reached the last week of year **2026**. The year was really tough both personally and professionally. I am so lucky to have such a strong supportive team. Thank you for your kind messages.

I have shared the report of the year **2026** as the last day post for the [**Advent Calendar 2026**](/blog/advent-calendar-2026-12-25).

Last week saw, a change in ranking in guest contributions. **Ruby** moved up a rank **#4** by pushing **Haskell** down. It is still a close battle, though.

### Task #1: Vowel Extractor

[**Perl: Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-405/mohammad-anwar/perl/ch-1.pl)
***
```perl
sub one_edit($s, $t) {
    my ($ls, $lt) = (length $s, length $t);
    return "false" if abs($ls - $lt) > 1;

    my ($i, $j, $edits) = (0, 0, 0);
    while ($i < $ls && $j < $lt) {
        if (substr($s, $i, 1) eq substr($t, $j, 1)) {
            $i++; $j++;
        } else {
            return "false" if ++$edits > 1;
            $i++ if $ls >= $lt; # delete or replace
            $j++ if $lt >= $ls; # insert or replace
        }
    }

    $edits += ($ls - $i) + ($lt - $j);
    return $edits == 1 ? "true" : "false";
}
```

[**Raku: Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-405/mohammad-anwar/raku/ch-1.raku)
***
```raku
sub one-edit($s, $t) {
    my ($ls, $lt) = ($s.chars, $t.chars);
    return "false" if abs($ls - $lt) > 1;

    my ($i, $j, $edits) = (0, 0, 0);
    while $i < $ls && $j < $lt {
        if $s.substr($i, 1) eq $t.substr($j, 1) {
            $i++; $j++;
        } else {
            return "false" if ++$edits > 1;
            $i++ if $ls >= $lt; # delete or replace
            $j++ if $lt >= $ls; # insert or replace
        }
    }

    $edits += ($ls - $i) + ($lt - $j);
    return $edits == 1 ?? "true" !! "false";
}
```

[**Python: Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-405/mohammad-anwar/python/ch-1.py)
***
```python
def one_edit(s: str, t: str) -> str:
    ls, lt = len(s), len(t)
    if abs(ls - lt) > 1:
        return "false"

    i = j = edits = 0
    while i < ls and j < lt:
        if s[i] == t[j]:
            i += 1
            j += 1
        else:
            edits += 1
            if edits > 1:
                return "false"
            if ls >= lt:
                i += 1
            if lt >= ls:
                j += 1

    edits += (ls - i) + (lt - j)
    return "true" if edits == 1 else "false"
```

### Task #2: Total Distance

[**Perl: Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-405/mohammad-anwar/perl/ch-2.pl)
***
```perl
sub uniform_substrings($str) {
    my $total = 0;
    while ($str =~ /(.)\1*/g) {
        my $k   = length($&);
        $total += $k * ($k + 1) / 2;
    }
    return $total;
}
```

[**Raku: Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-405/mohammad-anwar/raku/ch-2.raku)
***
```raku
sub uniform-substrings($str) {
    my $total = 0;
    for $str.match(/(.) $0*/, :g) -> $m {
        my $k   = $m.chars;
        $total += $k * ($k + 1) / 2;
    }
    return $total;
}
```

[**Python: Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-405/mohammad-anwar/python/ch-2.py)
***
```python
def uniform_substrings(s: str) -> int:
    total = 0
    for m in re.finditer(r"(.)\1*", s):
        k = len(m.group(0))
        total += k * (k + 1) // 2
    return total
```

Thank you `Team PWC`, once again.

`Happy Hacking!!`
***

### Advent Calendar 2026
***

Contributions to the `Advent Calendar 2026`.

#### Day 1: [Thousand Seperator / Mountain Array](/blog/advent-calendar-2026-12-01) by `Jaldhar H. Vyas`.
#### Day 2: [Kolakoski Wins](/blog/advent-calendar-2026-12-02) by `Roger Bell_West`.
#### Day 3: [Stringed Max](/blog/advent-calendar-2026-12-03) by `Arne Sommer`.
#### Day 4: [Justified Order](/blog/advent-calendar-2026-12-04) by `Jorg Sommrey`.
#### Day 5: [Zeckendorf Representation / Find Celebrity](/blog/advent-calendar-2026-12-05) by `Lubos Kolouch`.
#### Day 6: [Echo Chamber](/blog/advent-calendar-2026-12-06) by `Bob Lied`.
#### Day 7: [I Don't Lie, Sheriff!](/blog/advent-calendar-2026-12-07) by `Matthias Muth`.
#### Day 8: [Weird encodings](/blog/advent-calendar-2026-12-08) by `Peter Campbell Smith`.
#### Day 9: [Are Post Alphabits a Token Breakfast Cereal?](/blog/advent-calendar-2026-12-09) by `Marc Perry`.
#### Day 10: [Count Prefixes / Valid Times](/blog/advent-calendar-2026-12-10) by `Reinier Maliepaard`.
#### Day 11: [Odd Binary / Conflict Events](/blog/advent-calendar-2026-12-11) by `W. Luis Mochan`.
#### Day 12: [Make It Bigger / Small and Big Omega](/blog/advent-calendar-2026-12-12) by `Abigail`.
#### Day 13: [Valid Tag / Group Division](/blog/advent-calendar-2026-12-13) by `Robbie Hatley`.
#### Day 14: [Random Scrambles](/blog/advent-calendar-2026-12-14) by `David Ferrone`.
#### Day 15: [Question the bits](/blog/advent-calendar-2026-12-15) by `Simon Green`.
#### Day 16: [Rearrange Spaces / Largest Substring](/blog/advent-calendar-2026-12-16) by `Ali Moradi`.
#### Day 17: [Equal List / List Division](/blog/advent-calendar-2026-12-17) by `Thomas Kohler`.
#### Day 18: [Valid Tag / Group Division](/blog/advent-calendar-2026-12-18) by `Luca Ferrari`.
#### Day 19: [Similar and Nearest but in No Way Clearest](/blog/advent-calendar-2026-12-19) by `Adam Russell`.
#### Day 20: [Array Median / Arrange Box](/blog/advent-calendar-2026-12-20) by `E. Choroba`.
#### Day 21: [Equal List / List Division](/blog/advent-calendar-2026-12-21) by `Abigail`.
#### Day 22: [Reverse Sum](/blog/advent-calendar-2026-12-22) by `Arne Sommer`.
#### Day 23: [Same Element, Different Column](/blog/advent-calendar-2026-12-23) by `Roger Bell_West`.
#### Day 24: [Hamiltonian Marks](/blog/advent-calendar-2026-12-24) by `Jorg Sommrey`.
#### Day 25: [Merry Christmas](/blog/advent-calendar-2026-12-25) by `Mohammad Sajid Anwar`.
<br>

Last `5 weeks` mainstream contribution stats. Thank you `Team PWC`  for your support and encouragements.

| | | | |
| :---: | :---: | :---: | :---: |
|&nbsp;&nbsp;`Week`&nbsp;&nbsp;|&nbsp;&nbsp; `Perl` &nbsp;&nbsp;|&nbsp;&nbsp; `Raku` &nbsp;&nbsp; |&nbsp;&nbsp; `Blog` &nbsp;&nbsp; |
|&nbsp;&nbsp; `401` &nbsp;&nbsp;|&nbsp;&nbsp; 33 &nbsp;&nbsp;|&nbsp;&nbsp; 18 &nbsp;&nbsp;|&nbsp;&nbsp; 11 &nbsp;&nbsp;|
|&nbsp;&nbsp; `402` &nbsp;&nbsp;|&nbsp;&nbsp; 36 &nbsp;&nbsp;|&nbsp;&nbsp; 18 &nbsp;&nbsp;|&nbsp;&nbsp; 10 &nbsp;&nbsp;|
|&nbsp;&nbsp; `403` &nbsp;&nbsp;|&nbsp;&nbsp; 38 &nbsp;&nbsp;|&nbsp;&nbsp; 18 &nbsp;&nbsp;|&nbsp;&nbsp; 12 &nbsp;&nbsp;|
|&nbsp;&nbsp; `404` &nbsp;&nbsp;|&nbsp;&nbsp; 39 &nbsp;&nbsp;|&nbsp;&nbsp; 24 &nbsp;&nbsp;|&nbsp;&nbsp; 11 &nbsp;&nbsp;|
|&nbsp;&nbsp; `405` &nbsp;&nbsp;|&nbsp;&nbsp; 33 &nbsp;&nbsp;|&nbsp;&nbsp; 23 &nbsp;&nbsp;|&nbsp;&nbsp; 11 &nbsp;&nbsp;|
***

<br>

Last `5 weeks` guest contribution stats. Thank you each and every guest contributors for your time and efforts.

| | | | |
| :---: | :---: | :---: | :---: |
|&nbsp;&nbsp;`Week`&nbsp;&nbsp;|&nbsp;&nbsp; `Guests` &nbsp;&nbsp;|&nbsp;&nbsp; `Contributions` &nbsp;&nbsp; |&nbsp;&nbsp; `Languages` &nbsp;&nbsp; |
|&nbsp;&nbsp; `401` &nbsp;&nbsp;|&nbsp;&nbsp; 8 &nbsp;&nbsp;|&nbsp;&nbsp; 30 &nbsp;&nbsp;|&nbsp;&nbsp; 14 &nbsp;&nbsp;|
|&nbsp;&nbsp; `402` &nbsp;&nbsp;|&nbsp;&nbsp; 13 &nbsp;&nbsp;|&nbsp;&nbsp; 67 &nbsp;&nbsp;|&nbsp;&nbsp; 27 &nbsp;&nbsp;|
|&nbsp;&nbsp; `403` &nbsp;&nbsp;|&nbsp;&nbsp; 12 &nbsp;&nbsp;|&nbsp;&nbsp; 72 &nbsp;&nbsp;|&nbsp;&nbsp; 26 &nbsp;&nbsp;|
|&nbsp;&nbsp; `404` &nbsp;&nbsp;|&nbsp;&nbsp; 15 &nbsp;&nbsp;|&nbsp;&nbsp; 92 &nbsp;&nbsp;|&nbsp;&nbsp; 33 &nbsp;&nbsp;|
|&nbsp;&nbsp; `405` &nbsp;&nbsp;|&nbsp;&nbsp; 12 &nbsp;&nbsp;|&nbsp;&nbsp; 93 &nbsp;&nbsp;|&nbsp;&nbsp; 30 &nbsp;&nbsp;|
***

### TOP 10 Guest Languages
***

Do you see your favourite language in the `Top #10`? If not then why not contribute regularly and make it to the top.

     1. Python     (4820)
     2. Rust       (1281)
     3. C          (1102)
     4. Ruby       (989)
     5. Haskell    (985)
     6. Lua        (967)
     7. C++        (774)
     8. Go         (753)
     9. JavaScript (676)
    10. Postscript (545)

### Blogs with Creative Title
***

#### 1. [A Single Delta Counter]() by Arne Sommer.
#### 2. [Divide and Conquer](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-405/matthias-muth/README.md) by Matthias Muth.
#### 3. [Take Off for the Holidays!](https://packy.dardan.com/b/17r) by Packy Anderson.
#### 4. [Single Delta Character Counter](https://blog.firedrake.org/archive/2026/12/The_Weekly_Challenge_405__Single_Delta_Character_Counter.html) by Roger Bell_West.
#### 5. [Counting the difference](https://dev.to/simongreennet/weekly-challenge-counting-the-difference-2p29) by Simon Green.

### [GitHub](https://github.com/manwar/perlweeklychallenge-club) Repository Stats
***
#### 1. Commits: 52,636 (`+96`)
#### 2. Pull Requests: 15,142 (`+30`)
#### 3. Contributors: 279
#### 4. Fork: 353
#### 5. Stars: 221

## SPONSOR {#SPONSOR}
***
With start of `Week #355`, we have a new sponsor `Marc Perry` until the end of year `2026`. Having said we are looking for more sponsors so that we can go back to weekly winner. If anyone interested please get in touch with us at `perlweeklychallenge@yahoo.com`. Thanks for your support in advance. You can find more informations [**here**](/sponsors).

## RECAP {#RECAP}
***
Quick recap of **[The Weekly Challenge - 405](/blog/recap-challenge-405)** by `Mohammad Sajid Anwar`.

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
Please find out [**How to contribute?**](/blog/how-to-contribute), if you have any doubts.

Please try the excellent tool [**EZPWC**](https://github.com/saiftynet/EZPWC) created by respected member `Saif Ahmed` of **Team PWC**.

## GUESTS {#GUESTS}
***
Please check out the guest contributions for the [**Week #405**](/blog/guest-contribution/#405).

Please find [**past solutions**](/blog/guest-contribution) by respected **guests**. Please share your creative solutions in other languages.

## Task 1: Abbreviation Magic {#TASK1}
##### **Submitted by:** [Mohammad Sajid Anwar](https://manwar.org)
***

You are given a string of lowercase English letters.

Write a script to create abbreviation of the given string using the expression: `first_char + str(length - 2) + last_char` when the string size is `> 2` otherwise keep it as is.

#### Example 1

    Input: $str = "dig"
    Output: "d1g"

#### Example 2

    Input: $str = "internationalization"
    Output: "i18n"

#### Example 3

    Input: $str = "weekly"
    Output: "w4y"

#### Example 4

    Input: $str = "perl"
    Output: "p2l"

#### Example 5

    Input: $str = "challenge"
    Output: "c7e"

## Task 2: Equal Score {#TASK2}
##### **Submitted by:** [Mohammad Sajid Anwar](https://manwar.org)
***

You are given a string of lowercase English letters.

The score of a string is the sum of the positions of its characters in the alphabet, where `'a' = 1`, `'b' = 2`, ..., `'z' = 26`.

Write a script to find out if there exists an index `i` such that the given string can be split into two non-empty substrings `str[0..i]` and `str[(i + 1)..(n - 1)]` that have equal scores. The score of a string is the sum of the positions of its characters in the alphabets: `a=1, b=2 etc`.

#### Example 1

    Input: $str = "aa"
    Output: true

    Split at i = 0: Left "b" = 2, Right "b" = 2

#### Example 2

    Input: $str = "az"
    Output: false

    Split at i = 0: Left "a" = 1, Right "z" = 26

#### Example 3

    Input: $str = "fcba"
    Output: true

    Split at i = 0: Left "f" = 6 (length 1), Right "cba" = 3 + 2 + 1 = 6 (length 3)

#### Example 4

    Input: $str = "aaaa"
    Output: true

    Split at i = 1: Left "aa" = 1 + 1 = 2, Right "aa" = 1 + 1 = 2

#### Example 5

    Input: $str = "abed"
    Output: false

    i = 0: Left "a" = 1, Right "bed" = 11
    i = 1: Left "ab" = 3, Right "ed" = 9
    i = 2: Left "abe" = 8, Right "d" = 4

***
By submitting a response to the challenge you agree that your name or pseudonym, any photograph you supply and any other personal information contained in your submission may be published on this website and the associated mobile app. Last date to submit the solution `23:59 (UK Time) Sunday 3rd January 2027`.
