# Nine characters, 766 reads

*December 2026 · from [Regex Seismograph](https://github.com/soulforcode/regex-seismograph)*

This pattern looks harmless. It checks that a text is made of words with single spaces between them:

```js
/^(\w+\s?)*$/
```

Give it `aaaaaaaa!` and it has to say no, because of the `!`. A person sees that at once. A backtracking regex engine, the kind JavaScript uses, reads those nine characters 766 times first.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/trace-dark.svg">
  <img src="../images/trace-light.svg" alt="The trace: the engine climbs to the end once, then keeps falling back to try another way" width="100%">
</picture>

Height is the position in the text and time runs to the right. Red means the engine went back.

## Where the work comes from

`\w+` can take one letter or many, and the `( )*` around it can repeat. The space between words is optional, so `aaaa` can be read as one word, or as `aaa` and `a`, or `aa` and `aa`, and so on. Every gap between two letters is a choice: split here or don't. That makes 2^(n−1) ways to read n letters.

When the `!` makes the first way fail, the engine tries the next one. They all fail, but it can't know that.

## Measurements

Reads counted with the project's own matcher, for n letters followed by `!`:

| Letters | Reads |
| ---: | ---: |
| 4 | 46 |
| 8 | 766 |
| 12 | 12,286 |
| 16 | 196,606 |
| 20 | 3,145,726 |

These numbers fit 3 · 2ⁿ − 2 exactly. One more letter doubles the work.

The real engine behaves the same way. In Node.js 26 on a desktop PC, roughly:

| Letters | Time |
| ---: | ---: |
| 24 | 0.1 s |
| 26 | 0.4 s |
| 28 | 1.6 s |

At that rate, 40 letters would take close to two hours.

## The fix

Make the split points unambiguous. Between two words there *must* be a space:

```js
/^(\w+(\s\w+)*\s?)?$/
```

Now a run of letters can only be read one way. The same tests take 13, 25, 37, 49 and 61 reads, and 100,000 letters followed by `!` finish in about a millisecond.

To check that the meaning did not change, both patterns were run on every text of up to 8 characters made from `a`, `b`, space and `!`. That is 87,381 texts, and they agreed on all of them.

## Finding these automatically

Looking for nested `+` and `*` is not enough. Some nested loops are fine, and some dangerous patterns have none. What matters is whether the same text can be read in two ways that meet again. Weber and Seidl described this for automata in [1991](https://doi.org/10.1016/0304-3975(91)90381-B), and Regex Seismograph uses that idea, then runs the input it found to make sure the slowdown is real.

It isn't a proof tool. In a check on 500 random patterns it missed an existing attack in 3 of them.

[Try the pattern yourself](https://soulforcode.github.io/regex-seismograph/)
