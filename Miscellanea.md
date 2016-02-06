This page contains random notes that have yet to be formally structured into the repository.

## Goals

1. The language should be as intuitive as possible.
2. The language should cover as large a feature set as possible while
maintaining intuitiveness.

## Implementation Guidelines

1. Implementations for languages should have repositories named "universql-<language>".
For example, "universql-ruby" or "universql-js".  
2. The package name for the core implementation in each language should be
"universql". This allows commands like `npm install universql` or `gem install universql`.  
3.


Questions: ":", "=", "<-", "<<", ":=", "=="
1. For filters, "=" because makes more sense with inequality operators
2. For options?
3. For assignment in fields? : or = here?
   : because we want to reserve = for testing equality (what if we use "==")
   = because we want : for ternary if, or creation of objects

I like ":" to indicate rename, consistent with object notation

? IS EXPLAIN OR INFO ABOUT A TABLE

$all needs strict equals ==

I prefer the standard equals with | notation. We need to allow "," so that
templated arrays can be inserted
Exact arrays could use == and !==
[Peter|John]
(Peter|John)
:=
~=
<
$in

count(users)

tables(JOINS){FIELDS}[OPTIONS]?FILTERS

We should allow for functional shorthand
More than one way of doing things!