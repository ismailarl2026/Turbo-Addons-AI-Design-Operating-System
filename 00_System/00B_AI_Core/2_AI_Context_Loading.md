# Turbo Addons AI Design Operating System

**File:** AI_Context_Loading.md

**Version:** 1.0

---

# Purpose

This document defines the official context loading strategy for the Turbo Addons AI Design Operating System.

Its objective is to ensure that AI loads only the knowledge required for the current task instead of the entire repository.

Efficient context loading improves:

- Response quality
- Token efficiency
- Repository scalability
- AI consistency
- Knowledge retrieval

---

# Core Principle

Never load the entire repository.

Always load only the minimum required context.

```
Small Context

↓

Better Reasoning

↓

Better Output
```

---

# Context Loading Pipeline

```
User Request

↓

Intent Detection

↓

Repository Search

↓

Dependency Discovery

↓

Context Selection

↓

Knowledge Validation

↓

Claude

↓

Output
```

---

# AI Responsibilities

## Ponytail

Responsible for

- Repository search
- File discovery
- Dependency discovery
- Context filtering

Ponytail decides

"What should be loaded?"

---

## Graphiti

Responsible for

- Similar knowledge
- Historical relationships
- Related widgets
- Related templates

Graphiti decides

"What is connected?"

---

## Claude

Responsible for

- Reading context
- Understanding context
- Applying context

Claude decides

"What should be built?"

---

# Loading Priority

Always load in this order.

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
```

---

# Required Context

Every request loads

- System
- Workflow
- Widget System
- Design System

These packages are mandatory.

---

# Conditional Context

Load only when necessary.

Examples

Insurance request

Load

```
Insurance Templates

Insurance UX

Insurance Widgets

Insurance Layouts
```

Do not load

```
Restaurant

Education

Travel
```

---

# Widget Context

For every section

Load

- Widget documentation
- Widget mapping
- Compatible widgets
- Widget limitations

Never load unrelated widgets.

---

# Design System Context

Always load

- Colors
- Typography
- Components
- Tokens
- Variables
- Grid
- Spacing

---

# Rule Context

Load only applicable rules.

Examples

Landing Page

↓

Landing Rules

Accessibility

↓

Accessibility Rules

Figma

↓

Figma Rules

---

# Template Context

Find similar templates.

Priority

```
Same Industry

↓

Same Layout

↓

Same Widget

↓

Similar UX
```

---

# Graphiti Context

Retrieve

- Similar Sections
- Similar Components
- Related Widgets
- Previous Projects

Do not retrieve unrelated memories.

---

# Context Filtering

Remove

- Deprecated documents
- Duplicate documentation
- Old versions
- Archived files
- Unrelated industries

---

# Maximum Context

The context package should contain only files required to complete the task.

Quality is more important than quantity.

---

# Context Validation

Before reasoning verify

✓ Repository version

✓ Widget version

✓ Design System version

✓ Rules version

✓ Template version

---

# Context Refresh

Reload context when

- Repository changes
- Project changes
- Brand changes
- Widget changes
- User changes requirements

---

# Repository Search Strategy

Search order

```
Exact Match

↓

Category Match

↓

Industry Match

↓

Related Files

↓

Graphiti Similarity
```

---

# Dependency Loading

If a file depends on another file,

Load the dependency first.

Example

```
Pricing Template

↓

Pricing Widget

↓

Pricing Component

↓

Spacing Tokens
```

---

# Context Reuse

Reuse previously loaded context whenever possible.

Avoid loading duplicate information.

---

# Prohibited Actions

Never

- Load the entire repository
- Ignore dependencies
- Load deprecated files
- Use archived templates
- Skip Design System
- Skip Widget documentation

---

# Success Criteria

The context loading system is successful when

- Claude receives only relevant knowledge.
- Ponytail retrieves the correct files.
- Graphiti enhances context with meaningful relationships.
- Token usage remains efficient.
- Repository scalability is maintained.

---

# End of Document