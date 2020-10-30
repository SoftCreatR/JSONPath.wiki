Below, you will find a list of queries, which are possibly supported by this library. Possibly means, that there's no consensus (aka expected result), therefore it is unclear if the results returned are correct, or not. This list has been created, based on the great [comparison list project by Christoph Burgmer](https://cburgmer.github.io/json-path-comparison/).

A list of supported queries can be found here.

---

<details>
<summary>Array Slice</summary>

##### Table of Contents
- [Array Slice With Large Number For End And Negative Step](#array-slice-with-large-number-for-end-and-negative-step)
- [Array Slice With Large Number For Start End Negative Step](#array-slice-with-large-number-for-start-end-negative-step)
- [Array Slice With Negative Step](#array-slice-with-negative-step)
- [Array Slice With Negative Step On Partially Overlapping Array](#array-slice-with-negative-step-on-partially-overlapping-array)
- [Array Slice With Open Start And End On Object](#array-slice-with-open-start-and-end-on-object)
- [Array Slice With Step 0](#array-slice-with-step-0)

# Array Slice With Large Number For End And Negative Step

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

# Array Slice With Large Number For Start End Negative Step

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

# Array Slice With Negative Step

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

# Array Slice With Negative Step On Partially Overlapping Array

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

# Array Slice With Open Start And End On Object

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

# Array Slice With Step 0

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

# Bracket Notation With Empty Path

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

# Bracket Notation With Number On Object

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

# Bracket Notation With Number On String

Test Data:

```json
"Hello World"
```

Selector:

```
$[0]
```

# Bracket Notation With Quoted Escaped Backslash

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

# Bracket Notation With Quoted Escaped Single Quote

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

# Bracket Notation With Quoted Special Characters Combined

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

# Bracket Notation With Quoted String And Unescaped Single Quote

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

# Bracket Notation With Quoted Wildcard Literal On Object Without Key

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

# Bracket Notation With Two Literals Separated By Dot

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

# Bracket Notation With Two Literals Separated By Dot Without Quotes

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

# Bracket Notation Without Quotes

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

# Dot Bracket Notation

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

# Dot Bracket Notation With Double Quotes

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

# Dot Bracket Notation Without Quotes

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

# Dot Notation With Double Quotes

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

# Dot Notation With Double Quotes After Recursive Descent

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

# Dot Notation With Empty Path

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

# Dot Notation With Key Root Literal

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

# Dot Notation With Number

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

# Dot Notation With Number -1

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

# Dot Notation With Single Quotes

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

# Dot Notation With Single Quotes After Recursive Descent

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

# Dot Notation With Single Quotes And Dot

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

# Dot Notation Without Root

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

# Filter Expression After Dot Notation With Wildcard After Recursive Descent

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

# Filter Expression After Recursive Descent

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

# Filter Expression On Object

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

# Filter Expression With Addition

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

# Filter Expression With Boolean And Operator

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

# Filter Expression With Boolean And Operator And Value False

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

# Filter Expression With Boolean And Operator And Value True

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

# Filter Expression With Boolean Or Operator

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

# Filter Expression With Boolean Or Operator And Value False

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

# Filter Expression With Boolean Or Operator And Value True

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

# Filter Expression With Bracket Notation With -1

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

# Filter Expression With Bracket Notation With Number On Object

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

# Filter Expression With Current Object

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

# Filter Expression With Different Grouped Operators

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

# Filter Expression With Different Ungrouped Operators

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

# Filter Expression With Division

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

# Filter Expression With Empty Expression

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

# Filter Expression With Equals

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

# Filter Expression With Equals Array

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

# Filter Expression With Equals Array For Array Slice With Range 1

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

# Filter Expression With Equals Array For Dot Notation With Star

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

# Filter Expression With Equals Array With Single Quotes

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

# Filter Expression With Equals Boolean Expression Value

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

# Filter Expression With Equals False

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

# Filter Expression With Equals Null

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

# Filter Expression With Equals Number For Array Slice With Range 1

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

# Filter Expression With Equals Number For Bracket Notation With Star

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

# Filter Expression With Equals Number For Dot Notation With Star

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

# Filter Expression With Equals Number With Fraction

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

# Filter Expression With Equals Number With Leading Zeros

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

# Filter Expression With Equals Object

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

# Filter Expression With Equals On Array Of Numbers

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

# Filter Expression With Equals On Object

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

# Filter Expression With Equals On Object With Key Matching Query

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

# Filter Expression With Equals String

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

# Filter Expression With Equals True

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

# Filter Expression With Equals With Root Reference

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

# Filter Expression With Greater Than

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

# Filter Expression With Greater Than Or Equal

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

# Filter Expression With In Array Of Values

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

# Filter Expression With In Current Object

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

# Filter Expression With Less Than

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

# Filter Expression With Less Than Or Equal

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

# Filter Expression With Multiplication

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

# Filter Expression With Negation And Equals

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

# Filter Expression With Negation And Less Than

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

# Filter Expression With Not Equals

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

# Filter Expression With Regular Expression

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

# Filter Expression With Set Wise Comparison To Scalar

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

# Filter Expression With Set Wise Comparison To Set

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

# Filter Expression With Single Equal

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

# Filter Expression With Subfilter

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

# Filter Expression With Subtraction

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

# Filter Expression With Tautological Comparison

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

# Filter Expression With Triple Equal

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

# Filter Expression With Value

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

# Filter Expression With Value After Dot Notation With Wildcard On Array Of Objects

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

# Filter Expression With Value After Recursive Descent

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

# Filter Expression With Value False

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

# Filter Expression With Value From Recursive Descent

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

# Filter Expression With Value Null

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

# Filter Expression With Value True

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

# Filter Expression Without Parens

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

# Filter Expression Without Value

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

# Parens Notation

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

# Recursive Descent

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

# Recursive Descent After Dot Notation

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

# Script Expression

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

# Union With Filter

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

# Union With Keys After Dot Notation With Wildcard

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

# Union With Keys After Recursive Descent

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

# Union With Repeated Matches After Dot Notation With Wildcard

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

# Union With Slice And Number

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

# Union With Wildcard And Number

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
