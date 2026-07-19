# Turbo Addons AI Design Operating System

**File:** Dependency_Map.md

**Version:** 1.0

---

# Purpose

This document defines the dependency relationships between all repository packages.

Dependencies determine:

- Execution order
- Context loading
- AI reasoning
- Graph relationships
- Repository scalability

This document is the official dependency reference for Claude, Ponytail, Graphiti, and Figma MCP.

---

# Dependency Philosophy

Dependencies always flow in one direction.

```
System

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

AI

↓

Automation

↓

Scripts

↓

Datasets

↓

Graph
```

Dependencies must never flow upward.

Circular dependencies are prohibited.

---

# Package Dependency Overview

| Package | Depends On |
|----------|------------|
| 00_System | None |
| 01_Workflow | 00_System |
| 02_Widget_System | 00_System, 01_Workflow |
| 03_Design_System | 00_System, 02_Widget_System |
| 04_Rules | 00_System, 03_Design_System |
| 05_Specifications | 02_Widget_System, 03_Design_System, 04_Rules |
| 06_Templates | 02_Widget_System, 03_Design_System, 04_Rules, 05_Specifications |
| 07_Knowledge_Base | All above packages |
| 08_AI | All above packages |
| 09_Automation | 08_AI |
| 10_Scripts | 08_AI, 09_Automation |
| 11_Datasets | 02_Widget_System, 03_Design_System, 06_Templates |
| 12_Graph | All repository packages |

---

# Dependency Diagram

```
00_System
      │
      ▼
01_Workflow
      │
      ▼
02_Widget_System
      │
      ▼
03_Design_System
      │
      ▼
04_Rules
      │
      ▼
05_Specifications
      │
      ▼
06_Templates
      │
      ▼
07_Knowledge_Base
      │
      ▼
08_AI
      │
      ▼
09_Automation
      │
      ▼
10_Scripts
      │
      ▼
11_Datasets
      │
      ▼
12_Graph
```

---

# Widget Dependency

Templates must never access widgets directly.

Correct flow

```
Template

↓

Specification

↓

Widget System

↓

Design System
```

---

# Design Dependency

Components depend on

```
Colors

Typography

Spacing

Grid

Tokens

Variables
```

Components must never define their own foundations.

---

# Template Dependency

Every template depends on

- Widget System
- Design System
- Rules
- Specifications
- Knowledge Base

No template may bypass these packages.

---

# AI Dependency

Claude depends on

- Workflow
- Widget System
- Design System
- Rules
- Specifications
- Templates
- Knowledge Base

Claude never bypasses repository knowledge.

---

# Ponytail Dependency

Ponytail reads

- Folder structure
- File names
- Dependencies
- Repository hierarchy

Ponytail never generates knowledge.

---

# Graphiti Dependency

Graphiti indexes

- Markdown
- Metadata
- Relationships
- Widgets
- Templates
- Components
- Sections

Graphiti depends on repository structure remaining stable.

---

# Figma MCP Dependency

Figma MCP depends on

- Claude reasoning
- Widget selection
- Design System
- Specifications

Figma MCP should never invent components.

---

# Rules

Dependencies must

- Flow downward
- Be documented
- Remain predictable
- Avoid duplication
- Avoid circular references

---

# Validation Checklist

Before adding a dependency verify

- Is it necessary?
- Does it create a circular dependency?
- Can it be simplified?
- Is it documented?
- Will AI understand it?

---

# Success Criteria

The dependency map is successful when

- Every package has a clear dependency chain.
- AI loads only the required context.
- Repository growth does not create dependency conflicts.
- New packages integrate without restructuring existing packages.

---

# End of Document