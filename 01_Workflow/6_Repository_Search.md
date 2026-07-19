# Turbo Addons AI Design Operating System

**Package:** 01_Workflow

**File:** Repository_Search.md

**Version:** 1.0

---

# Purpose

This document defines the official repository search workflow for the Turbo Addons AI Design Operating System.

Repository Search is responsible for finding the smallest possible set of repository files required to complete a project.

The objective is to maximize

- Accuracy
- Relevance
- Speed
- Context Quality
- AI Performance

Repository Search is executed primarily by Ponytail and enhanced by Graphiti.

---

# Objective

Repository Search answers one question.

> Which repository documents are required for this project?

Only relevant documentation should be loaded.

---

# Workflow Position

```
Project Initialization

↓

Project Analysis

↓

Brand Analysis

↓

Repository Search

↓

Context Loading
```

---

# Search Philosophy

Never search the entire repository.

Search only the packages relevant to the current project.

Smaller context produces better AI reasoning.

---

# Repository Scope

Search only active packages.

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

12_Graph
```

Never search archived folders.

---

# Search Pipeline

```
Receive Project Context

↓

Determine Industry

↓

Determine Website Type

↓

Determine Required Widgets

↓

Determine Required Templates

↓

Determine Required Rules

↓

Determine Required Specifications

↓

Rank Results

↓

Prepare Context Package
```

---

# Search Inputs

Receive

- Project Context
- Industry
- Website Type
- Business Goal
- Brand Profile
- Required Pages
- Required Sections

---

# Search Categories

Repository search consists of

- Workflow Search
- Widget Search
- Design System Search
- Rules Search
- Specification Search
- Template Search
- Knowledge Search
- Dataset Search

---

# Package Priority

Always search in this order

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

11_Datasets
```

---

# Search Priority

Ranking

```
Exact Match

↓

Industry Match

↓

Business Match

↓

Widget Match

↓

Section Match

↓

Template Match

↓

Knowledge Match
```

Exact matches always have highest priority.

---

# Industry Search

Examples

Insurance

↓

Insurance Templates

Insurance Widgets

Insurance UX

Insurance Components

Insurance Rules

---

# Widget Search

Every required section must locate

- Widget Documentation
- Widget Metadata
- Widget Examples
- Widget Compatibility

Example

```
Hero

↓

Hero Slider

↓

Advanced Heading

↓

Icon Button
```

---

# Template Search

Search order

```
Exact Industry

↓

Exact Layout

↓

Same Conversion Goal

↓

Similar Widgets

↓

Similar Design
```

Reuse before create.

---

# Rules Search

Load only required rules.

Example

Landing Page

↓

Landing Rules

Accessibility

↓

Accessibility Rules

Elementor

↓

Elementor Rules

---

# Specification Search

Search

- Grid
- Breakpoints
- Typography
- Responsive
- Auto Layout

Only relevant specifications.

---

# Knowledge Search

Search

- UX Psychology
- CTA Strategy
- Copywriting
- Marketing
- Accessibility

Knowledge supports reasoning.

---

# Metadata Search

Retrieve

- Widget Metadata
- Template Metadata
- Section Metadata
- Component Metadata

Metadata improves search accuracy.

---

# Dependency Search

Whenever a file is selected

Automatically retrieve

```
Parent

↓

Dependencies

↓

Children

↓

Related Files
```

Never load isolated files.

---

# Search Filters

Always exclude

- Draft
- Archive
- Deprecated
- Experimental
- Temporary
- Duplicate

Only production documentation should remain.

---

# Context Size

The final context should contain

Only

- Required files
- Required dependencies
- Required metadata

Nothing more.

---

# Graphiti Enhancement

After repository search

Graphiti retrieves

- Similar Projects
- Similar Templates
- Related Widgets
- Historical Patterns
- Component Relationships

Graphiti enriches search results.

---

# Search Validation

Before context loading verify

✓ Correct Industry

✓ Correct Templates

✓ Correct Widgets

✓ Correct Rules

✓ Correct Design System

✓ Correct Specifications

✓ Dependencies Loaded

---

# Search Output

Repository Search produces

- Selected Packages
- Selected Files
- Selected Templates
- Widget References
- Design System References
- Rules References
- Metadata References

This output becomes the Context Package.

---

# AI Responsibilities

## Ponytail

Responsible for

- Repository Search
- File Ranking
- Dependency Discovery
- Metadata Retrieval

---

## Graphiti

Responsible for

- Relationship Discovery
- Similar Templates
- Similar Widgets
- Historical Knowledge

---

## Claude

Responsible for

- Reading Retrieved Context
- Planning
- Reasoning

---

## Figma MCP

Waits until design generation.

---

# Validation Checklist

Before completion

✓ Search completed

✓ Exact matches prioritized

✓ Dependencies verified

✓ Duplicate files removed

✓ Archived files excluded

✓ Metadata loaded

✓ Graph relationships loaded

---

# Prohibited Actions

Never

❌ Search entire repository

❌ Load archived documentation

❌ Ignore dependencies

❌ Load duplicate files

❌ Ignore Widget Documentation

❌ Ignore Design System

❌ Ignore Rules

---

# Success Criteria

Repository Search is successful when

- Only relevant documentation is retrieved.
- Context size remains minimal.
- Widget documentation is always included.
- Design System files are correctly loaded.
- Dependencies are complete.
- Claude receives a clean, optimized context package.

---

# Repository Search Statement

Repository Search is the intelligence gateway of the Turbo Addons AI Design Operating System.

Its mission is to retrieve the smallest possible high-quality context package that enables Claude to generate consistent, widget-first, production-ready templates while preserving repository efficiency and scalability.

---

# End of Document