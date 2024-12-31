# Documentation

{{% alert title="Warning" color="warning" %}}
This documentation page is a work in progress and examples described are subject to change.
These features require CBE SDK 6.0.0 or newer.
{{% /alert %}}

## Structure of a State Machine

A State Machine is represented by a JSON Object.

#### Example: Hello World

```json
{
    "startAt": "s1",
    "states": {
        "s1": {
            "type": "Pass",
            "result": "Hello World",
            "end": true
        }
    }
}
```

When this state machine is launched, the interpreter begins execution by identifying the initial state (`startAt` field). After executing the initial state, it checks to see if the state is marked as a terminal state (`end` field). If so, the machine terminates and returns a result. If the state is not terminal, the interpreter looks for a `next` field to determine which state to execute next. The interpreter repeats this process until it reaches a terminal state
(`Succeed`, `Fail`, or any state with `{"end": true}`) or a runtime error occurs. In the above example, the machine contains a single state named "s1". Because "s1" is a `Pass` State, the interpreter tries to execute it.

__Supported fields__

* states (Object): The object containing the state definitions (required).
* startAt (String): The name of the initial state (required).

## States

States are represented as fields of the "states" object. The state name is the field name; state names MUST be unique within the scope of the whole state machine. States describe tasks
(units of work), or specify flow control (e.g. Choice).

__Note that:__

* All states MUST have a "type" field. This document refers to the value of this field as a state’s type, and to the state, such as the one in the example above, as a `Pass` State.
* Any state MAY have a "comment" field, which contains a comment or description.
* Most state types require additional fields as specified in this document.
* Any state except for `Choice`, `Succeed`, and `Fail` MAY have a field named `end` whose value MUST be a boolean value.

### Transitions

Transitions link states together, controlling the flow of the state machine. After executing a non-terminal state, the interpreter follows a transition to the next state. For most state types, transitions are unconditional and specified through the state's `next` field. All non-terminal states MUST have a `next` field, except for the `Choice` State. The value of the `next` field is case-sensitive and MUST exactly match the name of another state. States can have multiple incoming transitions from other states.

### Data

The interpreter passes data between states to perform calculations or to dynamically control the state machine’s flow. All such data MUST be expressed in JSON format. When a state machine is started, the caller can provide an initial JSON value as `input`, which is passed to the machine's initial state as `input`. If no `input` is provided, the default value is an empty JSON object: `{}`. As each state is executed, it receives a JSON value as input and produces an arbitrary output, which MUST be a JSON value. When two states are linked by a transition, the output from the first state is passed as input to the second state. The terminal state's output is the state machine's output.

### The Context Object

The interpreter can provide information to an executing state machine about the execution and other implementation details. This is available in the form of a JSON object called the "Context Object".

### JsonPath Expressions

