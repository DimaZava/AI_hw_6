# Prompts Summary – Realm Swift Community Analysis

## Overview
This document lists all prompts used during analysis sessions of the Realm Swift Community codebase. Each prompt is presented in a refined, concise form that preserves the essential meaning while being clear and actionable.

## 1. AGENTS.md Creation
**Prompt**: Create AGENTS.md files for AI assistants with project-specific, non-obvious information about build commands, test execution, and code style guidelines. Include mode-specific rules for code, debug, ask, and architect modes.

**Work**: Created AGENTS.md system with mode-specific rules.

## 2. Query Engine Deep Dive  
**Prompt**: Trace query implementation from public methods (`filter()`, `where()`) through predicate parsing, execution path (AST → executor → results), and performance optimizations (indexes, caching, lazy evaluation). Show code flow and flag thread-safety issues.

**Work**: Created `QueryEngineDeepDive.md` with comprehensive query engine analysis.

## 3. Prompt Accumulation
**Prompt**: Accumulate used prompts to the beginning of `prompts_summary.md` as a clear report for sharing.

**Work**: Created this prompts summary document.

## 4. Transaction & Concurrency Mechanics
**Prompt**: Dissect the transaction system and concurrency model: write transaction lifecycle, MVCC guarantees, actor/queue usage for background persistence, and notification system (KVO/AsyncStream). Provide XCTest snippets and comparisons.

**Work**: Created `TransactionConcurrencyMechanics.md` with 5 Mermaid diagrams.

## 5. Mermaid Diagram Refinement
**Prompt**: Refine diagrams in other `output_docs` files. Enhance visual clarity and information density while creating backups first.

**Work**: Refined diagrams in ArchitectureOverview.md, ModelsAnalysis.md, and QueryEngineDeepDive.md.

## 6. Persistence Layer Deep Dive
**Prompt**: Deep dive storage backend: schema creation/migration, serialization format, backup/encryption support, and disk I/O patterns. Extract key functions and suggest performance improvements.

**Work**: Created `PersistenceLayerDeepDive.md` with storage backend analysis.

## 7. Error Handling & Edge Cases
**Prompt**: Audit error paths across CRUD operations: common failures, error propagation patterns, and recovery mechanisms. Write XCTest examples for failure modes.

**Work**: Created `ErrorHandling.md` with error handling audit and XCTest examples.

## 8. Comprehensive Code Review
**Prompt**: Review the code of Realm Swift community library. The review must be specific (filename, line reference, code snippet), understandable (clear without jargon), and structured (project description, problems grouped by type, improvement suggestions, final conclusion).

**Work**: Conducted comprehensive code review identifying unsafe Swift patterns, architectural issues, build system problems, test quality issues, and documentation gaps. Created detailed review report.

## 9. Documentation Reorganization
**Prompt**: Create a git README file describing the documentation structure after relocating docs to `output_docs/Comprehensive` and `output_docs/Overview` folders. Include brief descriptions of each document's purpose and content, plus guidance on how to use them.

**Work**: Created `README.md` with directory structure, document descriptions, usage guidance, key findings, and improvement roadmap.