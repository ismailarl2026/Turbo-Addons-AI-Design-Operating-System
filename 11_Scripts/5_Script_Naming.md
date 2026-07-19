# Turbo Addons AI Design Operating System

**Package:** 11_Scripts

**File:** Script_Naming.md

**Version:** 1.0.0

---

# Purpose

This document defines the standardized naming conventions for every executable script within the Turbo Addons AI Design Operating System.

Consistent naming improves readability, discoverability, automation, repository maintenance, AI understanding, and long-term scalability.

---

# Objective

The Script Naming System answers one question.

> How should repository scripts be named so they remain predictable, searchable, and maintainable?

Every script name should be

Clear

↓

Descriptive

↓

Consistent

↓

Searchable

↓

Repository Compliant

↓

Production Ready

---

# Philosophy

A script name should immediately communicate its purpose.

Developers and AI systems should understand what a script does without opening the file.

Naming should describe responsibility rather than implementation.

---

# Naming Structure

Every script should follow

```
verb-object.extension
```

Example

```
create-component.ts

build-package.js

validate-repository.py

generate-documentation.sh

deploy-production.ps1
```

The action always comes first.

---

# Naming Pattern

```
verb

↓

target

↓

optional-modifier

↓

extension
```

Example

```
generate-component-icons.ts

validate-design-system.js

build-production-package.sh
```

---

# Approved Verbs

Use action-oriented verbs.

Generation

• create

• generate

• scaffold

• initialize

Development

• build

• compile

• bundle

• package

Validation

• validate

• verify

• check

• audit

Optimization

• optimize

• compress

• minify

• clean

Deployment

• deploy

• publish

• release

Maintenance

• update

• migrate

• repair

• backup

Utilities

• convert

• extract

• merge

• sync

• watch

• format

Only approved verbs should be used whenever possible.

---

# Naming Examples

Good

```
create-component.ts

generate-readme.js

validate-assets.py

deploy-production.sh

optimize-images.ts
```

Bad

```
script.js

helper.ts

new.py

temp.sh

test2.js
```

Names should always describe intent.

---

# Target Names

Targets should describe the primary object.

Examples

• component

• template

• block

• documentation

• assets

• repository

• package

• icons

• images

• fonts

• variables

• design-system

• validation

---

# Optional Modifiers

Modifiers provide additional context.

Examples

```
create-component-library.ts

build-production-assets.js

deploy-staging.sh

validate-component-accessibility.py
```

Modifiers should remain concise.

---

# File Extensions

Use the correct extension.

| Language | Extension |
|-----------|-----------|
| JavaScript | .js |
| TypeScript | .ts |
| Python | .py |
| Bash | .sh |
| PowerShell | .ps1 |
| PHP | .php |

Extensions should reflect the implementation language.

---

# Character Rules

Use

✓ lowercase

✓ hyphens

✓ descriptive words

Avoid

❌ spaces

❌ underscores

❌ camelCase

❌ PascalCase

❌ special characters

Correct

```
build-package.ts
```

Incorrect

```
BuildPackage.ts

build_package.ts

buildPackage.ts
```

---

# Directory Naming

Directories should use

```
lowercase

↓

hyphen-separated

↓

plural when appropriate
```

Examples

```
components

templates

validation

documentation

deployment
```

---

# Reserved Prefixes

The following prefixes may be used

```
create-

generate-

validate-

build-

deploy-

update-

optimize-

backup-

restore-

convert-

sync-

watch-
```

Prefixes should remain consistent across the repository.

---

# Versioning

Script names should not include version numbers.

Incorrect

```
build-v2.ts

deploy-final.js

component-new.py
```

Versioning belongs in Git history, not filenames.

---

# Temporary Scripts

Temporary scripts should never remain in the repository.

If temporary execution is required

```
local/

↓

temporary/

↓

delete after use
```

Temporary scripts must never become production assets.

---

# AI Responsibilities

## Claude

Generate repository-compliant script names that clearly communicate purpose.

---

## ChatGPT

Recommend standardized naming conventions and documentation.

---

## GitHub Copilot

Generate new scripts using approved naming standards.

---

## Figma MCP

Reference script names consistently when interacting with design automation workflows.

---

## Ponytail

Index script names and aliases for semantic retrieval.

---

## Graphiti

Maintain relationships between script names, workflows, packages, and repository assets.

---

# Repository Rules

Every script must

✓ Use lowercase

✓ Use hyphen-separated names

✓ Begin with an approved verb

✓ Clearly identify the target

✓ Avoid abbreviations where possible

✓ Avoid version numbers

✓ Follow repository naming standards

---

# Success Criteria

The Script Naming System is successful when

• Every script can be understood from its filename.

• Naming remains consistent across the repository.

• AI systems locate scripts efficiently.

• Developers can predict script responsibilities.

• Repository maintenance remains simple as the number of scripts grows.

---

# Script Naming Statement

The Script Naming System establishes the naming standard for every executable script within the Turbo Addons AI Design Operating System.

Its mission is to create a consistent, descriptive, and scalable naming convention that improves discoverability, automation, AI understanding, and long-term repository maintainability while preserving clarity across the entire Turbo Addons ecosystem.

---

# End of Document
