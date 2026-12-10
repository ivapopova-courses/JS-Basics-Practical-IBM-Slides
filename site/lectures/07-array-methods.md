---
title: 7. Array methods
---

# 7. Array methods: selecting and describing records

<div class="lecture-meta">
  <span>Session 7</span><span>practice: <code>07-array-methods/</code> in the homework repository</span>
  <span><a href="../example-document"><code>doc</code>: the example document (<code>sample-asset.json</code>)</a></span>
</div>

**Today you will learn to:**

- give an array method a function to call for every element (a callback), and
  read it in the arrow form and in the older `function (x) { ... }` form;
- make one new value from every element with `map` - for example the numbers of a
  version string;
- keep the matching records with `filter`, take the first match with `find`, and
  answer yes / no questions with `some` and `every`;
- use the same methods on a dictionary, through `Object.entries`;
- build the text of an alert with `filter`, `map` and `join`;
- read an older rule that does the same work with a `for` loop and `push`.

::: tip How to use this page
Sections **1 - 7** are the lesson; the homework needs only them. Sections
**8 - 14** are reference material: `forEach`, `reduce`, sorting, `flat`,
grouping, indexes and a longer rule. Read them when you need them. A heading
marked **(optional)** inside sections 1 - 7 is an extra example that you can skip.
:::

Where this fits in the sample check rule - the rule finds the enclosures that have
a problem and describes them in one line of text:

```js{3-4,6}
function rule(doc) {
    const enclosures = doc.inventory?.enclosures ?? [];
    const problems = enclosures.filter(enc => enc.state !== "normal");
    const lines = problems.map(enc => `${enc.id}: ${enc.state}`);
    if (lines.length === 0) return;
    emit(doc.status.device_alias, { "Problems": lines.join("; ") });
}
```

- Line 3: `filter` keeps only the enclosures whose state is not `"normal"`
  (section 3).
- Line 4: `map` turns each of them into a line of text, such as
  `"ENC-03: degraded"` (section 2).
- Line 6: `join` puts the lines together into one text (section 6).

Line 2 gives an empty array when the report has no enclosures (lecture 6), so the
methods always get an array. Section 7 shows the same rule in the older style.

## 1. From loops to methods

