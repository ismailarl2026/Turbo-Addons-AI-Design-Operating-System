# Turbo Addons AI Design Operating System

**File:** File_Organization.md

**Version:** 1.0

---

# Purpose

This document defines the official file organization standards for the Turbo Addons AI Design Operating System.

Every file in the repository must follow these standards.

The goal is to ensure:

- Predictable repository structure
- AI-friendly navigation
- Faster context loading
- Better maintainability
- Reusable knowledge

---

# Organization Philosophy

Every file should have **one responsibility**.

Never combine unrelated knowledge into a single document.

Good

```
Pricing_Table_Pro.md

Hero_Slider.md

Insurance_Homepage.md
```

Bad

```
Widgets.md

Everything.md

Notes.md

Final.md
```

---

# Repository Hierarchy

```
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

08_AI

↓

09_Automation

↓

10_Scripts

↓

11_Datasets

↓

12_Graph
```

Each folder has a single responsibility.

---

# File Categories

Repository files belong to one of the following categories.

- Documentation
- Workflow
- Widget
- Design System
- Rule
- Specification
- Template
- Knowledge
- Dataset
- Script
- Configuration

Never mix categories.

---

# One File One Topic

Every Markdown document should focus on one subject.

Example

```
Advanced_Heading.md

Only explains Advanced Heading.
```

Do not combine

```
Advanced Heading

Pricing Table

Hero Slider

Accordion

into one file.
```

---

# File Size Guidelines

Markdown

Recommended

```
300–1500 lines
```

Split documents when they become too large.

---

# Folder Ownership

Each folder owns its own knowledge.

Example

```
02_Widget_System

↓

Everything about widgets.
```

Do not place widget documentation elsewhere.

---

# Documentation Structure

Every documentation file should contain

```
Purpose

Overview

Rules

Examples

Validation

Best Practices

References
```

Use consistent headings.

---

# Widget Organization

Every widget has its own file.

Example

```
Content/

Advanced_Heading.md

Hero_Slider.md

Fancy_Card.md
```

---

# Design System Organization

Separate by responsibility.

Example

```
Foundations/

Typography/

Spacing/

Components/

Layouts/

Patterns/

Sections/

Templates/
```

Never place components inside Foundations.

---

# Rules Organization

Separate by domain.

```
AI/

Claude/

Graphiti/

Ponytail/

UX/

Accessibility/
```

---

# Template Organization

Group by niche.

```
Insurance/

Healthcare/

Agency/

WooCommerce/

Corporate/

SaaS/
```

---

# Knowledge Base Organization

Group by subject.

```
UX_Psychology/

Copywriting/

Design_Principles/

Accessibility/

ThemeForest/

Case_Studies/
```

---

# Dataset Organization

Metadata only.

```
Widget_Metadata.json

Component_Metadata.json

Section_Metadata.json

Template_Metadata.json
```

---

# Script Organization

Python utilities only.

```
graphiti_sync.py

widget_mapper.py

build_templates.py

validate_repository.py
```

Scripts should never contain documentation.

---

# Configuration Files

Store configuration separately.

Examples

```
config.yaml

graphiti.yaml

widget_mapping.yaml
```

Never mix configuration with documentation.

---

# README Policy

Every major folder must include a README.md.

Purpose of README

- Explain folder purpose
- Explain contents
- Explain dependencies
- Explain update rules

---

# AI Optimization

Files should be optimized for

- Claude
- Ponytail
- Graphiti

Requirements

- Clear titles
- Predictable headings
- Short sections
- Minimal duplication

---

# Duplicate Prevention

Do not duplicate information.

Instead

Reference the original document.

Repository knowledge should have one authoritative source.

---

# File Dependencies

A file may depend on another file.

Dependencies should always move downward.

Example

```
Workflow

↓

Widget System

↓

Design System

↓

Rules

↓

Templates
```

Never create circular dependencies.

---

# Archive Policy

Deprecated files should be moved to

```
Archive/
```

Never delete repository history without review.

---

# Validation Checklist

Before adding a file verify

- Correct folder
- Correct name
- Single responsibility
- No duplication
- AI readable
- Human readable
- Repository compliant

---

# Success Criteria

The repository is considered well organized when

- Files are easy to find.
- Folder purposes are obvious.
- AI retrieves correct documents.
- Documentation is not duplicated.
- Every file has a single responsibility.
- Repository growth remains manageable.

---

# End of Document