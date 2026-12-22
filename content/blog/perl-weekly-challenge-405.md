---
title: "The Weekly Challenge - 405"
date: 2026-12-21T00:00:00+00:00
description: "The Weekly Challenge - 405"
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
### &nbsp;&nbsp;9. [TASK #1: Single Character Delta](#TASK1)
### 10. [TASK #2: Substring Counter](#TASK2)

## HEADLINES {#HEADLINES}
***
Welcome to the `Week #405` of `The Weekly Challenge`.

For the first time, I see a new member joined the club, **Star Contributors**. For a long time, I have seen just three names i.e. **Jaldhar H. Vyas**, **Packy Anderson** and **Roger Bell_West**. After a long time, I see another name, **Ali Moradi**, in the list. To join the group, you would need to contribution solution to both tasks in **Perl** and **Raku** as well as one blog post.

Once again, guest contributors continue to surprise everyone. They are still leading the contributions chart. Last week we had **88** guest contributions as compared to **67** regular contributions. I am planning to share detailed analysis of the year 2026 performance as the last post, **Day 25**, for **Advent Calendar 2026**.

I would like to make this explicit, we only accept contributions by human. I am happy if that means fewer contributions. I have had few contributions in the past week that clearly mention **AI assisted**. I would like to keep the human touch otherwise there is no fun, if machine is doing all for you.

Last but not least, I am looking for new sponsor for year **2027**. I am looking for monthly prize sponsor for the entire year **2027**. The total prize pot is **$660**. The breakdown **$600=12*50** plus transfer fee **$60**.

Below is my contributions to the `Week #404`.

### Task #1: Vowel Extractor

[**Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-404/mohammad-anwar/perl/ch-1.pl)
***
```perl
sub remove_vowels($s) {
    $s =~ tr/aeiou//d;
    return $s;
}
```

[**Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-404/mohammad-anwar/raku/ch-1.raku)
***
```raku
sub remove-vowels($s) {
    $s.trans: <[aeiou]> => '';
}
```

[**Python**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-404/mohammad-anwar/python/ch-1.py)
***
```python
def remove_vowels(s: str) -> str:
    return s.translate(str.maketrans("", "", "aeiou"))
```

### Task #2: Total Distance

[**Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-404/mohammad-anwar/perl/ch-2.pl)
***
```perl
sub typing_distance($str) {
    state $pos = do {
        my $layout = 'qwertyuiopasdfghjklzxcvbnm';
        +{ map { substr($layout, $_, 1) => $_ } 0 .. length($layout) - 1 };
    };

    my ($curr, $dist) = (0, 0);
    for my $ch (split //, $str) {
        my $next = $pos->{$ch};
        $dist += abs($curr - $next);
        $curr = $next;
    }
    return $dist;
}
```

[**Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-404/mohammad-anwar/raku/ch-2.raku)
***
```raku
sub typing-distance(Str $str --> Int) {
    my %pos = 'qwertyuiopasdfghjklzxcvbnm'.comb.pairs.invert;
    my ($curr, $dist) = 0, 0;
    for $str.comb -> $ch {
        my $next = %pos{$ch};
        $dist += abs($curr - $next);
        $curr = $next;
    }
    $dist;
}
```

