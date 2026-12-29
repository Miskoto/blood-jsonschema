# blood-jsonschema

**English** · [Русский](README.ru.md)

A [JSON Schema](https://json-schema.org/) draft 2020-12 validator for [Blood](https://github.com/anomalyco/blood). It checks `std.json.Value` documents against a schema compiled once, and reports each violation with where it is in the data and which keyword refused it. Pure Blood, no FFI, no `unsafe`, no capabilities (`caps: []`).

It fills the gap Blood's own packages leave: `pkg/mcp` checks only a schema's `"type": "object"`, and `pkg/http` writes OpenAPI 3.1 documents whose schemas are draft 2020-12 but checks nothing against them.

> **Status: 0.1.** It passes the official [JSON-Schema-Test-Suite](https://github.com/json-schema-org/JSON-Schema-Test-Suite) for draft 2020-12: 2425 tests pass, 0 fail. Three optional tests are known gaps (see [Conformance](#conformance)).

## Install

```blood
Package {
    name: "app"
    deps: [
        Dep { name: "jsonschema", source: .Git { url: "https://github.com/Miskoto/blood-jsonschema.git", tag: "v0.1.0", path: "jsonschema" }, caps: [] }
    ]
}
```

Then run `blood pkg lock`. The only dependency is Blood's own `regex` package.

## Validate

```blood
namespace app

pub fn main() fails { jsonschema.Error } {
    provide { std.sys.Host } {
        let schema = jsonschema.compile_text(r#"{
            "type": "object",
            "properties": {
                "name": { "type": "string", "minLength": 1 },
                "age":  { "type": "integer", "minimum": 0 }
            },
            "required": ["name"],
            "additionalProperties": false
        }"#)?

        let report = schema.validate_text(r#"{ "age": -1, "admin": true }"#)?
        if !report.valid {
            for v in report.errors { std.sys.Stdio.eprintln("${v}") }
        }
    }
}
```

prints

```
(root): missing property `name` [#/required]
/age: -1 is less than the minimum [#/properties/age/minimum]
/admin: property `admin` is not allowed [#/additionalProperties]
```

Each `Violation` has `instance` (a JSON Pointer into the data), `keyword` (the schema location of the keyword that refused it) and `message`.

## API

| | |
|---|---|
| `compile(schema: std.json.Value) -> Schema` | Compiles with default `Options`. Every `$ref` is resolved now, so a schema that compiles cannot fail later on a missing reference. |
| `compile_text(schema: str) -> Schema` | The same, from JSON text. |
| `compile_with(schema, documents: Vec<(str, std.json.Value)>, options: Options) -> Schema` | `documents` are other schemas a `$ref` may point to, each under its absolute URI, as if fetched from there. A document is compiled only when something refers to it. |
| `Schema.validate(v) -> Report` | `valid`, up to `max_errors` violations, and `truncated` when more were found. |
| `Schema.is_valid(v) -> bool` | Stops at the first failure. |
| `Schema.validate_text(text: str) -> Report` | Parses, then validates. |
| `parse_json(text: str) -> std.json.Value` | JSON text, refusing an object that repeats a key anywhere (see below). |
| `json_equal(a, b) -> bool` | JSON Schema's equality: `1` equals `1.0`, member order does not matter. |

Compilation fails with `jsonschema.Error { kind, at, detail }`, where `kind` is one of:

- `InvalidSchema`: not valid 2020-12, for example `"type": "strin"`, `"minimum": "1"` or `"required": ["a", "a"]`.
- `UnresolvedRef`: a reference to nothing in the schema or `documents`.
- `UnsupportedPattern`: a regex the linear-time engine cannot run (lookaround, backreferences).
- `Unsupported`: an unknown `$schema`, or a metaschema that requires a vocabulary this library lacks.
- `TooLarge`: over a limit.
- `InvalidJson`: not JSON text, or a repeated key.

### Options

| Field | Default | |
|---|---|---|
| `max_depth` | `128` | Deepest nesting of subschemas evaluated at once. Each `$ref` hop counts. |
| `max_steps` | `1000000` | Most subschema evaluations for one instance. |
| `max_errors` | `32` | Most violations kept in a report. |
| `assert_formats` | `false` | Check `format`. Draft 2020-12 makes it an annotation unless asked. |

## Safe by default

The validator is built to check data from people and programs you do not trust:

- **Nothing is fetched.** A `$ref` resolves only inside the schema or to a document you passed in. An unresolved reference is a compile error, not a network request.
- **Every run is bounded.** Hitting `max_depth` or `max_steps` makes the instance *invalid*, with a violation that says which limit stopped it. That covers schemas that recurse on themselves and schemas that branch exponentially. Comparisons for `enum`, `const` and `uniqueItems` stop at 256 levels of nesting and also fail closed.
- **Patterns run in linear time.** `pattern` and `patternProperties` go through Blood's DFA/Pike regex engine. A pattern that needs backtracking is refused when the schema is compiled, so no input can make matching slow.
- **Repeated keys are refused.** In `{"role": "user", "role": "admin"}` one parser keeps the first key and another the last, so a validator and an application could see different objects. `parse_json` refuses such text, and validating a `Value` that repeats a key reports a violation.
- **Numbers are exact.** Numbers are compared as decimals from their JSON text, never as `f64`. `0.0075` is a multiple of `0.0001`, `1e400` is a number, and `1.0` is an integer. `multipleOf` on numbers whose scales differ by more than 20,000 digits fails closed instead of running for ever.

## What is covered

- **All of draft 2020-12:**
  - core: `$id`, `$anchor`, `$ref`, `$dynamicRef`/`$dynamicAnchor`, `$defs`, `$schema`, `$vocabulary`;
  - every applicator, including `unevaluatedItems` and `unevaluatedProperties`;
  - every validation keyword.
- **Custom metaschemas.** A `$schema` may name a metaschema passed in `documents`. Its `$vocabulary` turns keyword groups on and off: no `validation` vocabulary means `type`, `minimum` and the rest are ignored, and listing `format-assertion` makes `format` assert. Older drafts are refused (`Unsupported`).
- **`pattern` as ECMA-262 means it.** `\d`, `\w` and `\s` are the ASCII and ECMA-262 sets, `.` stops at every line terminator, and `\cX`, `\uXXXX`, surrogate pairs and `\u{...}` are understood. Matching is a search, not a full match.
- **Formats, when asserted:**
  - dates and times: `date`, `time`, `date-time`, `duration`;
  - addresses: `email`, `idn-email`, `hostname`, `idn-hostname`, `ipv4`, `ipv6`, `uuid`;
  - URIs and IRIs: `uri`, `uri-reference`, `iri`, `iri-reference`, `uri-template`;
  - pointers and patterns: `json-pointer`, `relative-json-pointer`, `regex`.

  Unknown formats pass. Host names use Blood's UTS #46 (`std.url.domain_to_ascii_with`) plus the IDNA2008 rules it leaves out: allowed characters, CONTEXTJ, CONTEXTO and the RFC 5893 Bidi rule. Some of those rules need Unicode data the regex engine does not have, so they are approximated: Bidi classes come from scripts, "virama" is a fixed list, and joining types come from scripts. They pass every suite case but are not a full IDNA2008 implementation.
- **The pre-2019 `dependencies` keyword** is read as `dependentRequired` / `dependentSchemas`.

## Conformance

`jsonschema/testdata` holds the draft 2020-12 cases of the official JSON-Schema-Test-Suite (commit `5010d028`, MIT license, see [`jsonschema/testdata/suite/LICENSE`](jsonschema/testdata/suite/LICENSE)). Run them with:

```
blood run jsonschema.suite.main               # everything
blood run jsonschema.suite.main -- unevaluated  # files whose name contains the filter
```

Tests tagged `format-assertion` run with `assert_formats: true`. The result is `passed 2425, failed 0, known gaps 3`. The gaps are listed with reasons in [`jsonschema/testdata/KNOWN`](jsonschema/testdata/KNOWN):

- two cross-draft cases that need draft 7 and 2019-09;
- one variable-width lookbehind in `format: "regex"`.

The runner fails if a listed gap starts passing, so the list cannot go stale.

## Tests

```
blood test jsonschema                 # unit tests (native; needs LLVM on PATH)
blood test --engine vm jsonschema     # the same on the VM (one test needs native: deep values)
blood test 'jsonschema.any schema, any instance: compiles or is refused, validates without trapping' --fuzz 60s
```

The fuzz tests generate random schemas and instances, and check three things:

- validation never traps;
- `is_valid` agrees with `validate`, and a report explains every failure;
- canonical equality agrees with structural equality.

Each safety property was mutation-tested: switching it off makes a test or the suite fail.

## License

MIT, see [LICENSE](LICENSE).
