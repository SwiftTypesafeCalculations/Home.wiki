# Compile-time parameters

* Proposal: [SE-NNNN](https://github.com/apple/swift-evolution/blob/master/proposals/NNNN-name.md)
* Author(s): [Swift Developer](https://github.com/swiftdev)
* Status: **Awaiting review**
* Review manager: TBD

## Introduction

Generics are often described as "simplified templates":
They are not as powerful, but therefore also not as complicated and possibly dangerous.
The feature illustrated here should not only make Swift more powerful, but also safer by adding basic datatypes like fixed-size arrays.

## Motivation

Right now, we can have something like
`let m = Matrix(rows: 3, columns: 4)`
easily.
There's just the problem that the compiler cannot deduce which matrices are "compatible", as there is only one Matrix-type.
If we had a way to tell the compiler that "rows" and "columns" have an effect on the type, errors due to dimension mismatches could be eliminated (vector math, but also the `zip`-function would benefit from this).

Additionally, the proposal would make it possible to create unit systems, so that calculations are checked for matching quantities (so you cannot add a force to a velocity without causing an error).

## Proposed solution

The basic idea is quite simple:
We just need a way to tell the compile that there are some parameters that have impact on their type.
On possible syntax would be
```
struct Matrix<T: FloatLiteralConvertible, let rows: UInt, let columns: UInt> {
...
}
```
## Detailed design

I think its easy to grasp with the example:
In addition to type parameters, we introduce constants that are defined in a similar way:

`let ` [identifier]`:` [type]

Although integer-type parameters are most likely the only ones with a broad use case, any type implementing one of the `...LiteralCovertible` protocols could be used; maybe enums could make sense as well.

Unlike templates, compile-time parameters (as the name already suggests) could live inside libs, without disclosing details about their implementation.

## Impact on existing code

None, it's a new feature that does not affect existing code; but it might be a good idea to change the generics syntax as well:

`struct Array<type T>...`


## Alternatives considered

#### Marked parameters

It would be possible to keep the parameters in the initializer (or function) and mark them with a keyword:
`init(static dimensions: Int) {...`

#### Different kind of braces

Instead of grouping value parameters with type parameters, they could be separated:
`class Test[Size: Int]<T>`

#### Macros and preprocessors

It is possible to generate distinct types using macros - but as there is no build-in support for those, this is quite cumbersome.