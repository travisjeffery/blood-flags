# blood-flags

Pure-Blood, zero-`unsafe` feature-flag evaluation engine and OpenFeature-compatible SDK (`namespace flags`, `caps: []`), with an optional filesystem loader package (`namespace flags.fs`, `caps: [.Fs]`).

## Features

- **Typed flag model:** boolean, string, integer (`i64`), floating-point (`f64`), and structured JSON-like (`Object` / `Array`) flags with named variants, `default_variant`, and optional `disabled_variant`.
- **Targeting rules & segments:** attribute matchers (`equals`, `not_equals`, `in`, `contains`, `starts_with`, `ends_with`, numeric `<`/`<=`/`>`/`>=`, SemVer 2.0.0 comparisons and Cargo-dialect `VersionReq` via `pkg/semver`, `exists`), dot-path attribute lookup, composable `All` / `Any` / `Not` boolean trees, and reusable `Segment`s with explicit `included`/`excluded` lists and dynamic predicates.
- **Deterministic percentage rollouts:** basis-point (`0..=10_000`) weighted rollouts using canonical Austin Appleby MurmurHash3 32-bit (`x86_32`), with optional `bucket_by` attribute and custom `salt`.
- **OpenFeature evaluation semantics:** `Details<T>` with `value`, `variant`, `Reason` (`STATIC`, `TARGETING_MATCH`, `SPLIT`, `DEFAULT`, `DISABLED`, `ERROR`), and `ErrorCode` (`FLAG_NOT_FOUND`, `TYPE_MISMATCH`, `PARSE_ERROR`, `TARGETING_KEY_MISSING`, `GENERAL`), plus typed getters with fallback defaults and a strict `evaluate_strict` variant using `fails { flags.Error }`.
- **OpenFeature-compatible SDK + Blood effects:** `Api<P>`, `Client<P>`, `Provider` trait, `MemoryProvider`, `NoopProvider`, `Context` merging (API → Client → Invocation), optional lifecycle `Hook`s, and Blood's `flags.Evaluator` service (`Evaluator.Memory`, `Evaluator.Noop`) for `needs { flags.Evaluator }` code.
- **JSON, YAML, and TOML flag definitions:** parse in-memory definitions from JSON (`std.json`), YAML 1.2.2 (`pkg/yaml`), or TOML 1.1/1.0 (`pkg/toml`) through one validated schema, or load from disk via the separate `blood-flags.fs` package.

## Install

Requires Blood `0.0.22` (`blood --version`).

Add the pure evaluation and SDK package (`caps: []`, package name `flags`):

```sh
blood pkg add github:travisjeffery/blood-flags@v0.1.0 --name flags
```

> Note: Blood 0.0.22 requires fetched package names to be lower-case ASCII words (no hyphens), so `--name flags` matches `package.blood` (`name: "flags"`).

To load flag definitions from files in an application that already holds `.Fs`, read the bytes with `std.sys.Fs.read(path)?` and pass them to `flags.parse_json_bytes`, `flags.parse_yaml_bytes`, or `flags.parse_toml_bytes` (or use the `pkg/fs` workspace member `flags.fs`, `caps: [.Fs]`, directly inside this workspace).

## Usage

All examples below are compiled and tested in [examples/src/main.blood](examples/src/main.blood) and [examples/src/main_tests.blood](examples/src/main_tests.blood).

### OpenFeature SDK with JSON definitions, segments, SemVer, and rollouts

```blood
let config_json = """
    {
      "segments": {
        "beta-testers": {
          "included": ["alice"],
          "when": {
            "all": [
              { "attribute": "email", "op": "ends_with", "value": "@example.com" },
              { "attribute": "app_version", "op": "semver_matches", "value": ">=2.0.0" }
            ]
          }
        }
      },
      "flags": {
        "new-checkout": {
          "state": "ENABLED",
          "variants": { "on": true, "off": false },
          "default_variant": "off",
          "disabled_variant": "off",
          "rules": [
            { "name": "beta-cohort", "when": { "segment": "beta-testers" }, "variant": "on" },
            {
              "name": "gradual-rollout",
              "when": { "attribute": "country", "op": "in", "value": ["CA", "US"] },
              "rollout": {
                "buckets": [
                  { "variant": "on", "weight": 2500 },
                  { "variant": "off", "weight": 7500 }
                ]
              }
            }
          ]
        },
        "welcome-banner": {
          "variants": { "standard": "Welcome!", "vip": "Welcome back, VIP!" },
          "default_variant": "standard",
          "rules": [
            { "when": { "attribute": "plan", "op": "equals", "value": "enterprise" }, "variant": "vip" }
          ]
        }
      }
    }
    """

let provider = flags.MemoryProvider.from_json(config_json)?
let api = flags.Api.new(move provider)
    .with_context(flags.Context.empty().with_str("country", "CA"))
let client = api.client("checkout-service")

let alice_ctx = flags.Context.for_key("alice").with_str("plan", "enterprise")
let checkout = client.bool_details("new-checkout", false, alice_ctx)
let banner = client.str_value("welcome-banner", "Hi", alice_ctx)
```

