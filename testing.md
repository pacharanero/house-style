# Testing

How tests are structured and the patterns worth reaching for. Tests run via `s/test` (`cargo test`) and are one of the three checks CI enforces, alongside `cargo fmt --check` and `cargo clippy -- -D warnings` (see [ci.md](ci.md), [scripts.md](scripts.md)). Never commit red. Unit tests live in-module under `#[cfg(test)]`; cross-binary and integration tests live in `tests/`.

## Registry / policy enforcement tests

When a crate has a registry of things that must *all* satisfy a contract, write one test that iterates the registry and asserts the contract for every member. It turns "remember to..." into a compile-and-test guarantee and scales for free as the registry grows - a new member that forgets the contract fails the suite, not code review.

> [`pacharanero/clincalc`](https://github.com/pacharanero/clincalc)'s `every_calculator_records_its_license` iterates `all()` and asserts each calculator returns a non-empty licence and an `http(s)` evidence URL. Adding a calculator without one is a test failure.

## Golden / literature-vector tests

For anything implementing a published method or a spec, test against known input-to-output vectors from the source, not just internal consistency. Encode the vectors as unit tests that cite where they came from, so the test doubles as provenance.

> Each clinical calculator is tested against the band boundaries and worked examples in its primary literature, with the citation in the test.

Keep the logic under test **pure** - no clock, no I/O, no global state; a host stamps timestamps and does I/O when it records a result. Pure logic is deterministic and trivially testable, and it is the same leaf discipline that makes a crate extractable (see [library-extraction.md](library-extraction.md)).

## Targeted mutation testing

**Use mutation testing to find missing assertions.** Start with one plausible mistake and one observable guarantee. Coverage can tell you that a test ran a comparison; changing `>=` to `>` tells you whether the test notices the boundary moving. Good candidates include calculator bands, parser rejection rules and a CLI's promise that `--dry-run` makes no writes.

Run the tests against the unchanged code first. In a disposable checkout, make one deliberate error and rerun the same tests. If they stay green, check whether the change violates the contract. For a meaningful survivor, write a regression that passes on unchanged code, fails on the intended assertion with only that mutation applied, then passes after restoration. A build error or timeout is inconclusive. If the change is equivalent for all supported inputs, record why rather than testing an implementation detail.

ClinCalc's tests let one mutated calculator say “decrease” while returning a higher rate, and another return the correct score with the wrong follow-up message. When callers see both a value and its label or action, assert them together. Test both sides of a boundary, each input that independently triggers refusal, and when conditional output must be absent as well as present.

Worked example: in [Turva's risk tests](https://github.com/turva-uk/turva/blob/264c654ecfc0d1bbecca6f3340b7c290cd124c2b/safety_file/tests/test_risk.py), all 27 tests passed with `python -m pytest -q safety_file/tests/test_risk.py`. Changing only `requires_elimination` from `risk_level >= 4` to `risk_level > 4` made exactly the level-4 case fail. This shows that the test protects the specified boundary. Whether four is the *right* threshold still needs independent evidence.

One hand-selected mutation is enough to check a particular assertion. For a Rust library with several such rules, trial [cargo-mutants](https://mutants.rs/) on one module and review the surviving changes. Keep the fast regression tests in PR CI and the expensive sweep out of it.

For an overnight sweep, pin the revision, split the work into restartable batches and retain each mutation's diff and outcome. A batch is complete only when its baseline passed and every planned mutation has a recorded outcome. Resume incomplete batches rather than starting over. Judge the run by which guarantees now have better tests, not by the mutation score.

## Conformance suites

The NHS Number libraries share [JSON test vectors](https://github.com/ohtf/nhs-number-py/blob/97d650089c3ba8de09c0f89a9869dc2799e748e0/tests/vectors/nhs_number_cases.json) for rules such as checksum validity and rejection of non-ASCII digits. The JavaScript and Java suites vendor the fixture and exercise their own implementations against the same inputs and expected results. Correct an expectation upstream, then refresh the pinned copies; a port should not change an expected result to make its own suite pass.

When behaviour must be identical across multiple implementations, put the contract in a conformance suite rather than duplicating tests per language. The suite is data: case manifest, fixtures, and expected outputs. Each implementation loads the same cases and compares its own output against the same expected data.

Use [specs.md](specs.md) for the repo shape and documentation rules. In tests, compare semantically where ordering does not matter; do not make JSON object key order or formatting part of the contract unless that is genuinely the feature under test.

Regenerate goldens only for intentional behaviour changes, and review the expected-output diff in the same change.

## Isolation for filesystem and git tests

Tests that touch the working directory or shell out to git must not depend on the developer's environment or on each other:

- Use `tempfile::tempdir()` and operate inside it. Mark tests `#[serial]` (`serial_test`) when they `set_current_dir`, so they do not race each other.
- **Disable commit signing inside the test's throwaway repo** with `git config commit.gpgsign false`. Otherwise a contributor whose global config signs commits (GPG/SSH) gets spurious failures in any test that git-commits. This is a real, repeated failure - bake the line into the test's `git init` helper, not into each test.
- Assert on observable behaviour (files created, stdout, exit code), not on internal helper functions that churn. When a refactor removes a feature, delete its tests rather than faking coverage - a test suite that lies is worse than a smaller honest one.
