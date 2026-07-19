# Turbo Addons AI Design Operating System

File: Repository_Guidelines.md

Version: 1.0

---

# Purpose

This document defines the global repository standards for the Turbo Addons AI Design Operating System.

Every contributor, AI system, automation, and future repository update must follow these guidelines.

These rules apply to the entire repository.

---

# Repository Goal

The repository is the single source of truth for:

- Workflow
- Widget System
- Design System
- Rules
- Specifications
- Templates
- Knowledge Base
- AI Configuration
- Graph Structure

No knowledge should exist outside the repository.

---

# Repository Principles

The repository follows these principles.

## 1. Repository First

GitHub is the permanent knowledge source.

Claude, Ponytail, and Graphiti must retrieve knowledge from the repository before making decisions.

---

## 2. Widget First

Turbo Addons widgets are the implementation layer.

Every generated template must prioritize existing Turbo Addons widgets.

Custom components may only be created when no suitable widget exists.

---

## 3. Design System First

Every design must inherit from the Design System.

No isolated components.

No duplicated design tokens.

No hardcoded values.

---

## 4. Reuse Before Create

Before creating a new:

- Component
- Section
- Pattern
- Layout
- Template

AI must search for an existing reusable version.

---

## 5. Knowledge Before Assumption

AI must never invent repository knowledge.

If documentation exists,

follow it.

If documentation does not exist,

create it.

---

# Repository Structure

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

Every package has a unique responsibility.

Packages should not duplicate each other.

---

# File Rules

Every file must:

- Have one clear responsibility.
- Be self-contained.
- Be reusable.
- Be searchable.
- Be easy for AI to understand.
- Follow consistent formatting.

---

# Folder Rules

Folders should group similar knowledge.

Avoid deeply nested structures unless required.

Each folder should include a `README.md` describing its purpose.

---

# Naming Rules

Use:

- PascalCase for folder names when appropriate.
- Descriptive names.
- English only.
- No abbreviations unless widely accepted.

Examples

Good

```
Design_System
Widget_System
Knowledge_Base
Pricing_Table_Pro.md
Hero_Slider.md
```

Bad

```
DS
temp
new
abc
test2
```

---

# Documentation Rules

Every document should answer:

- What?
- Why?
- How?
- When?
- Dependencies
- Validation

Avoid unnecessary repetition.

---

# AI Compatibility

Every document should be readable by:

- Claude
- Ponytail
- Graphiti

Use predictable headings.

Avoid ambiguous language.

---

# Widget Guidelines

Every widget must have:

- Purpose
- Category
- Use Cases
- Supported Sections
- Compatible Widgets
- Design Notes
- Accessibility Notes
- Responsive Notes

---

# Design System Guidelines

The Design System controls:

- Colors
- Typography
- Spacing
- Grid
- Radius
- Shadows
- Components
- Layouts
- Sections

No template may bypass the Design System.

---

# Template Guidelines

Every template must include:

- Project Brief
- Widget Mapping
- Section Flow
- Layout Structure
- Design Tokens
- Responsive Behavior

---

# Widget Traceability

Every Figma section must identify the Turbo Addons widgets used.

Example

```
Section / Hero

Widget / Hero Slider

Widget / Advanced Heading

Widget / Icon Button
```

No unnamed layers.

No anonymous components.

---

# Version Control

Every meaningful change must be committed.

Commit messages should clearly describe the update.

Example

```
Add Insurance Hero template

Improve Pricing widget documentation

Update Design Tokens

Fix Widget Mapping
```

---

# Repository Quality Standards

Every contribution should improve:

- Consistency
- Reusability
- Documentation
- AI Readability
- Design Quality
- Commercial Value

---

# Things That Are Not Allowed

- Duplicate documentation
- Duplicate components
- Hardcoded styles
- Random file placement
- Unnamed layers
- Custom widgets when Turbo Addons widgets exist
- Breaking repository structure
- Ignoring Design System rules

---

# Repository Success Criteria

The repository is considered healthy when:

- Knowledge is organized.
- AI retrieves correct information.
- Templates remain consistent.
- Widgets are reusable.
- Documentation stays current.
- New contributors can understand the structure quickly.

---

# End of Document