markdown
---
name: check-validation-sequence
description: Audits the codebase to ensure validation follows the strict architectural sequence: DTO/Binding -> Service -> Util -> Adapter.
---

# Validation Sequence Audit

When the user asks to check validation flow or sequence variations, trace the data lifecycle across layers and enforce this exact order:

## Expected Sequence
1. **DTO / Model Binding Layer** (`*Dto`, `*Request`, Controllers/Handlers)
    - *Responsibility:* Schema, type, nullability, and basic format checks (e.g., `@NotNull`, Zod, Pydantic, class-validator).
    - *Violation:* Business logic or database lookups happening here.
2. **Service Layer** (`*Service`, `*UseCase`)
    - *Responsibility:* Business rules, state validation, and domain invariants.
    - *Violation:* Re-validating basic DTO formatting or throwing raw HTTP/Adapter errors.
3. **Util Layer** (`*Util`, `*Helper`)
    - *Responsibility:* Pure, stateless data transformation or shared invariant checks.
    - *Violation:* Side effects or stateful external calls.
4. **Adapter Layer** (`*Adapter`, `*Client`, `*Repository`)
    - *Responsibility:* External contract/boundary validation before sending/saving to third-party APIs or DBs.
    - *Violation:* Core business validation leaking into the adapter.

## Execution Steps
1. Identify the entry point (Controller/Endpoint) for the requested feature or modified files.
2. Trace the call stack downward: `DTO -> Service -> Util -> Adapter`.
3. Flag any **sequence variations**, such as:
    - Skipping a layer (e.g., Controller calling Adapter directly).
    - Reverse flow (e.g., Adapter calling Service).
    - Misplaced validation (e.g., DTO format checks inside the Util or Adapter layer, or business rules inside the DTO).
4. Output a trace table showing `[Layer] -> [File:Line] -> [Validation Found] -> [Status: PASS/VIOLATION]`.