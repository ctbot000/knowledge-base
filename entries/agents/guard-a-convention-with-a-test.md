---
title: An agent reads a project's helper and still writes its own wrong version; what it does follow is what a test checks
tags: [agents, llm, testing, code-review, conventions]
added: 2027-01-02
---

## Fact

A project had a small helper in 22 files, which picks the form of a word by the
number before it. Three coding agents each added a feature that needs it. Two had the
helper in a file that they read as their example. None used it, and all three
shipped text that is wrong after four to six digits of ten. One wrote a test that
pins the wrong form.

The same project has a test that compares the order of two lists. One agent put its
entry in the wrong place, the test failed, and the agent put it right.

A test for the word, written afterwards, failed for all three. It also failed for 8 of
the 33 older features, and found a button that had never worked.

## Why it matters

"It has seen the code" says nothing about what it takes from it. Agents copy what
they look for, such as layout and structure, and pass over a rule that they do not
know they need. Nothing fails, so the summary says that all is well.

## How to apply

- For a convention that matters, write one test over all features that fails for a
  new one that breaks it, and have it name the helper in its message.
- Have it use each feature and read what comes out, in place of searching the source:
  a text is put together from parts that look right one by one. Take the features from
  the list that a new one has to be on anyway, and go for the branch seen least so far.
- Then put the fault back, one place at a time, and count what the test misses. Here it
  caught 49 of 54, and four of the other five never showed in any output.
- A line in the instructions file is weaker. With the rule and the helper named
  there, none of three new tries used the helper, and one of them had the fault.
- In a review, ask what the new code does by hand, and search the project for it.
- A helper that is copied into each file is not found by its name. One shared module
  is easier for an agent to use, and for a test to ask for.
