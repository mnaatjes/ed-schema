# ed-schema `v1.1.0`

Deterministic JSON Schema registry, contract validator, and Python dataclass code generation engine for Elite Dangerous.

`ed-schema` ships zero built-in third-party API endpoints; consumers supply their own JSON Schema manifests at build time or runtime.

## Core Capabilities

* **Multi-Namespace Registry:** Indexes JSON Schemas by `(namespace, endpoint, discriminator_field, discriminator_value)` (`SchemaKey`).
* **Build-Time Dataclass Compilation:** Compiles JSON Schemas into typed, frozen Python dataclasses.
* **AST Parity Verification:** Verifies structural equivalence between JSON Schemas on disk and compiled dataclasses.
* **Pre-Flight Validation:** Validates HTTP headers and JSON payloads against registered contracts before dispatch.

## Quickstart (`SchemaEngine`)

```python
from ed_schema import SchemaKey, create_schema_engine

engine = create_schema_engine()
key = SchemaKey(
    namespace="eddn",
    endpoint="journal",
    discriminator_field="$schemaRef",
    discriminator_value="https://eddn.edcd.io/schemas/journal/1",
)
result = engine.validate_call(key=key, headers={}, payload={"event": "FSDJump"})
```

## Documentation

* [SchemaEngine API Reference](docs/reference/schema_engine_api.md)
* [How-To: Use SchemaEngine](docs/how-to/use_schema_engine.md)
* [Hexagonal Architecture Rules](docs/reference/hexagonal_rules.md)

## Verification

```bash
uv run python scripts/verify.py
```