[**Source Code**](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-404/mohammad-anwar/python/ch-2.py)
***
```python
def typing_distance(s: str) -> int:
    curr = 0
    dist = 0
    for ch in s:
        nxt = POS[ch]
        dist += abs(curr - nxt)
        curr = nxt
    return dist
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
#### Day 15: [Question the bits](/blog/advent-calendar-2026-12-15) by `Simon Green`.
#### Day 16: [Rearrange Spaces/Largest Substring](/blog/advent-calendar-2026-12-16) by `Ali Moradi`.
#### Day 17: [Equal List/List Division](/blog/advent-calendar-2026-12-17) by `Thomas Kohler`.
#### Day 18: [Valid Tag/Group Division](/blog/advent-calendar-2026-12-18) by `Luca Ferrari`.
#### Day 19: [Similar and Nearest but in No Way Clearest](/blog/advent-calendar-2026-12-19) by `Adam Russell`.
#### Day 20: [Array Median/Arrange Box](/blog/advent-calendar-2026-12-20) by `E. Choroba`.
<br>

Last `5 weeks` mainstream contribution stats. Thank you `Team PWC`  for your support and encouragements.

| | | | |
| :---: | :---: | :---: | :---: |
|&nbsp;&nbsp;`Week`&nbsp;&nbsp;|&nbsp;&nbsp; `Perl` &nbsp;&nbsp;|&nbsp;&nbsp; `Raku` &nbsp;&nbsp; |&nbsp;&nbsp; `Blog` &nbsp;&nbsp; |
|&nbsp;&nbsp; `400` &nbsp;&nbsp;|&nbsp;&nbsp; 36 &nbsp;&nbsp;|&nbsp;&nbsp; 20 &nbsp;&nbsp;|&nbsp;&nbsp; 11 &nbsp;&nbsp;|
|&nbsp;&nbsp; `401` &nbsp;&nbsp;|&nbsp;&nbsp; 33 &nbsp;&nbsp;|&nbsp;&nbsp; 18 &nbsp;&nbsp;|&nbsp;&nbsp; 11 &nbsp;&nbsp;|
|&nbsp;&nbsp; `402` &nbsp;&nbsp;|&nbsp;&nbsp; 36 &nbsp;&nbsp;|&nbsp;&nbsp; 18 &nbsp;&nbsp;|&nbsp;&nbsp; 10 &nbsp;&nbsp;|
|&nbsp;&nbsp; `403` &nbsp;&nbsp;|&nbsp;&nbsp; 38 &nbsp;&nbsp;|&nbsp;&nbsp; 18 &nbsp;&nbsp;|&nbsp;&nbsp; 12 &nbsp;&nbsp;|
|&nbsp;&nbsp; `404` &nbsp;&nbsp;|&nbsp;&nbsp; 39 &nbsp;&nbsp;|&nbsp;&nbsp; 24 &nbsp;&nbsp;|&nbsp;&nbsp; 11 &nbsp;&nbsp;|
***

<br>

Last `5 weeks` guest contribution stats. Thank you each and every guest contributors for your time and efforts.

| | | | |
| :---: | :---: | :---: | :---: |
|&nbsp;&nbsp;`Week`&nbsp;&nbsp;|&nbsp;&nbsp; `Guests` &nbsp;&nbsp;|&nbsp;&nbsp; `Contributions` &nbsp;&nbsp; |&nbsp;&nbsp; `Languages` &nbsp;&nbsp; |
|&nbsp;&nbsp; `400` &nbsp;&nbsp;|&nbsp;&nbsp; 13 &nbsp;&nbsp;|&nbsp;&nbsp; 51 &nbsp;&nbsp;|&nbsp;&nbsp; 20 &nbsp;&nbsp;|
|&nbsp;&nbsp; `401` &nbsp;&nbsp;|&nbsp;&nbsp; 8 &nbsp;&nbsp;|&nbsp;&nbsp; 28 &nbsp;&nbsp;|&nbsp;&nbsp; 12 &nbsp;&nbsp;|
|&nbsp;&nbsp; `402` &nbsp;&nbsp;|&nbsp;&nbsp; 13 &nbsp;&nbsp;|&nbsp;&nbsp; 67 &nbsp;&nbsp;|&nbsp;&nbsp; 27 &nbsp;&nbsp;|
|&nbsp;&nbsp; `403` &nbsp;&nbsp;|&nbsp;&nbsp; 12 &nbsp;&nbsp;|&nbsp;&nbsp; 74 &nbsp;&nbsp;|&nbsp;&nbsp; 27 &nbsp;&nbsp;|
|&nbsp;&nbsp; `404` &nbsp;&nbsp;|&nbsp;&nbsp; 15 &nbsp;&nbsp;|&nbsp;&nbsp; 90 &nbsp;&nbsp;|&nbsp;&nbsp; 32 &nbsp;&nbsp;|
***

### TOP 10 Guest Languages
***

Do you see your favourite language in the `Top #10`? If not then why not contribute regularly and make it to the top.

     1. Python     (4802)
     2. Rust       (1277)
     3. C          (1098)
     4. Haskell    (983)
     5. Ruby       (983)
     6. Lua        (961)
     7. C++        (772)
     8. Go         (749)
     9. JavaScript (673)
    10. Postscript (543)

### Blogs with Creative Title
***

