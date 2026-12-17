# ETL Pipeline Scaffold

**Prototype** · Public project overview

A Python command-line prototype that generates directory structures and starter files for data projects.

## Design question

A repeat command should protect existing work and tell automation whether a project was created.

## Intended workflow

This diagram describes the target behavior. Some stages still need implementation or verification.

```mermaid
flowchart TD
    A["Choose name"] --> B
    B["Check destination"] --> C
    C["Expand layout"] --> D
    D["Write starter files"]
```

## Proposed demonstration

Install in a clean environment, generate a project and repeat with the same name to verify that existing work survives.

This showcase contains documentation only.
