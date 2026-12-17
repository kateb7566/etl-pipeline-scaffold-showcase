# ETL Pipeline Scaffold

**Prototype** · Public project overview

A Python command-line prototype that generates directory structures and starter files for data projects.

## What should a second run do?

A developer generates a project, edits a transformation and later repeats the command from a setup script. The tool has two responsibilities. It should preserve the developer’s edits and give the calling script an unambiguous result.

This page describes the proposed behavior of the Python CLI. The examples are a design specification for the prototype. There is no installable release in this repository.

## From a layout to a directory

```mermaid
flowchart TD
    A["Read project name and layout"] --> B["Build a list of target paths"]
    B --> C{"Paths valid and unique?"}
    C -->|"No"| D["Report invalid layout"]
    C -->|"Yes"| E{"Can the destination be reserved?"}
    E -->|"No"| F["Leave existing files untouched"]
    E -->|"Yes"| G["Create directories and render files"]
    G --> H{"All files written?"}
    H -->|"Yes"| I["Report the generated project"]
    H -->|"No"| J["Report partial output and failed path"]
```

## Example layout

A small data project needs one place to retrieve records, one to transform them and one to verify the transformation. A layout can describe the files independently of the code that creates them.

| Example path | Purpose | Useful first check |
| --- | --- | --- |
| `demo/ingest.py` | Read a sample input | The example works without a live service |
| `demo/transform.py` | Normalize one record | The function accepts a documented input |
| `tests/test_transform.py` | Exercise the generated example | The expected output matches the starter implementation |
| `README.md` | Explain how to start | The command works from a clean checkout |

A successful generator can still produce an unusable project. The acceptance test should run the generated example from a fresh directory so imports cannot accidentally resolve against the generator’s own source tree.

## Proposed command outcomes

| Situation | Filesystem result | Process result |
| --- | --- | --- |
| New destination | Create the requested layout | Success |
| Existing destination | Preserve every file | Nonzero exit with the conflicting path |
| Duplicate target in a template | Stop before writing | Nonzero exit naming both entries |
| Write interrupted | Identify any partial output | Nonzero exit with recovery guidance |

## Why reserve the destination?

Checking whether a directory exists and then creating it are two operations. Two processes can both observe a free name. The proposed design uses exclusive directory creation to decide which process owns the destination. The second process must report a conflict.

The trade-off is partial output after interruption. Automatic cleanup is convenient, but removing an entire directory risks losing files created by somebody else. A conservative first release would list incomplete output and leave recovery to the developer.

## Reproducible acceptance test

1. Generate a project in an empty temporary directory and run its starter test.
2. Add a unique line to the transformation file and record its checksum.
3. Run the generator with the same destination and capture the exit status.
4. Require a nonzero status, the same checksum and no extra files.
5. Repeat with two simultaneous invocations against a fresh name. Exactly one should succeed.

---

[More projects by Fateh Lebbier](https://github.com/kateb7566) · Documentation only
