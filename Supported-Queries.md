Below, you will find a list of queries, which are currently supported by this library. This list has been created, based on the great [comparison list project by Christoph Burgmer](https://cburgmer.github.io/json-path-comparison/).

Other queries might be supported too, but there's no consensus (aka expected result), therefore it is unclear if the results returned are correct, or not. A list of possibly supported queries can be found [here](https://github.com/SoftCreatR/JSONPath/wiki/Possibly-supported-Queries).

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

# Array Slice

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

# Array Slice On Exact Match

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

# Array Slice On Non Overlapping Array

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

# Array Slice On Object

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

# Array Slice On Partially Overlapping Array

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

# Array Slice With Negative Start And End And Range Of -1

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

# Array Slice With Negative Start And End And Range Of 0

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

# Array Slice With Negative Start And End And Range Of 1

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

# Array Slice With Negative Start And Positive End And Range Of -1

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

# Array Slice With Negative Start And Positive End And Range Of 0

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

# Array Slice With Negative Start And Positive End And Range Of 1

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

# Array Slice With Open End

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

# Array Slice With Open Start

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

# Array Slice With Open Start And End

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

# Array Slice With Open Start And End And Step Empty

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

# Array Slice With Positive Start And Negative End And Range Of -1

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

# Array Slice With Positive Start And Negative End And Range Of 0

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

# Array Slice With Positive Start And Negative End And Range Of 1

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

# Array Slice With Range Of -1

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

# Array Slice With Range Of 0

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

# Array Slice With Range Of 1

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

# Array Slice With Start -1 And Open End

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

# Array Slice With Start -2 And Open End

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

# Array Slice With Start Large Negative Number And Open End On Short Array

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

# Array Slice With Step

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

# Array Slice With Step 1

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

# Array Slice With Step And Leading Zeros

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

# Array Slice With Step But End Not Aligned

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

# Array Slice With Step Empty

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

# Array Slice With Step Only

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

# Bracket Notation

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

# Bracket Notation After Recursive Descent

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

# Bracket Notation On Object Without Key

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

# Bracket Notation With NFC Path On NFD Key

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

# Bracket Notation With Dot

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

# Bracket Notation With Double Quotes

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

# Bracket Notation With Empty String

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

# Bracket Notation With Empty String Doubled Quoted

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

# Bracket Notation With Negative Number On Short Array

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

# Bracket Notation With Number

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

# Bracket Notation With Number -1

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

# Bracket Notation With Number -1 On Empty Array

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

# Bracket Notation With Number 0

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

# Bracket Notation With Number After Dot Notation With Wildcard On Nested Arrays With Different Length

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

# Bracket Notation With Number On Short Array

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

# Bracket Notation With Quoted Array Slice Literal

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

# Bracket Notation With Quoted Closing Bracket Literal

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

# Bracket Notation With Quoted Current Object Literal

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

# Bracket Notation With Quoted Dot Literal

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

# Bracket Notation With Quoted Dot Wildcard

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

# Bracket Notation With Quoted Double Quote Literal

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

# Bracket Notation With Quoted Number On Object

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

# Bracket Notation With Quoted Root Literal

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

# Bracket Notation With Quoted Union Literal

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

# Bracket Notation With Quoted Wildcard Literal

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

# Bracket Notation With String Including Dot Wildcard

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

# Bracket Notation With Wildcard After Array Slice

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

# Bracket Notation With Wildcard After Dot Notation After Bracket Notation With Wildcard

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

# Bracket Notation With Wildcard After Recursive Descent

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

# Bracket Notation With Wildcard On Array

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

# Bracket Notation With Wildcard On Empty Array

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

# Bracket Notation With Wildcard On Empty Object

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

# Bracket Notation With Wildcard On Null Value Array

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

# Bracket Notation With Wildcard On Object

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

# Dot Notation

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

# Dot Notation After Array Slice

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

# Dot Notation After Bracket Notation After Recursive Descent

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

# Dot Notation After Bracket Notation With Wildcard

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

# Dot Notation After Bracket Notation With Wildcard On One Matching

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

# Dot Notation After Bracket Notation With Wildcard On Some Matching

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

# Dot Notation After Filter Expression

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

# Dot Notation After Recursive Descent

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

# Dot Notation After Recursive Descent After Dot Notation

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

# Dot Notation After Union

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

# Dot Notation After Union With Keys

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

# Dot Notation On Array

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

# Dot Notation On Array Value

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

# Dot Notation On Array With Containing Object Matching Key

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

# Dot Notation On Empty Object Value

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

# Dot Notation On Null Value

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

# Dot Notation On Object Without Key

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

# Dot Notation With Dash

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

# Dot Notation With Key Named In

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

# Dot Notation With Key Named Length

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

# Dot Notation With Key Named Length On Array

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

# Dot Notation With Key Named Null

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

# Dot Notation With Key Named True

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

# Dot Notation With Non ASCII Key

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

# Dot Notation With Number On Object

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

# Dot Notation With Wildcard After Dot Notation After Dot Notation With Wildcard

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

# Dot Notation With Wildcard After Dot Notation With Wildcard On Nested Arrays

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

# Dot Notation With Wildcard After Recursive Descent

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

# Dot Notation With Wildcard After Recursive Descent On Null Value Array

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

# Dot Notation With Wildcard After Recursive Descent On Scalar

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

# Dot Notation With Wildcard On Array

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

# Dot Notation With Wildcard On Empty Array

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

# Dot Notation With Wildcard On Empty Object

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

# Dot Notation With Wildcard On Object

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

# Filter Expression With Bracket Notation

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

# Filter Expression With Bracket Notation And Current Object Literal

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

# Filter Expression With Bracket Notation With Number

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

# Filter Expression With Equals On Array Without Match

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

# Filter Expression With Equals String With Current Object Literal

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

# Filter Expression With Equals String With Dot Literal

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

# Filter Expression With Equals String With Single Quotes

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

# Filter Expression With Subpaths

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

# Root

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

# Root On Scalar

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

# Root On Scalar False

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

# Root On Scalar True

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

# Union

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

# Union With Keys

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

# Union With Keys After Array Slice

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

# Union With Keys After Bracket Notation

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

# Union With Keys On Object Without Key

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

# Union With Numbers In Decreasing Order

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

# Union With Spaces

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
