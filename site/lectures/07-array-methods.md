---
title: 7. Array methods
---

# 7. Array methods: selecting records and simple lookups

<div class="lecture-meta">
  <span>Session 7</span><span>practice: <code>07-array-methods/</code> in the homework repository</span>
  <span><a href="../example-document"><code>doc</code>: the example document (<code>sample-asset.json</code>)</a></span>
</div>

**Today you will learn to:**

- write a callback that answers one question about one record;
- select records with `filter` and produce values with `map`;
- find one record with `find`, or answer yes/no questions with `some` and `every`;
- build alert text with `filter`, `map` and `join`, without changing the report;
- build a simple object index for repeated lookups, if we reach it in class.

::: tip Your route through this page
Start with sections **1, 3, 4 and 5**, then **8: Chains** and the first example of
**10: An index**. The short older-code example is in section 1. The other
sections are optional reference material, not extra homework. If we defer the
index, its task waits too. The course project starts later.
:::

Where this fits in the sample check rule - select the records, then describe them.
Return to this example after sections 3, 4 and 8:

```js
function rule(doc) {
    const enclosures = doc.inventory?.enclosures ?? [];
    const problems = enclosures.filter(enc => enc.state !== "normal"); // 4
    const lines = problems.map(enc => `${enc.id}: ${enc.state}`);      // 3
    if (lines.length === 0) return;
    emit(doc.status.device_alias, { "Problems": lines.join("; ") });   // 8
}
```

This example assumes that `enclosures`, when present, is an array of records.
A loop is still a good choice when it makes the steps easier to understand.

## 1. From loops to methods

