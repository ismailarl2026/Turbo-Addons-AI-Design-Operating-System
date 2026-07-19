# Turbo Addons AI Design Operating System

**File:** Source_of_Truth.md

**Version:** 1.0

---

# Purpose

This document defines the official Source of Truth hierarchy for the Turbo Addons AI Design Operating System.

Every AI system, contributor, automation, and workflow must follow this hierarchy when making decisions.

The Source of Truth hierarchy ensures:

- Consistent AI behavior
- Predictable design generation
- Reliable repository knowledge
- Elimination of conflicting information
- Long-term maintainability

---

# Principle

The repository is the only permanent knowledge source.

AI must never invent knowledge that contradicts the repository.

Whenever multiple sources disagree, the highest-priority source always wins.

---

# Source of Truth Hierarchy

Priority

```
GitHub Repository

↓

System Documents

↓

Workflow

↓

Widget System

↓

Design System

↓

Rules

↓

Specifications

↓

Templates

↓

Knowledge Base

↓

Datasets

↓

Graphiti

↓

Ponytail Retrieval

↓

Claude Reasoning

↓

Figma MCP Output
```

---

# Level 1

## GitHub Repository

The repository is the permanent knowledge source.

Everything important must exist inside GitHub.

Examples

- Rules
- Widgets
- Design System
- Templates
- Documentation
- Metadata

If repository documentation exists,

AI must follow it.

---

# Level 2

## 00_System

System documents define repository behavior.

Examples

Architecture

Mission

Vision

Execution Order

Dependency Map

Naming Convention

Repository Guidelines

These documents override all lower-level documents.

---

# Level 3

## Workflow

Workflow determines

- execution order
- generation pipeline
- loading sequence

Workflow cannot override System.

---

# Level 4

## Widget System

Widget documentation is the official source for

- Widget capabilities
- Widget limitations
- Widget combinations
- Widget mapping

AI must never invent widget features.

---

# Level 5

## Design System

The Design System defines

- Colors
- Typography
- Components
- Tokens
- Variables
- Layouts

Design decisions must follow the Design System.

---

# Level 6

## Rules

Rules define

- UX
- Accessibility
- AI behavior
- Figma behavior
- Component behavior

Rules override templates.

---

# Level 7

## Specifications

Specifications define

- spacing
- responsiveness
- breakpoints
- interaction

Specifications override templates.

---

# Level 8

## Templates

Templates provide implementation examples.

Templates are not system rules.

Templates may evolve without changing repository architecture.

---

# Level 9

## Knowledge Base

Knowledge Base contains

- UX
- Psychology
- Marketing
- Design principles
- Best practices

Knowledge supports decisions.

Knowledge does not override rules.

---

# Level 10

## Datasets

Datasets provide metadata.

Examples

Widget Metadata

Section Metadata

Template Metadata

Datasets support AI retrieval.

---

# Level 11

## Graphiti

Graphiti stores relationships.

Graphiti does not become the primary source of truth.

Graphiti only connects repository knowledge.

---

# Level 12

## Ponytail

Ponytail discovers context.

Ponytail does not create knowledge.

Ponytail retrieves repository knowledge.

---

# Level 13

## Claude

Claude reasons using repository knowledge.

Claude should never replace repository knowledge.

Claude should never invent undocumented repository rules.

---

# Level 14

## Figma MCP

Figma MCP implements design.

Figma MCP is an output layer.

It does not define knowledge.

---

# Conflict Resolution

If two sources disagree,

always choose the higher priority source.

Example

Repository

↓

Graphiti

Repository wins.

Example

Design System

↓

Template

Design System wins.

Example

Rules

↓

Knowledge Base

Rules win.

---

# AI Responsibilities

## Claude

Must always verify repository knowledge before reasoning.

---

## Ponytail

Must retrieve the most relevant repository documents.

---

## Graphiti

Must connect repository knowledge.

Must not replace repository documentation.

---

## Figma MCP

Must implement repository decisions.

---

# Repository Update Rule

Whenever repository documentation changes,

Graphiti should refresh relationships.

Ponytail should rebuild context.

Claude should use the latest repository version.

---

# Validation Checklist

Before generating UI verify

✓ Repository exists

✓ Widget documentation exists

✓ Design System loaded

✓ Rules loaded

✓ Specifications loaded

✓ Template found

✓ Knowledge retrieved

---

# Things That Are Never Allowed

❌ AI inventing widget behavior

❌ Ignoring repository rules

❌ Hardcoded design decisions

❌ Overriding Design System

❌ Conflicting documentation

❌ Multiple sources of truth

---

# Success Criteria

The Source of Truth is successful when

- Every AI tool retrieves the same knowledge.
- Repository knowledge remains authoritative.
- Design decisions are consistent.
- Templates remain reproducible.
- Knowledge conflicts are eliminated.

---

# End of Document