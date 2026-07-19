# Turbo Addons AI Design Operating System

**File:** Ponytail_Architecture.md

**Version:** 1.0

---

# Purpose

This document defines the official architecture, responsibilities, execution model, and operational boundaries of Ponytail within the Turbo Addons AI Design Operating System.

Ponytail is the Repository Intelligence Engine.

Its responsibility is to discover, retrieve, rank, and deliver only the most relevant repository knowledge to Claude.

Ponytail never creates knowledge.

Ponytail never makes design decisions.

Ponytail never generates UI.

---

# Ponytail Role

Ponytail is responsible for

- Repository Search
- Context Retrieval
- Dependency Discovery
- Metadata Lookup
- File Ranking
- Context Packaging

Ponytail answers

> What information should Claude read?

---

# Position In AI Architecture

```
User

↓

Claude

↓

Ponytail

↓

GitHub Repository

↓

Selected Context

↓

Claude

↓

Graphiti

↓

Figma MCP
```

Ponytail is the gateway between the Repository and Claude.

---

# Core Responsibilities

Ponytail must

- Search repository
- Find related documents
- Resolve dependencies
- Rank relevant files
- Filter unnecessary files
- Build optimized context

Ponytail does not perform reasoning.

---

# Repository Scope

Ponytail searches

```
00_System

01_Workflow

02_Widget_System

03_Design_System

04_Rules

05_Specifications

06_Templates

07_Knowledge_Base

11_Datasets
```

Archived folders must not be searched.

---

# Repository Search Strategy

Search order

```
Exact Match

↓

Industry Match

↓

Category Match

↓

Widget Match

↓

Section Match

↓

Template Match

↓

Knowledge Match
```

Always prefer exact matches.

---

# Context Discovery Pipeline

```
Receive Query

↓

Understand Keywords

↓

Search Repository

↓

Resolve Dependencies

↓

Remove Duplicates

↓

Rank Results

↓

Create Context Package

↓

Send To Claude
```

---

# Dependency Discovery

Whenever a file is selected

Its dependencies must also be loaded.

Example

```
Insurance Homepage

↓

Insurance Hero

↓

Hero Slider

↓

Advanced Heading

↓

Typography

↓

Spacing Tokens
```

Dependencies must always be loaded before parent files.

---

# Context Ranking

Ranking priority

```
Exact File

↓

Exact Widget

↓

Exact Industry

↓

Exact Layout

↓

Related Template

↓

Related Knowledge
```

---

# Context Filtering

Always remove

- Duplicate files
- Deprecated files
- Archived files
- Temporary files
- Drafts
- Unrelated industries

Only relevant documentation should remain.

---

# Widget Discovery

When searching widgets

Priority

```
Official Turbo Addons Widget

↓

Compatible Widget

↓

Widget Combination

↓

Related Widget
```

Never recommend unsupported widgets.

---

# Template Discovery

Priority

```
Exact Industry

↓

Same Business

↓

Same Layout

↓

Same Conversion Goal

↓

Related Template
```

---

# Metadata Usage

Ponytail should read

- Widget Metadata
- Component Metadata
- Section Metadata
- Template Metadata

Metadata improves search precision.

---

# Context Package

A context package may contain

- Project Brief
- Brand Identity
- Widget Documentation
- Design System
- Rules
- Specifications
- Template References
- Knowledge Articles

Only the required documents.

---

# Search Optimization

Prefer

- Smaller context
- Higher relevance
- Fewer duplicates
- Better dependencies

Context quality is more important than context quantity.

---

# Integration With Graphiti

After repository search

Graphiti may enrich context using

- Similar widgets
- Related templates
- Previous projects
- Historical relationships

Ponytail remains responsible for repository retrieval.

Graphiti remains responsible for relationship discovery.

---

# Integration With Claude

Claude receives

- Ranked Context
- Dependency Chain
- Widget References
- Template References
- Repository Rules

Claude performs reasoning.

Ponytail does not.

---

# Integration With Figma MCP

Ponytail never communicates directly with Figma MCP.

Flow

```
Ponytail

↓

Claude

↓

Figma MCP
```

---

# Performance Goals

Repository search should

- Minimize token usage
- Reduce duplicate context
- Prioritize exact matches
- Maintain fast retrieval
- Improve reasoning quality

---

# Validation Checklist

Before sending context

✓ Repository Version Verified

✓ Dependencies Loaded

✓ Widget Documents Included

✓ Design System Included

✓ Rules Included

✓ Specifications Included

✓ Templates Verified

✓ Duplicate Files Removed

✓ Archived Files Removed

---

# Ponytail Must Never

Never

❌ Generate UI

❌ Modify Repository

❌ Invent Knowledge

❌ Ignore Dependencies

❌ Load Entire Repository

❌ Recommend Unsupported Widgets

❌ Override Repository Rules

❌ Replace Claude

---

# Success Criteria

Ponytail is successful when

- Claude receives only relevant repository knowledge.
- Repository search is accurate.
- Context size remains minimal.
- Dependencies are complete.
- Widget documentation is always available.
- Design System documents are consistently retrieved.
- Token usage is optimized.

---

# Ponytail Mission

Ponytail is the Repository Intelligence Engine of the Turbo Addons AI Design Operating System.

Its mission is to discover, organize, and deliver the smallest possible high-quality context package that enables Claude to make accurate, repository-driven, and production-ready design decisions.

---

# End of Document