#### 1. [Totally Vowel](https://raku-musings.com/totally-vowel.html) by Arne Sommer.
#### 2. [Not Found](https://github.sommrey.de/the-bears-den/2026/12/18/ch-404.html) by Jorg Sommrey.
#### 3. [Totally Extracted](https://github.com/manwar/perlweeklychallenge-club/blob/master/challenge-404/matthias-muth/README.md) by Matthias Muth.
#### 4. [404 – Challenge Not Found](https://packy.dardan.com/b/17Q) by Packy Anderson.
#### 5. [The Distance Through Your Vowels](https://blog.firedrake.org/archive/2026/12/The_Weekly_Challenge_404__The_Distance_Through_Your_Vowels.html) by Roger Bell_West.

### [GitHub](https://github.com/manwar/perlweeklychallenge-club) Repository Stats
***
#### 1. Commits: 52,540 (`+100`)
#### 2. Pull Requests: 15,112 (`+36`)
#### 3. Contributors: 281
#### 4. Fork: 353
#### 5. Stars: 221

## SPONSOR {#SPONSOR}
***
With start of `Week #355`, we have a new sponsor `Marc Perry` until the end of year `2026`. Having said we are looking for more sponsors so that we can go back to weekly winner. If anyone interested please get in touch with us at `perlweeklychallenge@yahoo.com`. Thanks for your support in advance. You can find more informations [**here**](/sponsors).

## RECAP {#RECAP}
***
Quick recap of **[The Weekly Challenge - 404](/blog/recap-challenge-404)** by `Mohammad Sajid Anwar`.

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
Please check out the guest contributions for the [**Week #404**](/blog/guest-contribution/#404).

Please find [**past solutions**](/blog/guest-contribution) by respected **guests**. Please share your creative solutions in other languages.

## Task 1: Single Character Delta {#TASK1}
##### **Submitted by:** [Mohammad Sajid Anwar](https://manwar.org)
***

You are given two strings, `$source` and `$target`.

Write a script if you can transform `$source` into `$target` using exactly one of the following operations.

    Insert: add one character into $source to form $target
    Delete: Remove one character from $source to form $target
    Replace: Change one character in $source to a different character to form $target

#### Example 1

    Input: $source = "ab"
           $target = "acb"
    Output: true

    Insert 'c' in 'ab'.

#### Example 2

    Input: $source = "1203"
           $target = "1213"
    Output: true

    Replace '0' with '1' in '1203'.

#### Example 3

    Input: $source = "a"
           $target = ""
    Output: true

    Delete 'a' from 'a'.

#### Example 4

    Input: $source = "cab"
           $target = "ad"
    Output: false

    Requires more than one edit.

#### Example 5

    Input: $source = "abc"
           $target = "abc"
    Output: false

    Zero edits needed.

## Task 2: Substring Counter {#TASK2}
##### **Submitted by:** [Mohammad Sajid Anwar](https://manwar.org)
***

You are given a string of lowercase English letters.

Write a script to find the total count of contiguous non-empty substrings whose characters are all identical. Each positional occurrence of a uniform substring is counted separately by summing over every consecutive run of matching characters.

#### Example 1

    Input: $str = "zzzz"
    Output: 10

    Substrings ("z" × 4, "zz" × 3, "zzz" × 2, "zzzz" × 1) => 10.

#### Example 2

    Input: $str = "abcd"
    Output: 4

    Substrings ("a", "b", "c", "d") have one distinct letter => 4.

#### Example 3

    Input: $str = "xxyyxx"
    Output: 9

    Substrings ("xx", "yy", "xx") have lengths 2, 2, and 2.
    Each contributes (2 x 3)/2 = 3 substrings => 3 + 3 + 3 = 9.

#### Example 4

    Input: $str = "bbbabbb"
    Output: 13

    "bbb" (3 -> 6 substrings)
    "a" (1 -> 1 substring)
    "bbb" (3 -> 6 substrings)
    6 + 1 + 6 = 13

#### Example 5

    Input: $str = "m"
    Output: 1

***
By submitting a response to the challenge you agree that your name or pseudonym, any photograph you supply and any other personal information contained in your submission may be published on this website and the associated mobile app. Last date to submit the solution `23:59 (UK Time) Sunday 27th December 2026`.
