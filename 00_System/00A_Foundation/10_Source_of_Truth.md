# Turbo Addons AI Design Operating System

**File:** Source_of_Truth.md

**Version:** 1.0

---

# Purpose

This document defines the official **Source of Truth** hierarchy for the Turbo Addons AI Design Operating System.

Every AI system, contributor, automation, and workflow must follow this hierarchy when making decisions.

The objective is to ensure:

- Consistent AI behavior
- Predictable template generation
- Reliable repository knowledge
- Zero conflicting information
- Long-term maintainability

---

# Core Principle

The GitHub repository is the **only permanent source of truth**.

Claude, Ponytail, Graphiti, Figma MCP, and every future AI agent must retrieve knowledge from this repository.

No AI may invent, modify, or override repository knowledge without an explicit repository update.

---

# Repository First Philosophy

Every design decision must originate from repository documentation.

The repository owns:

- Widget definitions
- Design System
- Rules
- Specifications
- Templates
- UX Knowledge
- AI Configuration
- Metadata

Nothing outside the repository is considered authoritative.

---

# Source of Truth Hierarchy

The following priority order must always be respected.

```
GitHub Repository
        ↓
00_System
        ↓
01_Workflow
        ↓
02_Widget_System
        ↓
03_Design_System
        ↓
04_Rules
        ↓
05_Specifications
        ↓
06_Templates
        ↓
07_Knowledge_Base
        ↓
11_Datasets
        ↓
12_Graph
        ↓
Ponytail
        ↓
Claude
        ↓
Figma MCP
```

Lower levels can consume information from higher levels.

Higher levels must never depend on lower levels.

---

# Priority Levels

## Level 1

### GitHub Repository

GitHub stores the permanent knowledge.

Everything important must exist inside GitHub.

Examples

- Documentation
- Widgets
- Components
- Templates
- Design Tokens
- Rules
- Specifications

---

## Level 2

### 00_System

Defines

- Architecture
- Mission
- Vision
- Execution
- Naming
- Dependencies
- Repository Standards

Nothing may override System documents.

---

## Level 3

### Workflow

Workflow controls

- execution order
- generation pipeline
- context loading

Workflow never overrides System.

---

## Level 4

### Widget System

The Widget System is the official reference for every Turbo Addons widget.

Widget documentation defines

- Purpose
- Capabilities
- Limitations
- Best Practices
- Compatible Widgets

AI must never invent widget functionality.

---

## Level 5

### Design System

The Design System defines

- Colors
- Typography
- Grid
- Components
- Tokens
- Variables
- Patterns
- Layouts

Design consistency always depends on this package.

---

## Level 6

### Rules

Rules define

- UX
- Accessibility
- AI behavior
- Widget behavior
- Repository behavior

Rules override templates.

---

## Level 7

### Specifications

Specifications define

- Breakpoints
- Responsive behavior
- Component sizing
- Layout standards
- Technical implementation

Specifications override templates.

---

## Level 8

### Templates

Templates demonstrate implementation.

Templates are examples.

Templates are **not** repository rules.

---

## Level 9

### Knowledge Base

Contains

- UX
- Psychology
- Marketing
- Copywriting
- Best Practices
- Research

Knowledge supports decisions.

Knowledge does not override Rules or Design System.

---

## Level 10

### Datasets

Datasets provide structured metadata.

Examples

- Widget Metadata
- Component Metadata
- Section Metadata
- Template Metadata

Datasets support AI retrieval.

Datasets do not define repository policy.

---

## Level 11

### Graphiti

Graphiti creates relationships between repository knowledge.

Graphiti

- stores relationships
- stores similarities
- stores memories

Graphiti never replaces repository documentation.

---

## Level 12

### Ponytail

Ponytail retrieves repository context.

Responsibilities

- Search
- Context Loading
- Dependency Discovery
- File Selection

Ponytail never creates knowledge.

---

## Level 13

### Claude

Claude performs reasoning.

Claude

- analyzes requests
- selects widgets
- builds layouts
- plans sections

Claude must never contradict repository knowledge.

---

## Level 14

### Figma MCP

Figma MCP implements designs.

Responsibilities

- Components
- Auto Layout
- Variables
- Pages
- Sections

Figma MCP is an implementation layer only.

---

# Conflict Resolution

Whenever two sources disagree, always use the higher-priority source.

Examples

```
Repository

↓

Graphiti

Repository wins.
```

```
Design System

↓

Template

Design System wins.
```

```
Rules

↓

Knowledge Base

Rules win.
```

```
Widget Documentation

↓

Claude Suggestion

Widget Documentation wins.
```

---

# AI Responsibilities

## Claude

Must

- Read repository first
- Verify Design System
- Verify Widget Library
- Verify Rules
- Follow Specifications

Must never invent undocumented knowledge.

---

## Ponytail

Must

- Search repository
- Retrieve only relevant files
- Respect dependency order

Must never modify repository knowledge.

---

## Graphiti

Must

- Connect entities
- Connect widgets
- Connect layouts
- Connect templates

Must never replace documentation.

---

## Figma MCP

Must

- Build from repository decisions
- Follow widget mappings
- Follow naming standards
- Apply Design Tokens

---

# Repository Update Policy

Whenever repository documentation changes

Graphiti should

- Refresh relationships
- Update entities
- Update graph memory

Ponytail should

- Refresh search index
- Refresh retrieval cache

Claude should

- Use the newest documentation

---

# Validation Checklist

Before generating any design verify

- Repository exists
- System loaded
- Workflow loaded
- Widget documentation loaded
- Design System loaded
- Rules loaded
- Specifications loaded
- Template references found
- Knowledge retrieved

---

# Prohibited Actions

The following actions are never allowed.

❌ Invent widget capabilities

❌ Ignore Design System

❌ Ignore Repository Rules

❌ Override Widget Documentation

❌ Hardcode design decisions

❌ Duplicate repository knowledge

❌ Create conflicting documentation

❌ Rename official Turbo Addons widgets

---

# Success Criteria

The Source of Truth strategy is successful when

- Every AI retrieves identical knowledge.
- Every design follows repository standards.
- Widget usage remains consistent.
- Repository documentation stays authoritative.
- Knowledge conflicts never occur.
- AI reasoning becomes predictable.
- Templates remain reproducible.

---

# Source of Truth Statement

The GitHub repository is the permanent knowledge foundation of the Turbo Addons AI Design Operating System.

Claude reasons from the repository.

Ponytail retrieves from the repository.

Graphiti connects repository knowledge.

Figma MCP implements repository decisions.

Every AI system follows the repository.

The repository follows no AI.

---

# End of Document