### YAML and TOML flag definitions

```blood
let yaml_doc = """
    flags:
      max-retries:
        variants:
          low: 2
          high: 5
        default_variant: low
        rules:
          - when:
              attribute: tier
              op: greater_or_equal
              value: 3
            variant: high
    """
let yaml_client = flags.Client.new(flags.MemoryProvider.from_yaml(yaml_doc)?)
let retries = yaml_client.int_value("max-retries", 1i64, flags.Context.empty().with_int("tier", 4i64))

let toml_doc = """
    [flags.theme]
    default_variant = "light"

    [flags.theme.variants]
    light = { bg = "#ffffff", accent = "#0055ff" }
    dark = { bg = "#111111", accent = "#33aaff" }

    [[flags.theme.rules]]
    variant = "dark"
    [flags.theme.rules.when]
    attribute = "prefers_dark"
    op = "equals"
    value = true
    """
let toml_client = flags.Client.new(flags.MemoryProvider.from_toml(toml_doc)?)
let theme = toml_client.object_value(
    "theme",
    flags.Value.object(),
    flags.Context.empty().with_bool("prefers_dark", true),
)
```

### Effect-based evaluation with `flags.Evaluator`

```blood
let flag_set = flags.FlagSet.new()
    .with_flag(flags.Flag.boolean("dark-launch", true))

provide { flags.Evaluator.Memory(move flag_set) } {
    let enabled = flags.bool_value("dark-launch", false, flags.Context.empty())
}
```

### Loading flag definitions from disk (`blood-flags.fs`)

```blood
let provider = flags.fs.load_provider("/etc/app/flags.toml")?
let client = flags.Client.new(move provider)
let enabled = client.bool_value("file-flag", false, flags.Context.empty())
```

## API Overview

| Module | Key Types & Functions |
|---|---|
| `src/value.blood` | `Value` (`Null`, `Bool`, `Int`, `Float`, `Str`, `Array`, `Object`), `Value.Kind`, `as_*`, `get_view`, `get_path_view`, `from_json`, `to_json`, `parse_json`, `to_json_str` |
| `src/context.blood` | `Context`, `empty`, `for_key`, `with_targeting_key`, `with_bool`/`with_int`/`with_float`/`with_str`/`with_value`, `set`, `remove`, `get_view`, `resolve_attribute`, `merge` |
| `src/model.blood` | `FlagState`, `MatchOp`, `Clause`, `Predicate`, `Bucket`, `Rollout`, `Allocation`, `Rule`, `Segment`, `Flag`, `FlagSet`, `FlagSet.validate` |
| `src/hash.blood` | `BASIS_POINTS_TOTAL` (`10_000`), `murmur3_32(data, seed)`, `bucket_key(salt, subject)` |
| `src/error.blood` | `Reason`, `ErrorCode`, `Error`, `Error.Kind`, `Details<T>` (`is_ok`, `is_err`, `ok`, `err`) |
| `src/eval.blood` | `evaluate_value`, `evaluate_strict`, `evaluate_bool`, `evaluate_str`, `evaluate_int`, `evaluate_float`, `evaluate_object`, `select_rollout_variant` |
| `src/parse.blood` | `FlagSet.from_value`, `parse_json`, `parse_json_bytes`, `parse_yaml`, `parse_yaml_bytes`, `parse_toml`, `parse_toml_bytes` |
| `src/sdk.blood` | `ProviderMetadata`, `Provider`, `NoopProvider`, `MemoryProvider`, `HookContext`, `Hook`, `Api<P>`, `Client<P>`, `service Evaluator` (`Evaluator.Noop`, `Evaluator.Memory`), `bool_value`/`str_value`/`int_value`/`float_value`/`object_value` |
| `pkg/fs/src/loader.blood` | `flags.fs.Format`, `detect_format`, `load_json`, `load_yaml`, `load_toml`, `load_with_format`, `load_file`, `load_provider` |

