# Checkpoint conformance fixtures

Each JSON file is a test case for the Kontinuo checkpoint format, version `"1"`. Use the local [Draft 2020-12 checkpoint schema](https://kontinuo.dev/schema/checkpoint.schema.json) to check each file.

Copy the schema into the fixtures directory. Run this command from that directory.

```sh
check-jsonschema --schemafile checkpoint.schema.json valid-agent-write.json
```

Run the command once per fixture and compare the result with the table. The two lint fixtures pass schema validation and fail Kontinuo's handoff quality checks. With the Kontinuo source tree, run both checks with `go test ./internal/checkpoint -run '^TestConformance'`.

| Fixture | Schema | Expected result |
| --- | --- | --- |
| [`valid-agent-write.json`](valid-agent-write.json) | Pass | Records the goal, stopping point, next action, and evidence. |
| [`valid-workspace-only.json`](valid-workspace-only.json) | Pass | Records workspace state with no inferred goal or next action. |
| [`invalid-deferred-missing-evidence.json`](invalid-deferred-missing-evidence.json) | Fail | Deferred work lacks evidence. |
| [`invalid-deferred-missing-reopen.json`](invalid-deferred-missing-reopen.json) | Fail | Deferred work lacks a reopen condition. |
| [`invalid-empty-parent.json`](invalid-empty-parent.json) | Fail | The explicit parent ID is empty. |
| [`invalid-lint-vague-next-action.json`](invalid-lint-vague-next-action.json) | Pass | Lint rejects a vague `next_action`. |
| [`invalid-lint-vague-reopen-condition.json`](invalid-lint-vague-reopen-condition.json) | Pass | Lint rejects a vague `deferred[0].reopen_condition`. |
| [`invalid-missing-dirty.json`](invalid-missing-dirty.json) | Fail | Provenance lacks the `dirty` flag. |
| [`invalid-missing-evidence.json`](invalid-missing-evidence.json) | Fail | Completed work lacks evidence. |
| [`invalid-missing-fingerprint-complete.json`](invalid-missing-fingerprint-complete.json) | Fail | Provenance lacks the `fingerprint_complete` flag. |
| [`invalid-not-done-missing-evidence.json`](invalid-not-done-missing-evidence.json) | Fail | Unfinished work lacks evidence. |
| [`invalid-parent-nonexplicit.json`](invalid-parent-nonexplicit.json) | Fail | A parent ID appears without `parent_status: "explicit"`. |
| [`invalid-partially-done-missing-evidence.json`](invalid-partially-done-missing-evidence.json) | Fail | Partially completed work lacks evidence. |
| [`invalid-verification-missing-evidence.json`](invalid-verification-missing-evidence.json) | Fail | A verification entry lacks evidence. |
| [`invalid-whitespace-parent.json`](invalid-whitespace-parent.json) | Fail | The explicit parent ID contains only whitespace. |
| [`invalid-whitespace-required-field.json`](invalid-whitespace-required-field.json) | Fail | The goal contains only whitespace. |
| [`invalid-workspace-fingerprint.json`](invalid-workspace-fingerprint.json) | Fail | The workspace fingerprint does not match the required format. |

## License

The fixtures are available under the [Apache License 2.0](LICENSE).