MDN: [Array methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#instance_methods)

The method walks the array. Your callback receives one element and returns one
answer. First, trace a named function, then the equivalent arrow function:

```js run
function double(number) {
    return number * 2;
}
const numbers = [2, 4, 6];
console.log(numbers.map(double));             // [4, 8, 12]
console.log(numbers.map(number => number * 2)); // [4, 8, 12]
```

`map` calls `double(2)`, `double(4)`, then `double(6)`, and collects the returned
values. Pass `double`, not `double()`: the method supplies each argument.

| Question | Method | Result |
|---|---|---|
| One value from each element? | `map` | A new array |
| Which elements match? | `filter` | A new array of matching elements |
| Which is the first match? | `find` | One element, or `undefined` |
| Does any element match? | `some` | A boolean |
| Does every element match? | `every` | A boolean |

### Reading existing callbacks

Older rules use `function (enc) { ... }`. It is the same callback written in
another form. Read the parameter and the returned value in both versions:

```js run
const enclosures = doc.inventory.enclosures;
const ids = enclosures.map(enc => enc.id);
var olderIds = enclosures.map(function (enc) { return enc.id; });
console.log(ids, olderIds);
```

These methods also pass the index and the array after the element; most callbacks
need only the element. `reduce` and `sort` have different callback arguments;
they are optional reference topics below.

::: info Animation
**Functions and data:** [5. A callback, call by call](../animations/functionsAndData.html#5){target="_blank"}
:::

### Look at the data first: `console.table` (optional)

MDN: [console.table()](https://developer.mozilla.org/en-US/docs/Web/API/console/table_static)

Use a table to inspect the records before writing a condition:

```js run
console.table(doc.inventory.enclosures, ["id", "state"]);
```

## 2. `forEach` - do something with every element (optional) {#_2-foreach-do-something-with-every-element}

MDN: [Array.prototype.forEach()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)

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

### What `forEach` cannot do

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

To stop at the first match, use `find` or `some` (section 5) - or a `for...of`
loop with `break`.

::: tip `forEach` + `push` = `map` or `filter`
Older rules often build a new array like this:
`var ids = []; list.forEach(function (e) { ids.push(e.id); });`. That is `map`:
`const ids = list.map(e => e.id);`. And `forEach` with an `if` before the `push`
is `filter`.
:::

### Changing the elements (optional)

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
a rule must **not** do (lectures 5 and 6). `map` can build new objects when its callback returns a new object literal
(section 3). Merely using `map` does not prevent mutation.

## 3. `map` - a new array, one result per element

MDN: [Array.prototype.map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

`map` puts what the callback **returns** into a new array of the same length:

```js run
const words = ["red", "blue"];
console.log(words.map(word => word.toUpperCase())); // ["RED", "BLUE"]

const enclosures = doc.inventory.enclosures;
console.log(enclosures.map(enc => enc.id));
console.log(enclosures.map(enc => `${enc.id}: ${enc.state}`));
```

With a body in braces, write `return`: `enc => { return enc.id; }`.
`enc => { enc.id; }` returns `undefined` for each element.

A new array does not automatically mean new objects. The callback must avoid
changing the input record. To return a changed record, create a new object:

```js run
const records = [{ id: "ENC-01", state: "normal" }];
const rows = records.map(enc => ({ id: enc.id, ok: enc.state === "normal" }));
console.log(rows);       // [{ id: "ENC-01", ok: true }]
console.log(records);    // [{ id: "ENC-01", state: "normal" }] - unchanged
```

**Try it:** use `map` to return the state of each enclosure. Keep the same order.

### More transformations (optional)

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

### Versions, dictionaries and callback traps (optional)

For `map`, the callback arguments are the element, its index and the input array:

```js run
["a", "b", "c"].map((element, index, array) => {
    console.log(element, index, array);
    return element.toUpperCase();
});
```

Lecture 4 promised it: the parts of a version as numbers.

```js run
console.log("4.2.1.7".split(".").map(Number));      // [ 4, 2, 1, 7 ]
```

A dictionary has no `map`, but `Object.entries` turns it into an array of
`[key, value]` pairs (lecture 6):

```js run
const lines = Object.entries(doc.inventory.modules)
    .map(([key, m]) => `${key}: ${m.status}`);
console.log(lines);     // [ '12_4.20: OK', '12_4.08: OK', '47_1.07: FAILED' ]
```

#### Two traps

```js run
// 1. braces without return: every result is undefined (lecture 5)
const wrong = [1, 2, 3].map(x => { x * 2 });
console.log(wrong);                 // [ undefined, undefined, undefined ]

// 2. map passes THREE arguments - parseInt takes the index as its radix!
console.log(["1", "2", "3"].map(parseInt));                 // [ 1, NaN, NaN ]
console.log(["1", "2", "3"].map(s => parseInt(s, 10)));     // [ 1, 2, 3 ]
```

The second trap explains why existing rules write
`.map(function (x) { return parseInt(x, 10) || 0; })` and not `.map(parseInt)`:
`parseInt("2", 1)` and `parseInt("3", 2)` are `NaN` - base 1 does not exist, and
"3" is not a digit in base 2.

## 4. `filter` - the elements that pass

MDN: [Array.prototype.filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)

`filter` keeps an element when the callback returns a truthy value. Write a
condition: the result contains the original matching elements, not the booleans.

```js run
console.log([1, 2, 3, 4].filter(number => number > 2)); // [3, 4]

const problems = doc.inventory.enclosures.filter(enc => enc.state !== "normal");
console.log(problems);        // the matching records
console.log(problems.length); // 1
```

The result can be empty. It is a new array, but its objects are still shared with
the input. Read them without changing them.

**Try it:** keep only the enclosures whose state is `"normal"`. How many remain?

### More conditions (optional)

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

The failed modules of a dictionary: `Object.entries`, then `filter`, then `map`.

```js run
const failed = Object.entries(doc.inventory.modules)
    .filter(([, m]) => m.status !== "OK")
    .map(([key]) => key);
console.log(failed);                            // [ '47_1.07' ]
```

`[, m]` skips the first element of the pair - array destructuring with a hole
(lecture 6).

#### `filter(Boolean)`: drop the empty values (optional)

`Boolean` is a function too: `Boolean(x)` is `true` for truthy values. As a
callback it drops `""`, `undefined`, `null` - and also `0` and `false`:

```js run
const consoles = "CON-01;;CON-02;".split(";");
console.log(consoles);                      // [ 'CON-01', '', 'CON-02', '' ]
console.log(consoles.filter(Boolean));      // [ 'CON-01', 'CON-02' ]

console.log([3, 0, 5, null].filter(Boolean));   // [ 3, 5 ] - the 0 is gone too!
```

::: tip Instead of `splice` in a loop
Lecture 4 showed the bug of `splice` while walking forwards
([Array methods 7](../animations/arrayMethods.html#7){target="_blank"}). `filter`
does not change the array: build a new one with the elements you **keep**:
`const left = list.filter(x => x.state !== "removed");`
:::

## 5. `find`, `findIndex`, `some` and `every`

MDN: [find](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find), [some](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some), [every](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)

### `find`: one record, or no match

`find` returns the first matching element, or `undefined`. It stops when it finds
a match. Check the result before reading its properties:

```js run
console.log([1, 2, 3].find(number => number > 1)); // 2
const enclosures = doc.inventory.enclosures;
const firstBad = enclosures.find(enc => enc.state !== "normal");
console.log(firstBad?.id ?? "none");             // ENC-03
const missing = enclosures.find(enc => enc.id === "ENC-99");
console.log(missing?.state ?? "not found");      // not found
```

### `some` and `every`

`some` asks whether at least one element passes. `every` asks whether all pass.
Both return a boolean and stop as soon as the answer is known.

```js run
console.log([1, 2, 3].some(number => number > 2));  // true
console.log([1, 2, 3].every(number => number > 2)); // false
const enclosures = doc.inventory.enclosures;
console.log(enclosures.some(enc => enc.state !== "normal"));  // true
console.log(enclosures.every(enc => enc.state === "normal")); // false
```

::: warning An empty array
`[].some(...)` is `false`; `[].every(...)` is `true`. If an empty list means
"no data", do not report it as healthy. Check the length too:
`list.length > 0 && list.every(enc => enc.state === "normal")`.
:::

**Try it:** write `allNormal(list)` and call it with normal records, a failed
record, and `[]`. For this check, an empty list must give `false`.

### `findIndex` (optional)

`findIndex` returns the position of the first match, or `-1`, instead of the
record. Use `find` when you need the record itself.

```js run
console.log([1, 2, 3].findIndex(number => number > 1)); // 1
console.log([1, 2, 3].findIndex(number => number > 9)); // -1
```

### `includes` or `some`? (optional)

`includes` (lecture 4) compares with `===` - for **exact values**. `some` takes a
**condition**:

```js run
const features = doc.inventory.features;    // [ 'dedup', 'compression', 'encryption' ]

console.log(features.includes("encryption"));                  // exact value
console.log(features.some(f => f.startsWith("encr")));         // a condition
console.log(features.some(f => f.toLowerCase() === "DEDUP".toLowerCase()));   // case-insensitive
```

### Finding a value in the record list (optional)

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

One `find` is fine. A `find` **inside** a loop over thousands of records is the
slow pattern of lecture 4 - [section 10](#_10-indexes-map-and-set) builds an index
instead.

## 6. `reduce` - many values into one (optional) {#_6-reduce-many-values-into-one}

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

### Always give an initial value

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
the length first. The extended rule in section 11 checks for an empty list
before reaching its `reduce`.

### `reduce` on the report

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

A count per value, into an object (more in section 9):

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

## 7. Sorting: `sort` and `toSorted` (optional) {#_7-sorting-sort-and-tosorted}

MDN: [Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort), [Array.prototype.toSorted()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/toSorted)

`sort` puts the elements in order **in place** - it changes the array - and
returns the same array.

### Without a compare function: as strings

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

### The compare function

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

### Sorting records (optional)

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

### One compare function for any key (optional)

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

### Several keys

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

### `sort` changes the array - sort a copy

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

### The boolean compare function - a bug in older code (optional)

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

## 8. Chaining, `flat` and `flatMap` - and when a loop is clearer

### Chains

Start with separate steps. Each name lets you inspect the result:

```js run
const problems = doc.inventory.enclosures.filter(enc => enc.state !== "normal");
const lines = problems.map(enc => `${enc.id}: ${enc.state}`);
const text = lines.join("; ");
console.log(problems.length, text); // 1 ENC-03: degraded
```

The same steps form a chain because `filter` and `map` return arrays:

```js run
const text = doc.inventory.enclosures
    .filter(enc => enc.state !== "normal")
    .map(enc => `${enc.id}: ${enc.state}`)
    .join("; ");
console.log(text); // ENC-03: degraded
```

For debugging, use the separate variables again. Read the records without
changing them. A plain `for...of` loop is equally valid when it is clearer.

**Try it:** write `problemText(list)` with these steps. With no matching records,
return `""`. Keep the original order; no sorting is needed.

### Two classic tasks as chains (optional)

```js run
// TASK 1: the words that start with a given letter
const quote = "A common mistake that people make when trying to design something completely foolproof is to underestimate the ingenuity of complete fools";
const filterWordsStartingWithLetter = (sentence, letter) =>
    sentence.split(" ").filter(word => word.startsWith(letter));
console.log(filterWordsStartingWithLetter(quote, "t"));
// [ 'that', 'trying', 'to', 'to', 'the' ]
```

```js run
// TASK 2: the sum of the squares of the even numbers
const sumOfSquaredEvens = arr =>
    arr.filter(x => x % 2 === 0).map(x => x * x).reduce((sum, x) => sum + x, 0);
console.log(sumOfSquaredEvens([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]));     // 220
```

More tasks of this kind are in practice task 5.

### `flat` and `flatMap` (ES2019) (advanced)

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

### When a loop is clearer (optional)

Methods are short and clear for **one** question at a time. A `for...of` loop is
often better when:

- you need to **stop early** in a way `find` / `some` cannot express, or skip with
  complex conditions;
- you compute **several results in one pass** (a count, a list and a maximum at
  once);
- the array is very large and the chain walks it several times - each method is
  one more pass over all elements (for a few thousand records this rarely
  matters);
- the callback becomes long - a long `reduce` especially.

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
for `"2.9"`. In a real rule, use `compareVersions`.)

Choose what your team reads most easily. Both are correct; mixing is fine.

## 9. Grouping records (optional) {#_9-grouping-records}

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

### Four ways to write the same grouping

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
Your rule engine may not have `Object.groupBy`. The extended rule in section 11
shows `groupBy(list, keyOf)`, where `keyOf` returns the key of a record. This is
optional preparation for the later project, not a required helper now.
:::

### Two levels: group, then item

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

### Counting per group (optional)

With the groups ready, counting is `Object.entries` + `map`:

```js run
const enclosures = doc.inventory.enclosures;
const byState = Object.groupBy(enclosures, enc => enc.state);
const counts = Object.entries(byState).map(([state, list]) => `${state}: ${list.length}`);
console.log(counts.join(", "));         // normal: 3, degraded: 1
```

## 10. Indexes: `Map` and `Set`

### An index: look up instead of searching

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
the lookups, not inside them. Use `homework-index.js` only if we practised this
section in class.

### How much faster? (optional)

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

### `Map` (optional) {#map}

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

### `Set`: unique values (optional) {#set-unique-values}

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

## 11. Reading existing rules (optional)

This extended rule combines the optional topics. Read it after studying those
sections; it is not the small rule from the start of the lecture.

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
   not reliable (section 7). It does not change `doc`: `filter` made a new array,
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

## 12. The course project: kickoff (later) {#_12-the-course-project-kickoff}

The project starts later. There is no repository setup or library submission for
this lesson. Keep your completed helper functions for reuse. The
[project page](/project) describes the proposed library; the kickoff date and
first assignment will be confirmed separately.

Grouping, `nestRecords`, `get` and modules are future project work, not assumed
knowledge from this lesson.

## 13. Practice

Get the new tasks in your Homework repository:

```bash
git pull --no-rebase --no-edit upstream main
node 07-array-methods/practice/task6-core.js
```

Write inside each `your code` block, then run the file again. The checks print
`OK`, `FAIL` or `TODO`.

| Route | File | Work |
|---|---|---|
| In class | `practice/task6-core.js` | `some` and alert text with `filter`, `map`, `join` |
| Required homework | `homework.js` | Four small helpers using `map`, `filter`, `find`, `every` |
| Only after the index lesson | `homework-index.js` | Build an object index once; look up requested keys |
| Optional reference practice | `practice/task1-predict.js` | Predictions, including `reduce`, sorting, `Map`, `Set` |
| Optional reference practice | `practice/task2-enclosures.js` | Parts 1 - 4 repeat the basics; 5 - 8 extend them with `reduce`, sorting and new objects |
| Optional reference practice | `practice/task3-sort.js` | Sorting, including several keys (section 7) |
| Optional reference practice | `practice/task4-group-records.js` | Grouping, nesting, `Map`, unique values and totals (sections 6, 7, 9, 10) |
| Optional reference practice | `practice/task5-classic-methods.js` | Extra examples with methods, sorting and grouping |
| Optional extended homework | `homework-extension.js` | Outdated modules, a pool report and repeated lookups |

The optional files are a practice bank. You do not need to finish them for the
next session. The required work uses no `reduce`, sorting, `Map`, `Set`, grouping
or project setup.

## Summary

| Need | Use |
|---|---|
| One value per element | `map`; return the new value from the callback |
| All matching records | `filter`; return a condition |
| First matching record | `find`; handle `undefined` |
| Any / all records match | `some` / `every`; decide what an empty list means |
| Alert text | `filter`, then `map`, then `join` |
| Repeated lookups | Build an object index once; use brackets and `??` |
| Read old callbacks | `function (x) { return ...; }` has the same role as `x => ...` |
| Protect the report | Do not change input records inside callbacks; a new array can still share objects |

## Homework

1. Complete `07-array-methods/homework.js`: ids, failed records, the first failed
   record, and a check that a non-empty list is all normal.
2. Finish `practice/task6-core.js` if needed. Bring any failing check and the
   code you tried to the next session.
3. Only if we built an index together: complete `homework-index.js`. Otherwise
   leave it until the index lesson. Preserve valid falsy values and use `"?"`
   only for missing or null values.
4. No project repository is required yet. The other files are optional extensions,
   not work to catch up on before the next session.

## Read more

- MDN: [Array methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#instance_methods),
  [map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map),
  [filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter),
  [reduce()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce),
  [sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort),
  [find()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find),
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
