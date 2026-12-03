# Kontinuo checkpoint schema

A checkpoint records where work stopped so another coding agent can continue it. Each checkpoint is one JSON object. [`checkpoint.schema.json`](checkpoint.schema.json) defines version `"1"` in JSON Schema Draft 2020-12.

`capture_mode` identifies how Kontinuo got the checkpoint. `provenance` records the source agent and workspace state. `parent_status` records whether the checkpoint has a known parent. Entries for finished, unfinished, and deferred work include evidence.

Read the [checkpoint schema guide](https://kontinuo.dev/docs/#/checkpoint-schema) or learn more about [Kontinuo](https://kontinuo.dev).

## Validate a checkpoint

Pass the local schema file to a validator that supports Draft 2020-12. All references in the schema resolve within that file.

With [`check-jsonschema`](https://check-jsonschema.readthedocs.io/en/latest/usage.html), run this command from the directory that contains both files.

```sh
check-jsonschema --schemafile checkpoint.schema.json checkpoint.json
```

Kontinuo also runs a lint check. Lint checks whether fields such as `next_action` give the next agent a concrete step.

The [conformance fixture index](conformance/README.md) lists sample checkpoints and the expected results.

## License

The schema is available under the [Apache License 2.0](LICENSE).
