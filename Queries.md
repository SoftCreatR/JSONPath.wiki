# Supported Queries

Below, you will find a list of queries, which are currently supported by this library. This list has been created, based on the great [comparison list project by Christoph Burgmer](https://cburgmer.github.io/json-path-comparison/).

Other queries might be supported too, but there's no consensus (aka expected result), therefore it is unclear if the results returned are correct, or not. A list of possibly supported queries can be found [here](https://github.com/SoftCreatR/JSONPath/wiki/Queries#possibly-supported-queries).

Corresponding unit/functional tests for these specific queries can be found [here](https://github.com/SoftCreatR/JSONPath/blob/main/tests/QueryTest.php).

---

<details>
<summary>Array Slice</summary>

##### Table of Contents
- [Array Slice](#array-slice)
- [Array Slice On Exact Match](#array-slice-on-exact-match)
- [Array Slice On Non Overlapping Array](#array-slice-on-non-overlapping-array)
- [Array Slice On Object](#array-slice-on-object)
- [Array Slice On Partially Overlapping Array](#array-slice-on-partially-overlapping-array)
- [Array Slice With Negative Start And End And Range Of -1](#array-slice-with-negative-start-and-end-and-range-of--1)
- [Array Slice With Negative Start And End And Range Of 0](#array-slice-with-negative-start-and-end-and-range-of-0)
- [Array Slice With Negative Start And End And Range Of 1](#array-slice-with-negative-start-and-end-and-range-of-1)
- [Array Slice With Negative Start And Positive End And Range Of -1](#array-slice-with-negative-start-and-positive-end-and-range-of--1)
- [Array Slice With Negative Start And Positive End And Range Of 0](#array-slice-with-negative-start-and-positive-end-and-range-of-0)
- [Array Slice With Negative Start And Positive End And Range Of 1](#array-slice-with-negative-start-and-positive-end-and-range-of-1)
- [Array Slice With Open End](#array-slice-with-open-end)
- [Array Slice With Open Start](#array-slice-with-open-start)
- [Array Slice With Open Start And End](#array-slice-with-open-start-and-end)
- [Array Slice With Open Start And End And Step Empty](#array-slice-with-open-start-and-end-and-step-empty)
- [Array Slice With Positive Start And Negative End And Range Of -1](#array-slice-with-positive-start-and-negative-end-and-range-of--1)
- [Array Slice With Positive Start And Negative End And Range Of 0](#array-slice-with-positive-start-and-negative-end-and-range-of-0)
- [Array Slice With Positive Start And Negative End And Range Of 1](#array-slice-with-positive-start-and-negative-end-and-range-of-1)
- [Array Slice With Range Of -1](#array-slice-with-range-of--1)
- [Array Slice With Range Of 0](#array-slice-with-range-of-0)
- [Array Slice With Range Of 1](#array-slice-with-range-of-1)
- [Array Slice With Start -1 And Open End](#array-slice-with-start--1-and-open-end)
- [Array Slice With Start -2 And Open End](#array-slice-with-start--2-and-open-end)
- [Array Slice With Start Large Negative Number And Open End On Short Array](#array-slice-with-start-large-negative-number-and-open-end-on-short-array)
- [Array Slice With Step](#array-slice-with-step)
- [Array Slice With Step 1](#array-slice-with-step-1)
- [Array Slice With Step And Leading Zeros](#array-slice-with-step-and-leading-zeros)
- [Array Slice With Step But End Not Aligned](#array-slice-with-step-but-end-not-aligned)
- [Array Slice With Step Empty](#array-slice-with-step-empty)
- [Array Slice With Step Only](#array-slice-with-step-only)

## Array Slice

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[1:3]
```

Consensus:

```json
[
    "second",
    "third"
]
```

## Array Slice On Exact Match

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[0:5]
```

Consensus:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

## Array Slice On Non Overlapping Array

Test Data:

```json
[
    "first",
    "second",
    "third"
]
```

Selector:

```
$[7:10]
```

Consensus:

```json
[]
```

## Array Slice On Object

Test Data:

```json
{
    ":": 42,
    "more": "string",
    "a": 1,
    "b": 2,
    "c": 3,
    "1:3": "nice"
}
```

Selector:

```
$[1:3]
```

Consensus:

```json
[]
```

## Array Slice On Partially Overlapping Array

Test Data:

```json
[
    "first",
    "second",
    "third"
]
```

Selector:

```
$[1:10]
```

Consensus:

```json
[
    "second",
    "third"
]
```

## Array Slice With Negative Start And End And Range Of -1

Test Data:

```json
[
    2,
    "a",
    4,
    5,
    100,
    "nice"
]
```

Selector:

```
$[-4:-5]
```

Consensus:

```json
[]
```

## Array Slice With Negative Start And End And Range Of 0

Test Data:

```json
[
    2,
    "a",
    4,
    5,
    100,
    "nice"
]
```

Selector:

```
$[-4:-4]
```

Consensus:

```json
[]
```

## Array Slice With Negative Start And End And Range Of 1

Test Data:

```json
[
    2,
    "a",
    4,
    5,
    100,
    "nice"
]
```

Selector:

```
$[-4:-3]
```

Consensus:

```json
[
    4
]
```

## Array Slice With Negative Start And Positive End And Range Of -1

Test Data:

```json
[
    2,
    "a",
    4,
    5,
    100,
    "nice"
]
```

Selector:

```
$[-4:1]
```

Consensus:

```json
[]
```

## Array Slice With Negative Start And Positive End And Range Of 0

Test Data:

```json
[
    2,
    "a",
    4,
    5,
    100,
    "nice"
]
```

Selector:

```
$[-4:2]
```

Consensus:

```json
[]
```

## Array Slice With Negative Start And Positive End And Range Of 1

Test Data:

```json
[
    2,
    "a",
    4,
    5,
    100,
    "nice"
]
```

Selector:

```
$[-4:3]
```

Consensus:

```json
[
    4
]
```

## Array Slice With Open End

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[1:]
```

Consensus:

```json
[
    "second",
    "third",
    "forth",
    "fifth"
]
```

## Array Slice With Open Start

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[:2]
```

Consensus:

```json
[
    "first",
    "second"
]
```

## Array Slice With Open Start And End

Test Data:

```json
[
    "first",
    "second"
]
```

Selector:

```
$[:]
```

Consensus:

```json
[
    "first",
    "second"
]
```

## Array Slice With Open Start And End And Step Empty

Test Data:

```json
[
    "first",
    "second"
]
```

Selector:

```
$[::]
```

Consensus:

```json
[
    "first",
    "second"
]
```

## Array Slice With Positive Start And Negative End And Range Of -1

Test Data:

```json
[
    2,
    "a",
    4,
    5,
    100,
    "nice"
]
```

Selector:

```
$[3:-4]
```

Consensus:

```json
[]
```

## Array Slice With Positive Start And Negative End And Range Of 0

Test Data:

```json
[
    2,
    "a",
    4,
    5,
    100,
    "nice"
]
```

Selector:

```
$[3:-3]
```

Consensus:

```json
[]
```

## Array Slice With Positive Start And Negative End And Range Of 1

Test Data:

```json
[
    2,
    "a",
    4,
    5,
    100,
    "nice"
]
```

Selector:

```
$[3:-2]
```

Consensus:

```json
[
    5
]
```

## Array Slice With Range Of -1

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth"
]
```

Selector:

```
$[2:1]
```

Consensus:

```json
[]
```

## Array Slice With Range Of 0

Test Data:

```json
[
    "first",
    "second"
]
```

Selector:

```
$[0:0]
```

Consensus:

```json
[]
```

## Array Slice With Range Of 1

Test Data:

```json
[
    "first",
    "second"
]
```

Selector:

```
$[0:1]
```

Consensus:

```json
[
    "first"
]
```

## Array Slice With Start -1 And Open End

Test Data:

```json
[
    "first",
    "second",
    "third"
]
```

Selector:

```
$[-1:]
```

Consensus:

```json
[
    "third"
]
```

## Array Slice With Start -2 And Open End

Test Data:

```json
[
    "first",
    "second",
    "third"
]
```

Selector:

```
$[-2:]
```

Consensus:

```json
[
    "second",
    "third"
]
```

## Array Slice With Start Large Negative Number And Open End On Short Array

Test Data:

```json
[
    "first",
    "second",
    "third"
]
```

Selector:

```
$[-4:]
```

Consensus:

```json
[
    "first",
    "second",
    "third"
]
```

## Array Slice With Step

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[0:3:2]
```

Consensus:

```json
[
    "first",
    "third"
]
```

## Array Slice With Step 1

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[0:3:1]
```

Consensus:

```json
[
    "first",
    "second",
    "third"
]
```

## Array Slice With Step And Leading Zeros

Test Data:

```json
[
    0,
    1,
    2,
    3,
    4,
    5,
    6,
    7,
    8,
    9,
    10,
    11,
    12,
    13,
    14,
    15,
    16,
    17,
    18,
    19,
    20,
    21,
    22,
    23,
    24,
    25
]
```

Selector:

```
$[010:024:010]
```

Consensus:

```json
[
    10,
    20
]
```

## Array Slice With Step But End Not Aligned

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[0:4:2]
```

Consensus:

```json
[
    "first",
    "third"
]
```

## Array Slice With Step Empty

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[1:3:]
```

Consensus:

```json
[
    "second",
    "third"
]
```

## Array Slice With Step Only

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[::2]
```

Consensus:

```json
[
    "first",
    "third",
    "fifth"
]
```
</details>

<details>
<summary>Bracket Notation</summary>

##### Table of Contents
- [Bracket Notation](#bracket-notation)
- [Bracket Notation After Recursive Descent](#bracket-notation-after-recursive-descent)
- [Bracket Notation On Object Without Key](#bracket-notation-on-object-without-key)
- [Bracket Notation With NFC Path On NFD Key](#bracket-notation-with-nfc-path-on-nfd-key)
- [Bracket Notation With Dot](#bracket-notation-with-dot)
- [Bracket Notation With Double Quotes](#bracket-notation-with-double-quotes)
- [Bracket Notation With Empty String](#bracket-notation-with-empty-string)
- [Bracket Notation With Empty String Doubled Quoted](#bracket-notation-with-empty-string-doubled-quoted)
- [Bracket Notation With Negative Number On Short Array](#bracket-notation-with-negative-number-on-short-array)
- [Bracket Notation With Number](#bracket-notation-with-number)
- [Bracket Notation With Number -1](#bracket-notation-with-number--1)
- [Bracket Notation With Number -1 On Empty Array](#bracket-notation-with-number--1-on-empty-array)
- [Bracket Notation With Number 0](#bracket-notation-with-number-0)
- [Bracket Notation With Number After Dot Notation With Wildcard On Nested Arrays With Different Length](#bracket-notation-with-number-after-dot-notation-with-wildcard-on-nested-arrays-with-different-length)
- [Bracket Notation With Number On Short Array](#bracket-notation-with-number-on-short-array)
- [Bracket Notation With Quoted Array Slice Literal](#bracket-notation-with-quoted-array-slice-literal)
- [Bracket Notation With Quoted Closing Bracket Literal](#bracket-notation-with-quoted-closing-bracket-literal)
- [Bracket Notation With Quoted Current Object Literal](#bracket-notation-with-quoted-current-object-literal)
- [Bracket Notation With Quoted Dot Literal](#bracket-notation-with-quoted-dot-literal)
- [Bracket Notation With Quoted Dot Wildcard](#bracket-notation-with-quoted-dot-wildcard)
- [Bracket Notation With Quoted Double Quote Literal](#bracket-notation-with-quoted-double-quote-literal)
- [Bracket Notation With Quoted Number On Object](#bracket-notation-with-quoted-number-on-object)
- [Bracket Notation With Quoted Root Literal](#bracket-notation-with-quoted-root-literal)
- [Bracket Notation With Quoted Union Literal](#bracket-notation-with-quoted-union-literal)
- [Bracket Notation With Quoted Wildcard Literal](#bracket-notation-with-quoted-wildcard-literal)
- [Bracket Notation With String Including Dot Wildcard](#bracket-notation-with-string-including-dot-wildcard)
- [Bracket Notation With Wildcard After Array Slice](#bracket-notation-with-wildcard-after-array-slice)
- [Bracket Notation With Wildcard After Dot Notation After Bracket Notation With Wildcard](#bracket-notation-with-wildcard-after-dot-notation-after-bracket-notation-with-wildcard)
- [Bracket Notation With Wildcard After Recursive Descent](#bracket-notation-with-wildcard-after-recursive-descent)
- [Bracket Notation With Wildcard On Array](#bracket-notation-with-wildcard-on-array)
- [Bracket Notation With Wildcard On Empty Array](#bracket-notation-with-wildcard-on-empty-array)
- [Bracket Notation With Wildcard On Empty Object](#bracket-notation-with-wildcard-on-empty-object)
- [Bracket Notation With Wildcard On Null Value Array](#bracket-notation-with-wildcard-on-null-value-array)
- [Bracket Notation With Wildcard On Object](#bracket-notation-with-wildcard-on-object)

## Bracket Notation

Test Data:

```json
{
    "key": "value"
}
```

Selector:

```
$['key']
```

Consensus:

```json
[
    "value"
]
```

## Bracket Notation After Recursive Descent

Test Data:

```json
[
    "first",
    {
        "key": [
            "first nested",
            {
                "more": [
                    {
                        "nested": [
                            "deepest",
                            "second"
                        ]
                    },
                    [
                        "more",
                        "values"
                    ]
                ]
            }
        ]
    }
]
```

Selector:

```
$..[0]
```

Consensus:

```json
[
    "deepest",
    "first nested",
    "first",
    "more",
    {
        "nested": [
            "deepest",
            "second"
        ]
    }
]
```

## Bracket Notation On Object Without Key

Test Data:

```json
{
    "key": "value"
}
```

Selector:

```
$['missing']
```

Consensus:

```json
[]
```

## Bracket Notation With NFC Path On NFD Key

Test Data:

```json
{
    "u\u0308": 42
}
```

Selector:

```
$['ü']
```

Consensus:

```json
[]
```

## Bracket Notation With Dot

Test Data:

```json
{
    "one": {
        "key": "value"
    },
    "two": {
        "some": "more",
        "key": "other value"
    },
    "two.some": "42"
}
```

Selector:

```
$['two.some']
```

Consensus:

```json
[
    "42"
]
```

## Bracket Notation With Double Quotes

Test Data:

```json
{
    "key": "value"
}
```

Selector:

```
$["key"]
```

Consensus:

```json
[
    "value"
]
```

## Bracket Notation With Empty String

Test Data:

```json
{
    "": 42,
    "''": 123,
    "\"\"": 222
}
```

Selector:

```
$['']
```

Consensus:

```json
[
    42
]
```

## Bracket Notation With Empty String Doubled Quoted

Test Data:

```json
{
    "": 42,
    "''": 123,
    "\"\"": 222
}
```

Selector:

```
$[""]
```

Consensus:

```json
[
    42
]
```

## Bracket Notation With Negative Number On Short Array

Test Data:

```json
[
    "one element"
]
```

Selector:

```
$[-2]
```

Consensus:

```json
[]
```

## Bracket Notation With Number

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[2]
```

Consensus:

```json
[
    "third"
]
```

## Bracket Notation With Number -1

Test Data:

```json
[
    "first",
    "second",
    "third"
]
```

Selector:

```
$[-1]
```

Consensus:

```json
[
    "third"
]
```

## Bracket Notation With Number -1 On Empty Array

Test Data:

```json
[]
```

Selector:

```
$[-1]
```

Consensus:

```json
[]
```

## Bracket Notation With Number 0

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[0]
```

Consensus:

```json
[
    "first"
]
```

## Bracket Notation With Number After Dot Notation With Wildcard On Nested Arrays With Different Length

Test Data:

```json
[
    [
        1
    ],
    [
        2,
        3
    ]
]
```

Selector:

```
$.*[1]
```

Consensus:

```json
[
    3
]
```

## Bracket Notation With Number On Short Array

Test Data:

```json
[
    "one element"
]
```

Selector:

```
$[1]
```

Consensus:

```json
[]
```

## Bracket Notation With Quoted Array Slice Literal

Test Data:

```json
{
    ":": "value",
    "another": "entry"
}
```

Selector:

```
$[':']
```

Consensus:

```json
[
    "value"
]
```

## Bracket Notation With Quoted Closing Bracket Literal

Test Data:

```json
{
    "]": 42
}
```

Selector:

```
$[']']
```

Consensus:

```json
[
    42
]
```

## Bracket Notation With Quoted Current Object Literal

Test Data:

```json
{
    "@": "value",
    "another": "entry"
}
```

Selector:

```
$['@']
```

Consensus:

```json
[
    "value"
]
```

## Bracket Notation With Quoted Dot Literal

Test Data:

```json
{
    ".": "value",
    "another": "entry"
}
```

Selector:

```
$['.']
```

Consensus:

```json
[
    "value"
]
```

## Bracket Notation With Quoted Dot Wildcard

Test Data:

```json
{
    "key": 42,
    ".*": 1,
    "": 10
}
```

Selector:

```
$['.*']
```

Consensus:

```json
[
    1
]
```

## Bracket Notation With Quoted Double Quote Literal

Test Data:

```json
{
    "\"": "value",
    "another": "entry"
}
```

Selector:

```
$['"']
```

Consensus:

```json
[
    "value"
]
```

## Bracket Notation With Quoted Number On Object

Test Data:

```json
{
    "0": "value"
}
```

Selector:

```
$['0']
```

Consensus:

```json
[
    "value"
]
```

## Bracket Notation With Quoted Root Literal

Test Data:

```json
{
    "$": "value",
    "another": "entry"
}
```

Selector:

```
$['$']
```

Consensus:

```json
[
    "value"
]
```

## Bracket Notation With Quoted Union Literal

Test Data:

```json
{
    ",": "value",
    "another": "entry"
}
```

Selector:

```
$[',']
```

Consensus:

```json
[
    "value"
]
```

## Bracket Notation With Quoted Wildcard Literal

Test Data:

```json
{
    "*": "value",
    "another": "entry"
}
```

Selector:

```
$['*']
```

Consensus:

```json
[
    "value"
]
```

## Bracket Notation With String Including Dot Wildcard

Test Data:

```json
{
    "nice": 42,
    "ni.*": 1,
    "mice": 100
}
```

Selector:

```
$['ni.*']
```

Consensus:

```json
[
    1
]
```

## Bracket Notation With Wildcard After Array Slice

Test Data:

```json
[
    [
        1,
        2
    ],
    [
        "a",
        "b"
    ],
    [
        0,
        0
    ]
]
```

Selector:

```
$[0:2][*]
```

Consensus:

```json
[
    1,
    2,
    "a",
    "b"
]
```

## Bracket Notation With Wildcard After Dot Notation After Bracket Notation With Wildcard

Test Data:

```json
[
    {
        "bar": [
            42
        ]
    }
]
```

Selector:

```
$[*].bar[*]
```

Consensus:

```json
[
    42
]
```

## Bracket Notation With Wildcard After Recursive Descent

Test Data:

```json
{
    "key": "value",
    "another key": {
        "complex": "string",
        "primitives": [
            0,
            1
        ]
    }
}
```

Selector:

```
$..[*]
```

Consensus:

```json
[
    "string",
    "value",
    0,
    1,
    [
        0,
        1
    ],
    {
        "complex": "string",
        "primitives": [
            0,
            1
        ]
    }
]
```

## Bracket Notation With Wildcard On Array

Test Data:

```json
[
    "string",
    42,
    {
        "key": "value"
    },
    [
        0,
        1
    ]
]
```

Selector:

```
$[*]
```

Consensus:

```json
[
    "string",
    42,
    {
        "key": "value"
    },
    [
        0,
        1
    ]
]
```

## Bracket Notation With Wildcard On Empty Array

Test Data:

```json
[]
```

Selector:

```
$[*]
```

Consensus:

```json
[]
```

## Bracket Notation With Wildcard On Empty Object

Test Data:

```json
{}
```

Selector:

```
$[*]
```

Consensus:

```json
[]
```

## Bracket Notation With Wildcard On Null Value Array

Test Data:

```json
[
    40,
    null,
    42
]
```

Selector:

```
$[*]
```

Consensus:

```json
[
    40,
    null,
    42
]
```

## Bracket Notation With Wildcard On Object

Test Data:

```json
{
    "some": "string",
    "int": 42,
    "object": {
        "key": "value"
    },
    "array": [
        0,
        1
    ]
}
```

Selector:

```
$[*]
```

Consensus:

```json
[
    "string",
    42,
    [
        0,
        1
    ],
    {
        "key": "value"
    }
]
```
</details>

<details>
<summary>Dot Notation</summary>

##### Table of Contents
- [Dot Notation](#dot-notation)
- [Dot Notation After Array Slice](#dot-notation-after-array-slice)
- [Dot Notation After Bracket Notation After Recursive Descent](#dot-notation-after-bracket-notation-after-recursive-descent)
- [Dot Notation After Bracket Notation With Wildcard](#dot-notation-after-bracket-notation-with-wildcard)
- [Dot Notation After Bracket Notation With Wildcard On One Matching](#dot-notation-after-bracket-notation-with-wildcard-on-one-matching)
- [Dot Notation After Bracket Notation With Wildcard On Some Matching](#dot-notation-after-bracket-notation-with-wildcard-on-some-matching)
- [Dot Notation After Filter Expression](#dot-notation-after-filter-expression)
- [Dot Notation After Recursive Descent](#dot-notation-after-recursive-descent)
- [Dot Notation After Recursive Descent After Dot Notation](#dot-notation-after-recursive-descent-after-dot-notation)
- [Dot Notation After Union](#dot-notation-after-union)
- [Dot Notation After Union With Keys](#dot-notation-after-union-with-keys)
- [Dot Notation On Array](#dot-notation-on-array)
- [Dot Notation On Array Value](#dot-notation-on-array-value)
- [Dot Notation On Array With Containing Object Matching Key](#dot-notation-on-array-with-containing-object-matching-key)
- [Dot Notation On Empty Object Value](#dot-notation-on-empty-object-value)
- [Dot Notation On Null Value](#dot-notation-on-null-value)
- [Dot Notation On Object Without Key](#dot-notation-on-object-without-key)
- [Dot Notation With Dash](#dot-notation-with-dash)
- [Dot Notation With Key Named In](#dot-notation-with-key-named-in)
- [Dot Notation With Key Named Length](#dot-notation-with-key-named-length)
- [Dot Notation With Key Named Length On Array](#dot-notation-with-key-named-length-on-array)
- [Dot Notation With Key Named Null](#dot-notation-with-key-named-null)
- [Dot Notation With Key Named True](#dot-notation-with-key-named-true)
- [Dot Notation With Non ASCII Key](#dot-notation-with-non-ascii-key)
- [Dot Notation With Number On Object](#dot-notation-with-number-on-object)
- [Dot Notation With Wildcard After Dot Notation After Dot Notation With Wildcard](#dot-notation-with-wildcard-after-dot-notation-after-dot-notation-with-wildcard)
- [Dot Notation With Wildcard After Dot Notation With Wildcard On Nested Arrays](#dot-notation-with-wildcard-after-dot-notation-with-wildcard-on-nested-arrays)
- [Dot Notation With Wildcard After Recursive Descent](#dot-notation-with-wildcard-after-recursive-descent)
- [Dot Notation With Wildcard After Recursive Descent On Null Value Array](#dot-notation-with-wildcard-after-recursive-descent-on-null-value-array)
- [Dot Notation With Wildcard After Recursive Descent On Scalar](#dot-notation-with-wildcard-after-recursive-descent-on-scalar)
- [Dot Notation With Wildcard On Array](#dot-notation-with-wildcard-on-array)
- [Dot Notation With Wildcard On Empty Array](#dot-notation-with-wildcard-on-empty-array)
- [Dot Notation With Wildcard On Empty Object](#dot-notation-with-wildcard-on-empty-object)
- [Dot Notation With Wildcard On Object](#dot-notation-with-wildcard-on-object)

## Dot Notation

Test Data:

```json
{
    "key": "value"
}
```

Selector:

```
$.key
```

Consensus:

```json
[
    "value"
]
```

## Dot Notation After Array Slice

Test Data:

```json
[
    {
        "key": "ey"
    },
    {
        "key": "bee"
    },
    {
        "key": "see"
    }
]
```

Selector:

```
$[0:2].key
```

Consensus:

```json
[
    "ey",
    "bee"
]
```

## Dot Notation After Bracket Notation After Recursive Descent

Test Data:

```json
{
    "k": [
        {
            "key": "some value"
        },
        {
            "key": 42
        }
    ],
    "kk": [
        [
            {
                "key": 100
            },
            {
                "key": 200
            },
            {
                "key": 300
            }
        ],
        [
            {
                "key": 400
            },
            {
                "key": 500
            },
            {
                "key": 600
            }
        ]
    ],
    "key": [
        0,
        1
    ]
}
```

Selector:

```
$..[1].key
```

Consensus:

```json
[
    200,
    42,
    500
]
```

## Dot Notation After Bracket Notation With Wildcard

Test Data:

```json
[
    {
        "a": 1
    },
    {
        "a": 1
    }
]
```

Selector:

```
$[*].a
```

Consensus:

```json
[
    1,
    1
]
```

## Dot Notation After Bracket Notation With Wildcard On One Matching

Test Data:

```json
[
    {
        "a": 1
    }
]
```

Selector:

```
$[*].a
```

Consensus:

```json
[
    1
]
```

## Dot Notation After Bracket Notation With Wildcard On Some Matching

Test Data:

```json
[
    {
        "a": 1
    },
    {
        "b": 1
    }
]
```

Selector:

```
$[*].a
```

Consensus:

```json
[
    1
]
```

## Dot Notation After Filter Expression

Test Data:

```json
[
    {
        "id": 42,
        "name": "forty-two"
    },
    {
        "id": 1,
        "name": "one"
    }
]
```

Selector:

```
$[?(@.id==42)].name
```

Consensus:

```json
[
    "forty-two"
]
```

## Dot Notation After Recursive Descent

Test Data:

```json
{
    "object": {
        "key": "value",
        "array": [
            {
                "key": "something"
            },
            {
                "key": {
                    "key": "russian dolls"
                }
            }
        ]
    },
    "key": "top"
}
```

Selector:

```
$..key
```

Consensus:

```json
[
    "russian dolls",
    "something",
    "top",
    "value",
    {
        "key": "russian dolls"
    }
]
```

## Dot Notation After Recursive Descent After Dot Notation

Test Data:

```json
{
    "store": {
        "book": [
            {
                "category": "reference",
                "author": "Nigel Rees",
                "title": "Sayings of the Century",
                "price": 8.95
            },
            {
                "category": "fiction",
                "author": "Evelyn Waugh",
                "title": "Sword of Honour",
                "price": 12.99
            },
            {
                "category": "fiction",
                "author": "Herman Melville",
                "title": "Moby Dick",
                "isbn": "0-553-21311-3",
                "price": 8.99
            },
            {
                "category": "fiction",
                "author": "J. R. R. Tolkien",
                "title": "The Lord of the Rings",
                "isbn": "0-395-19395-8",
                "price": 22.99
            }
        ],
        "bicycle": {
            "color": "red",
            "price": 19.95
        }
    }
}
```

Selector:

```
$.store..price
```

Consensus:

```json
[
    12.99,
    19.95,
    22.99,
    8.95,
    8.99
]
```

## Dot Notation After Union

Test Data:

```json
[
    {
        "key": "ey"
    },
    {
        "key": "bee"
    },
    {
        "key": "see"
    }
]
```

Selector:

```
$[0,2].key
```

Consensus:

```json
[
    "ey",
    "see"
]
```

## Dot Notation After Union With Keys

Test Data:

```json
{
    "one": {
        "key": "value"
    },
    "two": {
        "k": "v"
    },
    "three": {
        "some": "more",
        "key": "other value"
    }
}
```

Selector:

```
$['one','three'].key
```

Consensus:

```json
[
    "value",
    "other value"
]
```

## Dot Notation On Array

Test Data:

```json
[
    0,
    1
]
```

Selector:

```
$.key
```

Consensus:

```json
[]
```

## Dot Notation On Array Value

Test Data:

```json
{
    "key": [
        "first",
        "second"
    ]
}
```

Selector:

```
$.key
```

Consensus:

```json
[
    [
        "first",
        "second"
    ]
]
```

## Dot Notation On Array With Containing Object Matching Key

Test Data:

```json
[
    {
        "id": 2
    }
]
```

Selector:

```
$.id
```

Consensus:

```json
[]
```

## Dot Notation On Empty Object Value

Test Data:

```json
{
    "key": {}
}
```

Selector:

```
$.key
```

Consensus:

```json
[
    {}
]
```

## Dot Notation On Null Value

Test Data:

```json
{
    "key": null
}
```

Selector:

```
$.key
```

Consensus:

```json
[
    null
]
```

## Dot Notation On Object Without Key

Test Data:

```json
{
    "key": "value"
}
```

Selector:

```
$.missing
```

Consensus:

```json
[]
```

## Dot Notation With Dash

Test Data:

```json
{
    "key-dash": "value"
}
```

Selector:

```
$.key-dash
```

Consensus:

```json
[
    "value"
]
```

## Dot Notation With Key Named In

Test Data:

```json
{
    "in": "value"
}
```

Selector:

```
$.in
```

Consensus:

```json
[
    "value"
]
```

## Dot Notation With Key Named Length

Test Data:

```json
{
    "length": "value"
}
```

Selector:

```
$.length
```

Consensus:

```json
[
    "value"
]
```

## Dot Notation With Key Named Length On Array

Test Data:

```json
[
    4,
    5,
    6
]
```

Selector:

```
$.length
```

Consensus:

```json
[]
```

## Dot Notation With Key Named Null

Test Data:

```json
{
    "null": "value"
}
```

Selector:

```
$.null
```

Consensus:

```json
[
    "value"
]
```

## Dot Notation With Key Named True

Test Data:

```json
{
    "true": "value"
}
```

Selector:

```
$.true
```

Consensus:

```json
[
    "value"
]
```

## Dot Notation With Non ASCII Key

Test Data:

```json
{
    "\u5c6c\u6027": "value"
}
```

Selector:

```
$.屬性
```

Consensus:

```json
[
    "value"
]
```

## Dot Notation With Number On Object

Test Data:

```json
{
    "a": "first",
    "2": "second",
    "b": "third"
}
```

Selector:

```
$.2
```

Consensus:

```json
[
    "second"
]
```

## Dot Notation With Wildcard After Dot Notation After Dot Notation With Wildcard

Test Data:

```json
[
    {
        "bar": [
            42
        ]
    }
]
```

Selector:

```
$.*.bar.*
```

Consensus:

```json
[
    42
]
```

## Dot Notation With Wildcard After Dot Notation With Wildcard On Nested Arrays

Test Data:

```json
[
    [
        1,
        2,
        3
    ],
    [
        4,
        5,
        6
    ]
]
```

Selector:

```
$.*.*
```

Consensus:

```json
[
    1,
    2,
    3,
    4,
    5,
    6
]
```

## Dot Notation With Wildcard After Recursive Descent

Test Data:

```json
{
    "key": "value",
    "another key": {
        "complex": "string",
        "primitives": [
            0,
            1
        ]
    }
}
```

Selector:

```
$..*
```

Consensus:

```json
[
    "string",
    "value",
    0,
    1,
    [
        0,
        1
    ],
    {
        "complex": "string",
        "primitives": [
            0,
            1
        ]
    }
]
```

## Dot Notation With Wildcard After Recursive Descent On Null Value Array

Test Data:

```json
[
    40,
    null,
    42
]
```

Selector:

```
$..*
```

Consensus:

```json
[
    40,
    42,
    null
]
```

## Dot Notation With Wildcard After Recursive Descent On Scalar

Test Data:

```json
42
```

Selector:

```
$..*
```

Consensus:

```json
[]
```

## Dot Notation With Wildcard On Array

Test Data:

```json
[
    "string",
    42,
    {
        "key": "value"
    },
    [
        0,
        1
    ]
]
```

Selector:

```
$.*
```

Consensus:

```json
[
    "string",
    42,
    {
        "key": "value"
    },
    [
        0,
        1
    ]
]
```

## Dot Notation With Wildcard On Empty Array

Test Data:

```json
[]
```

Selector:

```
$.*
```

Consensus:

```json
[]
```

## Dot Notation With Wildcard On Empty Object

Test Data:

```json
{}
```

Selector:

```
$.*
```

Consensus:

```json
[]
```

## Dot Notation With Wildcard On Object

Test Data:

```json
{
    "some": "string",
    "int": 42,
    "object": {
        "key": "value"
    },
    "array": [
        0,
        1
    ]
}
```

Selector:

```
$.*
```

Consensus:

```json
[
    "string",
    42,
    [
        0,
        1
    ],
    {
        "key": "value"
    }
]
```
</details>

<details>
<summary>Filter Expression</summary>

##### Table of Contents
- [Filter Expression With Bracket Notation](#filter-expression-with-bracket-notation)
- [Filter Expression With Bracket Notation And Current Object Literal](#filter-expression-with-bracket-notation-and-current-object-literal)
- [Filter Expression With Bracket Notation With Number](#filter-expression-with-bracket-notation-with-number)
- [Filter Expression With Equals On Array Without Match](#filter-expression-with-equals-on-array-without-match)
- [Filter Expression With Equals String With Current Object Literal](#filter-expression-with-equals-string-with-current-object-literal)
- [Filter Expression With Equals String With Dot Literal](#filter-expression-with-equals-string-with-dot-literal)
- [Filter Expression With Equals String With Single Quotes](#filter-expression-with-equals-string-with-single-quotes)
- [Filter Expression With Subpaths](#filter-expression-with-subpaths)

## Filter Expression With Bracket Notation

Test Data:

```json
[
    {
        "key": 0
    },
    {
        "key": 42
    },
    {
        "key": -1
    },
    {
        "key": 41
    },
    {
        "key": 43
    },
    {
        "key": 42.0001
    },
    {
        "key": 41.9999
    },
    {
        "key": 100
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(@['key']==42)]
```

Consensus:

```json
[
    {
        "key": 42
    }
]
```

## Filter Expression With Bracket Notation And Current Object Literal

Test Data:

```json
[
    {
        "@key": 0
    },
    {
        "@key": 42
    },
    {
        "key": 42
    },
    {
        "@key": 43
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(@['@key']==42)]
```

Consensus:

```json
[
    {
        "@key": 42
    }
]
```

## Filter Expression With Bracket Notation With Number

Test Data:

```json
[
    [
        "a",
        "b"
    ],
    [
        "x",
        "y"
    ]
]
```

Selector:

```
$[?(@[1]=='b')]
```

Consensus:

```json
[
    [
        "a",
        "b"
    ]
]
```

## Filter Expression With Equals On Array Without Match

Test Data:

```json
[
    {
        "key": 42
    }
]
```

Selector:

```
$[?(@.key==43)]
```

Consensus:

```json
[]
```

## Filter Expression With Equals String With Current Object Literal

Test Data:

```json
[
    {
        "key": "some"
    },
    {
        "key": "value"
    },
    {
        "key": "hi@example.com"
    }
]
```

Selector:

```
$[?(@.key=="hi@example.com")]
```

Consensus:

```json
[
    {
        "key": "hi@example.com"
    }
]
```

## Filter Expression With Equals String With Dot Literal

Test Data:

```json
[
    {
        "key": "some"
    },
    {
        "key": "value"
    },
    {
        "key": "some.value"
    }
]
```

Selector:

```
$[?(@.key=="some.value")]
```

Consensus:

```json
[
    {
        "key": "some.value"
    }
]
```

## Filter Expression With Equals String With Single Quotes

Test Data:

```json
[
    {
        "key": "some"
    },
    {
        "key": "value"
    }
]
```

Selector:

```
$[?(@.key=='value')]
```

Consensus:

```json
[
    {
        "key": "value"
    }
]
```

## Filter Expression With Subpaths

Test Data:

```json
[
    {
        "address": {
            "city": "Berlin"
        }
    },
    {
        "address": {
            "city": "London"
        }
    }
]
```

Selector:

```
$[?(@.address.city=='Berlin')]
```

Consensus:

```json
[
    {
        "address": {
            "city": "Berlin"
        }
    }
]
```
</details>

<details>
<summary>Root</summary>

##### Table of Contents
- [Root](#root)
- [Root On Scalar](#root-on-scalar)
- [Root On Scalar False](#root-on-scalar-false)
- [Root On Scalar True](#root-on-scalar-true)

## Root

Test Data:

```json
{
    "key": "value",
    "another key": {
        "complex": [
            "a",
            1
        ]
    }
}
```

Selector:

```
$
```

Consensus:

```json
[
    {
        "another key": {
            "complex": [
                "a",
                1
            ]
        },
        "key": "value"
    }
]
```

## Root On Scalar

Test Data:

```json
42
```

Selector:

```
$
```

Consensus:

```json
[
    42
]
```

## Root On Scalar False

Test Data:

```json
false
```

Selector:

```
$
```

Consensus:

```json
[
    false
]
```

## Root On Scalar True

Test Data:

```json
true
```

Selector:

```
$
```

Consensus:

```json
[
    true
]
```
</details>

<details>
<summary>Union</summary>

##### Table of Contents
- [Union](#union)
- [Union With Keys](#union-with-keys)
- [Union With Keys After Array Slice](#union-with-keys-after-array-slice)
- [Union With Keys After Bracket Notation](#union-with-keys-after-bracket-notation)
- [Union With Keys On Object Without Key](#union-with-keys-on-object-without-key)
- [Union With Numbers In Decreasing Order](#union-with-numbers-in-decreasing-order)
- [Union With Spaces](#union-with-spaces)

## Union

Test Data:

```json
[
    "first",
    "second",
    "third"
]
```

Selector:

```
$[0,1]
```

Consensus:

```json
[
    "first",
    "second"
]
```

## Union With Keys

Test Data:

```json
{
    "key": "value",
    "another": "entry"
}
```

Selector:

```
$['key','another']
```

Consensus:

```json
[
    "value",
    "entry"
]
```

## Union With Keys After Array Slice

Test Data:

```json
[
    {
        "c": "cc1",
        "d": "dd1",
        "e": "ee1"
    },
    {
        "c": "cc2",
        "d": "dd2",
        "e": "ee2"
    }
]
```

Selector:

```
$[:]['c','d']
```

Consensus:

```json
[
    "cc1",
    "dd1",
    "cc2",
    "dd2"
]
```

## Union With Keys After Bracket Notation

Test Data:

```json
[
    {
        "c": "cc1",
        "d": "dd1",
        "e": "ee1"
    },
    {
        "c": "cc2",
        "d": "dd2",
        "e": "ee2"
    }
]
```

Selector:

```
$[0]['c','d']
```

Consensus:

```json
[
    "cc1",
    "dd1"
]
```

## Union With Keys On Object Without Key

Test Data:

```json
{
    "key": "value",
    "another": "entry"
}
```

Selector:

```
$['missing','key']
```

Consensus:

```json
[
    "value"
]
```

## Union With Numbers In Decreasing Order

Test Data:

```json
[
    1,
    2,
    3,
    4,
    5
]
```

Selector:

```
$[4,1]
```

Consensus:

```json
[
    5,
    2
]
```

## Union With Spaces

Test Data:

```json
[
    "first",
    "second",
    "third"
]
```

Selector:

```
$[ 0 , 1 ]
```

Consensus:

```json
[
    "first",
    "second"
]
```
</details>

# Possibly supported queries

Below, you will find a list of queries, which are possibly supported by this library. Possibly means, that there's no consensus (aka expected result), therefore it is unclear if the results returned are correct, or not.

<details>
<summary>Array Slice</summary>

##### Table of Contents
- [Array Slice With Large Number For End And Negative Step](#array-slice-with-large-number-for-end-and-negative-step)
- [Array Slice With Large Number For Start End Negative Step](#array-slice-with-large-number-for-start-end-negative-step)
- [Array Slice With Negative Step](#array-slice-with-negative-step)
- [Array Slice With Negative Step On Partially Overlapping Array](#array-slice-with-negative-step-on-partially-overlapping-array)
- [Array Slice With Open Start And End On Object](#array-slice-with-open-start-and-end-on-object)
- [Array Slice With Step 0](#array-slice-with-step-0)

## Array Slice With Large Number For End And Negative Step

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[2:-113667776004:-1]
```

## Array Slice With Large Number For Start End Negative Step

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[113667776004:2:-1]
```

## Array Slice With Negative Step

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[3:0:-2]
```

## Array Slice With Negative Step On Partially Overlapping Array

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[7:3:-1]
```

## Array Slice With Open Start And End On Object

Test Data:

```json
{
    ":": 42,
    "more": "string"
}
```

Selector:

```
$[:]
```

## Array Slice With Step 0

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[0:3:0]
```
</details>

<details>
<summary>Bracket Notation</summary>

##### Table of Contents
- [Bracket Notation With Empty Path](#bracket-notation-with-empty-path)
- [Bracket Notation With Number On Object](#bracket-notation-with-number-on-object)
- [Bracket Notation With Number On String](#bracket-notation-with-number-on-string)
- [Bracket Notation With Quoted Escaped Backslash](#bracket-notation-with-quoted-escaped-backslash)
- [Bracket Notation With Quoted Escaped Single Quote](#bracket-notation-with-quoted-escaped-single-quote)
- [Bracket Notation With Quoted Special Characters Combined](#bracket-notation-with-quoted-special-characters-combined)
- [Bracket Notation With Quoted String And Unescaped Single Quote](#bracket-notation-with-quoted-string-and-unescaped-single-quote)
- [Bracket Notation With Quoted Wildcard Literal On Object Without Key](#bracket-notation-with-quoted-wildcard-literal-on-object-without-key)
- [Bracket Notation With Two Literals Separated By Dot](#bracket-notation-with-two-literals-separated-by-dot)
- [Bracket Notation With Two Literals Separated By Dot Without Quotes](#bracket-notation-with-two-literals-separated-by-dot-without-quotes)
- [Bracket Notation Without Quotes](#bracket-notation-without-quotes)
- [Dot Bracket Notation](#dot-bracket-notation)
- [Dot Bracket Notation With Double Quotes](#dot-bracket-notation-with-double-quotes)
- [Dot Bracket Notation Without Quotes](#dot-bracket-notation-without-quotes)
- [Dot Notation With Double Quotes](#dot-notation-with-double-quotes)
- [Dot Notation With Double Quotes After Recursive Descent](#dot-notation-with-double-quotes-after-recursive-descent)
- [Dot Notation With Empty Path](#dot-notation-with-empty-path)
- [Dot Notation With Key Root Literal](#dot-notation-with-key-root-literal)
- [Dot Notation With Number](#dot-notation-with-number)
- [Dot Notation With Number -1](#dot-notation-with-number--1)
- [Dot Notation With Single Quotes](#dot-notation-with-single-quotes)
- [Dot Notation With Single Quotes After Recursive Descent](#dot-notation-with-single-quotes-after-recursive-descent)
- [Dot Notation With Single Quotes And Dot](#dot-notation-with-single-quotes-and-dot)
- [Dot Notation Without Root](#dot-notation-without-root)

## Bracket Notation With Empty Path

Test Data:

```json
{
    "": 42,
    "''": 123,
    "\"\"": 222
}
```

Selector:

```
$[]
```

## Bracket Notation With Number On Object

Test Data:

```json
{
    "0": "value"
}
```

Selector:

```
$[0]
```

## Bracket Notation With Number On String

Test Data:

```json
"Hello World"
```

Selector:

```
$[0]
```

## Bracket Notation With Quoted Escaped Backslash

Test Data:

```json
{
    "\\": "value"
}
```

Selector:

```
$['\\']
```

## Bracket Notation With Quoted Escaped Single Quote

Test Data:

```json
{
    "'": "value"
}
```

Selector:

```
$['\'']
```

## Bracket Notation With Quoted Special Characters Combined

Test Data:

```json
{
    ":@.\"$,*'\\": 42
}
```

Selector:

```
$[':@."$,*\'\\']
```

## Bracket Notation With Quoted String And Unescaped Single Quote

Test Data:

```json
{
    "single'quote": "value"
}
```

Selector:

```
$['single'quote']
```

## Bracket Notation With Quoted Wildcard Literal On Object Without Key

Test Data:

```json
{
    "another": "entry"
}
```

Selector:

```
$['*']
```

## Bracket Notation With Two Literals Separated By Dot

Test Data:

```json
{
    "one": {
        "key": "value"
    },
    "two": {
        "some": "more",
        "key": "other value"
    },
    "two.some": "42",
    "two'.'some": "43"
}
```

Selector:

```
$['two'.'some']
```

## Bracket Notation With Two Literals Separated By Dot Without Quotes

Test Data:

```json
{
    "one": {
        "key": "value"
    },
    "two": {
        "some": "more",
        "key": "other value"
    },
    "two.some": "42"
}
```

Selector:

```
$[two.some]
```

## Bracket Notation Without Quotes

Test Data:

```json
{
    "key": "value"
}
```

Selector:

```
$[key]
```

## Dot Bracket Notation

Test Data:

```json
{
    "key": "value",
    "other": {
        "key": [
            {
                "key": 42
            }
        ]
    }
}
```

Selector:

```
$.['key']
```

## Dot Bracket Notation With Double Quotes

Test Data:

```json
{
    "key": "value",
    "other": {
        "key": [
            {
                "key": 42
            }
        ]
    }
}
```

Selector:

```
$.["key"]
```

## Dot Bracket Notation Without Quotes

Test Data:

```json
{
    "key": "value",
    "other": {
        "key": [
            {
                "key": 42
            }
        ]
    }
}
```

Selector:

```
$.[key]
```

## Dot Notation With Double Quotes

Test Data:

```json
{
    "key": "value",
    "\"key\"": 42
}
```

Selector:

```
$."key"
```

## Dot Notation With Double Quotes After Recursive Descent

Test Data:

```json
{
    "object": {
        "key": "value",
        "\"key\"": 100,
        "array": [
            {
                "key": "something",
                "\"key\"": 0
            },
            {
                "key": {
                    "key": "russian dolls"
                },
                "\"key\"": {
                    "\"key\"": 99
                }
            }
        ]
    },
    "key": "top",
    "\"key\"": 42
}
```

Selector:

```
$.."key"
```

## Dot Notation With Empty Path

Test Data:

```json
{
    "key": 42,
    "": 9001,
    "''": "nice"
}
```

Selector:

```
$.
```

## Dot Notation With Key Root Literal

Test Data:

```json
{
    "$": "value"
}
```

Selector:

```
$.$
```

## Dot Notation With Number

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$.2
```

## Dot Notation With Number -1

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$.-1
```

## Dot Notation With Single Quotes

Test Data:

```json
{
    "key": "value",
    "'key'": 42
}
```

Selector:

```
$.'key'
```

## Dot Notation With Single Quotes After Recursive Descent

Test Data:

```json
{
    "object": {
        "key": "value",
        "'key'": 100,
        "array": [
            {
                "key": "something",
                "'key'": 0
            },
            {
                "key": {
                    "key": "russian dolls"
                },
                "'key'": {
                    "'key'": 99
                }
            }
        ]
    },
    "key": "top",
    "'key'": 42
}
```

Selector:

```
$..'key'
```

## Dot Notation With Single Quotes And Dot

Test Data:

```json
{
    "some.key": 42,
    "some": {
        "key": "value"
    },
    "'some.key'": 43
}
```

Selector:

```
$.'some.key'
```

## Dot Notation Without Root

Test Data:

```json
{
    "key": "value"
}
```

Selector:

```
key
```
</details>

<details>
<summary>Filter Expression</summary>

##### Table of Contents
- [Filter Expression After Dot Notation With Wildcard After Recursive Descent](#filter-expression-after-dot-notation-with-wildcard-after-recursive-descent)
- [Filter Expression After Recursive Descent](#filter-expression-after-recursive-descent)
- [Filter Expression On Object](#filter-expression-on-object)
- [Filter Expression With Addition](#filter-expression-with-addition)
- [Filter Expression With Boolean And Operator](#filter-expression-with-boolean-and-operator)
- [Filter Expression With Boolean And Operator And Value False](#filter-expression-with-boolean-and-operator-and-value-false)
- [Filter Expression With Boolean And Operator And Value True](#filter-expression-with-boolean-and-operator-and-value-true)
- [Filter Expression With Boolean Or Operator](#filter-expression-with-boolean-or-operator)
- [Filter Expression With Boolean Or Operator And Value False](#filter-expression-with-boolean-or-operator-and-value-false)
- [Filter Expression With Boolean Or Operator And Value True](#filter-expression-with-boolean-or-operator-and-value-true)
- [Filter Expression With Bracket Notation With -1](#filter-expression-with-bracket-notation-with--1)
- [Filter Expression With Bracket Notation With Number On Object](#filter-expression-with-bracket-notation-with-number-on-object)
- [Filter Expression With Current Object](#filter-expression-with-current-object)
- [Filter Expression With Different Grouped Operators](#filter-expression-with-different-grouped-operators)
- [Filter Expression With Different Ungrouped Operators](#filter-expression-with-different-ungrouped-operators)
- [Filter Expression With Division](#filter-expression-with-division)
- [Filter Expression With Empty Expression](#filter-expression-with-empty-expression)
- [Filter Expression With Equals](#filter-expression-with-equals)
- [Filter Expression With Equals Array](#filter-expression-with-equals-array)
- [Filter Expression With Equals Array For Array Slice With Range 1](#filter-expression-with-equals-array-for-array-slice-with-range-1)
- [Filter Expression With Equals Array For Dot Notation With Star](#filter-expression-with-equals-array-for-dot-notation-with-star)
- [Filter Expression With Equals Array With Single Quotes](#filter-expression-with-equals-array-with-single-quotes)
- [Filter Expression With Equals Boolean Expression Value](#filter-expression-with-equals-boolean-expression-value)
- [Filter Expression With Equals False](#filter-expression-with-equals-false)
- [Filter Expression With Equals Null](#filter-expression-with-equals-null)
- [Filter Expression With Equals Number For Array Slice With Range 1](#filter-expression-with-equals-number-for-array-slice-with-range-1)
- [Filter Expression With Equals Number For Bracket Notation With Star](#filter-expression-with-equals-number-for-bracket-notation-with-star)
- [Filter Expression With Equals Number For Dot Notation With Star](#filter-expression-with-equals-number-for-dot-notation-with-star)
- [Filter Expression With Equals Number With Fraction](#filter-expression-with-equals-number-with-fraction)
- [Filter Expression With Equals Number With Leading Zeros](#filter-expression-with-equals-number-with-leading-zeros)
- [Filter Expression With Equals Object](#filter-expression-with-equals-object)
- [Filter Expression With Equals On Array Of Numbers](#filter-expression-with-equals-on-array-of-numbers)
- [Filter Expression With Equals On Object](#filter-expression-with-equals-on-object)
- [Filter Expression With Equals On Object With Key Matching Query](#filter-expression-with-equals-on-object-with-key-matching-query)
- [Filter Expression With Equals String](#filter-expression-with-equals-string)
- [Filter Expression With Equals True](#filter-expression-with-equals-true)
- [Filter Expression With Equals With Root Reference](#filter-expression-with-equals-with-root-reference)
- [Filter Expression With Greater Than](#filter-expression-with-greater-than)
- [Filter Expression With Greater Than Or Equal](#filter-expression-with-greater-than-or-equal)
- [Filter Expression With In Array Of Values](#filter-expression-with-in-array-of-values)
- [Filter Expression With In Current Object](#filter-expression-with-in-current-object)
- [Filter Expression With Less Than](#filter-expression-with-less-than)
- [Filter Expression With Less Than Or Equal](#filter-expression-with-less-than-or-equal)
- [Filter Expression With Multiplication](#filter-expression-with-multiplication)
- [Filter Expression With Negation And Equals](#filter-expression-with-negation-and-equals)
- [Filter Expression With Negation And Less Than](#filter-expression-with-negation-and-less-than)
- [Filter Expression With Not Equals](#filter-expression-with-not-equals)
- [Filter Expression With Regular Expression](#filter-expression-with-regular-expression)
- [Filter Expression With Set Wise Comparison To Scalar](#filter-expression-with-set-wise-comparison-to-scalar)
- [Filter Expression With Set Wise Comparison To Set](#filter-expression-with-set-wise-comparison-to-set)
- [Filter Expression With Single Equal](#filter-expression-with-single-equal)
- [Filter Expression With Subfilter](#filter-expression-with-subfilter)
- [Filter Expression With Subtraction](#filter-expression-with-subtraction)
- [Filter Expression With Tautological Comparison](#filter-expression-with-tautological-comparison)
- [Filter Expression With Triple Equal](#filter-expression-with-triple-equal)
- [Filter Expression With Value](#filter-expression-with-value)
- [Filter Expression With Value After Dot Notation With Wildcard On Array Of Objects](#filter-expression-with-value-after-dot-notation-with-wildcard-on-array-of-objects)
- [Filter Expression With Value After Recursive Descent](#filter-expression-with-value-after-recursive-descent)
- [Filter Expression With Value False](#filter-expression-with-value-false)
- [Filter Expression With Value From Recursive Descent](#filter-expression-with-value-from-recursive-descent)
- [Filter Expression With Value Null](#filter-expression-with-value-null)
- [Filter Expression With Value True](#filter-expression-with-value-true)
- [Filter Expression Without Parens](#filter-expression-without-parens)
- [Filter Expression Without Value](#filter-expression-without-value)

## Filter Expression After Dot Notation With Wildcard After Recursive Descent

Test Data:

```json
[
    {
        "complext": {
            "one": [
                {
                    "name": "first",
                    "id": 1
                },
                {
                    "name": "next",
                    "id": 2
                },
                {
                    "name": "another",
                    "id": 3
                },
                {
                    "name": "more",
                    "id": 4
                }
            ],
            "more": {
                "name": "next to last",
                "id": 5
            }
        }
    },
    {
        "name": "last",
        "id": 6
    }
]
```

Selector:

```
$..*[?(@.id>2)]
```

## Filter Expression After Recursive Descent

Test Data:

```json
{
    "id": 2,
    "more": [
        {
            "id": 2
        },
        {
            "more": {
                "id": 2
            }
        },
        {
            "id": {
                "id": 2
            }
        },
        [
            {
                "id": 2
            }
        ]
    ]
}
```

Selector:

```
$..[?(@.id==2)]
```

## Filter Expression On Object

Test Data:

```json
{
    "key": 42,
    "another": {
        "key": 1
    }
}
```

Selector:

```
$[?(@.key)]
```

## Filter Expression With Addition

Test Data:

```json
[
    {
        "key": 60
    },
    {
        "key": 50
    },
    {
        "key": 10
    },
    {
        "key": -50
    },
    {
        "key+50": 100
    }
]
```

Selector:

```
$[?(@.key+50==100)]
```

## Filter Expression With Boolean And Operator

Test Data:

```json
[
    {
        "key": 42
    },
    {
        "key": 43
    },
    {
        "key": 44
    }
]
```

Selector:

```
$[?(@.key>42 && @.key<44)]
```

## Filter Expression With Boolean And Operator And Value False

Test Data:

```json
[
    {
        "key": 1
    },
    {
        "key": 3
    },
    {
        "key": "nice"
    },
    {
        "key": true
    },
    {
        "key": null
    },
    {
        "key": false
    },
    {
        "key": {}
    },
    {
        "key": []
    },
    {
        "key": -1
    },
    {
        "key": 0
    },
    {
        "key": ""
    }
]
```

Selector:

```
$[?(@.key>0 && false)]
```

## Filter Expression With Boolean And Operator And Value True

Test Data:

```json
[
    {
        "key": 1
    },
    {
        "key": 3
    },
    {
        "key": "nice"
    },
    {
        "key": true
    },
    {
        "key": null
    },
    {
        "key": false
    },
    {
        "key": {}
    },
    {
        "key": []
    },
    {
        "key": -1
    },
    {
        "key": 0
    },
    {
        "key": ""
    }
]
```

Selector:

```
$[?(@.key>0 && true)]
```

## Filter Expression With Boolean Or Operator

Test Data:

```json
[
    {
        "key": 42
    },
    {
        "key": 43
    },
    {
        "key": 44
    }
]
```

Selector:

```
$[?(@.key>43 || @.key<43)]
```

## Filter Expression With Boolean Or Operator And Value False

Test Data:

```json
[
    {
        "key": 1
    },
    {
        "key": 3
    },
    {
        "key": "nice"
    },
    {
        "key": true
    },
    {
        "key": null
    },
    {
        "key": false
    },
    {
        "key": {}
    },
    {
        "key": []
    },
    {
        "key": -1
    },
    {
        "key": 0
    },
    {
        "key": ""
    }
]
```

Selector:

```
$[?(@.key>0 || false)]
```

## Filter Expression With Boolean Or Operator And Value True

Test Data:

```json
[
    {
        "key": 1
    },
    {
        "key": 3
    },
    {
        "key": "nice"
    },
    {
        "key": true
    },
    {
        "key": null
    },
    {
        "key": false
    },
    {
        "key": {}
    },
    {
        "key": []
    },
    {
        "key": -1
    },
    {
        "key": 0
    },
    {
        "key": ""
    }
]
```

Selector:

```
$[?(@.key>0 || true)]
```

## Filter Expression With Bracket Notation With -1

Test Data:

```json
[
    [
        2,
        3
    ],
    [
        "a"
    ],
    [
        0,
        2
    ],
    [
        2
    ]
]
```

Selector:

```
$[?(@[-1]==2)]
```

## Filter Expression With Bracket Notation With Number On Object

Test Data:

```json
{
    "1": [
        "a",
        "b"
    ],
    "2": [
        "x",
        "y"
    ]
}
```

Selector:

```
$[?(@[1]=='b')]
```

## Filter Expression With Current Object

Test Data:

```json
[
    "some value",
    null,
    "value",
    0,
    1,
    -1,
    "",
    [],
    {},
    false,
    true
]
```

Selector:

```
$[?(@)]
```

## Filter Expression With Different Grouped Operators

Test Data:

```json
[
    {
        "a": true
    },
    {
        "a": true,
        "b": true
    },
    {
        "a": true,
        "b": true,
        "c": true
    },
    {
        "b": true,
        "c": true
    },
    {
        "a": true,
        "c": true
    },
    {
        "c": true
    },
    {
        "b": true
    }
]
```

Selector:

```
$[?(@.a && (@.b || @.c))]
```

## Filter Expression With Different Ungrouped Operators

Test Data:

```json
[
    {
        "a": true,
        "b": true
    },
    {
        "a": true,
        "b": true,
        "c": true
    },
    {
        "b": true,
        "c": true
    },
    {
        "a": true,
        "c": true
    },
    {
        "a": true
    },
    {
        "b": true
    },
    {
        "c": true
    },
    {
        "d": true
    },
    {}
]
```

Selector:

```
$[?(@.a && @.b || @.c)]
```

## Filter Expression With Division

Test Data:

```json
[
    {
        "key": 60
    },
    {
        "key": 50
    },
    {
        "key": 10
    },
    {
        "key": -50
    },
    {
        "key\/10": 5
    }
]
```

Selector:

```
$[?(@.key/10==5)]
```

## Filter Expression With Empty Expression

Test Data:

```json
[
    1,
    {
        "key": 42
    },
    "value",
    null
]
```

Selector:

```
$[?()]
```

## Filter Expression With Equals

Test Data:

```json
[
    {
        "key": 0
    },
    {
        "key": 42
    },
    {
        "key": -1
    },
    {
        "key": 1
    },
    {
        "key": 41
    },
    {
        "key": 43
    },
    {
        "key": 42.0001
    },
    {
        "key": 41.9999
    },
    {
        "key": 100
    },
    {
        "key": "some"
    },
    {
        "key": "42"
    },
    {
        "key": null
    },
    {
        "key": 420
    },
    {
        "key": ""
    },
    {
        "key": {}
    },
    {
        "key": []
    },
    {
        "key": [
            42
        ]
    },
    {
        "key": {
            "key": 42
        }
    },
    {
        "key": {
            "some": 42
        }
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(@.key==42)]
```

## Filter Expression With Equals Array

Test Data:

```json
[
    {
        "d": [
            "v1",
            "v2"
        ]
    },
    {
        "d": [
            "a",
            "b"
        ]
    },
    {
        "d": "v1"
    },
    {
        "d": "v2"
    },
    {
        "d": {}
    },
    {
        "d": []
    },
    {
        "d": null
    },
    {
        "d": -1
    },
    {
        "d": 0
    },
    {
        "d": 1
    },
    {
        "d": "['v1','v2']"
    },
    {
        "d": "['v1', 'v2']"
    },
    {
        "d": "v1,v2"
    },
    {
        "d": "[\"v1\", \"v2\"]"
    },
    {
        "d": "[\"v1\",\"v2\"]"
    }
]
```

Selector:

```
$[?(@.d==["v1","v2"])]
```

## Filter Expression With Equals Array For Array Slice With Range 1

Test Data:

```json
[
    [
        1,
        2,
        3
    ],
    [
        1
    ],
    [
        2,
        3
    ],
    1,
    2
]
```

Selector:

```
$[?(@[0:1]==[1])]
```

## Filter Expression With Equals Array For Dot Notation With Star

Test Data:

```json
[
    [
        1,
        2
    ],
    [
        2,
        3
    ],
    [
        1
    ],
    [
        2
    ],
    [
        1,
        2,
        3
    ],
    1,
    2,
    3
]
```

Selector:

```
$[?(@.*==[1,2])]
```

## Filter Expression With Equals Array With Single Quotes

Test Data:

```json
[
    {
        "d": [
            "v1",
            "v2"
        ]
    },
    {
        "d": [
            "a",
            "b"
        ]
    },
    {
        "d": "v1"
    },
    {
        "d": "v2"
    },
    {
        "d": {}
    },
    {
        "d": []
    },
    {
        "d": null
    },
    {
        "d": -1
    },
    {
        "d": 0
    },
    {
        "d": 1
    },
    {
        "d": "['v1','v2']"
    },
    {
        "d": "['v1', 'v2']"
    },
    {
        "d": "v1,v2"
    },
    {
        "d": "[\"v1\", \"v2\"]"
    },
    {
        "d": "[\"v1\",\"v2\"]"
    }
]
```

Selector:

```
$[?(@.d==['v1','v2'])]
```

## Filter Expression With Equals Boolean Expression Value

Test Data:

```json
[
    {
        "key": 42
    },
    {
        "key": 43
    },
    {
        "key": 44
    }
]
```

Selector:

```
$[?((@.key<44)==false)]
```

## Filter Expression With Equals False

Test Data:

```json
[
    {
        "some": "some value"
    },
    {
        "key": true
    },
    {
        "key": false
    },
    {
        "key": null
    },
    {
        "key": "value"
    },
    {
        "key": ""
    },
    {
        "key": 0
    },
    {
        "key": 1
    },
    {
        "key": -1
    },
    {
        "key": 42
    },
    {
        "key": {}
    },
    {
        "key": []
    }
]
```

Selector:

```
$[?(@.key==false)]
```

## Filter Expression With Equals Null

Test Data:

```json
[
    {
        "some": "some value"
    },
    {
        "key": true
    },
    {
        "key": false
    },
    {
        "key": null
    },
    {
        "key": "value"
    },
    {
        "key": ""
    },
    {
        "key": 0
    },
    {
        "key": 1
    },
    {
        "key": -1
    },
    {
        "key": 42
    },
    {
        "key": {}
    },
    {
        "key": []
    }
]
```

Selector:

```
$[?(@.key==null)]
```

## Filter Expression With Equals Number For Array Slice With Range 1

Test Data:

```json
[
    [
        1,
        2,
        3
    ],
    [
        1
    ],
    [
        2,
        3
    ],
    1,
    2
]
```

Selector:

```
$[?(@[0:1]==1)]
```

## Filter Expression With Equals Number For Bracket Notation With Star

Test Data:

```json
[
    [
        1,
        2
    ],
    [
        2,
        3
    ],
    [
        1
    ],
    [
        2
    ],
    [
        1,
        2,
        3
    ],
    1,
    2,
    3
]
```

Selector:

```
$[?(@[*]==2)]
```

## Filter Expression With Equals Number For Dot Notation With Star

Test Data:

```json
[
    [
        1,
        2
    ],
    [
        2,
        3
    ],
    [
        1
    ],
    [
        2
    ],
    [
        1,
        2,
        3
    ],
    1,
    2,
    3
]
```

Selector:

```
$[?(@.*==2)]
```

## Filter Expression With Equals Number With Fraction

Test Data:

```json
[
    {
        "key": -12.3
    },
    {
        "key": -0.123
    },
    {
        "key": -12
    },
    {
        "key": 12.3
    },
    {
        "key": 2
    },
    {
        "key": "-0.123e2"
    }
]
```

Selector:

```
$[?(@.key==-0.123e2)]
```

## Filter Expression With Equals Number With Leading Zeros

Test Data:

```json
[
    {
        "key": "010"
    },
    {
        "key": "10"
    },
    {
        "key": 10
    },
    {
        "key": 0
    },
    {
        "key": 8
    }
]
```

Selector:

```
$[?(@.key==010)]
```

## Filter Expression With Equals Object

Test Data:

```json
[
    {
        "d": {
            "k": "v"
        }
    },
    {
        "d": {
            "a": "b"
        }
    },
    {
        "d": "k"
    },
    {
        "d": "v"
    },
    {
        "d": {}
    },
    {
        "d": []
    },
    {
        "d": null
    },
    {
        "d": -1
    },
    {
        "d": 0
    },
    {
        "d": 1
    },
    {
        "d": "[object Object]"
    },
    {
        "d": "{\"k\": \"v\"}"
    },
    {
        "d": "{\"k\":\"v\"}"
    },
    "v"
]
```

Selector:

```
$[?(@.d=={"k":"v"})]
```

## Filter Expression With Equals On Array Of Numbers

Test Data:

```json
[
    0,
    42,
    -1,
    41,
    43,
    42.0001,
    41.9999,
    null,
    100
]
```

Selector:

```
$[?(@==42)]
```

## Filter Expression With Equals On Object

Test Data:

```json
{
    "a": {
        "key": 0
    },
    "b": {
        "key": 42
    },
    "c": {
        "key": -1
    },
    "d": {
        "key": 41
    },
    "e": {
        "key": 43
    },
    "f": {
        "key": 42.0001
    },
    "g": {
        "key": 41.9999
    },
    "h": {
        "key": 100
    },
    "i": {
        "some": "value"
    }
}
```

Selector:

```
$[?(@.key==42)]
```

## Filter Expression With Equals On Object With Key Matching Query

Test Data:

```json
{
    "id": 2
}
```

Selector:

```
$[?(@.id==2)]
```

## Filter Expression With Equals String

Test Data:

```json
[
    {
        "key": "some"
    },
    {
        "key": "value"
    },
    {
        "key": null
    },
    {
        "key": 0
    },
    {
        "key": 1
    },
    {
        "key": -1
    },
    {
        "key": ""
    },
    {
        "key": {}
    },
    {
        "key": []
    },
    {
        "key": "valuemore"
    },
    {
        "key": "morevalue"
    },
    {
        "key": [
            "value"
        ]
    },
    {
        "key": {
            "some": "value"
        }
    },
    {
        "key": {
            "key": "value"
        }
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(@.key=="value")]
```

## Filter Expression With Equals True

Test Data:

```json
[
    {
        "some": "some value"
    },
    {
        "key": true
    },
    {
        "key": false
    },
    {
        "key": null
    },
    {
        "key": "value"
    },
    {
        "key": ""
    },
    {
        "key": 0
    },
    {
        "key": 1
    },
    {
        "key": -1
    },
    {
        "key": 42
    },
    {
        "key": {}
    },
    {
        "key": []
    }
]
```

Selector:

```
$[?(@.key==true)]
```

## Filter Expression With Equals With Root Reference

Test Data:

```json
{
    "value": 42,
    "items": [
        {
            "key": 10
        },
        {
            "key": 42
        },
        {
            "key": 50
        }
    ]
}
```

Selector:

```
$.items[?(@.key==$.value)]
```

## Filter Expression With Greater Than

Test Data:

```json
[
    {
        "key": 0
    },
    {
        "key": 42
    },
    {
        "key": -1
    },
    {
        "key": 41
    },
    {
        "key": 43
    },
    {
        "key": 42.0001
    },
    {
        "key": 41.9999
    },
    {
        "key": 100
    },
    {
        "key": "43"
    },
    {
        "key": "42"
    },
    {
        "key": "41"
    },
    {
        "key": "value"
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(@.key>42)]
```

## Filter Expression With Greater Than Or Equal

Test Data:

```json
[
    {
        "key": 0
    },
    {
        "key": 42
    },
    {
        "key": -1
    },
    {
        "key": 41
    },
    {
        "key": 43
    },
    {
        "key": 42.0001
    },
    {
        "key": 41.9999
    },
    {
        "key": 100
    },
    {
        "key": "43"
    },
    {
        "key": "42"
    },
    {
        "key": "41"
    },
    {
        "key": "value"
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(@.key>=42)]
```

## Filter Expression With In Array Of Values

Test Data:

```json
[
    {
        "d": 1
    },
    {
        "d": 2
    },
    {
        "d": 1
    },
    {
        "d": 3
    },
    {
        "d": 4
    }
]
```

Selector:

```
$[?(@.d in [2, 3])]
```

## Filter Expression With In Current Object

Test Data:

```json
[
    {
        "d": [
            1,
            2,
            3
        ]
    },
    {
        "d": [
            2
        ]
    },
    {
        "d": [
            1
        ]
    },
    {
        "d": [
            3,
            4
        ]
    },
    {
        "d": [
            4,
            2
        ]
    }
]
```

Selector:

```
$[?(2 in @.d)]
```

## Filter Expression With Less Than

Test Data:

```json
[
    {
        "key": 0
    },
    {
        "key": 42
    },
    {
        "key": -1
    },
    {
        "key": 41
    },
    {
        "key": 43
    },
    {
        "key": 42.0001
    },
    {
        "key": 41.9999
    },
    {
        "key": 100
    },
    {
        "key": "43"
    },
    {
        "key": "42"
    },
    {
        "key": "41"
    },
    {
        "key": "value"
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(@.key<42)]
```

## Filter Expression With Less Than Or Equal

Test Data:

```json
[
    {
        "key": 0
    },
    {
        "key": 42
    },
    {
        "key": -1
    },
    {
        "key": 41
    },
    {
        "key": 43
    },
    {
        "key": 42.0001
    },
    {
        "key": 41.9999
    },
    {
        "key": 100
    },
    {
        "key": "43"
    },
    {
        "key": "42"
    },
    {
        "key": "41"
    },
    {
        "key": "value"
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(@.key<=42)]
```

## Filter Expression With Multiplication

Test Data:

```json
[
    {
        "key": 60
    },
    {
        "key": 50
    },
    {
        "key": 10
    },
    {
        "key": -50
    },
    {
        "key*2": 100
    }
]
```

Selector:

```
$[?(@.key*2==100)]
```

## Filter Expression With Negation And Equals

Test Data:

```json
[
    {
        "key": 0
    },
    {
        "key": 42
    },
    {
        "key": -1
    },
    {
        "key": 41
    },
    {
        "key": 43
    },
    {
        "key": 42.0001
    },
    {
        "key": 41.9999
    },
    {
        "key": 100
    },
    {
        "key": "43"
    },
    {
        "key": "42"
    },
    {
        "key": "41"
    },
    {
        "key": "value"
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(!(@.key==42))]
```

## Filter Expression With Negation And Less Than

Test Data:

```json
[
    {
        "key": 0
    },
    {
        "key": 42
    },
    {
        "key": -1
    },
    {
        "key": 41
    },
    {
        "key": 43
    },
    {
        "key": 42.0001
    },
    {
        "key": 41.9999
    },
    {
        "key": 100
    },
    {
        "key": "43"
    },
    {
        "key": "42"
    },
    {
        "key": "41"
    },
    {
        "key": "value"
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(!(@.key<42))]
```

## Filter Expression With Not Equals

Test Data:

```json
[
    {
        "key": 0
    },
    {
        "key": 42
    },
    {
        "key": -1
    },
    {
        "key": 1
    },
    {
        "key": 41
    },
    {
        "key": 43
    },
    {
        "key": 42.0001
    },
    {
        "key": 41.9999
    },
    {
        "key": 100
    },
    {
        "key": "some"
    },
    {
        "key": "42"
    },
    {
        "key": null
    },
    {
        "key": 420
    },
    {
        "key": ""
    },
    {
        "key": {}
    },
    {
        "key": []
    },
    {
        "key": [
            42
        ]
    },
    {
        "key": {
            "key": 42
        }
    },
    {
        "key": {
            "some": 42
        }
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(@.key!=42)]
```

## Filter Expression With Regular Expression

Test Data:

```json
[
    {
        "name": "hullo world"
    },
    {
        "name": "hello world"
    },
    {
        "name": "yes hello world"
    },
    {
        "name": "HELLO WORLD"
    },
    {
        "name": "good bye"
    }
]
```

Selector:

```
$[?(@.name=~/hello.*/)]
```

## Filter Expression With Set Wise Comparison To Scalar

Test Data:

```json
[
    [
        1,
        2
    ],
    [
        3,
        4
    ],
    [
        5,
        6
    ]
]
```

Selector:

```
$[?(@[*]>=4)]
```

## Filter Expression With Set Wise Comparison To Set

Test Data:

```json
{
    "x": [
        [
            1,
            2
        ],
        [
            3,
            4
        ],
        [
            5,
            6
        ]
    ],
    "y": [
        3,
        4,
        5
    ]
}
```

Selector:

```
$.x[?(@[*]>=$.y[*])]
```

## Filter Expression With Single Equal

Test Data:

```json
[
    {
        "key": 0
    },
    {
        "key": 42
    },
    {
        "key": -1
    },
    {
        "key": 1
    },
    {
        "key": 41
    },
    {
        "key": 43
    },
    {
        "key": 42.0001
    },
    {
        "key": 41.9999
    },
    {
        "key": 100
    },
    {
        "key": "some"
    },
    {
        "key": "42"
    },
    {
        "key": null
    },
    {
        "key": 420
    },
    {
        "key": ""
    },
    {
        "key": {}
    },
    {
        "key": []
    },
    {
        "key": [
            42
        ]
    },
    {
        "key": {
            "key": 42
        }
    },
    {
        "key": {
            "some": 42
        }
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(@.key=42)]
```

## Filter Expression With Subfilter

Test Data:

```json
[
    {
        "a": [
            {
                "price": 1
            },
            {
                "price": 3
            }
        ]
    },
    {
        "a": [
            {
                "price": 11
            }
        ]
    },
    {
        "a": [
            {
                "price": 8
            },
            {
                "price": 12
            },
            {
                "price": 3
            }
        ]
    },
    {
        "a": []
    }
]
```

Selector:

```
$[?(@.a[?(@.price>10)])]
```

## Filter Expression With Subtraction

Test Data:

```json
[
    {
        "key": 60
    },
    {
        "key": 50
    },
    {
        "key": 10
    },
    {
        "key": -50
    },
    {
        "key-50": -100
    }
]
```

Selector:

```
$[?(@.key-50==-100)]
```

## Filter Expression With Tautological Comparison

Test Data:

```json
[
    1,
    3,
    "nice",
    true,
    null,
    false,
    {},
    [],
    -1,
    0,
    ""
]
```

Selector:

```
$[?(1==1)]
```

## Filter Expression With Triple Equal

Test Data:

```json
[
    {
        "key": 0
    },
    {
        "key": 42
    },
    {
        "key": -1
    },
    {
        "key": 1
    },
    {
        "key": 41
    },
    {
        "key": 43
    },
    {
        "key": 42.0001
    },
    {
        "key": 41.9999
    },
    {
        "key": 100
    },
    {
        "key": "some"
    },
    {
        "key": "42"
    },
    {
        "key": null
    },
    {
        "key": 420
    },
    {
        "key": ""
    },
    {
        "key": {}
    },
    {
        "key": []
    },
    {
        "key": [
            42
        ]
    },
    {
        "key": {
            "key": 42
        }
    },
    {
        "key": {
            "some": 42
        }
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?(@.key===42)]
```

## Filter Expression With Value

Test Data:

```json
[
    {
        "some": "some value"
    },
    {
        "key": true
    },
    {
        "key": false
    },
    {
        "key": null
    },
    {
        "key": "value"
    },
    {
        "key": ""
    },
    {
        "key": 0
    },
    {
        "key": 1
    },
    {
        "key": -1
    },
    {
        "key": 42
    },
    {
        "key": {}
    },
    {
        "key": []
    }
]
```

Selector:

```
$[?(@.key)]
```

## Filter Expression With Value After Dot Notation With Wildcard On Array Of Objects

Test Data:

```json
[
    {
        "some": "some value"
    },
    {
        "key": "value"
    }
]
```

Selector:

```
$.*[?(@.key)]
```

## Filter Expression With Value After Recursive Descent

Test Data:

```json
{
    "id": 2,
    "more": [
        {
            "id": 2
        },
        {
            "more": {
                "id": 2
            }
        },
        {
            "id": {
                "id": 2
            }
        },
        [
            {
                "id": 2
            }
        ]
    ]
}
```

Selector:

```
$..[?(@.id)]
```

## Filter Expression With Value False

Test Data:

```json
[
    1,
    3,
    "nice",
    true,
    null,
    false,
    {},
    [],
    -1,
    0,
    ""
]
```

Selector:

```
$[?(false)]
```

## Filter Expression With Value From Recursive Descent

Test Data:

```json
[
    {
        "key": [
            {
                "child": 1
            },
            {
                "child": 2
            }
        ]
    },
    {
        "key": [
            {
                "child": 2
            }
        ]
    },
    {
        "key": [
            {}
        ]
    },
    {
        "key": [
            {
                "something": 42
            }
        ]
    },
    {}
]
```

Selector:

```
$[?(@..child)]
```

## Filter Expression With Value Null

Test Data:

```json
[
    1,
    3,
    "nice",
    true,
    null,
    false,
    {},
    [],
    -1,
    0,
    ""
]
```

Selector:

```
$[?(null)]
```

## Filter Expression With Value True

Test Data:

```json
[
    1,
    3,
    "nice",
    true,
    null,
    false,
    {},
    [],
    -1,
    0,
    ""
]
```

Selector:

```
$[?(true)]
```

## Filter Expression Without Parens

Test Data:

```json
[
    {
        "key": 0
    },
    {
        "key": 42
    },
    {
        "key": -1
    },
    {
        "key": 1
    },
    {
        "key": 41
    },
    {
        "key": 43
    },
    {
        "key": 42.0001
    },
    {
        "key": 41.9999
    },
    {
        "key": 100
    },
    {
        "key": "some"
    },
    {
        "key": "42"
    },
    {
        "key": null
    },
    {
        "key": 420
    },
    {
        "key": ""
    },
    {
        "key": {}
    },
    {
        "key": []
    },
    {
        "key": [
            42
        ]
    },
    {
        "key": {
            "key": 42
        }
    },
    {
        "key": {
            "some": 42
        }
    },
    {
        "some": "value"
    }
]
```

Selector:

```
$[?@.key==42]
```

## Filter Expression Without Value

Test Data:

```json
[
    {
        "some": "some value"
    },
    {
        "key": true
    },
    {
        "key": false
    },
    {
        "key": null
    },
    {
        "key": "value"
    },
    {
        "key": ""
    },
    {
        "key": 0
    },
    {
        "key": 1
    },
    {
        "key": -1
    },
    {
        "key": 42
    },
    {
        "key": {}
    },
    {
        "key": []
    }
]
```

Selector:

```
$[?(!@.key)]
```
</details>

<details>
<summary>Parens Notation</summary>

##### Table of Contents
- [Parens Notation](#parens-notation)

## Parens Notation

Test Data:

```json
{
    "key": 1,
    "some": 2,
    "more": 3
}
```

Selector:

```
$(key,more)
```
</details>

<details>
<summary>Recursive Descent</summary>

##### Table of Contents
- [Recursive Descent](#recursive-descent)
- [Recursive Descent After Dot Notation](#recursive-descent-after-dot-notation)

## Recursive Descent

Test Data:

```json
[
    {
        "a": {
            "b": "c"
        }
    },
    [
        0,
        1
    ]
]
```

Selector:

```
$..
```

## Recursive Descent After Dot Notation

Test Data:

```json
{
    "some key": "value",
    "key": {
        "complex": "string",
        "primitives": [
            0,
            1
        ]
    }
}
```

Selector:

```
$.key..
```
</details>

<details>
<summary>Script Expression</summary>

##### Table of Contents
- [Script Expression](#script-expression)

## Script Expression

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[(@.length-1)]
```
</details>

<details>
<summary>Union</summary>

##### Table of Contents
- [Union With Filter](#union-with-filter)
- [Union With Keys After Dot Notation With Wildcard](#union-with-keys-after-dot-notation-with-wildcard)
- [Union With Keys After Recursive Descent](#union-with-keys-after-recursive-descent)
- [Union With Repeated Matches After Dot Notation With Wildcard](#union-with-repeated-matches-after-dot-notation-with-wildcard)
- [Union With Slice And Number](#union-with-slice-and-number)
- [Union With Wildcard And Number](#union-with-wildcard-and-number)

## Union With Filter

Test Data:

```json
[
    {
        "key": 1
    },
    {
        "key": 8
    },
    {
        "key": 3
    },
    {
        "key": 10
    },
    {
        "key": 7
    },
    {
        "key": 2
    },
    {
        "key": 6
    },
    {
        "key": 4
    }
]
```

Selector:

```
$[?(@.key<3),?(@.key>6)]
```

## Union With Keys After Dot Notation With Wildcard

Test Data:

```json
[
    {
        "c": "cc1",
        "d": "dd1",
        "e": "ee1"
    },
    {
        "c": "cc2",
        "d": "dd2",
        "e": "ee2"
    }
]
```

Selector:

```
$.*['c','d']
```

## Union With Keys After Recursive Descent

Test Data:

```json
[
    {
        "c": "cc1",
        "d": "dd1",
        "e": "ee1"
    },
    {
        "c": "cc2",
        "child": {
            "d": "dd2"
        }
    },
    {
        "c": "cc3"
    },
    {
        "d": "dd4"
    },
    {
        "child": {
            "c": "cc5"
        }
    }
]
```

Selector:

```
$..['c','d']
```

## Union With Repeated Matches After Dot Notation With Wildcard

Test Data:

```json
{
    "a": [
        "string",
        null,
        true
    ],
    "b": [
        false,
        "string",
        5.4
    ]
}
```

Selector:

```
$.*[0,:5]
```

## Union With Slice And Number

Test Data:

```json
[
    1,
    2,
    3,
    4,
    5
]
```

Selector:

```
$[1:3,4]
```

## Union With Wildcard And Number

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[*,1]
```
</details>

# Problematic queries

The following queries are considered problematic, because they may crash the PHP process, thus they shouldn't be executed.

<details>
<summary>Array Slice</summary>

##### Table of Contents
- [Array Slice With Large Number For Start](#array-slice-with-large-number-for-start)
- [Array Slice With Negative Step And Start Greater Than End](#array-slice-with-negative-step-and-start-greater-than-end)
- [Array Slice With Negative Step Only](#array-slice-with-negative-step-only)
- [Array Slice With Open End And Negative Step](#array-slice-with-open-end-and-negative-step)
- [Array Slice With Open Start And Negative Step](#array-slice-with-open-start-and-negative-step)

## Array Slice With Large Number For Start

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[-113667776004:2]
```

## Array Slice With Negative Step And Start Greater Than End

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[0:3:-2]
```

## Array Slice With Negative Step Only

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[::-2]
```

## Array Slice With Open End And Negative Step

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[3::-1]
```

## Array Slice With Open Start And Negative Step

Test Data:

```json
[
    "first",
    "second",
    "third",
    "forth",
    "fifth"
]
```

Selector:

```
$[:2:-1]
```
</details>
