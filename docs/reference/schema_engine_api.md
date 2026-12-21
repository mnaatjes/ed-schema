---
title: "SchemaEngine API Reference"
tags: ["reference", "api", "schema-engine", "ed-schema"]
created_at: "2026-12-21"
last_updated_at: "2026-12-21"
---

# `SchemaEngine` API Reference

## Factory

`create_schema_engine(*, storage_adapter=None, header_validator=None, schema_parser=None, code_generator=None) -> SchemaEngine`

Instantiates a wired `SchemaEngine` driving facade with default driven adapters (or custom test/production adapters).

## `SchemaEngine` Methods

| Method | Signature | Description |
| :--- | :--- | :--- |
| `register_descriptor` | `(descriptor: SchemaDescriptor) -> None` | Stores a schema descriptor in the in-memory registry. |
| `resolve_descriptor` | `(key: SchemaKey) -> SchemaDescriptor \| None` | Resolves a registered descriptor by composite `SchemaKey`. |
| `load_manifests` | `(manifests: Sequence[Any]) -> int` | Batch-loads schemas across provider manifest declarations. |
| `compile_models` | `(schema_dir: str \| Path, output_dir: str \| Path, class_prefix: str) -> tuple[Path, ...]` | Compiles JSON Schemas into typed Python dataclasses. |
| `verify_parity` | `(schema_dir: str \| Path, models_dir: str \| Path, namespace: str, class_prefix: str) -> ParityReport` | Verifies AST equivalence between schemas and compiled models. |
| `validate_call` | `(key: SchemaKey, headers: Mapping[str, str], payload: dict[str, Any] \| None = None) -> ValidationResult` | Runs pre-flight header and payload validation. |

## Core Models & Exceptions

* **Models:** `SchemaKey`, `SchemaDescriptor`, `EndpointContract`, `HeaderContract`, `HeaderParameterContract`, `ValidationResult`, `ParityReport`, `ParityMismatch`.
* **Exceptions:** `DomainError`, `DomainValidationError`, `ContractViolationError`, `SchemaRegistrationError`, `SchemaCompilationError`, `SchemaParityError`, `SchemaStorageError`, `SchemaValidationError`.