A JsonPath expression is a string, beginning with "$", used to identify components of a JSON value. An expression beginning with "$$" is applied to the Context Object. The first dollar sign is stripped, and the remaining text, which begins with a dollar sign, is interpreted as the JsonPath expression applying to the Context Object. More information about the syntax can be found at
[JsonPath](https://github.com/json-path/JsonPath).

### Reference Paths

JsonPath expressions always refer to a JSON structure the same way XPath expressions are used in combination with an XML document. The "root member object" in JsonPath is always referred to as "$", whether it is an object or an array.

JsonPath expressions can use dot notation:

`$.store.book[0].title`

or bracket notation:

`$['store']['book'][0]['title']`

Operators
---------

| Operator                  | Description                                                     |
|:--------------------------|:----------------------------------------------------------------|
| `$`                       | The root element to query. Precedes every expression.           |
| `@`                       | The current element being processed by a filter predicate.      |
| `*`                       | Wildcard. Available anywhere a name or numeric is required.     |
| `..`                      | Deep scan. Available anywhere a name is required.               |
| `.<name>`                 | Dot-notated child                                               |
| `['<name>' (, '<name>')]` | Bracket-notated child or children                               |
| `[<number> (, <number>)]` | Array index or indices                                          |
| `[start:end]`             | Array slice operator (inclusive:exclusive)                      |
| `[?(<expression>)]`       | Filter expression. Expression must evaluate to a boolean value. |

#### JsonPath Examples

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
    },
    "expensive": 10
}
```

| JsonPath                              | Result                                                       |
|:--------------------------------------|:-------------------------------------------------------------|
| $.store.book[*].author                | The authors of all books                                     |
| $..author                             | All authors                                                  |
| $.store.*                             | All things, both books and bicycles                          |
| $.store..price                        | The price of everything                                      |
| $..book[2]                            | The third book                                               |
| $..book[-2]                           | The second to last book                                      |
| $..book[0,1]                          | The first two books                                          |
| $..book[:2]                           | All books from index 0 (inclusive) until index 2 (exclusive) |
| $..book[1:2]                          | All books from index 1 (inclusive) until index 2 (exclusive) |
| $..book[-2:]                          | Last two books                                               |
| $..book[2:]                           | Book number two from tail                                    |
| $..book[?(@.isbn)]                    | All books with an ISBN number                                |
| $.store.book[?(@.price < 10)]         | All books in store cheaper than 10                           |
| $..book[?(@.price <= $['expensive'])] | All books in store that are not "expensive"                  |
| $..book[?(@.author =~ /.*REES/i)]     | All books matching regex (ignore case)                       |
| $..*                                  | Give me every thing                                          |
| $..book.length()                      | The number of books                                          |

### Input and Output Processing

As described above, data is passed between states as JSON values. However, a state may only want to process a subset of its input data, and it may want that data structured differently from the way it appears in the input. Similarly, the state may want to control the format and content of its output.

Fields named `inputPath`, `result`, `resultPath`, and `outputPath` exist to support the formatting of state data. Any state except for the `Fail` and `Succeed` states MAY have `inputPath` and `outputPath`. States which can generate results MAY have `result` and `resultPath`
(see [Table of State Types and Fields](https://documentation.connexbe.com/docs/modules/cbe-state-machine/documentation/#table-of-state-types-and-fields)).

__Using InputPath, Result, ResultPath and OutputPath__

Before we begin the discussion, we need to define some terms:

* Raw input: The JSON value that represents a state's input.
* Effective input: The result of applying `inputPath` to a state's raw input.
* Raw result: The JSON value that a state generates (e.g. the result of the JavaScript `code` in a `Script` state).
* Effective result: The result of applying `result` to a state's raw result.
* Raw output: The result of inserting the effective result into the raw input using `resultPath`.
* Effective output: The result of applying the `outputPath` to the raw output.

Rules for input and output processing:

* The value of `inputPath` MUST be a JsonPath expression, using the raw input as the root element to produce the effective input.
* The value of `result` can be an independent JsonValue or a JsonPath expression that uses the raw result as the root element to produce the effective result.
* The value of `resultPath` MUST be a JsonPath expression, using the raw input as the root element to indicate the location where the effective result should be saved, producing the raw output.
    * The value of `resultPath` MUST NOT begin with "$$"; i.e. it may not be used to modify the Context Object.
* The value of `outputPath` MUST be a JsonPath expression, using the raw output as the root element to produce the effective output.

Note that a JsonPath expression can yield multiple values when applied to a JSON value. For example, given the value:

`{ "a": [1, 2, 3, 4] }`

If the JsonPath expression `$.a[0,1]` is applied, then the result will be two JSON values, `1` and `2`. To produce the effective input, the interpreter gathers the values into an array:

`[ 1, 2 ]`

The same rule applies to `outputPath` processing; if the `outputPath` result contains multiple values, the effective output is a JSON array containing all of them.

__Null Values__

If the value of `inputPath` is `null`, the raw input is discarded, and the effective input for the state is an empty JSON object, `{}`.

If the value of `result` is `null`, the raw result is discarded, and the effective result for the state is an empty JSON object, `{}`.

If the value of `resultPath` is `null`, the state’s raw output is its raw input.

If the value of `outputPath` is `null`, the raw output is discarded, and the effective output from the state is an empty JSON object, `{}`.

Note that an explicit value of `null` is not the same as a missing field.

__Defaults__

Each of `inputPath`, `result`, `resultPath`, and `outputPath` are optional.

* The default value of `inputPath` is `$` (raw input = effective input).
* The default value of `result` is `$` (raw result = effective result).
* The default value of `resultPath` is `$` (effective result = raw output).
* The default value of `outputPath` is `$` (raw output = effective output).

Therefore, if none of `inputPath`, `result`, `resultPath`, or `outputPath` are supplied, the state consumes the raw input as provided and passes its raw result as the effective output to the next state.

#### Input/Output Processing Examples

__Example of `result`:__

Suppose a state's raw result is:

```json
[
    {
        "value": 1
    },
    {
        "value": 2
    },
    {
        "value": 3
    }
]
```

If the value of `result.$` is `$[*].value`, then the state's effective result will be:

```json
[
    1,
    2,
    3
]
```

__Example of `resultPath`:__

If a state's raw input has a field at the location addressed by the `resultPath` value, then that field's value is overwritten by the state's effective result. Otherwise, a new field is created. For example, given the raw input:

```json
{
    "master": {
        "detail": [
            1,
            2,
            3
        ]
    }
}
```

If the state's effective result is the number `6`, and the `resultPath` is `$.master.detail`, then the raw output would be:

```json
{
    "master": {
        "detail": 6
    }
}
```

If a `resultPath` of `$.master.result.sum` was used instead, then the effective result would be combined with the raw input:

```json
{
    "master": {
        "detail": [
            1,
            2,
            3
        ],
        "result": {
            "sum": 6
        }
    }
}
```

Consider the example of a state that sums a pair of numbers.

Suppose the raw input is:

```json
{
    "title": "Numbers to add",
    "numbers": {
        "val1": 3,
        "val2": 4
    }
}
```

Then, suppose we modify the state definition by adding the following fields:

```json
{
    "inputPath": "$.numbers",
    "result": {
        "answer.$": "$"
    },
    "resultPath": "$.sum"
}
```

In this case, the effective output would be:

```json
{
    "title": "Numbers to add",
    "numbers": {
        "val1": 3,
        "val2": 4
    },
    "sum": {
        "answer": 7
    }
}
```

The interpreter might need to construct multiple levels of JSON object to achieve the desired effect. Suppose the raw input to some state is:

`{ "a": 1 }`

Suppose the effective result is "Hi!", and the value of the `resultPath` field is `$.b.greeting`. Then the output from the state would be:

```json
{
    "a": 1,
    "b": {
        "greeting": "Hi!"
    }
}
```

## Errors

Any state can encounter runtime errors. Errors can arise because of state machine definition issues (e.g. the `resultPath` problem discussed above), state failures (e.g. an exception thrown by a worker call) or because of transient issues, such as network partition events.

When a state reports an error, the default course of action for the interpreter is to fail the whole state machine.

__Error representation__

Errors are identified by case-sensitive strings, called error names.

__Retrying after error__

Some states MAY have a field named `retry`, whose value MUST be an array of objects, called "Retriers" (see below).

Each "Retrier" MUST contain a field named `errorEquals`, which MUST contain a non-empty array of valid error names.

When a state reports an error, the interpreter scans through the "Retriers", and, if the error name appears in the `errorEquals` array, it implements the retry policy described in that "Retrier".

An individual "Retrier" represents a certain number of retries, usually at increasing time intervals.

A "Retrier" MAY contain a field named `interval`, whose value MUST be an ISO-8601 duration string, representing the number of seconds before the first retry attempt (default value: `PT1S`); a field named `maxAttempts` whose value MUST be a non-negative integer, representing the maximum number of retry attempts (default: `3`); and a field named `backoffRate`, a number which is the multiplier that increases the retry interval on each attempt (default: `2.0`). The value of `backoffRate` MUST be greater than or equal to `1.0`. Note that a `maxAttempts` field whose value is `0` is legal, specifying that some error or errors should never be retried.

Here is an example of a "Retrier" which will make 3 retry attempts after waits of 3, 4.5 and 6.75 seconds:

```json
{
    "retry": [
        {
            "errorEquals": [
                "System.Timeout"
            ],
            "interval": "PT3S",
            "maxAttempts": 3,
            "backoffRate": 1.5
        }
    ]
}
```

The reserved error name `*` in a Retrier’s `errorEquals` field is a wildcard and matches any error name. Such a value MUST appear alone in the `errorEquals` array and MUST appear in the last "Retrier" in the `retry` array.

Here is an example of a "Retrier" which will retry any error except for "System.Timeout", using the default retry parameters.

```json
{
    "retry": [
        {
            "errorEquals": [
                "System.Timeout"
            ],
            "maxAttempts": 0
        },
        {
            "errorEquals": [
                "*"
            ]
        }
    ]
}
```

If the error recurs more times than allowed for by the `maxAttempts` field, retries cease and normal error handling resumes.

__Complex retry scenarios__

A Retrier’s parameters apply across all visits to that "Retrier" in the context of a single state execution. This is best illustrated by example; consider the following `Execute` state:

```json
{
    "type": "Execute",
    "routingKey": "IAM.$cbe-version.User.id.GET",
    "parameters": [
        "$.id"
    ],
    "retry": [
        {
            "errorEquals": [
                "ErrorA",
                "ErrorB"
            ],
            "interval": "PT1S",
            "backoffRate": 2,
            "maxAttempts": 2
        },
        {
            "errorEquals": [
                "ErrorC"
            ],
            "interval": "PT5S"
        }
    ],
    "catch": [
        {
            "errorEquals": [
                "*"
            ],
            "next": "Z"
        }
    ]
}
```

Suppose that this state fails four successive times, throwing error names "ErrorA", "ErrorB", "ErrorC", and "ErrorB". The first two errors match the first Retrier and cause waits of one and two seconds. The third error matches the second Retrier and causes a wait of five seconds. The fourth error would match the first Retrier, but its `maxAttempts` of two retries has already been reached, so that Retrier fails, and execution is redirected to the state "Z" via the `catch` field.

Note that all the Retrier parameters reset once the interpreter transitions to another state.

__Fallback states__

Some States MAY have a field named `catch`, whose value MUST be an array of objects called "Catchers". Each Catcher MUST contain a field named `errorEquals`, equivalent to a Retrier's `errorEquals` field, and a field named `next`, specifying the state name to transition to. When a state reports an error, the Retriers have higher precedence than the Catchers. If no Retriers are triggered, the interpreter scans through the Catchers in array order, and when the name of the error appears in the `errorEquals` field, it transitions the machine to the next state, specified by the `next` field.

The reserved error name `*` behaves equivalently to the wildcard in the Retrier. Such a value MUST appear alone in the `errorEquals` array and MUST appear in the last Catcher in the `catch` array.

__Error output__

When a state reports an error, and it matches a Catcher, causing a transition to another state, the state’s raw result is a JSON object, called the error output. The error output MUST have a string-valued field named `error`, containing the error name. It SHOULD also have a string-valued field named `cause`, containing human-readable text about the error.

A Catcher MAY have a `resultPath` field, which works exactly like a state’s top-level `resultPath`, and may be used to inject the error output into the state’s raw input to create the input for the Catcher’s `next` state. The default value, if the `resultPath`
field is not provided, is `$`, meaning that the state's effective output consists entirely of the error output.

A Catcher MAY also have a `result` field, which works exactly like a state's top-level `result`, and may be used to transform the error output into the state's effective result. The default value is also `$`, meaning that the state's effective result is the error output.

Here is an example of a Catcher that will transition to the state named "RecoveryState" when a state throws an unhandled "Error1", and otherwise to the "EndMachine" state, which is presumably terminal.

Also in this example, if the first Catcher matches the error name, the input to "RecoveryState" will be the raw input, with the error output's cause as the value of the top-level "error-info" field. For any other error, the input to "EndMachine" will just be the error output.

```json
{
    "catch": [
        {
            "errorEquals": [
                "Error1"
            ],
            "result.$": "$.cause",
            "resultPath": "$.error-info",
            "next": "RecoveryState"
        },
        {
            "errorEquals": [
                "*"
            ],
            "next": "EndMachine"
        }
    ]
}
```

If the error output is:

```json
{
    "error": "Error1",
    "cause": {
        "message": "Error1 message"
    }
}
```

The effective output is:

```json
{
    "error-info": {
        "message": "Error1 message"
    }
}
```

## State Types

### Table of State Types and Fields

Many fields can appear in more than one state type. The table below summarizes which fields can appear in which states.

|                             | `BusinessRule` | `Choice` | `Email`  | `Execute` | `Fail`   | `Manual` | `Map`    | `Notification` | `Parallel` | `Pass`   | `Rest`   | `Script` | `Sms`    | `StateMachine` | `Succeed` | `Wait`   |
|:----------------------------|:---------------|:---------|:---------|:----------|:---------|:---------|:---------|:---------------|:-----------|:---------|:---------|:---------|----------|:---------------|:----------|:---------|
| `comment`                   | allowed        | allowed  | allowed  | allowed   | allowed  | allowed  | allowed  | allowed        | allowed    | allowed  | allowed  | allowed  | allowed  | allowed        | allowed   | allowed  |
| `inputPath`                 | allowed        | allowed  | allowed  | allowed   |          |          | allowed  | allowed        | allowed    | allowed  | allowed  | allowed  | allowed  | allowed        | allowed   |          |
| `next` or `end`             | required       |          | required | required  |          | required | required | required       | required   | required | required | required | required | required       |           | required |
| `outputPath`                | allowed        |          | allowed  | allowed   |          | allowed  | allowed  |                | allowed    | allowed  | allowed  | allowed  | allowed  | allowed        | allowed   |          |
| `resultPath`                | allowed        |          | allowed  | allowed   |          | allowed  | allowed  |                | allowed    | allowed  | allowed  | allowed  | allowed  | allowed        |           |          |
| `type`                      | required       | required | required | required  | required | required | required | required       | required   | required | required | required | required | required       | required  | required |
|                             |                |          |          |           |          |          |          |                |            |          |          |          |          |                |           |          |
| `allowedContentTypes`       |                |          |          |           |          |          |          |                |            |          | allowed  |          |          |                |           |          |
| `authParams`                |                |          |          |           |          |          |          |                |            |          | allowed  |          |          |                |           |          |
| `authType`                  |                |          |          |           |          |          |          |                |            |          | allowed  |          |          |                |           |          |
| `bcc`*                      |                |          | allowed  |           |          |          |          |                |            |          |          |          |          |                |           |          |
| `body`*                     |                |          |          |           |          |          |          |                |            |          | allowed  |          |          |                |           |          |
| `branches`                  |                |          |          |           |          |          |          |                | required   |          |          |          |          |                |           |          |
| `catch`                     | allowed        |          | allowed  | allowed   |          | allowed  | allowed  |                | allowed    |          | allowed  | allowed  | allowed  | allowed        |           |          |
| `cause`                     |                |          |          |           | required |          |          |                |            |          |          |          |          |                |           |          |
| `cc`*                       |                |          | allowed  |           |          |          |          |                |            |          |          |          |          |                |           |          |
| `choices`                   |                | required |          |           |          |          |          |                |            |          |          |          |          |                |           |          |
| `code`                      |                |          |          |           |          |          |          |                |            |          |          | required |          |                |           |          |
| `context`                   |                |          |          |           |          |          | allowed  |                | allowed    |          |          |          |          |                |           |          |
| `count`*                    |                |          |          | allowed   |          |          |          |                |            |          |          |          |          |                |           |          |
| `default`                   |                | required |          |           |          |          |          |                |            |          |          |          |          |                |           |          |
| `distinct`                  |                |          |          | allowed   |          |          |          |                |            |          |          |          |          |                |           |          |
| `duration`* or `timestamp`* |                |          |          |           |          |          |          |                |            |          |          |          |          |                |           | required |
| `error`                     |                |          |          |           | required |          |          |                |            |          |          |          |          |                |           |          |
| `exchange`                  |                |          |          | allowed   |          |          |          |                |            |          |          |          |          |                |           |          |
| `facts`*                    | allowed        |          |          |           |          |          |          |                |            |          |          |          |          |                |           |          |
| `fetchOptions`              |                |          |          | allowed   |          |          |          |                |            |          |          |          |          |                |           |          |
| `filter`*                   | allowed        |          | allowed  | allowed   |          |          |          |                |            |          |          |          | allowed  | allowed        |           |          |
| `from`*                     |                |          | required |           |          |          |          |                |            |          |          |          | required |                |           |          |
| `headers`                   |                |          |          |           |          |          |          |                |            |          | allowed  |          |          |                |           |          |
| `input`*                    |                |          |          |           |          |          |          |                |            |          |          |          |          | allowed        |           |          |
| `instance`*                 |                |          |          | allowed   |          |          |          |                |            |          |          |          |          |                |           |          |
| `iterator`                  |                |          |          |           |          |          | required |                |            |          |          |          |          |                |           |          |
| `method`                    |                |          |          |           |          |          |          |                |            |          | required |          |          |                |           |          |
| `name`                      |                |          |          |           |          |          |          |                |            |          |          |          |          | allowed        |           |          |
| `notification`              |                |          |          |           |          |          |          | required       |            |          |          |          |          |                |           |          |
| `orderBy`                   | allowed        |          | allowed  | allowed   |          |          |          |                |            |          |          |          | allowed  | allowed        |           |          |
| `parameters`*               |                |          |          | allowed   |          |          |          |                |            |          |          |          |          |                |           |          |
| `priority`                  | allowed        |          | allowed  | allowed   |          | allowed  | allowed  |                | allowed    |          |          |          | allowed  | allowed        |           |          |
| `queryParams`               |                |          |          |           |          |          |          |                |            |          | allowed  |          |          |                |           |          |
| `result`*                   | allowed        |          |          | allowed   |          |          | allowed  |                | allowed    | allowed  | allowed  |          |          | allowed        |           |          |
| `retry`                     | allowed        |          | allowed  | allowed   |          | allowed  | allowed  |                | allowed    |          | allowed  |          | allowed  | allowed        |           |          |
| `routingKey`*               |                |          |          | required  |          |          |          |                |            |          |          |          |          |                |           |          |
| `select`                    |                |          |          | allowed   |          |          |          |                |            |          |          |          |          |                |           |          |
| `skip`*                     | allowed        |          | allowed  | allowed   |          |          |          |                |            |          |          |          | allowed  | allowed        |           |          |
| `template`*                 |                |          | allowed  |           |          |          |          |                |            |          |          |          | allowed  |                |           |          |
| `templateParameters`*       |                |          | allowed  |           |          |          |          |                |            |          |          |          | allowed  |                |           |          |
| `timeout`                   | allowed        | allowed  | allowed  | allowed   |          |          | allowed  | allowed        | allowed    |          | allowed  |          | allowed  |                |           |          |
| `to`*                       |                |          | required |           |          |          |          |                |            |          |          |          | required |                |           |          |
| `top`*                      | allowed        |          | allowed  | allowed   |          |          |          |                |            |          |          |          | allowed  | allowed        |           |          |
| `url`*                      |                |          |          |           |          |          |          |                |            |          | required |          |          |                |           |          |
| `useInstanceReferences`     |                |          |          |           |          |          |          |                |            |          | allowed  |          |          |                |           |          |

Notes:

`*`: Field supports JsonPath expression, must be written as `"<key>.$": <JsonPath expression>` (e.g.: `"routingKey.$": "$.value"`).

### BusinessRule

Executes the business rules (RuleSets) selected by the filter criteria with the state's effective input (input facts), or the specified `facts`.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* outputPath: The expression to apply to the state's output after the application of `resultPath` to produce the effective output.
* resultPath: The reference path that specifies the raw input's combination with or replacement by the state's effective result.
* type (String): The name of the current state's type (`BusinessRule` in this case).
* catch (Object Array): The array of Catchers for the current state.
* facts (Object Array): The facts to process in the RuleSets, defaults to effective input if omitted.
* filter (String): The CQL filter clause, used to find the RuleSets to execute.
* orderBy (String): The CQL order by clause, used to find the RuleSets to execute.
* priority (String): The message priority ('lowest', 'low', 'medium', 'high', 'highest'), defaults to 'low' if omitted.
* result (JsonValue): The state's effective result.
* retry (Object Array): The array of Retriers for the current state.
* skip (Integer): The CQL skip clause, used to find the RuleSets to execute.
* timeout (String): The time to wait for the operation to complete, ISO-8601 Duration string (e.g. `PT10S`).
* top (Integer): The CQL top clause, used to find the RuleSets to execute.

__Raw Result__

`JsonObject` instance on success, syntax:

```json
{
    "facts": [
        {
            "$class": "A"
        }
    ]
}
```

__Errors__

* System.Timeout: When operation times out
* System.RPC.XXX: When an error occurs processing the request
  * `System.RPC.503` is returned by the RuleSet execution service when the rule is being deployed. 

__Example:__

```json
{
    "type": "BusinessRule",
    "timeout": "PT60S",
    "priority": "high",
    "filter": "name eq 'My RuleSet' and version eq 'v1'",
    "facts.$": "$.data",
    "next": "NextState"
}
```

### Choice

A Choice state adds branching logic to a state machine.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* type (String): The name of the current state's type (`Choice` in this case).
* choices (Array of Choice): The array of choice rules (see below for details).
* default (String): The name of the state to transition to if no condition in `choices` is met.
* timeout (String): The time to wait for the operation to complete, ISO-8601 Duration string.

Choice:

* condition (String): The JavaScript boolean expression to evaluate. The following global variables are available to the script:
    * context (Object): The state machine context object.
    * input (any): The state's effective input.
* next (String): The name of the state to transition if the condition evaluates to `true`.

__Errors__

* System.Timeout: When operation times out (execution of the choice conditions take too much time).
* System.Script.SyntaxError: When a syntax error is detected in one of the conditions.
* System.Script.Error: When a runtime error occurs at the time of evaluating a choice condition.

__Example:__

```json
{
    "type": "Choice",
    "timeout": "PT10S",
    "choices": [
        {
            "condition": "input.var1 > 6",
            "next": "state-1"
        },
        {
            "condition": "input.var1 > 2",
            "next": "state-2"
        }
    ],
    "default": "state-3"
}
```

### Email

Sends an email from the `from` address to the `to` address, optionally with the given `template` (one).

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* outputPath: The expression to apply to the state's output after the application of `resultPath` to produce the effective output.
* resultPath: The reference path that specifies the raw input's combination with or replacement by the state's effective result.
* type (String): The name of the current state's type (`Email` in this case).
* bcc (Array): Email address(es) to bcc.
* catch (Object Array): The array of Catchers for the current state.
* cc (Array): Email address(es) to cc.
* filter (String): The CQL filter clause, used to find the EmailTemplate to execute.
* from (String): The sending address of the email.
* orderBy (String): The CQL order by clause, used to find the EmailTemplate to execute.
* priority (String): The message priority ('lowest', 'low', 'medium', 'high', 'highest'), defaults to 'low' if omitted.
* retry (Object Array): The array of Retriers for the current state.
* skip (Integer): The CQL skip clause, used to find the EmailTemplate to execute.
* template (Object): The EmailTemplate to use if defining one on the fly
  (see [EmailTemplate](https://documentation.connexbe.com/docs/modules/cbe-common/entities/#emailtemplate) entity definition in the Common Module).
* templateParameters (Object): The parameters for the defined EmailTemplate in `template`.
* timeout (String): The time to wait for the operation to complete, ISO-8601 Duration string (e.g. `PT10S`).
* to (Array): The destination address(es) of the email.
* top (Integer): The CQL top clause, used to find the EmailTemplate to execute.

__Raw Result__

`null` value on success.

__Errors__

* System.Timeout: When operation times out
* System.RPC.XXX: When an error occurs processing the request

__Example:__

```json
{
    "type": "Email",
    "from": "from@a.com",
    "to": [
        "to@a.com"
    ],
    "filter": "name eq 'Template 1'",
    "end": true
}
```

### Execute

Executes a worker operation, invoking the endpoint specified by the `routingKey` field.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* outputPath: The expression to apply to the state's output after the application of `resultPath` to produce the effective output.
* resultPath: The reference path that specifies the raw input's combination with or replacement by the state's effective result.
* type (String): The name of the current state's type (`Execute` in this case).
* catch (Object Array): The array of Catchers for the current state.
* count (Boolean): Whether to retrieve the total number of records, omitting the filter criteria, or not.
* distinct (Boolean): The CQL distinct clause.
* fetchOptions (String): The comma separated list of fields to fetch as part of the result.
* filter (String): The CQL filter clause.
* instance (Object): The request body, defaults to effective input if omitted.
* orderBy (String): The CQL order by clause.
* parameters (String Array): The `routingKey` parameters.
* priority (String): The message priority ('lowest', 'low', 'medium', 'high', 'highest'), defaults to 'low' if omitted.
* result (JsonValue): The state's effective result.
* retry (Object Array): The array of Retriers for the current state.
* exchange (String): The CBE endpoint AMQP exchange, defaults to `amq.topic` if not omitted.
* routingKey (String): The CBE endpoint address to invoke.
* select (String): The CQL select clause.
* skip (Integer): The CQL skip clause.
* timeout (String): The time to wait for the operation to complete, ISO-8601 Duration string.
* top (Integer): The CQL top clause.

__Raw Result__

Return value of the worker operation.

__Errors__

* System.Timeout: When operation times out
* System.RPC.XXX: When an error occurs processing the request

__Example:__

```json
{
    "type": "Execute",
    "routingKey": "IAM.$cbe-version.Entity.id.PUT",
    "priority": "low",
    "parameters": [
        "$.id"
    ],
    "instance": {
        "$class": "Entity1",
        "id.$": "$.id",
        "name.$": "$.name"
    },
    "next": "NextState"
}
```

### Fail

Fails the state machine with the given `cause` and `error`.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* type (String): The name of the current state's type (`Fail` in this case).
* cause (String): Human-readable text about the error.
* error (String): The error name.

__Raw Result__

The error output.

__Example:__

```json
{
    "type": "Fail",
    "cause": "Missing required parameter.",
    "error": "Error1"
}
```

### Manual

Suspends state machine, awaiting an external call to resume.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* outputPath: The expression to apply to the state's output after the application of `resultPath` to produce the effective output.
* resultPath: The reference path that specifies the raw input's combination with or replacement by the state's effective result.
* type (String): The name of the current state's type (`Manual` in this case).
* catch (Object Array): The array of Catchers for the current state.
* priority (String): The message priority ('lowest', 'low', 'medium', 'high', 'highest'), defaults to 'low' if omitted.
* retry (Object Array): The array of Retriers for the current state.

__Raw Result__

Result of external call.

__Example:__

```json
{
    "type": "Manual",
    "end": true
}
```

### Map

Executes a state machine for each item in the input received by the state.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* outputPath: The expression to apply to the state's output after the application of `resultPath` to produce the effective output.
* resultPath: The reference path that specifies the raw input's combination with or replacement by the state's effective result.
* type (String): The name of the current state's type (`Map` in this case).
* catch (Object Array): The array of Catchers for the current state.
* context (Object): Initial context of child state machine.
* iterator (Json Object): Definition of state machine to be executed for each input.
* priority (String): The message priority ('lowest', 'low', 'medium', 'high', 'highest'), defaults to 'low' if omitted.
* result (JsonValue): The state's effective result.
* retry (Object Array): The array of Retriers for the current state.
* timeout (String): The time to wait for the child state machines to complete, ISO-8601 Duration string.

__Raw Result__

`Array` with results of the state machine execution for each input item:

```json
[
    {
        "a": 1
    },
    {
        "a": 2
    },
    {
        "a": 3
    }
]
```

__Errors__

* System.Timeout: When operation times out
* Any error returned by a child state machine execution.

__Example:__

```json
{
    "type": "Map",
    "iterator": {
        "startAt": "start",
        "states": {
            "start": {
                "type": "Pass",
                "result": {
                    "a.$": "$.id"
                },
                "end": true
            }
        }
    },
    "end": true
}
```

### Notification

Suspends state machine, awaiting a notification to resume.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* type (String): The name of the current state's type (`Notification` in this case).
* catch (Object Array): The array of Catchers for the current state.
* notification (Json Object): The information for the notification that the state will resume in response to, containing the `entity`, `operation`, and, optionally, the `identifier` of the instance being operated on.
* retry (Object Array): The array of Retriers for the current state.
* timeout (String): The time to wait for the notification to arrive, ISO-8601 Duration string.

__Errors__

* System.Timeout: When operation times out

__Example:__

```json
{
    "type": "Notification",
    "notification": {
        "entity": "Test",
        "operation": "insert"
    },
    "end": true
}
```

### Parallel

Executes each of the state machines for the given input.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* outputPath: The expression to apply to the state's output after the application of `resultPath` to produce the effective output.
* resultPath: The reference path that specifies the raw input's combination with or replacement by the state's effective result.
* type (String): The name of the current state's type (`Parallel` in this case).
* branches (Object Array): The array of state machines to be executed in parallel.
* catch (Object Array): The array of Catchers for the current state.
* context (Object): Initial context of child state machine.
* priority (String): The message priority ('lowest', 'low', 'medium', 'high', 'highest'), defaults to 'low' if omitted.
* result (JsonValue): The state's effective result.
* retry (Object Array): The array of Retriers for the current state.
* timeout (String): The time to wait for the child state machines to complete, ISO-8601 Duration string.

__Raw Result__

`Array` with results of each state machine:

```json
[
    {
        "x": 1
    },
    {
        "y": 2
    }
]
```

__Errors__

* System.Timeout: When operation times out
* Any error returned by a state machine execution.

__Example:__

```json
{
    "type": "Parallel",
    "branches": [
        {
            "startAt": "a",
            "states": {
                "a": {
                    "type": "Pass",
                    "result": {
                        "x": 1
                    },
                    "end": true
                }
            }
        },
        {
            "startAt": "b",
            "states": {
                "b": {
                    "type": "Pass",
                    "result": {
                        "y": 2
                    },
                    "end": true
                }
            }
        }
    ],
    "end": true
}
```

### Pass

Passes `result` to the next step.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* outputPath: The expression to apply to the state's output after the application of `resultPath` to produce the effective output.
* resultPath: The reference path that specifies the raw input's combination with or replacement by the state's effective result.
* type (String): The name of the current state's type (`Pass` in this case).
* result (JsonValue): The state's effective result.

__Raw Result__

The state's effective input.

```json
"Hello World"
```

__Example:__

```json
{
    "type": "Pass",
    "result": "Hello World",
    "end": true
}
```

### Rest

Makes an HTTP REST call to an external API using the given `url` and `method`.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* outputPath: The expression to apply to the state's output after the application of `resultPath` to produce the effective output.
* resultPath: The reference path that specifies the raw input's combination with or replacement by the state's effective result.
* type (String): The name of the current state's type (`Rest` in this case).
* allowedContentTypes (JsonArray): The allowed content type header values.
* authParams (JsonObject): The authentication parameters to pass in to the HTTP request, depending on the authentication type (`authType`).
* authType (String): The type of authentication protocol to use. Supported types include: `None`, `Basic Auth`, `API Key`, `Bearer Token`, `AWS Signature`, `AWS Cognito User` and `OAuth2`.
* body (JsonValue): The body of the HTTP request.
* catch (Object Array): The array of Catchers for the current state.
* headers (JsonObject): The headers of the HTTP request.
* method (String): The HTTP method to use. Supported methods include: `GET`, `POST`, `PUT`, and `DELETE`.
* queryParams (JsonObject): The query string parameters of the HTTP request.
* result (JsonValue): The state's effective result.
* retry (Object Array): The array of Retriers for the current state.
* timeout (String): The time to wait for the operation to complete, ISO-8601 Duration string (e.g. `PT10S`).
* url (String): The url to send the HTTP request to.
* useInstanceReferences (Boolean): Whether to use instance references for the JSON `body` of the request.

__Requirements__

There are different requirements for `authParams` depending on the `authType`:

* `None`: No `authParams` required.
* `Basic Auth`: Requires `secret` field. e.g.:

```json
{
    "authParams": {
        "secret": "My Secret"
    }
}
```

`My Secret` Value:

```json
{
    "username": "user1",
    "password": "password1"
}
```

* `API Key`: Requires `key` (name of key depending on service) and `secret` with the actual API Key. Optionally, the
  `addTo` field specifies where to add the API key (`headers` by default or `query params`). e.g.:

```json
{
    "authParams": {
        "key": "my-header",
        "secret": "My Secret",
        "addTo": "headers"
    }
}
```

`My Secret` Value:

```json
"My API Key"
```

* `Bearer Token`: Requires `secret` with the actual Token. e.g.:

```json
{
    "authParams": {
        "secret": "My Secret"
    }
}
```

`My Secret` Value:

```json
"My Bearer Token"
```

* `AWS Signature`: Requires `secret` the AWS credentials. Optionally, the `regionName` (uses environment variable `AWS_REGION` by default) and `serviceName` (`execute-api` by default). e.g.:

```json
{
    "authParams": {
        "secret": "My Secret",
        "regionName": "us-east-1",
        "serviceName": "s3"
    }
}
```

`My Secret` Value:

```json
{
    "accessKeyId": "my access key id",
    "secretAccessKey": "my secret access key",
    "sessionToken": "optional session token"
}
```

* `AWS Cognito User`: Requires `applicationSecret` the OAUTH2 application requesting the credentials, `userSecret` with the Cognito user credentials, `cognitoIdentityPoolId` the AWS Cognito Identity Pool identifier and `cognitoUserPoolId` the AWS Cognito User Pool identifier. Optionally, the `authenticationFlow` specifying the Cognito Flow to use (USER_PASSWORD_AUTH or USER_SRP_AUTH, defaults to USER_SRP_AUTH), the `regionName` (uses environment variable `AWS_REGION` by default) and `serviceName` (`execute-api` by default). e.g.:

```json
{
    "authParams": {
        "applicationSecret": "My Application Secret",
        "userSecret": "My User Secret",
        "authenticationFlow": "USER_SRP_AUTH",
        "cognitoIdentityPoolId": "us-east-1:identity-pool-identifier",
        "cognitoUserPoolId": "us-east-1:user-pool-identifier",
        "regionName": "us-east-1",
        "serviceName": "s3"
    }
}
```

`My Application Secret` Value:

```json
{
    "clientId": "my application clientId",
    "clientSecret": "optional application clientSecret"
}
```

`My User Secret` Value:

```json
{
    "username": "user1",
    "password": "password1"
}
```

The following `context` values are defined at the time of evaluating JsonPath expressions:

`idToken`: the AWS Cognito user IdToken.
`accessToken`: the AWS Cognito user AccessToken.
`clientId`: the AWS Cognito application ClientId.

* `OAuth2`: Requires `secret` and `tokenEndpoint` field values. e.g.:

```json
{
    "authParams": {
        "secret": "My Secret",
        "tokenEndpoint": "https://my-identity-provider.com/token"
    }
}
```

`My Secret` Value (Client Credentials Grant):

```json
{
    "grant_type": "client_credentials",
    "client_id": "my client id",
    "client_secret": "my client secret",
    "scope": "my scope"
}
```

The following `context` values are defined at the time of evaluating JsonPath expressions:

`accessToken`: the OAuth2 access token.

__Raw Result__

The response of the REST call.

__Errors__

* System.Timeout: When operation times out
* System.RPC.XXX: When an error occurs processing the request
* System.InvalidResponse: When the response from the REST call is invalid

__Example:__

```json
{
    "type": "Rest",
    "authType": "AWS Signature",
    "authParams": {
        "secret": "My Secret",
        "regionName": "us-east-1",
        "serviceName": "execute-api"
    },
    "body": {
        "$class": "Test",
        "name": "Entity created through REST state"
    },
    "headers": {
        "X-Tenant-Id": "1",
        "Content-Type": "application/json"
    },
    "url": "https://api.dev.connexbe.com/test/v6/test",
    "method": "POST",
    "end": true
}
```

### Script

Executes JavaScript code and returns the result.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* outputPath: The expression to apply to the state's output after the application of `resultPath` to produce the effective output.
* resultPath: The reference path that specifies the raw input's combination with or replacement by the state's effective result.
* type (String): The name of the current state's type (`Script` in this case).
* catch (Object Array): The array of Catchers for the current state.
* code (String): The JavaScript code executed by the state. The following global variables are available to the script:
    * context (Object): The state machine context object.
    * input (any): The state's effective input.
    * result (any): The state's raw result.
* timeout (String): The time to wait for the operation to complete, ISO-8601 Duration string.

__Raw Result__

Result of the JavaScript execution.

__Errors__

* System.Timeout: When operation times out
* System.Script.SyntaxError: When a syntax error is detected in one of the conditions.
* System.Script.Error: When a runtime error occurs at the time of evaluating a choice condition.

__Example:__

```json
{
    "type": "Script",
    "timeout": "PT10S",
    "code": "result = 10;",
    "next": "NextState"
}
```

### Sms

Sends an SMS from the `from` phone number to the `to` phone number, optionally with the given `template` (one).

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* outputPath: The expression to apply to the state's output after the application of `resultPath` to produce the effective output.
* resultPath: The reference path that specifies the raw input's combination with or replacement by the state's effective result.
* type (String): The name of the current state's type (`Sms` in this case).
* catch (Object Array): The array of Catchers for the current state.
* filter (String): The CQL filter clause, used to find the SmsTemplate to execute.
* from (String): The sending number of the SMS.
* orderBy (String): The CQL order by clause, used to find the SmsTemplate to execute.
* priority (String): The message priority ('lowest', 'low', 'medium', 'high', 'highest'), defaults to 'low' if omitted.
* retry (Object Array): The array of Retriers for the current state.
* skip (Integer): The CQL skip clause, used to find the SmsTemplate to execute.
* template (Object): The SmsTemplate to use if defining one on the fly
  (see [SmsTemplate](https://documentation.connexbe.com/docs/modules/cbe-common/entities/#smstemplate) entity definition in the Common Module).
* templateParameters (Object): The parameters for the defined SmsTemplate in `template`.
* timeout (String): The time to wait for the operation to complete, ISO-8601 Duration string (e.g. `PT10S`).
* to (Array): The destination number of the SMS.
* top (Integer): The CQL top clause, used to find the SmsTemplate to execute.

__Raw Result__

`null` value on success.

__Errors__

* System.Timeout: When operation times out
* System.RPC.XXX: When an error occurs processing the request

__Example:__

```json
{
    "type": "Sms",
    "from": "+11234567890",
    "to": [
        "+10987654321"
    ],
    "filter": "name eq 'Template 1'",
    "end": true
}
```

### StateMachine

Executes a state machine, optionally with the given `definition`.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* outputPath: The expression to apply to the state's output after the application of `resultPath` to produce the effective output.
* resultPath: The reference path that specifies the raw input's combination with or replacement by the state's effective result.
* type (String): The name of the current state's type (`StateMachine` in this case).
* catch (Object Array): The array of Catchers for the current state.
* filter (String): The CQL filter clause, used to find the StateMachine to execute.
* input (JsonValue): The StateMachine input.
* name (String): The StateMachine name.
* orderBy (String): The CQL order by clause, used to find the StateMachine to execute.
* priority (String): The message priority ('lowest', 'low', 'medium', 'high', 'highest'), defaults to 'low' if omitted.
* result (JsonValue): The state's effective result.
* retry (Object Array): The array of Retriers for the current state.
* skip (Integer): The CQL skip clause, used to find the StateMachine to execute.
* top (Integer): The CQL top clause, used to find the StateMachine to execute.

__Raw Result__

The result of the state machine execution.

__Errors__

* System.RPC.XXX: When an error occurs processing the request
* Any error returned by a child state machine execution.

__Example:__

```json
{
    "type": "StateMachine",
    "input": "Test input",
    "filter": "name eq 'State Machine 1'",
    "end": true
}
```

### Succeed

Terminal state indicating the successful completion of the state machine.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* outputPath: The expression to apply to the state's output to produce the effective output of the state machine.
* type (String): The name of the current state's type (`Succeed` in this case).

__Raw Result__

The state's effective input.

__Example:__

```json
{
    "type": "Succeed"
}
```

### Wait

Causes the interpreter to delay the machine for a specified duration or until a certain time.

__Supported fields__

* comment (String): The human-readable comment or description of the state.
* inputPath (String): The expression to apply to the state's raw input to obtain the effective input.
* next (String): The name (case-sensitive) of the next state the interpreter transitions to after executing the current state.
* end (Boolean): Whether the current state is terminal or not.
* type (String): The name of the current state's type (`Wait` in this case).
* duration (String): The time to wait for the state machine to resume (ISO-8601 Duration string).
* timestamp (String): The ISO-8601 datetime when the state machine should resume.

One of `duration` or `timestamp` is required.

__Example:__

Using `duration`:

```json
{
    "type": "Wait",
    "duration": "PT60S",
    "next": "NextState"
}
```

Using `timestamp`:

```json
{
    "type": "Wait",
    "timestamp": "2021-03-04T17:31:00+05:00",
    "next": "NextState"
}
```

## Functions

Functions allow for extra processing of JsonPath expressions. Similar to JsonPath fields, they require the format `"<key>.$": "Fn.<function>(...)"`.

Note: Arguments denoted by `expressionX` MUST be JsonPath expressions.

### Fn.Array()

__Syntax__

`Fn.Array(item1, item2, ..., itemN)`

__Returns__

A JSON array containing the values of the arguments in the order provided. The arguments can be JsonPath expressions or JSON values.

__Example:__

Given the effective input:

```json
{
    "id": 20
}
```

And the template expression:

```json
{
    "array.$": "Fn.Array(10, \"value\", null, {}, [], true, false, $.id)"
}
```

Result after evaluation:

```json
{
    "array": [
        10,
        "value",
        null,
        {},
        [],
        true,
        false,
        20
    ]
}
```

### Fn.Format()

__Syntax__

`Fn.Format("double quoted template string", expression1, expression2, ..., expressionN)`

__Returns__

The formatted text replacing "{}" with the corresponding JsonPath expression value.

__Example:__

Given the effective input:

```json
{
    "id": 10
}
```

And the template expression:

```json
{
    "filter.$": "Fn.Format(\"id eq '{}'\", $.id)"
}
```

Result after evaluation:

```json
{
    "filter": "id eq '10'"
}
```

### Fn.Join()

__Syntax__

`Fn.Join(expression, separator)`

Or

`Fn.Join(expression, separator, quote)`

__Returns__

The result of evaluating `expression` joined by the `separator` string.

__Example 1:__

Given the effective input:

```json
{
    "array": [
        "a",
        1,
        true,
        false,
        null
    ]
}
```

And the template expression:

```json
{
    "text.$": "Fn.Join($.array, \", \")"
}
```

Result after evaluation:

```json
{
    "text": "\"a\", 1, true, false, null"
}
```
__Example 2:__

Given the effective input:

```json
{
    "array": [
        "a",
        1,
        true,
        false,
        null
    ]
}
```

And the template expression:

```json
{
    "text.$": "Fn.Join($.array, \", \", \"'\")"
}
```

Result after evaluation:

```json
{
    "text": "'a', 1, true, false, null"
}
```

### Fn.Nano()

__Syntax__

`Fn.Nano(length)`

__Returns__

A Nano id value of the specified length.

__Example:__

Given the template expression:

```json
{
    "identifier.$": "Fn.Nano(8)"
}
```

Result after evaluation:

```json
{
    "identifier": "RjxCKgJh"
}
```

### Fn.Now()

__Syntax__

`Fn.Now()`

__Returns__

The ISO-8601 formatted current datetime.

__Example:__

Given the template expression:

```json
{
    "value.$": "Fn.Now()"
}
```

Result after evaluation:

```json
{
    "value": "2020-01-31T12:00:00.000Z"
}
```

### Fn.Parse()

__Syntax__

`Fn.Parse(expression)`

__Returns__

The JSON value represented by the JSON string identified by the JsonPath expression.

__Example:__

Given the effective input:

```json
{
    "text": "{ \"$class\": \"A\", \"id\": \"10\"}"
}
```

And the template expression:

```json
{
    "instance.$": "Fn.Parse($.text)"
}
```

Result after evaluation:

```json
{
    "instance": {
        "$class": "A",
        "id": "10"
    }
}
```

### Fn.Put()

__Syntax__

`Fn.Put(expression1, expression2, key1, value1, ..., keyN, valueN)`

__Returns__

The result of evaluating `expression2` after each key-value pair is `put` into the object evaluated at `expression1`.

OR

__Syntax__

`Fn.Put(expression1, expression2, object)`

__Returns__

The result of evaluating `expression2` after each entry in `object` is `put` into the object evaluated at `expression1`.

__Additional Notes__

* If `expression1` does not evaluate to an object, the value at that location will be overridden by an empty object, into which the new entries will be `put`.
* All non-expression arguments can be JsonPath expressions or explicit values.
* Each key MUST evaluate to a string.

__Example 1:__

Given the effective input:

```json
{
    "obj1": {
        "a": 1,
        "b": 2
    },
    "obj2": {
        "b": 3,
        "c": 3
    }
}
```

And the template expression:

```json
{
    "instance.$": "Fn.Put($.obj1, $.obj1, $.obj2)"
}
```

Result after evaluation:

```json
{
    "instance": {
        "a": 1,
        "b": 3,
        "c": 3
    }
}
```

__Example 2:__

Given the effective input:

```json
{
    "obj1": {
        "a": 1,
        "b": 2
    },
    "key1": "b",
    "value1": 3,
    "key2": "c",
    "value2": 3
}
```

And the template expression:

```json
{
    "instance.$": "Fn.Put($.obj1, $.obj1, $.key1, $.value1, $.key2, $.value2, \"d\", 4)"
}
```

Result after evaluation:

```json
{
    "instance": {
        "a": 1,
        "b": 3,
        "c": 3,
        "d": 4
    }
}
```

__Example 3:__

Given the raw result:

```json
{
    "id": "1",
    "$class": "User",
    "name": "John"
}
```

And the template expression:

```json
{
    "result.$": "Fn.Put($.status, $, \"value\", \"Active\", \"description\", \"Active status\")"
}
```

Result after evaluation:

```json
{
    "id": "1",
    "$class": "User",
    "name": "John",
    "status": {
        "value": "Active",
        "description": "Active status"
    }
}
```

### Fn.Today()

__Syntax__

`Fn.Today()`

__Returns__

The ISO-8601 formatted current date.

__Example:__

Given the template expression:

```json
{
    "value.$": "Fn.Today()"
}
```

Result after evaluation:

```json
{
    "value": "2020-01-31"
}
```

### Fn.ToJson()

__Syntax__

`Fn.ToJson(expression)`

__Returns__

The JSON string representing the JSON value identified by the JsonPath expression.

__Example:__

Given the effective input:

```json
{
    "instance": {
        "$class": "A",
        "id": "10"
    }
}
```

And the template expression:

```json
{
    "text.$": "Fn.ToJson($.instance)"
}
```

Result after evaluation:

```json
{
    "text": "{ \"$class\": \"A\", \"id\": \"10\"}"
}
```

### Fn.UUID()

__Syntax__

`Fn.UUID()`

__Returns__

A new UUID string value.

__Example:__

Given the template expression:

```json
{
    "identifier.$": "Fn.UUID()"
}
```

Result after evaluation:

```json
{
    "identifier": "a0e33abc-b4b8-45a9-93ad-df93d7dbc6cc"
}
```