## Architecture Notes

- **Workspace & capability separation:** The repository root (`package.blood`) publishes the pure `flags` library (`caps: []`) with source confined to `src/`. Filesystem I/O lives in its own workspace member (`pkg/fs`, package `flags.fs`, `caps: [.Fs]`), and runnable example binaries live in `examples/` (`caps: [.Fs, .Stdio]`) so downstream consumers fetching `flags` never pull in executables or ambient host capabilities.
- **Zero `unsafe`, zero FFI:** Every parser, evaluator, hash function, and SDK type is pure Blood.
- **Deterministic rollout bucketing:** `bucket_key(salt, subject)` computes `murmur3_32("${salt}:${subject}", 0) % 10_000` using Austin Appleby's canonical 32-bit `x86_32` MurmurHash3 with explicit little-endian block assembly and `@overflow(wrap)` arithmetic. `salt` defaults to `flag.key` unless `rollout.salt` is set; `subject` defaults to `context.targeting_key` unless `rollout.bucket_by` names another context attribute. Because bucket assignment checks cumulative thresholds (`bucket < sum(weights[0..=i])`), increasing a rollout's weight is strictly monotonic: subjects already in the rollout never drop out.
- **Single validated schema across JSON, YAML, and TOML:** `parse_json*`, `parse_yaml*`, and `parse_toml*` normalize each document into `flags.Value` and run one `FlagSet.from_value` decoder + `FlagSet.validate` pass (checking variant existence, rollout weight ceiling `<= 10_000`, segment references, cycle detection, and SemVer literal syntax). Both `snake_case` (`default_variant`, `bucket_by`) and OpenFeature/flagd `camelCase` (`defaultVariant`, `bucketBy`) keys are accepted.
- **Fail-closed evaluation:** Evaluation never panics on missing attributes, malformed runtime SemVer strings, missing segments, or cyclic segment references (bounded by `MAX_EVAL_DEPTH = 32`).

## Capabilities Required

| Workspace Member | Package Name | `caps` | `test_caps` |
|---|---|---|---|
| `.` (`src/`) | `flags` | `[]` | `[]` |
| `pkg/fs` | `flags.fs` | `[.Fs]` | `[.Env, .Fs]` |
| `examples` | `blood-flags-examples` | `[.Fs, .Stdio]` | `[.Env, .Fs, .Stdio]` |

## Testing & Verification

```sh
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
blood build flags_examples.main -o /tmp/blood-flags-examples && /tmp/blood-flags-examples
```

Tests cover:
- **Unit & edge-case tests** (`src/hash_tests.blood`, `src/eval_tests.blood`, `src/parse_tests.blood`, `src/sdk_tests.blood`, `pkg/fs/src/loader_tests.blood`, `examples/src/main_tests.blood`): MurmurHash3 32-bit reference vectors, 10,000-subject rollout distribution checks, every matcher and boolean combinator, SemVer precedence and requirements, rule precedence, segments (inclusion/exclusion/predicates/cycles), missing flags, type mismatches, disabled flags, JSON/YAML/TOML parity, OpenFeature context precedence, hooks, `Evaluator` service layers, and `MemFs`/`TempDir` file loading.
- **`pkg/verify` property & model-checking tests** (`src/verify_tests.blood`):
  - `verify.property`: deterministic evaluation, bucket range and stability (`0..10_000`), rollout monotonicity as percentage increases, `Context.merge` associativity and identity, and `Value` JSON round-trip.
  - `verify.spec` + `Spec.explore`: exhaustive finite-state model check over flag lifecycle transitions (`Absent` / `Disabled` / `Enabled` + monotonic rollout promotion) proving `FlagNotFound`, `Disabled`, boundary weights (`0%` and `100%`), and monotonic cohort preservation across all reachable states.

## Status

Built and tested against **Blood 0.0.22** (pre-alpha; Blood does not promise backwards compatibility before 1.0). Blood's built-in crypto and TLS packages are unaudited and not for production; `blood-flags` does not use crypto or TLS and uses non-cryptographic MurmurHash3 32-bit strictly for deterministic feature-flag bucketing.

## License

MIT — Copyright (c) 2026 Travis Jeffery. See [LICENSE](LICENSE).
