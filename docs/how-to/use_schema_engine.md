---
title: "How-To: Use SchemaEngine"
tags: ["how-to", "schema-engine", "codegen", "validation", "ed-schema"]
created_at: "2026-12-21"
last_updated_at: "2026-12-21"
---

# How-To: Use `SchemaEngine`

## 1. Instantiate the Facade

```python
from ed_schema import create_schema_engine

engine = create_schema_engine()
```

## 2. Compile JSON Schemas into Dataclasses

```python
generated_files = engine.compile_models(
    schema_dir="schemas/eddn",
    output_dir="src/my_pkg/models",
    class_prefix="Eddn",
)
```

## 3. Verify Schema-to-Model Parity in CI

```python
report = engine.verify_parity(
    schema_dir="schemas/eddn",
    models_dir="src/my_pkg/models",
    namespace="eddn",
    class_prefix="Eddn",
)
assert report.is_in_sync
```

## 4. Validate Outbound/Inbound Payloads Pre-Flight

```python
from ed_schema import SchemaKey

key = SchemaKey(
    namespace="eddn",
    endpoint="journal",
    discriminator_field="$schemaRef",
    discriminator_value="https://eddn.edcd.io/schemas/journal/1",
)
result = engine.validate_call(key=key, headers={}, payload={"event": "FSDJump"})
```
