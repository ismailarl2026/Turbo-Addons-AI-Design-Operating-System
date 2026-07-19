# Turbo Addons AI Design Operating System

**File:** AI_Priority_System.md

**Version:** 1.0

---

# Purpose

This document defines the official priority system used by the Turbo Addons AI Design Operating System.

The priority system ensures that Claude, Ponytail, Graphiti, and Figma MCP always make consistent decisions when multiple sources of information are available.

This document eliminates ambiguity by defining exactly what information has the highest authority.

---

# Core Principle

The AI must always prioritize repository knowledge over generated assumptions.

The AI must never ignore higher-priority knowledge in favor of lower-priority information.

---

# Priority Philosophy

Every AI decision follows one rule.

```
Higher Priority

↓

Lower Priority

↓

AI Decision

↓

Figma Output
```

Only after all higher-priority sources have been checked may lower-priority sources be used.

---

# Global Priority Order

```
1. User Requirements

↓

2. Repository System

↓

3. Workflow

↓

4. Widget System

↓

5. Design System

↓

6. Rules

↓

7. Specifications

↓

8. Templates

↓

9. Knowledge Base

↓

10. Datasets

↓

11. Graphiti

↓

12. Ponytail

↓

13. Claude Reasoning

↓

14. Figma MCP
```

---

# Priority Level 1

## User Requirements

The user's explicit requirements always have the highest priority unless they conflict with repository rules.

Examples

- Business type
- Industry
- Brand identity
- Required pages
- Required widgets
- Design direction

---

# Priority Level 2

## Repository System

Repository architecture controls

- System behavior
- AI execution
- Naming
- Dependencies
- Repository standards

Nothing overrides System documents.

---

# Priority Level 3

## Workflow

Workflow determines

- execution order
- loading sequence
- generation sequence

Workflow overrides implementation details.

---

# Priority Level 4

## Widget System

Widget documentation defines

- Capabilities
- Limitations
- Compatible widgets
- Supported layouts
- Widget mapping

AI must never invent widget functionality.

---

# Priority Level 5

## Design System

Always prioritize

- Design Tokens
- Variables
- Components
- Typography
- Colors
- Grid
- Spacing

Visual consistency depends on this package.

---

# Priority Level 6

## Rules

Rules define

- UX
- Accessibility
- AI
- Repository
- Widget behavior

Rules override templates.

---

# Priority Level 7

## Specifications

Specifications define

- Technical implementation
- Responsive behavior
- Breakpoints
- Layout measurements

---

# Priority Level 8

## Templates

Templates provide implementation examples.

Templates are reusable references.

Templates never override Rules or the Design System.

---

# Priority Level 9

## Knowledge Base

Contains

- UX Psychology
- Copywriting
- Marketing
- Accessibility
- Best Practices

Knowledge supports design decisions.

---

# Priority Level 10

## Datasets

Datasets provide

- Metadata
- Relationships
- Categories
- Statistics

Datasets improve retrieval.

---

# Priority Level 11

## Graphiti

Graphiti enhances AI through

- Similar templates
- Related widgets
- Historical relationships
- Component relationships

Graphiti does not define repository truth.

---

# Priority Level 12

## Ponytail

Ponytail controls

- Repository search
- Context loading
- Dependency discovery

Ponytail improves retrieval efficiency.

---

# Priority Level 13

## Claude

Claude is responsible for

- Reasoning
- Planning
- Decision making

Claude must always follow repository knowledge.

Claude must never replace repository knowledge.

---

# Priority Level 14

## Figma MCP

Figma MCP is the implementation layer.

Responsibilities

- Create Components
- Generate Pages
- Build Auto Layout
- Apply Variables
- Organize Layers

Figma MCP never changes repository knowledge.

---

# Widget Priority

When selecting widgets

```
Official Turbo Addons Widget

↓

Compatible Turbo Widget

↓

Widget Combination

↓

Custom Component
```

Custom UI is always the final option.

---

# Component Priority

```
Existing Component

↓

Existing Variant

↓

Existing Pattern

↓

New Component
```

Reuse before create.

---

# Template Priority

```
Exact Industry

↓

Similar Industry

↓

Similar Layout

↓

Similar Widget

↓

New Template
```

---

# Design Token Priority

```
Existing Token

↓

Existing Variable

↓

Approved New Token
```

Hardcoded values are prohibited.

---

# Context Priority

Always load

```
System

↓

Workflow

↓

Widget System

↓

Design System
```

Load optional context only when required.

---

# Conflict Resolution

When conflicts occur

```
Higher Priority Source

↓

Lower Priority Source

↓

Repository Decision
```

Examples

Repository

↓

Template

Repository wins.

Rules

↓

Knowledge Base

Rules win.

Widget Documentation

↓

Claude Suggestion

Widget Documentation wins.

---

# AI Decision Rules

Before every decision verify

✓ User Requirement

✓ Repository

✓ Widget

✓ Design System

✓ Rules

✓ Specifications

✓ Templates

Only then continue.

---

# Priority Validation Checklist

Before generating any design

✓ Correct workflow loaded

✓ Correct widgets selected

✓ Design System loaded

✓ Rules applied

✓ Templates verified

✓ Context validated

✓ Repository version checked

---

# Success Criteria

The priority system is successful when

- Repository knowledge always takes precedence.
- AI decisions remain consistent.
- Widget selection is predictable.
- Design System integrity is preserved.
- Context loading remains efficient.
- Generated templates are reproducible.
- Conflicting decisions are eliminated.

---

# Priority Statement

The Turbo Addons AI Design Operating System always prioritizes repository knowledge over generated assumptions.

Every AI decision must be transparent, explainable, and reproducible by following the official priority hierarchy.

---

# End of Document