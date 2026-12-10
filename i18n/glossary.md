# Glossary - English to Bulgarian

The rule: **a programming term stays in English** when the Bulgarian word would hide
the English one the readers meet in documentation, error messages and code
(`variable`, not "променлива"; `array`, not "масив"). A term that is the same word in
both languages is written in Bulgarian (функция, обект, метод, оператор). Everyday
words are translated (стойност, условие, грешка).

The words of every course site (session, lecture, homework, "Check yourself", the
buttons), a few basic programming words and the rule above in full are in the common
glossary of the course kit: `node_modules/@sciscend/course-kit/i18n/glossary-common.md`.
This file has the terms of this course; where the two differ, this file wins.

## Stays in English

Written in Latin letters, without quotes or backticks. Plural in English
("variables", "arrays"). Avoid a Bulgarian article where you can ("в този array",
"елементите на array"); where you cannot, add it with a hyphen: "loop-ът",
"array-ят", "string-ът", "alias-а", "guard clause-ът".

| Term | Note |
|---|---|
| variable, variables | feminine, like "променлива": "една variable", "декларирана variable", "глобална variable" |
| string, strings | the type and its values: "стойност от тип string", "два strings" |
| number | the **type** (`number`); an ordinary number is "число" |
| boolean, booleans | |
| array, arrays | "array-ят" |
| property, properties | |
| loop, loops | "loop-ът"; "`for` loop", "безкраен loop", "вложени loops" |
| iterator, iterators | what `matchAll` and `entries()` return: "връща iterator, а не array"; "iterable" in error messages |
| scope, block scope, scope chain | |
| hoisting, closure, callback | |
| arrow function, function expression, function declaration | |
| statement, expression | as the pair in "statements and expressions"; an ordinary "expression" is "израз" (below) |
| truthy, falsy | |
| guard clause | "guard clause-ът", plural "guard clauses" |
| short-circuit evaluation | heading: "Short-circuit изчисляване" |
| fallback | |
| nullish coalescing, optional chaining | "nullish coalescing операторът" |
| template string | |
| escape sequence | "escape последователност" |
| strict mode | |
| helper, helper function | "helper функция", plural "helper функции" |
| dictionary, dictionaries | an object used as a dictionary |
| regular expression, regex, capture group | |
| repository | "repository-то"; "Homework repository", "Labs repository" |
| commit, push, pull, branch, pull request, code review | verbs: "направете commit", "качете с push" |
| engine, rule engine, runner, tokens, bytecode | |
| alert | "alert-ът" |
| firmware, firmware level | |
| allow-list, edge case | first use: "гранични случаи (edge cases)" |
| autocomplete, build | |
| command palette, DevTools, Source Control, IDE | names of tools and panels |
| (advanced) | the marker of the animation scenarios: keep "(advanced)" |
| (optional) | the marker of lecture sections that add one more example: keep "(optional)" |

## Translated

| English | Bulgarian |
|---|---|
| default value, defaults | стойност по подразбиране, стойности по подразбиране |
| comparison, to compare | сравнение, сравнявам |
| strictly / loosely equal | строго / нестрого равно |
| ternary operator | тернарен оператор |
| logical operators | логически оператори |
| expression (in general) | израз |
| precedence, associativity | приоритет, асоциативност |
| assignment, to assign | присвояване, присвоявам |
| declaring, defining (initialising) | деклариране, дефиниране (инициализиране) |
| object, object literal | обект, обектен литерал |
| reference | референция |
| key (of an object) | ключ |
| record, list | запис, списък |
| type, primitive type | тип, примитивен тип |
| block, braces | блок, фигурни скоби |
| reserved word | запазена дума |
| case-sensitive | различава малки и главни букви |
| to parse | разчитам (parse) |
| version | версия |
| check rule, rule | правило за проверка, правило |
| report (the JSON of a device) | отчет |
| device | устройство |
| document | документ |
| sample (data, rule, document) | примерен |
| example JSON document (the `doc` of the examples) | примерният JSON документ |
| Animation, Animations | Анимация, Анимации |
| under the hood | "под капака" |
