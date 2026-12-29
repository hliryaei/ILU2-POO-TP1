# ILU2 — Object-oriented programming, TP1

A Java coursework project modelling a village marketplace with sellers, stalls, products and inhabitants.

**Status:** Academic Java project · learning portfolio

## Learning objectives

- Domain modelling and class relationships.
- Managing sellers, product quantities and marketplace operations.
- Handling invalid or degraded scenarios, including a custom exception.

## Repository structure

| Path | Purpose |
| --- | --- |
| `src/personnages/` | Character entities |
| `src/villagegaulois/` | Village and marketplace domain model |
| `src/exceptions/` | Domain-specific exception |
| `src/histoire/` | Normal and degraded scenario entry points |

## Run locally

From the repository root, with a JDK installed (JDK 17 recommended):

```bash
mkdir -p out
javac -encoding UTF-8 -d out $(find src -name '*.java')
java -cp out histoire.Scenario
```

The commands are intended for macOS/Linux terminals; the source can also be opened in a Java IDE. Build and runtime behavior have not been independently re-tested as part of this documentation update.

Additional scenario:

```bash
java -cp out histoire.ScenarioCasDegrade
```

## Context

Coursework preserved as a learning artifact. The implementation and identifiers are primarily in French; it is not presented as production software.

Related coursework: [ILU2-POO-TP2](https://github.com/hliryaei/ILU2-POO-TP2), which separates the user-facing boundary from application control logic.
