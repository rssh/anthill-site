---
title: Map colouring
description: One sort and one rule. The rule says what a valid colouring is, and the search finds them all.
weight: 1
source: examples/classic-mini/map-colouring
---

Colour the mainland states and territories of Australia with three colours, so that no two neighbours share one.

A colour is one of three things:

```anthill
sort Colour
  entity red
  entity green
  entity blue
end
```

A valid colouring gives each region a colour, and every pair of neighbours differs:

```anthill
rule colouring(wa: Colour, nt: Colour, sa: Colour,
               q: Colour, nsw: Colour, v: Colour)
  :- wa != nt, wa != sa,
     nt != sa, nt != q,
     sa != q,  sa != nsw, sa != v,
     q != nsw,
     nsw != v
```

That is the whole specification. It contains no search algorithm: the rule says what a solution is, and Anthill looks for values that satisfy it. The type `Colour` also tells it which values to try.

Leave all six regions open, and the answer is every valid colouring:

```text
$ anthill query -p examples/classic-mini/map-colouring \
    -i 'classic.mapcolouring.*' \
    'colouring(?wa, ?nt, ?sa, ?q, ?nsw, ?v)'

  ?wa = red, ?nt = green, ?sa = blue, ?q = red, ?nsw = green, ?v = red
  ?wa = red, ?nt = blue, ?sa = green, ?q = red, ?nsw = blue, ?v = red
  ?wa = green, ?nt = red, ?sa = blue, ?q = green, ?nsw = red, ?v = green
  ?wa = green, ?nt = blue, ?sa = red, ?q = green, ?nsw = blue, ?v = green
  ?wa = blue, ?nt = red, ?sa = green, ?q = blue, ?nsw = red, ?v = blue
  ?wa = blue, ?nt = green, ?sa = red, ?q = blue, ?nsw = green, ?v = blue
6 solution(s)
```
