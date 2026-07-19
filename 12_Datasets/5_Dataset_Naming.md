# Turbo Addons AI Design Operating System

**Package:** 12_Datasets

**File:** Dataset_Naming.md

**Version:** 1.0.0

---

# Purpose

This document defines the standardized naming conventions for every dataset, collection, record, field, identifier, and metadata object within the Turbo Addons AI Design Operating System.

Consistent naming improves repository organization, AI reasoning, automation, semantic search, data validation, and long-term maintainability.

---

# Objective

The Dataset Naming System answers one question.

> How should datasets and their contents be named to ensure clarity, consistency, and repository compliance?

Every name should be

Descriptive

↓

Consistent

↓

Searchable

↓

Stable

↓

Repository Compliant

↓

Production Ready

---

# Philosophy

Names are identifiers.

Every dataset name should clearly communicate its purpose without requiring additional documentation.

AI systems and developers should understand a dataset from its name alone.

Naming should prioritize clarity over brevity.

---

# Naming Hierarchy

Every dataset follows

```text
Package

↓

Dataset

↓

Collection

↓

Record

↓

Field

↓

Value
```

Each level follows its own naming standard.

---

# Dataset Naming

Dataset files should use

```text
lowercase

↓

hyphen-separated

↓

plural

↓

descriptive
```

Examples

```text
components.json

blocks.json

templates.json

design-tokens.json

typography.json

accessibility-rules.json

repository-metadata.json
```

Dataset names should represent collections.

---

# Directory Naming

Directories should use

```text
lowercase

↓

hyphen-separated

↓

plural
```

Examples

```text
datasets/

components/

templates/

design-tokens/

accessibility/

performance/
```

Directory names should represent categories.

---

# Record Naming

Records should use

```text
domain-purpose-variant
```

Examples

```text
button-primary

button-secondary

hero-centered

pricing-table-modern

card-featured
```

Record names should remain unique within a dataset.

---

# Identifier Naming

Every record requires a stable identifier.

Format

```text
category_object_variant
```

Examples

```text
component_button_primary

block_pricing_modern

template_home_default

token_color_primary
```

Identifiers should never change after release.

---

# Field Naming

Fields should use

```text
camelCase
```

Examples

```text
componentName

backgroundColor

fontSize

borderRadius

createdDate

updatedDate

designTokens
```

Field names should clearly describe stored values.

---

# Metadata Naming

Metadata fields should use

```text
camelCase
```

Examples

```text
datasetId

datasetVersion

author

repository

package

status

createdAt

updatedAt

license
```

Metadata naming should remain consistent across all datasets.

---

# Enum Naming

Enumeration values should use

```text
lowercase
```

Examples

```text
active

inactive

draft

deprecated

archived

production
```

Enumeration values should remain predictable.

---

# Boolean Naming

Boolean fields should begin with

```text
is

has

can

should

supports
```

Examples

```text
isResponsive

hasIcon

canResize

supportsDarkMode

shouldValidate
```

Boolean names should read naturally.

---

# Relationship Naming

Relationship fields should clearly indicate references.

Examples

```text
componentId

templateId

blockId

parentId

childIds

relatedComponents
```

Relationships should use stable identifiers.

---

# Reserved Prefixes

The repository reserves

```text
component_

block_

template_

token_

pattern_

dataset_

rule_

spec_

asset_

automation_

ai_
```

Reserved prefixes improve consistency across packages.

---

# Characters

Use

✓ lowercase

✓ hyphens for filenames

✓ camelCase for fields

✓ underscores for stable IDs

Avoid

❌ spaces

❌ special characters

❌ abbreviations

❌ version numbers

❌ ambiguous names

---

# Version Naming

Version numbers should never appear in filenames.

Incorrect

```text
components-v2.json

new-components.json

final-data.json
```

Correct

```text
components.json
```

Versioning belongs in metadata.

---

# Deprecated Names

Deprecated datasets should retain their original identifiers while updating metadata.

Example

```text
status

↓

deprecated
```

Identifiers should remain stable for compatibility.

---

# AI Responsibilities

## Claude

Generate repository-compliant dataset names using standardized naming rules.

---

## ChatGPT

Generate naming documentation and recommend consistent dataset terminology.

---

## GitHub Copilot

Generate schemas, identifiers, and dataset names following repository standards.

---

## Figma MCP

Reference dataset identifiers consistently when generating Components, Variables, and Templates.

---

## Ponytail

Index dataset names, aliases, and metadata for semantic retrieval.

---

## Graphiti

Maintain relationships between dataset identifiers, repository assets, AI knowledge, and automation workflows.

---

# Repository Rules

Every dataset must

✓ Use descriptive names

✓ Follow repository naming conventions

✓ Use stable identifiers

✓ Avoid abbreviations

✓ Preserve identifier compatibility

✓ Keep version information in metadata

✓ Remain production ready

---

# Success Criteria

The Dataset Naming System is successful when

• Every dataset is identifiable from its name.

• AI systems locate datasets efficiently.

• Repository naming remains consistent.

• Identifiers remain stable across versions.

• Repository maintenance becomes simpler as datasets grow.

---

# Dataset Naming Statement

The Dataset Naming System establishes the naming standards for every dataset within the Turbo Addons AI Design Operating System.

Its mission is to create clear, consistent, searchable, and stable naming conventions that improve AI understanding, automation, semantic search, repository organization, and long-term maintainability while preserving compatibility across the entire Turbo Addons ecosystem.

---

# End of Document
