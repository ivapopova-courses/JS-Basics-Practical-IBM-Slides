# Final project

**A helper library for the JSON of one product.**

A small library of helper functions that makes writing check rules easier for
other users, mainly by making it simpler and safer to read properties from the
product's JSON. We build it for one product during the course; its structure
should make the next products easy to add.

::: info Project timing
The kickoff is postponed. Lecture 7 requires no project repository or library
submission. The start date, first assignment and presentation timetable will be
confirmed separately. Keep the helper functions you finish in the course.
:::

## How it grows

These are possible building blocks, not assignments for specific sessions:

| Topic | Possible library work |
|---|---|
| Functions | Small helpers with parameters and returned values |
| Objects | Safe property access; later, a path helper such as `get` |
| Array methods | Select and transform records; an index for many lookups (lecture 7, section 13) |
| Later extensions | Grouping, nested indexes and version comparison as needed |
| Strings, regex, dates | Normalise versions and parse dates for the chosen reports |
| Modules and errors | Export the helpers and try them on sample documents |
| Tests and documentation | Test helpers and explain how colleagues can use them |

## Step by step

When the kickoff is scheduled, we will choose the scope together:

1. Choose one product, two or three anonymised documents and one rule to improve.
2. Create a repository with `library.js`, `try.js` and a `samples/` folder.
3. Add completed helpers one at a time; run each on a sample before adding more.
4. Add `get`, grouping or an index only when the chosen data needs it and the
   technique has been explained.
5. Rewrite the selected rule and prepare a presentation at the agreed time.

Anonymised means: no real customer names, serials, addresses or product names in
the repository.

## Deliverables

For the presentation, once its date is agreed - the proposed minimum:

1. A CommonJS module (`library.js`, or `<product>.js`) with your helpers; each one
   has a comment that says what it does, with an example.
2. Two or three anonymised sample documents, and a `try.js` that uses the library
   on them.
3. One existing rule rewritten with the library.

The course project ends with the agreed presentation.

Recommended next steps, on your own after the course - the topics are taught in
session 10, and a follow-up course could start right here:

4. Tests with `node:test` on the sample documents.
5. JSDoc types (`@typedef`) for the product's JSON, checked with `// @ts-check`.
6. The local runner `run-rule.js`, and a README with examples for other users.
7. One or two more rules rewritten with the library.

## The repository

A suggested layout for the later kickoff; lectures 9 and 10 explain modules,
testing and documentation:

```text
my-library/
|-- library.js            the helpers (module.exports = { ... })
|-- rules/                rules rewritten with the library
|   `-- chk-0211.js
|-- samples/              anonymised sample documents, one JSON file each
|-- run-rule.js           runs a rule on every sample, with a fake emit (lecture 9)
|-- test/                 tests with node:test (lecture 10)
|   `-- library.test.js
|-- README.md             what the helpers do, with examples
`-- package.json
```

::: info Choices to make
Which product comes first, and which helpers are needed most. Collect
examples of rules that are hard to write today.
:::
