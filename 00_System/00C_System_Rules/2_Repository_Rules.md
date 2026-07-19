# Turbo Addons AI Design Operating System

**File:** Repository_Rules.md

**Version:** 1.0

---

# Purpose

This document defines the mandatory repository rules for the Turbo Addons AI Design Operating System.

These rules apply to

- Claude
- Ponytail
- Graphiti
- Figma MCP
- Human Contributors
- Automation Scripts

Every repository update must follow these rules.

---

# Core Principle

The repository is the permanent source of knowledge.

Repository quality is more important than repository size.

Never sacrifice structure for speed.

---

# Repository Principles

Every repository change must be

- Structured
- Documented
- Versioned
- Reviewable
- Reproducible

---

# One Responsibility Rule

Every file must have one responsibility.

Good

```
Hero_Slider.md

Pricing_Table.md

Design_Tokens.md
```

Bad

```
Widgets.md

Notes.md

Everything.md
```

---

# No Duplicate Knowledge

Every piece of knowledge should exist only once.

If the same documentation appears in multiple locations

↓

Move it to the correct location.

↓

Reference it elsewhere.

Never duplicate documentation.

---

# Folder Rules

Every document must belong to the correct package.

Example

```
Widget Documentation

↓

02_Widget_System
```

```
Design Tokens

↓

03_Design_System
```

```
Landing Templates

↓

06_Templates
```

---

# Naming Rules

All files must follow

```
Pascal_Case.md
```

Examples

```
Hero_Slider.md

Widget_Metadata.md

Insurance_Homepage.md
```

Avoid

```
new file.md

test.md

Untitled.md
```

---

# Version Rules

Every document must include

```
Version

Purpose
```

Every change should update the version when appropriate.

---

# Documentation Rules

Every Markdown document should contain

- Purpose
- Rules
- Examples
- Validation
- Success Criteria

Avoid undocumented files.

---

# Widget Rules

Only official Turbo Addons widgets may be documented.

Every widget document should include

- Purpose
- Features
- Limitations
- Best Practices
- Compatible Widgets
- Example Usage

---

# Design System Rules

Never hardcode

- Colors
- Typography
- Radius
- Shadows
- Spacing

Always use Design Tokens.

---

# Template Rules

Every template must

- Follow the Design System
- Use official Turbo Addons widgets
- Follow repository naming
- Support responsiveness
- Pass quality validation

---

# Layer Naming Rules

Every generated Figma file must use

```
Section / Hero

Widget / Hero Slider

Component / Primary Button

Element / Icon
```

Layer names must clearly identify

- Section
- Widget
- Component
- Element

---

# Widget Traceability

Every generated template must provide

Section

↓

Turbo Addons Widget

↓

Component

↓

Layer

Developers should immediately understand which widget builds each section.

---

# Repository Update Rules

Every update must

- Preserve structure
- Preserve history
- Preserve documentation
- Preserve naming standards

Breaking changes require a major version update.

---

# Review Rules

Before merging

Verify

✓ Naming

✓ Version

✓ Folder

✓ Dependencies

✓ Widget references

✓ Design System compliance

✓ Documentation completeness

---

# AI Rules

Claude must never

- Invent repository rules
- Ignore Design System
- Ignore Widget documentation
- Create duplicate files

Ponytail must never

- Retrieve archived files
- Ignore dependencies

Graphiti must never

- Modify repository documentation
- Become the source of truth

Figma MCP must never

- Generate unnamed layers
- Ignore widget mapping

---

# File Creation Rules

Before creating a new document verify

- Does a similar file already exist?
- Can the current file be expanded?
- Does the file belong to the correct package?
- Does the repository already contain this knowledge?

If yes,

Do not create a duplicate.

---

# Archive Rules

Deprecated documentation should move to

```
Archive/
```

Never delete repository history without review.

---

# Security Rules

Never commit

- API Keys
- Tokens
- Passwords
- Secrets
- Local configuration
- Personal information

Always use

```
.env

.gitignore
```

---

# Repository Health Checklist

The repository should always maintain

✓ Modular documentation

✓ Consistent naming

✓ No duplicate knowledge

✓ Clear dependencies

✓ Version tracking

✓ Searchable structure

✓ AI-friendly organization

---

# Success Criteria

The repository is considered healthy when

- Every file has a single responsibility.
- Documentation is easy to locate.
- AI retrieves correct information.
- Widget documentation remains authoritative.
- Design System stays consistent.
- Contributors follow the same standards.
- Repository growth remains organized.

---

# Repository Statement

The Turbo Addons repository is a structured knowledge system, not a collection of files.

Every document exists for a specific purpose.

Every change should improve clarity, consistency, maintainability, and AI reasoning.

Repository quality always takes precedence over repository size.

---

# End of Document