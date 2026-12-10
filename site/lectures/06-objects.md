---
title: 6. Objects, deep paths and data shapes
---

# 6. Objects, deep paths and data shapes

<div class="lecture-meta">
  <span>Session 6</span><span>practice: <code>06-objects/</code> in the homework repository</span>
  <span><a href="../example-document"><code>doc</code>: the example document (<code>sample-asset.json</code>)</a></span>
</div>

**Today you will learn to:**

- create an object, and read, add, change and delete its properties - with a dot
  and with square brackets;
- read long paths in nested objects without a `TypeError`: `?.` and `??`, and the
  older `&&` chain;
- walk all the keys and values of an object, and use an object as a
  **dictionary** - keys that are ids, and information hidden in the keys;
- recognise the same data in different shapes - a list, a dictionary, a flattened
  export;
- know when two variables share one object, and make a copy;
- use spread `...` and simple destructuring;
- write a function that builds the details object of an alert;
- read the object code of older rules.

Where this fits in the sample check rule - today's rule reads a **dictionary** of
modules and builds the details of an alert. It uses almost every topic of this
lecture, so you read it at the end, in
[section 12](#_12-reading-existing-rules), together with an older rule that does
the same work.

## 1. What is an object? {#_1-what-is-an-object}

MDN: [Working with objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects)

A rule needs several facts about one device: its name, its model, its serial
number. With what you know so far, that is one variable per fact:

```js run
const name = "LAB-DEV-01";
const model = "XR-220";
const serial = "SN4X7Q92";
console.log(name, model, serial);
```

The three values belong together, but nothing in the code says so. To give the
device to a function you pass three values, and a second device needs three more
variables (`name2`, `model2`, ...). An **object** keeps all of them under one
name:

```js run
const device = {
    name: "LAB-DEV-01",
    model: "XR-220",
    serial: "SN4X7Q92"
};

console.log(device);            // { name: 'LAB-DEV-01', model: 'XR-220', serial: 'SN4X7Q92' }
console.log(device.model);      // XR-220
```

Each line inside the braces is a **property**: a **key** (the name of the value)
and a **value**, with a colon between them. `device.model` reads the value of the
key `model`.

A value can be of any type - also an array, or another object:

```js run
const device = {
    name: "LAB-DEV-01",
    model: "XR-220",
    ports: ["P1", "P2", "P3"],              // an array
    location: { room: "B-312", rack: 4 }    // another object
};

console.log(device.ports[0]);           // P1 - first the ports, then element 0
console.log(device.location.room);      // B-312 - first the location, then its room
```

### 1.1. Objects and arrays {#objects-and-arrays}

An array keeps values by **position**: `ports[0]`, `ports[1]`. An object keeps
values by **name**: you look a value up by its key instead of counting positions.

| | Array | Object |
|---|---|---|
| Values are found by | a number: the **index** | a name: the **key** |
| Written as | `["a", "b"]` | `{ x: "a", y: "b" }` |
| Typical use | a list of things of one kind | the details of one thing |

![The same data in an array and in an object, in memory (simplified): the array keeps the values in a row and finds one by its index, which is not stored; the object stores each key next to its value and finds a value by its key](/diagrams/array-vs-object.svg){.diagram width=920 height=440}

### 1.2. The report is an object {#the-report-is-an-object}

The report `doc` is one big object: objects inside objects, with arrays in
between. Its part `overview` is an object with three properties:

```js run
console.log(doc.overview);
// { model: 'XR-220', serial_number: 'SN4X7Q92', version: '4.2.1.7' }
console.log(doc.overview.model);        // XR-220
```

Rules spend most of their lines reading such objects - safely.

**Check yourself:**

```js
const enc = { id: "ENC-03", state: "degraded", ports: ["P1", "P2"], firmware: { level: "2.10" } };
```

1. How many properties does `enc` have?
2. Write the expression that gives `"P2"`.
3. Write the expression that gives `"2.10"`.

::: details Answer
1. Four: `id`, `state`, `ports`, `firmware`.
2. `enc.ports[1]`
3. `enc.firmware.level`
:::

## 2. Creating an object {#_2-creating-an-object}

### 2.1. The object literal {#the-object-literal}

MDN: [Object initializer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer)

Write the `key: value` pairs in curly braces, separated by commas:

```text
const obj = {
    key1: value1,
    key2: value2,
    ...
};
```

```js run
const empty = {};               // an empty object

const enc = {
    id: "ENC-03",
    type: "HDD-12",
    state: "degraded",          // a comma after the last property is allowed
};

console.log(empty, enc);
```

A comma after the last property is allowed, as in arrays - it makes long lists
easier to edit.

### 2.2. When does a key need quotes? {#when-does-a-key-need-quotes}

A key is always a string. The quotes may be left out when the key is a valid
name (letters, digits, `_`, `$`, not starting with a digit). Otherwise they are
required:

```js run
const labels = {
    site: "Demo Lab",                   // a plain name: no quotes needed
    "Firmware Version": "4.2.1.7",      // a space
    "CHK-0132": "raised",               // a dash
    "12_4.20": "OK",                    // starts with a digit, has a dot
};
console.log(labels);
```

JSON always writes the quotes: `{ "site": "Demo Lab" }`. In JavaScript code both
forms work; many rules keep the quotes, because they copy keys from the JSON.

### 2.3. Shorthand properties (ES6) {#shorthand-properties-es6}

When a property should get the value of a variable **with the same name**, write
the name once:

```js run
const model = doc.overview.model;
const version = doc.overview.version;

const older = { model: model, version: version };   // the long form
const modern = { model, version };                  // the same object
console.log(older, modern);
```

## 3. Reading and writing properties {#_3-reading-and-writing-properties}

MDN: [Property accessors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Property_accessors)

### 3.1. The dot {#the-dot}

When you know the name of the key when you write the code:

```text
object.key
```

```js run
const device = { name: "LAB-DEV-01", model: "XR-220", ports: ["P1", "P2", "P3"] };

console.log(device.name);           // LAB-DEV-01
console.log(device.ports[0]);       // P1

device.name = "LAB-DEV-09";         // change a property
console.log(device.name);           // LAB-DEV-09
```

On the report - one dot per level:

```js run
console.log(doc.overview.serial_number);    // SN4X7Q92
console.log(doc.status.device_alias);       // D7F3A9C21E40B815
```

What you write after the dot is taken **literally** as the name of the key.

### 3.2. Square brackets {#square-brackets}

When the name of the key is in a **variable**, or is not a valid name:

```text
object[expression]
```

```js run
const device = { name: "LAB-DEV-01", model: "XR-220", serial: "SN4X7Q92" };

const field = "serial";             // the name of the key is in a variable
console.log(device[field]);         // SN4X7Q92

console.log(device["model"]);       // XR-220 - the same as device.model; prefer the dot
console.log(device.field);          // undefined - looks for a key named "field"
```

On the report - keys with spaces, dashes and dots need brackets:

```js run
console.log(doc.inventory.labels["Firmware Version"]);     // 4.2.1.7
console.log(doc.alerts["CHK-0132"].raised);                // yes
console.log(doc.inventory.modules["12_4.20"].status);      // OK
// doc.inventory.modules.12_4.20 would be a SyntaxError
```

::: info Animation
**Objects in memory:** [1. Dot or brackets](../animations/objectsInMemory.html#1){target="_blank"}
:::

### 3.3. A missing key, adding, deleting {#a-missing-key-adding-deleting}

MDN: [delete](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/delete)

Objects are forgiving - sometimes too forgiving:

- Reading a key that does not exist gives `undefined` - **no error**.
- Writing to a key that does not exist **creates** it.
- `delete obj.key` removes a property.

```js run
const enc = { id: "ENC-01", state: "normal" };

console.log(enc.firmware);      // undefined - no such key
enc.firmware = "2.14";          // a new property
enc.state = "degraded";         // a changed property
delete enc.id;                  // a removed property
console.log(enc);               // { state: 'degraded', firmware: '2.14' }

enc.sate = "failed";            // a typo: no error, a new key "sate"!
console.log(enc);
```

The last line is a common bug: a typo in a key **creates** a property instead of
changing one. `// @ts-check` (session 10) can catch it.

### 3.4. Missing, or empty? {#missing-or-empty}

In reports a key is often there, but its value is empty: `""`, `null` or
`"unknown"`. For a rule the question is "is the value usable?" - so check the
value:

```js run
const details = doc.inventory.details;

console.log(details.cpu);                   // undefined - no such key
console.log(details.bandwidth === "");      // true - the key is there, the value is empty

if (!details.bandwidth) {
    console.log("no bandwidth value");      // both cases end here
}
```

**Check yourself:** what does the last line print?

```js
const enc = { id: "ENC-03", state: "degraded" };
const key = "state";
enc.firmware = "2.10";
console.log(enc.key, enc[key], enc.firmware, enc.type);
```

::: details Answer
`undefined degraded 2.10 undefined` - `enc.key` looks for a key named `"key"`;
`enc[key]` reads the key whose name is in the variable `key`; `firmware` was
created by the assignment; `type` does not exist.
:::

## 4. Nested objects and long paths {#_4-nested-objects-and-long-paths}

Think of directions to a room: "building B, floor 3, room 12". You follow them
one step at a time. If there is no building B, you cannot even ask for floor 3.
A path in nested objects works the same: it is read **one dot at a time**, from
left to right, and every dot goes one level down.

```js run
const dev1 = { name: "LAB-DEV-01", location: { room: "B-312", rack: 4 } };
const dev2 = { name: "LAB-DEV-02" };            // no location

console.log(dev1.location.room);                // B-312 - two steps: location, then room
console.log(dev2.location);                     // undefined - a missing key, no error

try {
    console.log(dev2.location.room);            // a step into undefined
} catch (err) {
    console.log(err.name + ": " + err.message);
}
```

The last step fails: `dev2.location` is `undefined`, and `undefined` has no keys.
Remember this pair: a missing **key** is fine, a step **into** a missing value is
a `TypeError`.

A report is objects inside objects - with long paths:

```js run
const name = doc.inventory.extended_info.json.data.system.name;
console.log(name);      // LAB-DEV-01

// the same, step by step
const info = doc.inventory.extended_info;
const system = info.json.data.system;
console.log(system.name);
```

### 4.1. A missing level {#a-missing-level}

The same on the report: `doc.health` does not exist. Reading it is fine; one step
further - a key of `undefined` - is a `TypeError`, and the rule stops:

```js run
console.log(doc.status.device_alias);   // D7F3A9C21E40B815
console.log(doc.health);                // undefined - no such key

try {
    console.log(doc.health.state);      // a key of undefined
} catch (err) {
    console.log(err.name + ": " + err.message);
}
```

::: info Animation
**Objects in memory:** [2. A deep path](../animations/objectsInMemory.html#2){target="_blank"}
:::

### 4.2. Optional chaining `?.` and `??` (ES2020) {#optional-chaining-and-es2020}

MDN: [Optional chaining (?.)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining)

`a?.b` means: "if `a` is `undefined` or `null`, stop here and give `undefined`;
otherwise read `a.b`". `??` (lecture 3) then gives a fallback value:

```js run
const dev2 = { name: "LAB-DEV-02" };
console.log(dev2.location?.room);                   // undefined, no error
console.log(dev2.location?.room ?? "no room");      // no room
```

The same on the report, with a fallback at the end:

```js run
console.log(doc.health?.state);                                     // undefined, no error
console.log(doc.inventory?.extended_info?.json?.data?.system?.name); // LAB-DEV-01
console.log(doc.inventory.labels?.["Last Check"]);                   // 12-10-2026 18:25:23
console.log(doc.inventory.modules?.["99_1.00"]?.status);             // undefined

// with a fallback: ?? replaces only undefined and null
const state = doc.health?.state ?? "unknown";
console.log(state);     // unknown
```

`?.[...]` is the same with brackets.

::: info Animation
**Objects in memory:** [3. Safe access: `?.` and `??`](../animations/objectsInMemory.html#3){target="_blank"}
:::

::: tip Where to put the `?.`
Put `?.` after each level that **may be missing** in real reports - not
everywhere "just in case". `doc.overview?.model` says "a report can come without
an overview". Too many `?.` hide real bugs: if `overview` must be there, a
`TypeError` is the right signal.
:::

### 4.3. The older way: the `&&` chain {#the-older-way-the-chain}

Older rules check every level with `&&`. It stops at the first falsy value and
returns it (lecture 3):

```js run
var info = doc.inventory.extended_info;
var name = info && info.json && info.json.data && info.json.data.system
           && info.json.data.system.name;
console.log(name);      // LAB-DEV-01

var health = doc.health && doc.health.state;
console.log(health);    // undefined - stopped at doc.health
```

It works, but the path is written again and again, and `&&` also stops at `0`
and `""` - values that can be real data. In new code, write `?.`.

### 4.4. Arrays inside objects {#arrays-inside-objects}

Paths go through arrays too - with an index:

```js run
console.log(doc.inventory.enclosures[2].state);         // degraded
console.log(doc.inventory.enclosures.at(-1).id);        // ENC-04
console.log(doc.inventory.enclosures[9]?.id);           // undefined - no 10th element
```

## 5. Walking through an object

MDN: [Object.keys()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys), [Object.values()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/values), [Object.entries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries)

Sometimes you need **all** the properties - or you do not know the keys when you
write the code. `Object.keys(obj)` gives the keys as an array, and an array you can
walk with `for...of` (lecture 4). The key is then in a variable, so read the value
with brackets:

```js run
const device = { name: "LAB-DEV-01", model: "XR-220", serial: "SN4X7Q92" };

console.log(Object.keys(device));       // [ 'name', 'model', 'serial' ]

for (const key of Object.keys(device)) {
    console.log(key, "=", device[key]);
}
// name = LAB-DEV-01
// model = XR-220
// serial = SN4X7Q92
```

This is the loop to remember: **the keys, then `obj[key]`**. It works on every
object.

Two more methods give the values, or the keys and the values together:

| Method | Returns | For `device` |
|---|---|---|
| `Object.keys(obj)` | an array of the keys | `[ 'name', 'model', 'serial' ]` |
| `Object.values(obj)` | an array of the values | `[ 'LAB-DEV-01', 'XR-220', 'SN4X7Q92' ]` |
| `Object.entries(obj)` | an array of `[key, value]` pairs | `[ [ 'name', 'LAB-DEV-01' ], ... ]` |

`Object.keys(obj).length` is the number of properties.

### 5.1. Key and value together: `Object.entries` {#key-and-value-together-object-entries}

Each element of `Object.entries` is a small array of two: the key and the value.

```js run
const device = { name: "LAB-DEV-01", model: "XR-220", serial: "SN4X7Q92" };

for (const pair of Object.entries(device)) {
    console.log(pair[0], "=", pair[1]);         // pair is [ 'name', 'LAB-DEV-01' ], ...
}
```

`pair[0]` and `pair[1]` are hard to read. JavaScript can **unpack** the two
elements into two variables with names - *array destructuring* (more in
[section 9](#_9-spread-rest-and-destructuring)):

```js run
const [first, second] = ["name", "LAB-DEV-01"];     // by position: element 0, element 1
console.log(first, second);                         // name LAB-DEV-01

const device = { name: "LAB-DEV-01", model: "XR-220", serial: "SN4X7Q92" };
for (const [key, value] of Object.entries(device)) {
    console.log(key, "=", value);
}
```

Both loops of this section do the same work. Modern rules often use the
`Object.entries` form, because it names the key and the value.

### 5.2. The older loop: `for...in` {#the-older-loop-for-in}

MDN: [for...in](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in)

Older rules walk the keys with `for...in`, nearly always with a
`hasOwnProperty` check:

```js run
var device = { name: "LAB-DEV-01", model: "XR-220", serial: "SN4X7Q92" };

for (var key in device) {
    if (!device.hasOwnProperty(key)) continue;      // skip inherited keys
    console.log(key, "=", device[key]);
}
```

`for...in` gives the keys, like `Object.keys`. The check skips keys that an object
*inherits* from elsewhere; data parsed from JSON has none, so on reports the check
changes nothing. Keep it when you edit an old rule; in new code, write
`Object.keys` or `Object.entries`. Remember from lecture 4: `for...in` is for
objects, not for arrays.

## 6. Objects as dictionaries {#_6-objects-as-dictionaries}

A paper dictionary works by name: you look a word up and get its meaning. An
object can do the same - the keys are the words:

```js run
const dictionary = { apple: "Apfel", banana: "Banane", orange: "Orange" };

console.log(dictionary["banana"]);          // Banane
for (const [english, german] of Object.entries(dictionary)) {
    console.log(english, "->", german);
}
```

Report objects come in two kinds:

- **records** - fixed key names that describe one thing: `overview` has `model`,
  `serial_number`, `version`. You know the keys when you write the rule.
- **dictionaries** - the keys are **ids** of modules, drives, checks, slots. You do
  not know them when you write the rule, so the rule asks the object for them:

```js run
console.log(doc.inventory.modules);
// { '12_4.20': {...}, '12_4.08': {...}, '47_1.07': {...} }

const modules = doc.inventory.modules;
console.log(Object.keys(modules).length);       // 3 - the number of modules

for (const [key, m] of Object.entries(modules)) {
    console.log(key, "->", m.status);
}
```

::: info Animation
**Objects in memory:** [4. A dictionary](../animations/objectsInMemory.html#4){target="_blank"}
:::

### 6.1. Information in the key {#information-in-the-key}

A file name like `invoice_2026.pdf` tells you something before you open the file.
Keys can do the same. The key `"12_4.20"` **is** data: module number 12, version
4.20. The values do not repeat it. Take the key apart with `split`:

```js run
const [what, year] = "invoice_2026".split("_");
console.log(what, year);        // invoice 2026
```

On the report: every key of the modules dictionary.

```js run
for (const [key, m] of Object.entries(doc.inventory.modules)) {
    const [number, version] = key.split("_");
    console.log(`module ${number}, version ${version}: ${m.status}`);
}
```

Real exports also have keys like `"347_v2.12"` or `"drive_f01_r02"`. Check the
shape before you split: `key.includes("_")`, the number of parts. A regular
expression (session 8) can read such keys more strictly.

### 6.2. Building a dictionary: counting and grouping {#building-a-dictionary-counting-and-grouping}

Counting votes on paper: you write each answer once, and add a mark next to it
every time you see it again. An object is that sheet - the answer is the key, the
number of marks is the value:

```js run
const votes = ["red", "blue", "red", "green", "red"];
const tally = {};
for (const v of votes) {
    tally[v] = (tally[v] ?? 0) + 1;     // first time: undefined ?? 0 -> 0, then + 1
}
console.log(tally);         // { red: 3, blue: 1, green: 1 }
```

The same on the report - **count** by a key, and **group** (a list instead of a
number):

```js run
// count the enclosures per state
const counts = {};
for (const enc of doc.inventory.enclosures) {
    counts[enc.state] = (counts[enc.state] ?? 0) + 1;
}
console.log(counts);        // { normal: 3, degraded: 1 }

// group the enclosure ids per type
const byType = {};
for (const enc of doc.inventory.enclosures) {
    if (!byType[enc.type]) byType[enc.type] = [];   // first time: an empty list
    byType[enc.type].push(enc.id);
}
console.log(byType);        // { 'SSD-24': [ 'ENC-01', 'ENC-02' ], 'HDD-12': [ 'ENC-03', 'ENC-04' ] }
```

`counts[enc.state]` uses brackets: the key is in a variable. The first time a state
is seen, `counts[enc.state]` is `undefined`, and `?? 0` starts the count. Session 7
does the same with array methods.

## 7. The same data in different shapes {#_7-the-same-data-in-different-shapes}

Think of the marks of a class. The teacher can keep them in three ways:

1. **a stack of cards** - one card per student, with the name and the mark on it.
   To find Ada, you go through the cards;
2. **an index book** - one page per name. You open the page "Ada" directly;
3. **a table stored by columns** - one column of names, one column of marks. Ada's
   mark is in the same row of the second column as her name in the first.

The data is the same; only the way to reach it differs. Your reports describe the
same kind of thing - a list of modules, of drives, of disks - in these three
**shapes**. A helper written for one shape fails on the other silently. Learn to
recognise them:

```js run
// 1. a list of records (an array of objects) - the cards
const asList = [
    { id: "12_4.20", status: "OK" },
    { id: "47_1.07", status: "FAILED" }
];

// 2. a dictionary keyed by id (an object of objects) - the index book
const asDictionary = {
    "12_4.20": { status: "OK" },
    "47_1.07": { status: "FAILED" }
};

// 3. a flattened export: every leaf is "path.to.key": [values] - the columns
const asFields = {
    "modules.id": ["12_4.20", "47_1.07"],
    "modules.status": ["OK", "FAILED"]
};

console.log(asList[1].status, asDictionary["47_1.07"].status, asFields["modules.status"][1]);
// FAILED FAILED FAILED
```

| Shape | Find one item | Walk all items | Note |
|---|---|---|---|
| list of records | a loop with a condition (lecture 4) | `for...of` | the usual JSON array |
| dictionary by id | `obj[id]` - direct | `Object.entries` | the id is the key, not a field |
| flattened fields | the same index in every list | an index `i` over the lists | keys are whole paths with dots; values are always arrays |

### 7.1. Converting between the shapes {#converting-between-the-shapes}

Convert to the shape your code expects - **once**, at the start. A dictionary
becomes a list when the key goes into the record:

```js run
const asDictionary = {
    "12_4.20": { status: "OK" },
    "47_1.07": { status: "FAILED" }
};

const list = [];
for (const [id, m] of Object.entries(asDictionary)) {
    list.push({ id: id, status: m.status });    // { id: "12_4.20", status: "OK" }
}
console.log(list);
```

The other way, a list becomes a dictionary when a field of each record becomes the
key: `dict[item.id] = item` in a loop - the same as counting, with the record as
the value.

### 7.2. A flattened export {#a-flattened-export}

Some exports flatten the whole document: every key is the **full path** with
dots, and every value is an **array** - even when there is only one value. Lists of
records are split into one array per field. The homework folder has one,
`data/report-export.json` (the `fields` part):

```js run
// a small part of such an export
const fields = {
    "body.device_event.device_id": ["EDGE-77Q"],
    "body.device_event.software.version": ["3.8.1"],
    "body.payload.node_disks.node_name": ["node-01", "node-02", "node-03"],
    "body.payload.node_disks.percent_used": [21.6, 89.9, 0]
};

// one value: the key is the whole path; take element [0]
console.log(fields["body.device_event.software.version"]?.[0]);     // 3.8.1

// the records are split into parallel arrays - join them back by index
const names = fields["body.payload.node_disks.node_name"] ?? [];
const used = fields["body.payload.node_disks.percent_used"] ?? [];
for (let i = 0; i < names.length; i++) {
    console.log(names[i], used[i] + "%");
}
```

The dots here are part of **one** key, not steps between levels:
`fields.body.device_event` does not exist. Read such a key with brackets and the
whole path as a string.

## 8. References and copies {#_8-references-and-copies}

### 8.1. Primitives are copied, objects are shared {#primitives-are-copied-objects-are-shared}

A variable with an object in it is like a slip of paper with a house **address**
on it. Copy the slip, and you have two slips - but still **one** house. Whoever
paints the house through one slip, the other slip sees it painted. Lecture 4
showed this for arrays; objects work the same way.

- **Primitive** values (number, string, boolean, ...) are copied **by value**:
  the two variables are independent.
- **Objects** (and arrays) live in the **heap**, a separate part of memory. The
  variable holds a **reference** to the object - an arrow. Copying the variable
  copies the arrow, not the object.

```js run
// copy by value
let x = 5;
let y = x;          // y gets the value 5
x = 10;
console.log(x, y);  // 10 5 - y keeps its value

// copy by reference
const obj1 = { x: 1 };
const obj2 = obj1;  // obj2 gets the arrow to the SAME object
obj1.x = 2;
console.log(obj1.x, obj2.x);    // 2 2
```

`===` compares objects by reference: `{ x: 1 } === { x: 1 }` is `false` - two
different objects with the same content.

::: info Animations
**Variables in memory:** [2. Copying a value](../animations/variablesInMemory.html#2){target="_blank"},
[6. Objects and references](../animations/variablesInMemory.html#6){target="_blank"};
**Functions and data:** [2. The same array](../animations/functionsAndData.html#2){target="_blank"} -
the same for parameters
:::

### 8.2. A copy {#a-copy}

To get a second, separate object, make a **new** object and pour the keys of the
old one into it: `{ ...a }` (read: "a new object with all the keys of `a`" -
[section 9](#_9-spread-rest-and-destructuring)). Such a copy is **shallow**: the new
house has its own rooms, but the furniture in them - the nested objects and
arrays - is still shared with the old house:

```js run
const enc = { id: "ENC-01", ports: ["P1"] };

const same = enc;               // the same object, a second name
const copy = { ...enc };        // a new object, a shallow copy

same.id = "ENC-09";             // changes enc
copy.state = "normal";          // changes only copy
copy.ports.push("P2");          // changes enc.ports too - the array is shared

console.log(enc);               // { id: 'ENC-09', ports: [ 'P1', 'P2' ] }
console.log(copy);              // { id: 'ENC-01', ports: [ 'P1', 'P2' ], state: 'normal' }
```

| Code | What you get | Shared with the original |
|---|---|---|
| `const b = a;` | the same object, a second name | everything |
| `const b = { ...a };` | a new object, **shallow** copy | the nested objects and arrays |
| `const b = structuredClone(a);` | a new object, **deep** copy | nothing |

A deep copy is rarely needed in a rule. If you need one: `structuredClone(a)`
(check that your rule engine has it), or the older
`JSON.parse(JSON.stringify(a))`, which works for plain JSON data.

::: info Animation
**Objects in memory:** [6. Copies](../animations/objectsInMemory.html#6){target="_blank"}
:::

### 8.3. Do not change the report {#do-not-change-the-report}

Lecture 5 said: helpers must not change `doc`. With objects this is easy to break
by accident - an assignment or a `delete` on an object that came from `doc`. Do not
copy the report and change the copy: **build a new object** with only what you
need:

```js run
// wrong: changes the report
function withFallbackName(overview) {
    overview.name = overview.name ?? "unknown";
    return overview;
}

// right: a new object, the input is untouched
function withFallbackNamePure(overview) {
    return { ...overview, name: overview.name ?? "unknown" };
}

const before = JSON.stringify(doc.overview);
const result = withFallbackNamePure(doc.overview);
console.log(result.name, JSON.stringify(doc.overview) === before);   // unknown true
```

## 9. Spread and destructuring {#_9-spread-rest-and-destructuring}

MDN: [Spread syntax (...)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax), [Destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring)

Two short forms of modern JavaScript (ES6) that you meet in every codebase.

### 9.1. Spread `...` - pour out the contents {#spread-pour-out-the-contents}

Think of a box of pencils: `...box` takes the pencils **out** of the box and lays
them down one by one - into a new object, a new array or a function call.

```js run
// in an object literal: a new object; later keys win
const defaults = { locale: "en_US", power_saving: "off" };
const settings = { ...defaults, power_saving: "on" };
console.log(settings);              // { locale: 'en_US', power_saving: 'on' }

// in an array literal: a new array
const ports = ["P1", "P2"];
console.log([...ports, "P3"]);      // [ 'P1', 'P2', 'P3' ]
const copy = [...ports];            // a shallow copy of the array

// in a call: the elements become separate arguments
console.log(Math.max(...[3, 9, 4]));    // 9
```

Spread never changes the original - unlike `push`, `unshift` and `splice`.

### 9.2. Array destructuring {#array-destructuring}

Destructuring is unpacking: you take things out of a box and put each into its
own named place. For an array the places are chosen by **position** - section 5
used it for the pairs of `Object.entries`:

```js run
const [number, version] = "12_4.20".split("_");
console.log(number, version);               // 12 4.20

// more elements than variables: the rest is ignored
const [major, minor] = "4.2.1.7".split(".");
console.log(major, minor);                  // 4 2

// skip an element: leave its place empty
const [, second] = ["ENC-01", "ENC-02", "ENC-03"];
console.log(second);                        // ENC-02
```

### 9.3. Object destructuring {#object-destructuring}

For an object the places are chosen by **name**: each variable gets the property
with the same name.

```js run
const device = { name: "LAB-DEV-01", model: "XR-220", serial: "SN4X7Q92" };
const { name, model } = device;     // the same as: const name = device.name; const model = device.model;
console.log(name, model);           // LAB-DEV-01 XR-220

const { version } = doc.overview;
console.log(version);               // 4.2.1.7
```

::: warning Destructuring a missing object
`const { model } = doc.overview;` throws a `TypeError` when `overview` is missing -
like `doc.overview.model`. Give a fallback object:
`const { model } = doc.overview ?? {};`
:::

## 10. Methods

MDN: [Method definitions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Method_definitions)

You have used methods since lecture 2: `text.split("_")`, `list.push(x)`,
`list.includes(x)`. A **property** is a value: `list.length`. A **method** is a
property whose value is a **function** - an action, called with parentheses:

```js run
const list = ["P1", "P2"];
console.log(list.length);           // 2 - a property: a value
list.push("P3");                    // a method: an action, with ( )
console.log(list.includes("P3"));   // true
```

Your own objects can have methods too. An object can group helpers that belong
together:

```js run
const units = {
    toGB(mb) {
        return mb / 1024;
    },
    toTB(mb) {
        return mb / 1024 / 1024;
    }
};

console.log(units.toGB(2048));          // 2
console.log(units.toTB(3145728));       // 3
```

`toGB(mb) { ... }` is the short form (ES6) of `toGB: function (mb) { ... }` -
older code writes the long form. The report itself has no methods: JSON holds only
data.

::: tip `this`
Inside a method of other code you will see `this`: it means the object before
the dot of the call (`units` in `units.toGB(2048)`). Rules work on data and rarely
need it.
:::

## 11. A function that builds an object

In lecture 5 functions returned a number or a string. A function can also return
an **object** - a new one at every call, always with the same keys. Such a
function is sometimes called a *factory function*:

```js run
function makeLocation(room, rack) {
    return { room, rack };          // shorthand properties
}

console.log(makeLocation("B-312", 4));      // { room: 'B-312', rack: 4 }
console.log(makeLocation("A-101", 1));      // { room: 'A-101', rack: 1 }
```

On the report - one record per enclosure with a problem:

```js run
function problemRecord(enc) {
    return { "Enclosure": enc.id, "Type": enc.type, "Problem": enc.state };
}

const problems = [];
for (const enc of doc.inventory.enclosures) {
    if (enc.state !== "normal") problems.push(problemRecord(enc));
}
console.log(problems);
```

### 11.1. The details object of an alert {#the-details-object-of-an-alert}

Think of a row in a spreadsheet: the column titles at the top, the values in the
row. `emit(id, details)` creates an alert. The details object becomes a **table** in
the alert: every key is a **column**, every value a cell. So the keys are the
column titles - written for people, often with spaces - and their **order** is the
order of the columns. A function that builds the details keeps all the alerts of a
rule alike:

```js run
function emit(id, details) {        // fake: prints instead of creating an alert
    console.log("ALERT for " + id + ": " + JSON.stringify(details));
}

function alertDetails(doc, enc) {
    return {
        "Device": doc.inventory.extended_info?.json?.data?.system?.name ?? "unknown",
        "Model": doc.overview.model,
        "Enclosure": enc.id,
        "State": enc.state,
        "Action": "Check the enclosure and replace the failed part."
    };
}

const details = alertDetails(doc, doc.inventory.enclosures[2]);
emit(doc.status.device_alias, details);
console.log(Object.keys(details));      // the columns, in order
```

### 11.2. Fixing the order of the columns {#fixing-the-order-of-the-columns}

The keys keep the order in which they were **created** - with one exception: keys
that look like whole numbers (`"2"`, `"10"`) come **first, sorted**:

```js run
const o = { b: 1, "10": 2, a: 3, "2": 4, "12_4.20": 5 };
console.log(Object.keys(o));    // [ '2', '10', 'b', 'a', '12_4.20' ]
```

`"12_4.20"` is not a whole number, so it keeps its place. For the columns of an
alert that gives two traps:

- a column titled like a whole number (`"1"`, `"2024"`) jumps to the **front**;
- keys added later in an `if` come **last**, wherever you meant them to be.

Some engines take the order as a separate list - many rules send
`column_order: [...]` next to the details. Build it from the keys, or write it out
when the order must not depend on the code:

```js run
function emit(id, payload) {
    console.log("ALERT for " + id + ":\n" + JSON.stringify(payload, null, 2));
}

const COLUMNS = ["Device", "Model", "Version", "Problems"];

const details = {};
details["Problems"] = 2;                    // created in a different order...
details["Device"] = "LAB-DEV-01";
details["Version"] = "4.2.1.7";
details["Model"] = "XR-220";

// ...so put the columns in the fixed order before emit
const ordered = {};
for (const key of COLUMNS) ordered[key] = details[key] ?? "";

emit("LAB-DEV-01", { details: [ordered], column_order: COLUMNS });
```

A missing column becomes `""`, so every alert of a rule has the same columns -
easier to read in a table, and easier to compare between devices.

## 12. Reading existing rules

Older rules write objects in forms you now know by a newer name:

| In an older rule | What it means | In new code |
|---|---|---|
| `var details = new Object();` | an empty object | `const details = {};` |
| `var list = new Array();` | an empty array | `const list = [];` |
| `details["Model"] = model;` | add a property | the property in the literal: `{ "Model": model }` |
| `for (var k in obj) { if (!obj.hasOwnProperty(k)) continue; ... }` | walk the keys (section 5) | `for (const k of Object.keys(obj))` |
| `a && a.b && a.b.c` | a safe long path (section 4) | `a?.b?.c` |

First, run the sample rule of this lecture:

```js run
function emit(id, payload) {
    console.log("ALERT for " + id + ": " + JSON.stringify(payload));
}

const MODELS = ["XR-210", "XR-220"];

// 6. a dictionary: the keys are ids, and each key carries information
function failedModules(modules) {
    const failed = [];
    for (const [key, module] of Object.entries(modules ?? {})) {
        const [number, version] = key.split("_");       // "47_1.07" -> "47", "1.07"
        if (module.status !== "OK") failed.push(`${number} (${version})`);
    }
    return failed;
}

function rule(doc) {          // the engine calls rule(doc) - keep this line
    const model = doc.overview?.model;                  // 4. ?. - overview may be missing
    if (!MODELS.includes(model)) return;

    const failed = failedModules(doc.inventory?.modules);
    if (failed.length === 0) return;

    // 11. the details of the alert: one key per column, in this order
    const details = {
        "Device": doc.inventory.extended_info?.json?.data?.system?.name ?? "unknown",  // 4. a long path
        "Model": model,
        "Serial": doc.overview.serial_number,                           // 3. the dot
        "Firmware": doc.inventory.labels?.["Firmware Version"] ?? "",   // 3. brackets: a key with a space
        "Failed modules": failed.join(", ")
    };
    emit(doc.status?.device_alias, {
        details,                                         // 2. shorthand property
        column_order: Object.keys(details)               // 5, 11. the keys, in order
    });
}

console.log("example JSON document:");
rule(doc);

console.log("no modules:");
rule({ overview: { model: "XR-210" }, inventory: {}, status: { device_alias: "LAB-DEV-02" } });
console.log("(end)");
```

The number in each comment is the section of this lecture. Here is the same rule
in an older style:

```js run
function emit(id, payload) {
    console.log("ALERT for " + id + ": " + JSON.stringify(payload));
}

function rule(doc) {  // never change this line
    try {
        var overview = doc.overview;
        if (["XR-210", "XR-220"].indexOf(overview.model) == -1) return;

        var modules = doc.inventory.modules;
        var failed = new Array();
        for (var key in modules) {
            if (!modules.hasOwnProperty(key)) continue;
            var parts = key.split("_");
            if (modules[key].status != "OK") {
                failed.push(parts[0] + " (" + parts[1] + ")");
            }
        }
        if (failed.length == 0) return;

        var info = doc.inventory.extended_info;
        var details = new Object();
        details["Device"] = info && info.json && info.json.data && info.json.data.system
                            && info.json.data.system.name || "unknown";
        details["Model"] = overview.model;
        details["Serial"] = overview.serial_number;
        details["Firmware"] = doc.inventory.labels["Firmware Version"];
        details["Failed modules"] = failed.join(", ");

        var columns = new Array();
        for (var k in details) columns.push(k);

        emit(doc.status.device_alias, { "details": details, "column_order": columns });
    } catch (err) {
        return;
    }
}

console.log("example JSON document:");
rule(doc);

console.log("no modules:");
rule({ overview: { model: "XR-210" }, inventory: {}, status: { device_alias: "LAB-DEV-02" } });

console.log("no labels:");
rule({ overview: { model: "XR-210", serial_number: "SN0003" },
       inventory: { modules: { "47_1.07": { status: "FAILED" } } },
       status: { device_alias: "LAB-DEV-03" } });
console.log("(end)");
```

**Check yourself:**

1. Match the parts: which lines of the old rule do the work of `failedModules`,
   of the `?.` path for `"Device"`, of `Object.keys(details)`?
2. "no modules": `doc.inventory.modules` is `undefined`. What does `for (var key in
   undefined)` do? Is that why the old rule gives no alert there?
3. "no labels": the old rule gives **no** alert, the modern rule would. Which line
   fails, and why does nobody see an error?
4. `details["Device"] = info && ... && info.json.data.system.name || "unknown"` -
   when does it give `"unknown"`? Is that the same as `?? "unknown"` at the end of
   the `?.` path? Think of a name that is `""`.
5. The old rule builds `columns` with `for...in`. Do `Object.keys(details)` and this
   loop give the same order?

::: details Answer
1. The `for...in` loop with `hasOwnProperty` and `split` is `failedModules`; the
   `info && info.json && ...` chain is the `?.` path
   `doc.inventory.extended_info?.json?.data?.system?.name`; the
   `for (var k in details)` loop is `Object.keys(details)`.
2. `for...in` over `undefined` (or `null`) runs zero times - no error. `failed` stays
   empty and the rule returns: no alert, the same as the modern rule. Correct
   here, by luck.
3. `doc.inventory.labels["Firmware Version"]` - `labels` is `undefined`, so reading a
   key of it throws a `TypeError`. The catch-all `catch` returns silently: a failed
   module is never reported. The modern rule uses `labels?.["Firmware Version"] ??
   ""`.
4. When any level is missing - **or** when the name is falsy: `""` gives
   `"unknown"` with `||`. The modern rule uses `??`, so an empty name stays `""`. Decide which
   one you want: for a display name, `||` (treat `""` as missing) is often right.
5. Yes - both list the keys in the same order (section 11).
:::

## 13. Practice

In your copy of the Homework repository, first get the new tasks:

```bash
git pull --no-rebase --no-edit upstream main
node 06-objects/practice/task1-predict.js
```

`data/sample-asset.json` has two new parts (`inventory.modules`,
`inventory.labels`) - the pull brings them too.

Each file is split into parts. A part has its description, then the `your code`
lines - write your code between them - and right after them its checks, which
print `OK` or `FAIL`.

| Task | File | What you do |
|------|------|-------------|
| 1 | `task1-predict.js` | Predict 21 results: dot and brackets, missing and empty values, walking an object, references and copies, spread and destructuring |
| 2 | `task2-dictionaries.js` | The dictionaries of `report-dictionary.json`: information in the keys, a list of the modules, the failed ones, counting, the offline drives |
| 3 | `task3-shapes.js` | The flattened export `report-export.json`: one value, the same value from the nested document, a list from parallel arrays, list to dictionary and back |
| 4 | `task4-objects-classic.js` | Classic tasks: a function that returns an object with a method, `swap` with destructuring, `createPerson` with shorthand and a method, `combineArrays` with spread, the youngest person, a `calculator` object |

## Summary

| Topic | Remember |
|-------|----------|
| Object | Properties `key: value` under one name; keys are strings; values of any type |
| Literal | `{ a: 1, "b c": 2, name }` - quotes for keys with spaces, dashes, dots; shorthand `name` = `name: name` |
| Access | `obj.key` - a written key; `obj[expr]` - a key in a variable or with special characters; missing key -> `undefined`; writing creates; `delete` removes |
| Empty values | A key can be missing, or there with `""` / `null` - check the value |
| Long paths | One dot at a time; a key of `undefined` is a `TypeError`; `?.` stops at `undefined` / `null`; `??` gives a fallback; older code: `a && a.b && a.b.c` |
| Walking | `for (const key of Object.keys(obj))` with `obj[key]`; `Object.values`; `Object.entries` gives `[key, value]` pairs; older code: `for...in` + `hasOwnProperty` |
| Dictionary | Keys are ids; information in the key - `split` it; count and group into a new object |
| Shapes | List of records, dictionary by id, flattened `"a.b.c": [values]` - convert once, at the start |
| References | `=` shares one object; `{ ...obj }` is a new object, shallow; do not change `doc` - build new objects |
| `...` and destructuring | `{ ...a, k: v }`, `[...arr, x]`; `const [a, b] = arr;` by position; `const { x, y } = obj;` by name |
| Methods | A property whose value is a function, called with `( )`: `units.toGB(2048)` |
| Building objects | A function that returns a new object with the same keys every time - e.g. the details of an alert |
| Order of keys | Integer-like keys first (sorted), then creation order - it is the column order of an alert |

## Homework

1. `06-objects/homework.js` (in the homework repository): the details object of an
   alert with a fixed column order, settings merged with defaults, and a rule that
   reads the dictionary of drives - without changing the report.
2. The practice tasks you did not finish in class - recommended, as later tasks
   reuse them. Every check must print `OK`.
3. Optional: open one of your real reports and find each of the shapes of section
   7. Which paths do your rules read again and again? Write them down.

## Read more

- MDN: [Working with objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects),
  [Object.entries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries),
  [Optional chaining (?.)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining),
  [Destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring),
  [Spread syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
- MDN exercises: [Test your skills: Object basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Test_your_skills/Object_basics)
- javascript.info: [Objects](https://javascript.info/object),
  [Object references and copying](https://javascript.info/object-copy),
  [Destructuring assignment](https://javascript.info/destructuring-assignment)
- Exercises: [JavaScript Object - Exercises](https://www.w3resource.com/javascript-exercises/javascript-object-exercises.php) (w3resource)
- Video: [Modern JavaScript Tutorial #5 - Objects](https://www.youtube.com/watch?v=X0ipw1k7ygU)

**Next session:** array methods - select and transform records with `map`,
`filter`, `find`, `some` and `every`, also on a dictionary, and build the text of
an alert.
