# Data files

Some tasks use bigger made-up documents, in the other shapes the real data comes
in. They are in the folder `data/` of the homework repository, next to the
file <DataFile file="sample-asset.json" />.

::: warning These files are not `doc`
In the examples on this site, `doc` is always
[the example document](./example-document), <DataFile file="sample-asset.json" />. A task that uses
one of the files below loads it by name, for example
`const report = require("../../data/report-records.json");`.
:::

| File | Shape | Used in |
|---|---|---|
| <DataFile file="report-records.json" /> | a flat list of 79 key/value records `{ group, item, code, label, value }` that must be grouped | sessions 4, 7 and 8 |
| <DataFile file="report-dictionary.json" /> | dictionaries keyed by ids, with dots in the keys; dates and versions in mixed formats | sessions 5 - 8 |
| <DataFile file="report-export.json" /> | the same deep document twice: nested (`_source`) and as a flattened export (`fields`, where every key is a whole path: `"a.b.c": [value]`) | sessions 6 and 8 |
| [reports/](https://github.com/ivapopova-courses/JS-Basics-Practical-IBM-Homework/tree/main/data/reports) | five small reports in the shape of `doc`, for running a rule on a folder: <DataFile file="reports/lab-dev-01.json" /> fine, <DataFile file="reports/lab-dev-02.json" /> with problems, <DataFile file="reports/lab-dev-03.json" /> another model, <DataFile file="reports/lab-dev-04.json" /> with missing parts, and <DataFile file="reports/lab-dev-05.json" /> not valid JSON - on purpose | sessions 9 and 10 |

A click on a file name opens it in the viewer (how to use it: the tip on the page
[`doc`: the example document](./example-document#the-whole-document)).

Each task file says at the top which file it uses and what to look for in it.