MDN: [Array methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#instance_methods)

In lecture 4 you walked through arrays with loops. This loop collects the id of
every enclosure:

```js run
const ids = [];
for (const enc of doc.inventory.enclosures) {
    ids.push(enc.id);
}
console.log(ids);       // [ 'ENC-01', 'ENC-02', 'ENC-03', 'ENC-04' ]
```

Most of this code is the same in every such loop: an empty array, the `for...of`
and the `push`. Only one part changes from task to task: `enc.id` - what you want
from **one** element.

Every array has built-in **methods** that contain this loop. A method is a
function that belongs to the array, and you call it with a dot:
`list.map(...)`. You give the method only the part that changes, written as a
function. A function that you give to another function is a **callback**
(lecture 5, section 9).

The same task with the method `map`:

```js run
const ids = doc.inventory.enclosures.map(enc => enc.id);
console.log(ids);       // [ 'ENC-01', 'ENC-02', 'ENC-03', 'ENC-04' ]
```

- `enc => enc.id` is the callback, an arrow function (lecture 5, section 10). It
  gets one enclosure as `enc` and returns its id.
- `map` calls the callback once for every element, in order, and collects the
  returned values in a new array.
- You choose the name of the parameter. `enc` is short for "enclosure"; any name
  works.

### 1.1. How the method calls your callback {#how-the-method-calls-your-callback}

With a named function you can watch the calls:

```js run
function double(number) {
    console.log("double is called with", number);
    return number * 2;
}
const result = [2, 4, 6].map(double);
console.log(result);    // [ 4, 8, 12 ]
```

`map` calls `double(2)`, then `double(4)`, then `double(6)`, and puts the three
returned values into a new array. Write `map(double)`, not `map(double())`: you
give `map` the function itself, and `map` calls it with each element.

Usually the callback is written as an arrow function directly in the call:

```js run
console.log([2, 4, 6].map(number => number * 2));     // [ 4, 8, 12 ]
```

::: info Animation
**Functions and data:** [5. A callback, call by call](../animations/functionsAndData.html#5){target="_blank"}
:::

### 1.2. The methods of this lesson {#the-methods-of-this-lesson}

Each of these methods calls your callback with one element at a time. They differ
in what the callback must return and in what the method gives back:

| Your question | Method | The callback returns | The method returns |
|---|---|---|---|
| What is the new value of each element? | `map` | the new value | a new array of the same length |
| Which elements match? | `filter` | `true` or `false` | a new array with the matching elements |
| Which element is the first match? | `find` | `true` or `false` | that element, or `undefined` |
| Does at least one element match? | `some` | `true` or `false` | `true` or `false` |
| Do all elements match? | `every` | `true` or `false` | `true` or `false` |

None of them changes the original array.

### 1.3. The older form: `function (enc) { ... }` {#the-older-form-function-enc}

Older rules write the callback with the keyword `function` (lecture 5, section 9).
It is the same callback in another form:

```js run
const enclosures = doc.inventory.enclosures;
const ids = enclosures.map(enc => enc.id);
var olderIds = enclosures.map(function (enc) { return enc.id; });
console.log(ids);
console.log(olderIds);      // the same
```

In both forms `enc` is the parameter - one enclosure - and `enc.id` is the
returned value. The older form needs the word `return`; the short arrow form
returns the value without it.

### 1.4. Look at the data first: `console.table` (optional) {#look-at-the-data-first-console-table-optional}

MDN: [console.table()](https://developer.mozilla.org/en-US/docs/Web/API/console/table_static)

Before you write a condition, print the records as a table. The second argument
chooses the columns:

```js run
console.table(doc.inventory.enclosures, ["id", "state"]);
```

## 2. `map` - one new value for every element

MDN: [Array.prototype.map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

`map` makes a **new array** with the same number of elements. For each element of
the original array, it puts into the new array what your callback **returns**.

```js run
const words = ["red", "blue"];
console.log(words.map(word => word.toUpperCase()));      // [ 'RED', 'BLUE' ]

const enclosures = doc.inventory.enclosures;
console.log(enclosures.map(enc => enc.state));
// [ 'normal', 'normal', 'degraded', 'normal' ]
console.log(enclosures.map(enc => `${enc.id}: ${enc.state}`));
// [ 'ENC-01: normal', 'ENC-02: normal', 'ENC-03: degraded', 'ENC-04: normal' ]
```

### 2.1. Braces need `return` {#braces-need-return}

An arrow function with a body in braces `{ ... }` returns a value only with
`return` (lecture 5, section 10):

```js run
console.log([1, 2, 3].map(x => x * 2));                 // [ 2, 4, 6 ]
console.log([1, 2, 3].map(x => { return x * 2; }));     // [ 2, 4, 6 ]
console.log([1, 2, 3].map(x => { x * 2; }));            // [ undefined, undefined, undefined ]
```

The third callback calculates `x * 2` but does not return it, so every new
element is `undefined`.

### 2.2. New records, not changed ones {#new-records-not-changed-ones}

The callback can also return an object. Put the object in parentheses,
`=> ({ ... })` (lecture 5, "Returning an object"): without them, JavaScript reads
the braces as the body of the function.

```js run
const records = [{ id: "ENC-01", state: "normal" }, { id: "ENC-03", state: "degraded" }];
const rows = records.map(enc => ({ id: enc.id, ok: enc.state === "normal" }));
console.log(rows);       // [ { id: 'ENC-01', ok: true }, { id: 'ENC-03', ok: false } ]
console.log(records);    // unchanged
```

This callback builds a **new** object and does not touch `enc`. That matters: a
rule must not change the report (lecture 6). `map` always gives a new array, but
a callback that wrote `enc.ok = ...` would still change the original record in
`doc`.

### 2.3. The numbers of a version {#the-numbers-of-a-version}

A version such as `"4.2.1.7"` is a string. To compare two versions, a rule needs
the parts as numbers. In lecture 4 you did it with a loop; with `map` it is one
line:

```js run
const parts = "4.2.1.7".split(".");
console.log(parts);                 // [ '4', '2', '1', '7' ] - strings
console.log(parts.map(Number));     // [ 4, 2, 1, 7 ] - numbers
```

`Number` is a function too, so it can be the callback: `map(Number)` calls
`Number("4")`, then `Number("2")`, and so on.

Some versions have a suffix, like `"4.2.1.7-B00"`. `Number` gives `NaN` for a part
that is not a clean number. `parseInt` reads the digits at the start of the string
and stops at the first other character (lecture 2):

```js run
const parts = "4.2.1.7-B00".split(".");
console.log(parts.map(Number));                                     // [ 4, 2, 1, NaN ]
console.log(parts.map(x => parseInt(x, 10)));                       // [ 4, 2, 1, 7 ]
console.log("4.x.1".split(".").map(x => parseInt(x, 10) || 0));     // [ 4, 0, 1 ]
```

`parseInt("x", 10)` is `NaN`, and `NaN || 0` is `0`, because `NaN` is falsy
(lecture 3). Lecture 5, section 9 showed this line from an existing rule. Now you
know what `map` does in it:

```js
var parts = version.split(".").map(function (x) { return parseInt(x, 10) || 0; });
```

### 2.4. A trap: `.map(parseInt)` {#a-trap-map-parseint}

Why does the line above not simply say `map(parseInt)`, like `map(Number)`?
Because `map` calls the callback with **three** arguments: the element, its index
and the whole array. Most callbacks use only the first one:

```js run
["a", "b", "c"].map((element, index, array) => {
    console.log(element, index, array);
    return element;
});
```

`Number` ignores the extra arguments. `parseInt` does not: its second parameter is
the **radix**, the base of the number (10 for decimal, 2 for binary). So
`map(parseInt)` calls `parseInt("4", 0)`, `parseInt("2", 1)`, `parseInt("1", 2)`
and `parseInt("7", 3)`:

```js run
console.log("4.2.1.7".split(".").map(parseInt));                // [ 4, NaN, 1, NaN ]
console.log("4.2.1.7".split(".").map(x => parseInt(x, 10)));    // [ 4, 2, 1, 7 ]
```

A radix of `0` means "decide yourself", so the first part works by luck. Base 1
does not exist, and `7` is not a digit in base 3. Always write a callback that
passes only the element: `x => parseInt(x, 10)`.

**Try it:** use `map` to get the firmware of every enclosure. Then turn
`"2.14"` into `[ 2, 14 ]`.

### 2.5. More transformations (optional) {#more-transformations-optional}

Two tasks on a list of cities - the names only, and each name changed with a
dictionary (lecture 6):

```js run
const cities = [
    { name: "Sofia", population: 1_236_000 },
    { name: "Plovdiv", population: 343_424 },
    { name: "Burgas", population: 202_766 },
    { name: "Varna", population: 335_177 },
];

const cityNames = cities.map(city => city.name);
console.log(cityNames);             // [ 'Sofia', 'Plovdiv', 'Burgas', 'Varna' ]

// the airport code of each city, from a dictionary
const codes = { Sofia: "SOF", Plovdiv: "PDV", Burgas: "BOJ", Varna: "VAR" };
const cityCodes = cities.map(city => codes[city.name]);
console.log(cityCodes);             // [ 'SOF', 'PDV', 'BOJ', 'VAR' ]
```

## 3. `filter` - keep the elements that pass a test

MDN: [Array.prototype.filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)

The callback of `filter` is a **test**. It gets one element and returns `true`
(keep it) or `false` (leave it out). `filter` returns a new array with the
elements that passed - the elements themselves, not the `true` / `false` values.

```js run
console.log([1, 2, 3, 4].filter(number => number > 2));     // [ 3, 4 ]

const enclosures = doc.inventory.enclosures;
const problems = enclosures.filter(enc => enc.state !== "normal");
console.log(problems);
// [ { id: 'ENC-03', type: 'HDD-12', firmware: '2.14', state: 'degraded' } ]
console.log(problems.length);       // 1
```

- The new array can be shorter than the original, and it can be empty: `[]`.
- The callback may return any value. `filter` reads it as true or false - truthy
  or falsy (lecture 3).
- The new array holds the **same** record objects, not copies. Read them; do not
  change them.

**Try it:** keep only the enclosures of the type `"HDD-12"`. How many are there?

### 3.1. More conditions (optional) {#more-conditions-optional}

The cities with more than 340,000 people:

```js run
const cities = [
    { name: "Sofia", population: 1_236_000 },
    { name: "Plovdiv", population: 343_424 },
    { name: "Burgas", population: 202_766 },
    { name: "Varna", population: 335_177 },
];
const populatedCities = cities.filter(city => city.population > 340_000);
console.log(populatedCities);
// [ { name: 'Sofia', population: 1236000 }, { name: 'Plovdiv', population: 343424 } ]
```

### 3.2. `filter(Boolean)`: drop the empty values (optional) {#filter-boolean-drop-the-empty-values-optional}

`Boolean` is a function too: `Boolean(x)` is `true` for truthy values. As a
callback it drops `""`, `undefined` and `null` - and also `0` and `false`:

```js run
const consoles = "CON-01;;CON-02;".split(";");
console.log(consoles);                      // [ 'CON-01', '', 'CON-02', '' ]
console.log(consoles.filter(Boolean));      // [ 'CON-01', 'CON-02' ]

console.log([3, 0, 5, null].filter(Boolean));   // [ 3, 5 ] - the 0 is gone too!
```

::: tip Instead of `splice` in a loop
Lecture 4 showed the bug of `splice` while walking forwards
([Array methods 7](../animations/arrayMethods.html#7){target="_blank"}). `filter`
does not change the array. Build a new one with the elements you **keep**:
`const left = list.filter(x => x.state !== "removed");`
:::

## 4. `find`, `some` and `every`

MDN: [find](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find), [some](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some), [every](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)

These three methods take the same kind of test as `filter`, but they do not
return an array. `find` returns one element; `some` and `every` return `true` or
`false`.

### 4.1. `find`: the first match, or nothing {#find-the-first-match-or-nothing}

`find` returns the **first** element that passes the test, and stops there. When
no element passes, it returns `undefined`. Check for that before you read a
property of the result:

```js run
console.log([1, 2, 3].find(number => number > 1));      // 2

const enclosures = doc.inventory.enclosures;
const firstBad = enclosures.find(enc => enc.state !== "normal");
console.log(firstBad?.id ?? "none");                    // ENC-03

const missing = enclosures.find(enc => enc.id === "ENC-99");
console.log(missing);                                   // undefined
console.log(missing?.state ?? "not found");             // not found
```

`missing.state` would throw a `TypeError`, because `missing` is `undefined`.
`?.` and `??` (lecture 6) give a fallback instead.

### 4.2. `some` and `every` {#some-and-every}

- `some` answers "does **at least one** element pass?"
- `every` answers "do **all** elements pass?"

Both return `true` or `false`, and both stop as soon as the answer is known.

```js run
console.log([1, 2, 3].some(number => number > 2));      // true
console.log([1, 2, 3].every(number => number > 2));     // false

const enclosures = doc.inventory.enclosures;
console.log(enclosures.some(enc => enc.state !== "normal"));    // true - one is degraded
console.log(enclosures.every(enc => enc.state === "normal"));   // false
```

::: warning An empty array
`[].some(...)` is `false`: no element passes. `[].every(...)` is `true`: no element
fails. If an empty list means "no data", do not report it as healthy. Check the
length too: `list.length > 0 && list.every(enc => enc.state === "normal")`.
:::

**Try it:** write `allNormal(list)` and call it with normal records, with a
failed record, and with `[]`. For this check an empty list must give `false`.

### 4.3. `findIndex` (optional) {#findindex-optional}

`findIndex` returns the **position** of the first match, or `-1`, instead of the
element. Use `find` when you need the record itself.

```js run
console.log([1, 2, 3].findIndex(number => number > 1)); // 1
console.log([1, 2, 3].findIndex(number => number > 9)); // -1
```

### 4.4. `includes` or `some`? (optional) {#includes-or-some-optional}

`includes` (lecture 4) compares with `===` - it looks for an **exact value**.
`some` takes a **test**:

```js run
const features = doc.inventory.features;    // [ 'dedup', 'compression', 'encryption' ]

console.log(features.includes("encryption"));                  // exact value
console.log(features.some(f => f.startsWith("encr")));         // a test
console.log(features.some(f => f.toLowerCase() === "DEDUP".toLowerCase()));   // case-insensitive
```

### 4.5. Finding a value in the record list (optional) {#finding-a-value-in-the-record-list-optional}

The key / value records of lecture 4, with `find`:

```js run
const records = [
    { group: "Global Resources", item: "SYS", code: "BU", label: "Release", value: "10.12.39.0" },
    { group: "Enclosures", item: "ENC-01", code: "FW", label: "Firmware", value: "2.14" },
    { group: "Enclosures", item: "ENC-01", code: "ST", label: "State", value: "normal" },
];

const release = records.find(r => r.item === "SYS" && r.code === "BU")?.value;
console.log(release);       // 10.12.39.0
```

One `find` is fine. A `find` **inside** a loop over thousands of records walks the
whole list again and again - the slow pattern of lecture 4.
[Section 13](#_13-indexes) builds an index instead.

## 5. Methods on a dictionary: `Object.entries`

MDN: [Object.entries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries)

A dictionary (lecture 6) is an object whose keys are ids. In the report, the
modules are a dictionary - the key is the id of the module:

```js run
console.log(doc.inventory.modules);
// { '12_4.20': { status: 'OK', ... }, '12_4.08': { status: 'OK', ... },
//   '47_1.07': { status: 'FAILED', ... } }
```

An object is not an array, so it has no `map` or `filter`:
`doc.inventory.modules.map(...)` throws a `TypeError`. First turn the object into
an array. Lecture 6, section 5 showed three functions for it:

| Function | Gives an array of | For the modules |
|---|---|---|
| `Object.keys(obj)` | the keys | `[ '12_4.20', '12_4.08', '47_1.07' ]` |
| `Object.values(obj)` | the values | the three module objects |
| `Object.entries(obj)` | `[key, value]` pairs | `[ [ '12_4.20', { ... } ], ... ]` |

Then the array methods work as usual. When you need only the values, use
`Object.values`:

```js run
const modules = doc.inventory.modules;
console.log(Object.keys(modules));
console.log(Object.values(modules).some(m => m.status !== "OK"));      // true
```

### 5.1. Key and value in the callback {#key-and-value-in-the-callback}

When you need the key **and** the value, use `Object.entries`. Every element of
its array is a pair - an array of two. The callback can unpack the pair into two
names with array destructuring (lecture 6, section 9): `([key, m]) => ...`. The
parentheses are required, because the parameter is an array to unpack.

```js run
const entries = Object.entries(doc.inventory.modules);
console.log(entries[0]);        // [ '12_4.20', { status: 'OK', installed: '2025-11-20' } ]

const lines = entries.map(([key, m]) => `${key}: ${m.status}`);
console.log(lines);             // [ '12_4.20: OK', '12_4.08: OK', '47_1.07: FAILED' ]
```

`([key, m]) => ...` does the same as `pair => ...` with `pair[0]` and `pair[1]`
inside, but the names say what the two parts are.

The ids of the failed modules: `filter` keeps the pairs with a bad status, then
`map` takes the key of each pair.

```js run
const entries = Object.entries(doc.inventory.modules);
const failedPairs = entries.filter(([key, m]) => m.status !== "OK");
const failedIds = failedPairs.map(([key, m]) => key);
console.log(failedIds);         // [ '47_1.07' ]
```

Older rules do this with `for...in` and `hasOwnProperty` (lecture 6):

```js run
var modules = doc.inventory.modules;
var failedIds = [];
for (var key in modules) {
    if (modules.hasOwnProperty(key) && modules[key].status != "OK") {
        failedIds.push(key);
    }
}
console.log(failedIds);         // [ '47_1.07' ]
```

**Try it:** get the ids of the modules whose status is `"OK"`.

## 6. Chains: the text of an alert

The rule at the top of this page needs three steps: keep the problems, describe
each one, join the descriptions. First as separate steps, each with its own
variable:

```js run
const problems = doc.inventory.enclosures.filter(enc => enc.state !== "normal");
const lines = problems.map(enc => `${enc.id}: ${enc.state}`);
const text = lines.join("; ");
console.log(problems.length, text);     // 1 ENC-03: degraded
```

`join("; ")` (lecture 4) puts the elements of an array into one string, with
`"; "` between them.

`filter` returns an array, so you can call `map` directly on its result. `map`
returns an array too, so you can call `join` on its result. A series of calls
like this is a **chain**:

```js run
const text = doc.inventory.enclosures
    .filter(enc => enc.state !== "normal")
    .map(enc => `${enc.id}: ${enc.state}`)
    .join("; ");
console.log(text);                      // ENC-03: degraded
```

Read a chain from top to bottom: each line works on the result of the line above
it. A line that starts with a dot continues the expression of the line above.
`join` returns a string, not an array, so the chain ends there.

When nothing matches, `filter` gives `[]`, `map` of `[]` gives `[]`, and `join`
of `[]` gives the empty string:

```js run
const allNormal = [{ id: "ENC-01", state: "normal" }];
const text = allNormal
    .filter(enc => enc.state !== "normal")
    .map(enc => `${enc.id}: ${enc.state}`)
    .join("; ");
console.log(text === "");               // true
```

So check before you create an alert: `if (text === "") return;`.

::: tip Separate steps or a chain?
Both are correct. When a chain gives a wrong result, split it into steps again and
print each variable. A `for...of` loop is also fine when it is easier to read
("When a loop is clearer", below).
:::

**Try it:** write `problemText(list)` with these steps. With no matching records it
returns `""`. Keep the original order.

### 6.1. Two classic tasks as chains (optional) {#two-classic-tasks-as-chains-optional}

```js run
// TASK 1: the words that start with a given letter
const quote = "A common mistake that people make when trying to design something completely foolproof is to underestimate the ingenuity of complete fools";
const filterWordsStartingWithLetter = (sentence, letter) =>
    sentence.split(" ").filter(word => word.startsWith(letter));
console.log(filterWordsStartingWithLetter(quote, "t"));
// [ 'that', 'trying', 'to', 'to', 'the' ]
```

The second task ends with `reduce` - it adds the numbers up (section 9):

```js run
// TASK 2: the sum of the squares of the even numbers
const sumOfSquaredEvens = arr =>
    arr.filter(x => x % 2 === 0).map(x => x * x).reduce((sum, x) => sum + x, 0);
console.log(sumOfSquaredEvens([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]));     // 220
```

More tasks of this kind are in practice task 6.

### 6.2. When a loop is clearer (optional) {#when-a-loop-is-clearer-optional}

Methods are short and clear for **one** question at a time. A `for...of` loop is
often better when:

- you need to **stop early** in a way `find` / `some` cannot express, or skip with
  complex conditions;
- you compute **several results in one pass** (a count, a list and a minimum at
  once);
- the array is very large and the chain walks it several times - each method is
  one more pass over all elements (for a few thousand records this rarely
  matters);
- the callback becomes long.

```js run
// one pass, three results - a loop is natural here
let normal = 0;
const problems = [];
let lowest;
for (const enc of doc.inventory.enclosures) {
    if (enc.state === "normal") normal++;
    else problems.push(enc.id);
    if (lowest === undefined || enc.firmware < lowest) lowest = enc.firmware;
}
console.log(normal, problems, lowest);      // 3 [ 'ENC-03' ] 2.10
```

(`enc.firmware < lowest` compares strings - fine for `"2.10"` and `"2.14"`, but not
for `"2.9"`. In a real rule, use `compareVersions` of lecture 5.)

Choose what your team reads most easily. Both are correct; mixing is fine.

## 7. Reading existing rules

Older rules do the work of `filter` and `map` with a `for` loop, an `if` and
`push`. This rule creates the same alert as the rule at the top of the page:

```js run
function emit(id, details) {          // fake: prints instead of creating an alert
    console.log("ALERT for " + id + ": " + JSON.stringify(details));
}

function rule(doc) {  // never change this line
    var encs = doc.inventory.enclosures;
    var lines = [];
    for (var i = 0; i < encs.length; i++) {
        if (encs[i].state != "normal") {
            lines.push(encs[i].id + ": " + encs[i].state);
        }
    }
    if (lines.length == 0) return;
    var details = new Object();
    details["Problems"] = lines.join("; ");
    emit(doc.status.device_alias, details);
}

rule(doc);
```

The same rule, written with methods:

```js run
function emit(id, details) {          // fake: prints instead of creating an alert
    console.log("ALERT for " + id + ": " + JSON.stringify(details));
}

function rule(doc) {
    const enclosures = doc.inventory?.enclosures ?? [];
    const lines = enclosures
        .filter(enc => enc.state !== "normal")
        .map(enc => `${enc.id}: ${enc.state}`);
    if (lines.length === 0) return;
    emit(doc.status.device_alias, { "Problems": lines.join("; ") });
}

rule(doc);
```

Which part of the older rule became which part of the new one:

| Older rule | With methods |
|---|---|
| `for (var i = 0; i < encs.length; i++)` | the method walks the array |
| `encs[i]` | the callback parameter `enc` |
| `if (encs[i].state != "normal")` around the `push` | `filter(enc => enc.state !== "normal")` |
| `lines.push(encs[i].id + ": " + encs[i].state)` | `` map(enc => `${enc.id}: ${enc.state}`) `` |
| `var details = new Object(); details["Problems"] = ...` | the object literal `{ "Problems": ... }` (lecture 6) |
| `doc.inventory.enclosures` | `doc.inventory?.enclosures ?? []` (lecture 6) |

When you read a loop in an older rule, ask what it builds:

| The loop | The method |
|---|---|
| `push` of a value for **every** element | `map` |
| `if`, then `push` of the element itself | `filter` |
| `if`, then `push` of a value taken from the element | `filter`, then `map` |
| stops at the first match and keeps that element | `find` |
| sets a flag to `true` when one element matches | `some` |
| sets a flag to `false` when one element fails | `every` |

**Check yourself:**

1. Rewrite with a method:

   ```js
   var types = [];
   for (var i = 0; i < encs.length; i++) {
       types.push(encs[i].type);
   }
   ```

2. Rewrite with a method:

   ```js
   var ok = true;
   for (var i = 0; i < encs.length; i++) {
       if (encs[i].state != "normal") { ok = false; break; }
   }
   ```

3. A report has no `enclosures` key. What does each of the two rules above do?

::: details Answer
1. `const types = encs.map(enc => enc.type);` - a `push` for every element, so
   `map`.
2. `const ok = encs.every(enc => enc.state === "normal");` - the flag becomes
   `false` when one element fails, so `every`. For an empty list both give `true`;
   section 4 shows when that is a problem.
3. The older rule reads `encs.length` while `encs` is `undefined`: a `TypeError`,
   and the rule stops with an error. The modern rule gets `[]` from `?? []`, so
   `lines` is empty and it returns without an alert.
:::

## 8. `forEach` - do something with every element (optional) {#_8-foreach}

MDN: [Array.prototype.forEach()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)

::: info Reference material
Sections 8 - 14 are reference material. The homework does not need them.
:::

`forEach` calls the callback once for each element, in order. It is a `for...of`
loop written as a method:

```text
array.forEach((element, index, array) => {
    // code to run for each element
});
```

```js run
const numbers = [1, 2, 3, 4, 5];

// with a classic function
numbers.forEach(function (number, index) {
    console.log(`Index ${index}: ${number}`);
});

// with an arrow function
numbers.forEach((number, index) => {
    console.log(`Index ${index}: ${number}`);
});
```

`forEach` returns **nothing** (`undefined`). It is for **side effects**: printing,
adding to a total, pushing into another array.

The total of the sales:

```js run
const sales = [
    { product: "Laptop", amount: 1000 },
    { product: "Phone", amount: 500 },
    { product: "Tablet", amount: 300 }
];

let totalSales = 0;
sales.forEach(sale => totalSales += sale.amount);
console.log(totalSales);        // 1800
```

### 8.1. What `forEach` cannot do {#what-foreach-cannot-do}

```js run
const enclosures = doc.inventory.enclosures;

// 1. it returns undefined - not a new array
const result = enclosures.forEach(enc => enc.id);
console.log(result);            // undefined

// 2. there is no break: return only ends THIS call of the callback
enclosures.forEach(enc => {
    if (enc.state !== "normal") return;     // skips this one, goes on with the next
    console.log("normal:", enc.id);
});
```

To stop at the first match, use `find` or `some` (section 4) - or a `for...of`
loop with `break`.

::: tip `forEach` + `push` = `map` or `filter`
Older rules often build a new array like this:
`var ids = []; list.forEach(function (e) { ids.push(e.id); });`. That is `map`:
`const ids = list.map(e => e.id);`. And `forEach` with an `if` before the `push`
is `filter`.
:::

### 8.2. Changing the elements {#changing-the-elements}

Another task: add `isAdmin` to every user. `forEach` can change the objects
in the array:

```js run
const users = [
    { name: "Maria", role: "user" },
    { name: "Ivan", role: "admin" },
    { name: "Stoyan", role: "user" }
];

users.forEach(user => {
    user.isAdmin = user.role === "admin";       // changes the original objects!
});
console.log(users);
```

This changes the original objects - for the objects of `doc` that is exactly what
a rule must **not** do (lectures 5 and 6). To get records with the new key,
build new objects with `map` instead (section 2, "New records, not changed ones").

## 9. `reduce` - many values into one (optional) {#_9-reduce}

MDN: [Array.prototype.reduce()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)

`reduce` walks the array and carries one value from element to element - the
**accumulator**. The callback gets the accumulator so far and the current element,
and returns the **new** accumulator. At the end, `reduce` returns the last
accumulator.

```text
result = array.reduce((accumulator, current) => newAccumulator, initialValue);
```

```js run
const input = [1, 2, 3, 4];
const output = input.reduce((acc, curr) => {
    console.log(acc, curr);
    return acc + curr;
}, 0);
console.log(`output: ${output}`);
// 0 1
// 1 2
// 3 3
// 6 4
// output: 10
```

- **accumulator** - the value returned by the previous call (the first time: the
  initial value);
- **current** - the element being processed;
- **initialValue** - optional: the start value of the accumulator. Without it, the
  accumulator starts with the **first** element, and the callback starts at the
  **second**:

```js run
const input = [1, 2, 3, 4];
const output = input.reduce((acc, curr) => {
    console.log(acc, curr);
    return acc + curr;
});
console.log(`output: ${output}`);
// 1 2
// 3 3
// 6 4
// output: 10
```

This is the accumulator of lecture 4 (`let sum = 0; for (...) sum += x;`) as a
method.

::: info Animation
**Algorithms with arrays:** [3. Sum of the elements](../animations/arrayAlgorithms.html#3){target="_blank"} -
the same idea with a loop
:::

### 9.1. Always give an initial value {#always-give-an-initial-value}

```js run
try {
    [].reduce((acc, curr) => acc + curr);       // empty, no initial value
} catch (err) {
    console.log(err.name + ": " + err.message);
}
console.log([].reduce((acc, curr) => acc + curr, 0));     // 0 - fine
```

Without an initial value, `reduce` on an empty array throws a `TypeError`. A list
from a report can be empty - so give the initial value, unless you have checked
the length first. The rule in section 14 checks for an empty list
before reaching its `reduce`.

### 9.2. `reduce` on the report {#reduce-on-the-report}

```js run
const records = [
    { group: "Pools", item: "POOL-001", code: "CP", label: "Capacity GiB", value: "7168" },
    { group: "Pools", item: "POOL-002", code: "CP", label: "Capacity GiB", value: "10752" },
    { group: "Pools", item: "POOL-005", code: "CP", label: "Capacity GiB", value: "0" },
];

// a sum - the values are strings: convert them (lecture 2)
const totalGiB = records.reduce((sum, r) => sum + Number(r.value), 0);
console.log(totalGiB);              // 17920

// a maximum: keep the bigger one
const biggest = records.reduce((best, r) => (Number(r.value) > Number(best.value) ? r : best));
console.log(biggest.item);          // POOL-002
```

A count per value, into an object (more in section 12):

```js run
const states = doc.inventory.enclosures.reduce((counts, enc) => {
    counts[enc.state] = (counts[enc.state] ?? 0) + 1;
    return counts;
}, {});
console.log(states);                // { normal: 3, degraded: 1 }
```

::: tip When not to use `reduce`
`reduce` can do almost anything - and that is its problem: a long `reduce` is
hard to read. For a sum, a maximum or a count it is fine. When the callback grows
beyond a few lines, a `for...of` loop or a helper with a name is usually clearer.
`reduceRight` is the same as `reduce`, from the last element to the first.
:::

## 10. Sorting: `sort` and `toSorted` (optional) {#_10-sorting}

MDN: [Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort), [Array.prototype.toSorted()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/toSorted)

`sort` puts the elements in order **in place** - it changes the array - and
returns the same array.

### 10.1. Without a compare function: as strings {#without-a-compare-function-as-strings}

```js run
const input = [13, 1, 4, 1, 15, 9];
input.sort();
console.log(input);     // [ 1, 1, 13, 15, 4, 9 ] - sorted as strings!
```

Without a compare function, `sort` turns the elements into **strings** and sorts
them by their character codes - like the string comparison of lecture 3. `"13"`
comes before `"4"`, because `"1"` comes before `"4"`. Strings with capital letters
come before small ones:

```js run
console.log(["b", "a", "C"].sort());                            // [ 'C', 'a', 'b' ]
console.log(["2.10", "2.14", "2.9", "10.1"].sort());            // [ '10.1', '2.10', '2.14', '2.9' ]
```

The versions are in the wrong order too: `"10.1"` first, `"2.9"` last.

### 10.2. The compare function {#the-compare-function}

`sort(compareFn)` calls `compareFn(a, b)` for pairs of elements. The **sign** of the
number it returns decides the order:

| `compareFn(a, b)` returns | Order |
|---|---|
| a negative number | `a` comes **before** `b` |
| a positive number | `a` comes **after** `b` |
| `0` | `a` and `b` keep their order |

For numbers, `a - b` gives exactly that:

```js run
const input = [13, 1, 4, 1, 15, 9];
input.sort((a, b) => a - b);
console.log(input);                 // [ 1, 1, 4, 9, 13, 15 ] - ascending
input.sort((a, b) => b - a);
console.log(input);                 // [ 15, 13, 9, 4, 1, 1 ] - descending
```

For strings, `localeCompare` returns a negative number, `0` or a positive number:

```js run
const names = ["Maria", "ada", "Ivan"];
console.log([...names].sort());                                 // [ 'Ivan', 'Maria', 'ada' ]
console.log([...names].sort((a, b) => a.localeCompare(b)));     // [ 'ada', 'Ivan', 'Maria' ]
```

For versions, `compareVersions` of lecture 5 **is** a compare function - it
returns `-1`, `0` or `1`:

```js run
function compareVersions(a, b) {
    const pa = String(a ?? "").split(".").map(x => parseInt(x, 10) || 0);
    const pb = String(b ?? "").split(".").map(x => parseInt(x, 10) || 0);
    for (let i = 0; i < Math.max(pa.length, pb.length); i++) {
        const x = pa[i] ?? 0, y = pb[i] ?? 0;
        if (x !== y) return x < y ? -1 : 1;
    }
    return 0;
}

const levels = ["2.10", "2.14", "2.9", "10.1"];
console.log([...levels].sort(compareVersions));                       // [ '2.9', '2.10', '2.14', '10.1' ]
console.log([...levels].sort((a, b) => compareVersions(b, a)));       // highest first
```

### 10.3. Sorting records {#sorting-records}

Records are sorted by one of their keys. For example, the cities by population,
highest first:

```js run
const cities = [
    { name: "Sofia", population: 1_236_000 },
    { name: "Plovdiv", population: 343_424 },
    { name: "Burgas", population: 202_766 },
    { name: "Varna", population: 335_177 },
];
const sortedCities = [...cities].sort((a, b) => b.population - a.population);
console.log(sortedCities.map(c => c.name));     // [ 'Sofia', 'Plovdiv', 'Varna', 'Burgas' ]
```

### 10.4. One compare function for any key {#one-compare-function-for-any-key}

One compare function can sort by **any** key:

```js run
const todos = [
    { title: "Todo1", priority: "low" },
    { title: "Todo2", priority: "high" },
    { title: "Todo3", priority: "medium" },
    { title: "Todo4", priority: "high" },
];

function sortArrayByKey(arr, key) {
    return [...arr].sort((a, b) => (a[key] < b[key] ? -1 : a[key] > b[key] ? 1 : 0));
}
console.log(sortArrayByKey(todos, "priority").map(t => t.title + ":" + t.priority));
// [ 'Todo2:high', 'Todo4:high', 'Todo1:low', 'Todo3:medium' ]
```

The priorities are sorted as text: "high" < "low" < "medium". To sort them by
meaning, map each one to a number first: `const rank = { high: 0, medium: 1, low: 2 };`
and compare `rank[a.priority] - rank[b.priority]`.

### 10.5. Several keys {#several-keys}

Sort by the first key; when it is equal (the result is `0`), use the second. `||`
does it in one line: `0` is falsy, so `||` moves on to the next comparison. For
example, books by `id`, then by title:

```js run
const books = [
    { id: 2, title: "Book A", author: "Charles Dickens" },
    { id: 1, title: "Book B", author: "Jane Austen" },
    { id: 2, title: "Book C", author: "Agatha Christie" },
    { id: 1, title: "Book D", author: "H.G. Wells" },
];
const sortedBooks = [...books].sort((a, b) => a.id - b.id || a.title.localeCompare(b.title));
console.log(sortedBooks.map(b => `${b.id} ${b.title}`));
// [ '1 Book B', '1 Book D', '2 Book A', '2 Book C' ]
```

On the report - enclosures by type, then by firmware (lowest first), then by id:

```js run
function compareVersions(a, b) {
    const pa = String(a ?? "").split(".").map(x => parseInt(x, 10) || 0);
    const pb = String(b ?? "").split(".").map(x => parseInt(x, 10) || 0);
    for (let i = 0; i < Math.max(pa.length, pb.length); i++) {
        const x = pa[i] ?? 0, y = pb[i] ?? 0;
        if (x !== y) return x < y ? -1 : 1;
    }
    return 0;
}

const sorted = [...doc.inventory.enclosures].sort((a, b) =>
    a.type.localeCompare(b.type)
    || compareVersions(a.firmware, b.firmware)
    || a.id.localeCompare(b.id));

console.table(sorted);
```

Since ES2019 `sort` is **stable**: elements that compare as equal keep their
original order.

### 10.6. `sort` changes the array - sort a copy {#sort-changes-the-array-sort-a-copy}

```js run
const enclosures = doc.inventory.enclosures;
console.log(enclosures.map(e => e.id).join(" "));       // ENC-01 ENC-02 ENC-03 ENC-04

const byFirmware = [...enclosures].sort((a, b) => a.firmware.localeCompare(b.firmware));
console.log(byFirmware.map(e => e.id).join(" "));       // ENC-02 ENC-04 ENC-01 ENC-03
console.log(enclosures.map(e => e.id).join(" "));       // unchanged

// ES2023: toSorted returns a sorted COPY
const byState = enclosures.toSorted((a, b) => a.state.localeCompare(b.state));
console.log(byState.map(e => e.id).join(" "));          // ENC-03 ENC-01 ENC-02 ENC-04
```

- `[...arr].sort(...)` or `arr.slice().sort(...)` - copy, then sort. Works
  everywhere.
- `arr.toSorted(...)` - the same in one step (ES2023 - check that your rule engine
  supports it). Its brothers: `toReversed()`, `toSpliced()`, `with(index, value)`.
- **Never** `sort` an array of `doc` in place - the rest of the rule (and other
  helpers) would see the report in a different order.

`reverse` reverses the array in place; `toReversed` (ES2023) returns a reversed
copy.

### 10.7. The boolean compare function - a bug in older code {#the-boolean-compare-function-a-bug-in-older-code}

```js run
const levels = ["2.14", "2.10", "2.12"];

// a compare function that returns true / false
console.log([...levels].sort((a, b) => a > b));         // the order may not change at all!
// the fix: return a number
console.log([...levels].sort((a, b) => (a > b ? 1 : a < b ? -1 : 0)));
```

`a > b` returns `true` or `false`, which become `1` and `0` - never a negative
number. Some engines sorted such arrays by luck; in today's Node.js and Chrome the
array above stays as it is. If you find `sort(function (a, b) { return a > b; })`
in a rule, it is a bug.

## 11. `flat` and `flatMap` (ES2019) (advanced) {#_11-flat-and-flatmap}

MDN: [Array.prototype.flat()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat), [Array.prototype.flatMap()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flatMap)

`flat` turns an array of arrays into one array. `flatMap` is `map` followed by
`flat` - useful when each element gives **several** values:

```js run
console.log([[1, 2], [3, [4]]].flat());             // [ 1, 2, 3, [ 4 ] ] - one level
console.log([[1, 2], [3, [4]]].flat(Infinity));     // [ 1, 2, 3, 4 ] - all levels
```

Packed values: every record holds a list `"a;b"`. `map` gives an array of
arrays, `flatMap` gives one array:

```js run
const consoles = [
    { item: "SYS", value: "CON-01;CON-02" },
    { item: "BAK", value: "CON-03" },
];
console.log(consoles.map(r => r.value.split(";")));      // [ [ 'CON-01', 'CON-02' ], [ 'CON-03' ] ]
console.log(consoles.flatMap(r => r.value.split(";")));  // [ 'CON-01', 'CON-02', 'CON-03' ]
```

`flatMap` can also **drop** an element: return `[]` for it.

## 12. Grouping records (optional) {#_12-grouping-records}

MDN: [Object.groupBy()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/groupBy)

**Grouping** puts the elements of a list into an object: one key per group, and the
elements of the group in an array. First on a list of words, grouped by their
first letter:

```js run
const words = ["apple", "avocado", "banana", "blueberry", "cherry"];

const byLetter = {};
for (const word of words) {
    const letter = word[0];                         // the key of the group
    if (!byLetter[letter]) byLetter[letter] = [];   // first time: an empty list
    byLetter[letter].push(word);
}
console.log(byLetter);
// { a: [ 'apple', 'avocado' ], b: [ 'banana', 'blueberry' ], c: [ 'cherry' ] }
```

The record list of lecture 4 has one record per value - 79 records in
`report-records.json`, thousands in a real export:

```js run
const records = [
    { group: "Global Resources", item: "SYS", code: "BU", label: "Release", value: "10.12.39.0" },
    { group: "Enclosures", item: "ENC-01", code: "TY", label: "Type", value: "SSD-24" },
    { group: "Enclosures", item: "ENC-01", code: "FW", label: "Firmware", value: "2.14" },
    { group: "Enclosures", item: "ENC-01", code: "ST", label: "State", value: "normal" },
    { group: "Enclosures", item: "ENC-04", code: "TY", label: "Type", value: "SSD-24" },
    { group: "Enclosures", item: "ENC-04", code: "FW", label: "Firmware", value: "2.10" },
    { group: "Enclosures", item: "ENC-04", code: "ST", label: "State", value: "normal" },
    { group: "Pools", item: "POOL-001", code: "CP", label: "Capacity GiB", value: "7168" },
];
console.table(records);
```

A rule wants to ask "what is the firmware of ENC-04?" or "which enclosures are
there?". Grouping turns the flat list into an object that answers such questions
directly.

### 12.1. Four ways to write the same grouping {#four-ways-to-write-the-same-grouping}

The same task can be solved in several ways. All four group these records as
`{ "Global Resources": [...], "Enclosures": [...], "Pools": [...] }`:

```js run
const records = [
    { group: "Global Resources", item: "SYS", code: "BU", value: "10.12.39.0" },
    { group: "Enclosures", item: "ENC-01", code: "FW", value: "2.14" },
    { group: "Enclosures", item: "ENC-04", code: "FW", value: "2.10" },
    { group: "Pools", item: "POOL-001", code: "CP", value: "7168" },
];

// 1. a for...of loop (lecture 6)
const byGroup1 = Object.create(null);
for (const r of records) {
    if (!byGroup1[r.group]) byGroup1[r.group] = [];
    byGroup1[r.group].push(r);
}

// 2. forEach - the same, as a method
const byGroup2 = Object.create(null);
records.forEach(r => {
    if (!byGroup2[r.group]) byGroup2[r.group] = [];
    byGroup2[r.group].push(r);
});

// 3. reduce: the accumulator is the object of groups
const byGroup3 = records.reduce((acc, r) => {
    if (!acc[r.group]) acc[r.group] = [];
    acc[r.group].push(r);
    return acc;
}, Object.create(null));

// 4. Object.groupBy (ES2024): built in
const byGroup4 = Object.groupBy(records, r => r.group);

console.log(Object.keys(byGroup1), byGroup1.Enclosures.length);
console.log(Object.keys(byGroup3), byGroup3.Enclosures.length);
console.log(byGroup4);
```

- `Object.create(null)` makes a dictionary without inherited keys, so a group
  named `"constructor"` works too.
- The **loop** and **`forEach`** versions are the easiest to read.
- **`reduce`** keeps it in one expression - common in modern code.
- **`Object.groupBy`** is the shortest. It is new (ES2024, Node.js 21+): check that
  your rule engine supports it. Its result has no prototype, so Node.js prints it as
  `[Object: null prototype] { ... }` - it works like any other object, it only has
  no inherited keys such as `toString`.

You may also meet a "short" form:
`acc[r.group] = (acc[r.group] || []).concat(r);`. It works, but `concat` builds a
**new** array for every record and copies the old one into it - with thousands of
records that is much slower than `push`.

::: tip `groupBy` in your library
Your rule engine may not have `Object.groupBy`. The rule in section 14
shows `groupBy(list, keyOf)`, where `keyOf` returns the key of a record. This is
optional preparation for the later project, not a required helper now.
:::

### 12.2. Two levels: group, then item {#two-levels-group-then-item}

For a record list, one level is not enough: you want
`nested["Enclosures"]["ENC-04"]["Firmware"]` - the record list read like the nested
JSON document of lecture 6:

```js run
const records = [
    { group: "Global Resources", item: "SYS", code: "BU", label: "Release", value: "10.12.39.0" },
    { group: "Enclosures", item: "ENC-01", code: "FW", label: "Firmware", value: "2.14" },
    { group: "Enclosures", item: "ENC-01", code: "ST", label: "State", value: "normal" },
    { group: "Enclosures", item: "ENC-04", code: "FW", label: "Firmware", value: "2.10" },
    { group: "Enclosures", item: "ENC-04", code: "ST", label: "State", value: "normal" },
];

function nestRecords(records) {
    const nested = {};
    for (const r of records) {
        if (!nested[r.group]) nested[r.group] = {};
        if (!nested[r.group][r.item]) nested[r.group][r.item] = {};
        nested[r.group][r.item][r.label] = r.value;     // the label becomes a key
    }
    return nested;
}

const nested = nestRecords(records);
console.log(nested);
console.log(nested["Enclosures"]["ENC-04"]["Firmware"]);           // 2.10
console.log(Object.keys(nested["Enclosures"]));                    // [ 'ENC-01', 'ENC-04' ]
console.log(nested["Pools"]?.["POOL-001"]?.["Capacity GiB"] ?? "no data");   // no data
```

Walk the list **once**, and every later question is a direct lookup. A long
path with `?.` (lecture 6) works on the result too. This is what library helpers
for record exports do: group once, then read by path.

### 12.3. Counting per group {#counting-per-group}

With the groups ready, counting is `Object.entries` + `map`:

```js run
const enclosures = doc.inventory.enclosures;
const byState = Object.groupBy(enclosures, enc => enc.state);
const counts = Object.entries(byState).map(([state, list]) => `${state}: ${list.length}`);
console.log(counts.join(", "));         // normal: 3, degraded: 1
```

## 13. Indexes: an object, `Map` and `Set` (optional) {#_13-indexes}

### 13.1. An index: look up instead of searching {#an-index-look-up-instead-of-searching}

"For every enclosure, find its state" - with `find` inside `map`, each lookup may walk
the whole list again. An **index** is an object built in one pass, keyed by what
you look up:

```js run
// a small record list: two records for every enclosure
const records = [];
for (const enc of doc.inventory.enclosures) {
    records.push({ item: enc.id, code: "FW", value: enc.firmware });
    records.push({ item: enc.id, code: "ST", value: enc.state });
}
console.log(records.length);        // 8 records

// slow: a find for every lookup
const slow = ["ENC-03", "ENC-04"].map(id =>
    records.find(r => r.item === id && r.code === "ST")?.value);

// fast: an index, built once - the key is "item|code"
const index = {};
for (const r of records) index[`${r.item}|${r.code}`] = r.value;

const fast = ["ENC-03", "ENC-04"].map(id => index[`${id}|ST`]);
console.log(slow, fast);            // [ 'degraded', 'normal' ] [ 'degraded', 'normal' ]
```

The index keys combine `item` and `code` with `"|"`. In this example neither
part contains `"|"`, so different pairs give different keys. If a pair occurs
again, the last record wins. By contrast, `find` returns the first match; decide
which duplicate policy your data needs before replacing a search with an index.
Read a missing value with `index[key] ?? "?"` to keep valid `0`, `false` and `""`.

**Try it:** look up an existing state and a missing state. Build the index before
the lookups, not inside them. More practice: `homework-index.js`
(optional).

### 13.2. How much faster? {#how-much-faster}

With 9,500 records and 100 lookups, the slow version makes up to 950,000
comparisons; the index makes 9,500 steps once, and then each lookup is immediate.
Try it - the times and the ratio vary by computer:

```js run
// 10,000 made-up records: 2,500 items with 4 codes each
const many = Array.from({ length: 10_000 }, (_, i) => ({
    item: "ITEM-" + Math.floor(i / 4),
    code: ["FW", "ST", "TY", "TP"][i % 4],
    value: String(i)
}));
const ids = Array.from({ length: 1000 }, (_, i) => "ITEM-" + i * 2);

console.time("find in a loop");
const a = ids.map(id => many.find(r => r.item === id && r.code === "ST").value);
console.timeEnd("find in a loop");

console.time("index");
const idx = {};
for (const r of many) idx[r.item + "|" + r.code] = r.value;
const b = ids.map(id => idx[id + "|ST"]);
console.timeEnd("index");

console.log(a.join() === b.join());     // true - the same answers
```

### 13.3. `Map` {#map}

MDN: [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)

A `Map` is a collection of key / value pairs made for lookups:

```js run
const states = new Map();
states.set("ENC-01", "normal");
states.set("ENC-03", "degraded");

console.log(states.get("ENC-03"));      // degraded
console.log(states.get("ENC-99"));      // undefined
console.log(states.has("ENC-01"));      // true
console.log(states.size);               // 2
states.delete("ENC-01");
console.log(states);                    // Map(1) { 'ENC-03' => 'degraded' }
```

On the report: a `Map` built from `[key, value]` pairs - for example from `map()`.
A `for...of` walks the pairs in the order they were added:

```js run
const byId = new Map(doc.inventory.enclosures.map(enc => [enc.id, enc]));
console.log(byId.get("ENC-02").firmware);       // 2.10

for (const [id, enc] of byId) console.log(id, enc.state);
```

| | Object as an index | `Map` |
|---|---|---|
| Keys | strings (numbers become strings) | any value - also numbers, objects |
| Order | integer-like keys first, then creation order (lecture 6) | always the order of insertion |
| Size | `Object.keys(obj).length` | `map.size` |
| Inherited keys | yes (`constructor`, `toString`, ...) | none |
| JSON | `JSON.stringify` works | prints `{}` - convert with `Object.fromEntries(map)` |

For an index inside a rule, both work. Use `Map` when keys are not plain strings or
when ids could clash with inherited keys; use an object when the result goes into
JSON (an alert, a file).

### 13.4. `Set`: unique values {#set-unique-values}

MDN: [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

A `Set` holds each value **once**:

```js run
const numbers = new Set([1, 2, 2, 3, 3, 3]);
console.log(numbers);                   // Set(3) { 1, 2, 3 }
console.log([...numbers]);              // [ 1, 2, 3 ] - back to an array
```

On the report - the different firmware levels of the enclosures:

```js run
const firmware = doc.inventory.enclosures.map(enc => enc.firmware);
console.log(firmware);                  // [ '2.14', '2.10', '2.14', '2.10' ]

const unique = new Set(firmware);
console.log(unique);                    // Set(2) { '2.14', '2.10' }
console.log(unique.size);               // 2 - two different levels
console.log(unique.has("2.10"));        // true

// back to an array
console.log([...unique]);               // [ '2.14', '2.10' ]

// "do all enclosures run the same firmware?"
console.log(new Set(firmware).size === 1);      // false
```

The older way to remove duplicates is
`list.filter((x, i, arr) => arr.indexOf(x) === i)` - "keep the first occurrence".
It walks the array again for every element; `[...new Set(list)]` is shorter and
faster.

`Set` and `Map` are ES2015 - available everywhere. ES2025 added set operations
(`union`, `intersection`, `difference`, ...) - check that your rule engine supports
them before you use them.

## 14. A longer rule to read (optional) {#_14-a-longer-rule}

This rule also uses the reference sections: `reduce` (section 9), sorting
(section 10) and grouping (section 12). It reports the enclosures whose firmware
is below a minimum version, with `compareVersions` of lecture 5.

```js run
function emit(id, details) {          // fake: prints instead of creating an alert
    console.log("ALERT for " + id + ": " + JSON.stringify(details));
}

const MODELS = ["XR-210", "XR-220"];
const MIN_FIRMWARE = "2.14";

function compareVersions(a, b) {
    const pa = String(a ?? "").split(".").map(x => parseInt(x, 10) || 0);
    const pb = String(b ?? "").split(".").map(x => parseInt(x, 10) || 0);
    for (let i = 0; i < Math.max(pa.length, pb.length); i++) {
        const x = pa[i] ?? 0, y = pb[i] ?? 0;
        if (x !== y) return x < y ? -1 : 1;
    }
    return 0;
}

function groupBy(list, keyOf) {
    const groups = Object.create(null);
    for (const item of list) {
        const key = keyOf(item);
        if (!groups[key]) groups[key] = [];
        groups[key].push(item);
    }
    return groups;
}

function rule(doc) {
    if (!MODELS.includes(doc.overview?.model)) return;
    const enclosures = doc.inventory?.enclosures ?? [];

    const outdated = enclosures.filter(enc => compareVersions(enc.firmware, MIN_FIRMWARE) < 0);
    const anyNotNormal = enclosures.some(enc => enc.state !== "normal");
    if (outdated.length === 0 && !anyNotNormal) return;

    const lowest = enclosures
        .map(enc => enc.firmware)
        .reduce((low, fw) => (compareVersions(fw, low) < 0 ? fw : low));

    const lines = [...outdated]
        .sort((a, b) => compareVersions(a.firmware, b.firmware) || a.id.localeCompare(b.id))
        .map(enc => `${enc.id} (${enc.firmware})`);

    const byType = groupBy(enclosures, enc => enc.type);
    const types = Object.entries(byType).map(([type, list]) => `${type}: ${list.length}`);

    emit(doc.status.device_alias, {
        "Model": doc.overview.model,
        "Enclosures": types.join(", "),
        "Lowest firmware": lowest,
        "Outdated": lines.join("; "),
        "Not normal": enclosures.filter(enc => enc.state !== "normal").map(enc => enc.id).join(", ")
    });
}

console.log("example JSON document:");
rule(doc);

console.log("a second report:");
rule({
    overview: { model: "XR-210" },
    status: { device_alias: "LAB-DEV-02" },
    inventory: { enclosures: [
        { id: "ENC-01", type: "SSD-24", firmware: "2.14", state: "normal" },
        { id: "ENC-02", type: "SSD-24", firmware: "2.9", state: "normal" },
        { id: "ENC-03", type: "SSD-24", firmware: "2.12", state: "normal" }
    ] }
});
```

Here is a rule in the older style that does the same work - `var`, `function (x)`
callbacks, `forEach` with `push`, `for...in`, a catch-all `try`:

```js run
function emit(id, details) {
    console.log("ALERT for " + id + ": " + JSON.stringify(details));
}

function rule(doc) {  // never change this line
    try {
        var models = ["XR-210", "XR-220"];
        if (models.indexOf(doc.overview.model) === -1) return;
        var encs = doc.inventory.enclosures;

        var outdated = encs.filter(function (e) { return e.firmware < "2.14"; });
        var notNormal = [];
        encs.forEach(function (e) {
            if (e.state != "normal") notNormal.push(e.id);
        });
        if (outdated.length == 0 && notNormal.length == 0) return;

        var byType = {};
        encs.forEach(function (e) {
            if (!byType.hasOwnProperty(e.type)) byType[e.type] = [];
            byType[e.type].push(e);
        });
        var types = [];
        for (var t in byType) {
            if (byType.hasOwnProperty(t)) types.push(t + ": " + byType[t].length);
        }

        var lines = [];
        outdated.sort(function (a, b) { return a.firmware > b.firmware; })
                .forEach(function (e) { lines.push(e.id + " (" + e.firmware + ")"); });

        var details = new Object();
        details["Model"] = doc.overview.model;
        details["Enclosures"] = types.join(", ");
        details["Outdated"] = lines.join("; ");
        details["Not normal"] = notNormal.join(", ");
        emit(doc.status.device_alias, details);
    } catch (err) {
        return;
    }
}

console.log("example JSON document:");
rule(doc);

console.log("a second report:");
rule({
    overview: { model: "XR-210" },
    status: { device_alias: "LAB-DEV-02" },
    inventory: { enclosures: [
        { id: "ENC-01", type: "SSD-24", firmware: "2.14", state: "normal" },
        { id: "ENC-02", type: "SSD-24", firmware: "2.9", state: "normal" },
        { id: "ENC-03", type: "SSD-24", firmware: "2.12", state: "normal" }
    ] }
});
console.log("(end)");
```

**Check yourself:**

1. Match the parts: which lines of the old rule do the work of `filter`, of the
   `notNormal` list, of `groupBy`, of `Object.entries(...).map(...)`?
2. For the second report the modern rule reports `ENC-02 (2.9); ENC-03 (2.12)`,
   the old rule only `ENC-03 (2.12)`. Which line misses ENC-02, and why? (Lecture 3.)
3. `outdated.sort(function (a, b) { return a.firmware > b.firmware; })` - what is
   wrong with it? Does it change `doc`?
4. The old rule has no "Lowest firmware". Write it with `reduce` and
   `compareVersions`, in one line.
5. A report has `enclosures: []`. What does each rule do? And a report **without**
   `enclosures`?

::: details Answer
1. `encs.filter(function (e) { ... })` is the `filter`; the first `forEach` with
   `push` is `filter` + `map` (the `notNormal` list); the second `forEach` with
   `hasOwnProperty` is `groupBy`; the `for...in` loop with `push` is
   `Object.entries(byType).map(...)`.
2. `encs.filter(function (e) { return e.firmware < "2.14"; })` compares
   **strings**, character by character: `"2.12" < "2.14"` is `true` (`"2"` < `"4"`
   at position 3), but `"2.9" < "2.14"` is `false` (`"9"` > `"1"` at position 2) -
   although version 2.9 is lower than 2.14. The modern rule compares the parts as
   numbers with `compareVersions`. Nothing fails, so nobody notices: one outdated
   enclosure is silently missing from the alert.
3. The callback returns `true` / `false`, never a negative number - the order is
   not reliable (section 10). It does not change `doc`: `filter` made a new array,
   and `sort` changes only that one. `encs.sort(...)` would change `doc`.
4. `const lowest = encs.map(e => e.firmware).reduce((low, fw) => (compareVersions(fw, low) < 0 ? fw : low));` -
   safe here, because the rule already returned when there were no enclosures (or
   give an initial value).
5. `[]`: both return without an alert - nothing is outdated, nothing is not normal.
   Without `enclosures`: the old rule calls `undefined.filter` - a `TypeError`,
   swallowed by the `catch`: no alert and no error. The modern rule uses
   `?? []` and also gives no alert - but on purpose, and a real bug elsewhere would
   still show as an error.
:::

## 15. Practice

Get the new tasks in your Homework repository:

```bash
git pull --no-rebase --no-edit upstream main
node 07-array-methods/practice/task1-core.js
```

Write inside each `your code` block, then run the file again. The checks print
`OK`, `FAIL` or `TODO`.

In class we write `practice/task1-core.js`: `some`, and the text of an alert with
`filter`, `map` and `join` (sections 3, 4 and 6). The homework is `homework.js`
(see [Homework](#homework) below).

::: details More practice, for the reference sections (optional)
None of these files is needed for the next session.

| File | What you practise | Sections |
|---|---|---|
| `practice/task2-predict.js` | Predict the results: the methods of the lesson, `forEach`, `reduce`, sorting, `Map`, `Set` | 1 - 4, 8 - 13 |
| `practice/task3-enclosures.js` | Parts 1 - 4 repeat the lesson; parts 5 - 8 add `reduce`, sorting and new objects | 2 - 4, 9, 10 |
| `practice/task4-sort.js` | Sorting numbers, names, versions and records, also by several keys | 10 |
| `practice/task5-group-records.js` | Grouping, nesting, an index, unique values and totals | 5, 9, 10, 12, 13 |
| `practice/task6-classic-methods.js` | Classic tasks with methods, sorting and grouping | 2 - 4, 8 - 10, 12 |
| `homework-index.js` | An object index, built once, for many lookups | 13 |
| `homework-extension.js` | Outdated modules, a pool report and many lookups | 5, 9, 10, 13 |
:::

## Summary

| Need | Use |
|---|---|
| One new value per element | `map`; the callback returns the new value |
| The numbers of a version | `version.split(".").map(x => parseInt(x, 10) \|\| 0)` - never `.map(parseInt)` |
| All matching records | `filter`; the callback returns a test |
| The first matching record | `find`; it gives `undefined` when nothing matches |
| Does any / do all records match? | `some` / `every`; decide what an empty list means |
| Methods on a dictionary | `Object.values(obj)`, or `Object.entries(obj)` with `([key, value]) => ...` |
| The text of an alert | `filter`, then `map`, then `join`; `""` when nothing matches |
| Older callbacks | `function (x) { return ...; }` does the same as `x => ...` |
| Older loops | `push` for every element = `map`; `if` + `push` = `filter` |
| Protect the report | The callback must not change the records; build new objects instead |

## Homework

1. Complete `07-array-methods/homework.js` - six small helpers: the ids, the
   failed records, the first failed record, "all normal" for a non-empty list,
   the numbers of a version, and the failed modules of a dictionary (an older
   loop to rewrite with methods).
2. Finish `practice/task1-core.js` if you did not finish it in class.
3. Bring any check that still fails, and the code you tried, to the next session.

The other files of `07-array-methods/` are optional (see Practice above).

## Read more

- MDN: [Array methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#instance_methods),
  [map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map),
  [filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter),
  [find()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find),
  [Object.entries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries),
  [reduce()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce),
  [sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort),
  [Object.groupBy()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/groupBy),
  [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map),
  [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set),
  [console.table()](https://developer.mozilla.org/en-US/docs/Web/API/console/table_static)
- javascript.info: [Array methods](https://javascript.info/array-methods),
  [Map and Set](https://javascript.info/map-set)
- Eloquent JavaScript (4th edition): [Higher-order functions](https://eloquentjavascript.net/05_higher_order.html)
- Exercises: [JavaScript array exercises](https://www.w3resource.com/javascript-exercises/javascript-array-exercises.php) (w3resource)

**Next session:** strings, regular expressions, dates and numbers - clean the
version formats of your products, read the patterns in existing rules, and turn
the many date formats of the reports into dates you can compare.
