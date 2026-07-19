# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Data Display

**File:** Tag.md

**Component ID:** CMP-DSP-018

**Version:** 1.0.0

---

# Purpose

The Tag component represents descriptive metadata that classifies, groups, or labels content.

Unlike Chips, Tags are primarily informational and are not intended to represent user selections or interactive controls. They help users discover related content through categorization.

Tags are commonly used for blog posts, products, portfolios, documentation, WooCommerce stores, news articles, knowledge bases, courses, and search indexing.

---

# Objective

The Tag component answers one question.

> How should metadata labels be presented consistently for content classification and discovery?

Every Tag should be

Meaningful

↓

Compact

↓

Readable

↓

Accessible

↓

Responsive

↓

Reusable

↓

Repository Compliant

---

# Philosophy

Tags organize information.

Users should immediately understand

Category

↓

Topic

↓

Relationship

↓

Classification

↓

Grouping

↓

Search Context

A Tag should improve discoverability without distracting from primary content.

---

# Component Hierarchy

```
Data Display

↓

Tag

↓

Tag Group

↓

Applications
```

Tag is the primary content classification component.

---

# Component Anatomy

```
Tag

├── Container

├── Label

├── Leading Icon (Optional)

├── Counter (Optional)

├── Status Indicator (Optional)

└── Link (Optional)
```

---

# Component Composition

Tag may contain

Text

↓

Icon

↓

Counter

↓

Status Dot

↓

Emoji

↓

Hyperlink

↓

Custom Prefix

↓

Custom Suffix

---

# Component Purpose

Represent

Categories

↓

Topics

↓

Keywords

↓

Industries

↓

Technologies

↓

Skills

↓

Authors

↓

Collections

↓

Departments

↓

Product Types

↓

Article Labels

↓

Documentation Sections

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| label | String | ✅ | — |
| variant | Enum | No | Soft |
| color | Token | No | Neutral |
| icon | Boolean | No | false |
| counter | Number | No | None |
| clickable | Boolean | No | false |
| removable | Boolean | No | false |
| size | Enum | No | Medium |
| rounded | Boolean | No | true |

---

# Supported Variants

```
Soft

↓

Solid

↓

Outlined

↓

Ghost

↓

Minimal

↓

Linked

↓

Category

↓

Keyword

↓

Topic
```

---

# Supported Semantic Types

```
Primary

↓

Secondary

↓

Success

↓

Warning

↓

Danger

↓

Info

↓

Neutral
```

Repository colors must come from Design Tokens.

---

# Supported Sizes

```
Extra Small

↓

Small

↓

Medium

↓

Large
```

---

# Supported States

```
Default

↓

Hover

↓

Focused

↓

Active

↓

Disabled

↓

Loading
```

---

# Behaviour

Render Tag

↓

Display Classification

↓

Navigate (Optional)

↓

Update Metadata

↓

Maintain Layout

Tags should always communicate one classification.

---

# Content Rules

Recommended content

One Word

↓

Short Phrase

↓

Category

↓

Keyword

↓

Technology

↓

Industry

↓

Author

Recommended length

```
1–30 characters
```

---

# Accessibility

Requirements

```html
<a
class="ta-tag"
href="/category/design">

Design

</a>
```

Support

Semantic HTML

↓

Meaningful Labels

↓

Visible Focus

↓

Keyboard Navigation

↓

Screen Readers

↓

Touch Accessibility

↓

WCAG 2.2 AA Compliance

Interactive Tags should be implemented using semantic links or buttons.

---

# Keyboard Navigation

Support

```
Tab

↓

Shift + Tab

↓

Enter

↓

Space
```

Interactive Tags should follow standard link behavior.

---

# Responsive Behaviour

Support

Desktop

↓

Laptop

↓

Tablet

↓

Mobile

↓

Foldables

↓

Landscape

↓

Portrait

Responsive Adaptation

↓

Flexible Width

↓

Wrap Within Groups

↓

Adaptive Padding

↓

Responsive Typography

Tag groups should wrap naturally across screen sizes.

---

# Motion Rules

Support

Hover

↓

Fade

↓

Color Transition

↓

Focus Transition

↓

Reduced Motion

Animation duration

```
100–180ms
```

Motion should provide subtle interaction feedback.

---

# Design Tokens

Use repository tokens only

Color

↓

Typography

↓

Spacing

↓

Radius

↓

Border

↓

Shadow

↓

Opacity

↓

Motion

↓

Focus Ring

Hardcoded values are prohibited.

---

# Events

Supported events

```
click

↓

hover

↓

focus

↓

blur

↓

navigate

↓

update
```

---

# HTML Structure

```html
<a
class="ta-tag"
href="/tags/elementor">

Elementor

</a>
```

---

# CSS Architecture

```css
.ta-tag

.ta-tag__icon

.ta-tag__label

.ta-tag__counter

.ta-tag--soft

.ta-tag--solid

.ta-tag--outlined

.ta-tag--linked

.ta-tag--disabled
```

---

# Figma Implementation

Use

Component Set

↓

Variants

↓

Variables

↓

Auto Layout

↓

Component Properties

↓

Developer Mode

---

# Elementor Mapping

Widget

```
Tag
```

Controls

Label

↓

Variant

↓

Color

↓

Icon

↓

Link

↓

Counter

↓

Typography

↓

Spacing

↓

Responsive Controls

↓

Accessibility

---

# Turbo Addons Mapping

Widget

```
Turbo Tag
```

Repository Features

Dynamic Taxonomies

↓

WooCommerce Categories

↓

Post Tags

↓

Custom Taxonomies

↓

Responsive Layout

↓

Accessibility

↓

Design Tokens

↓

Preset Library

↓

Global Styles

---

# AI Generation Rules

AI should

Generate semantic Tag components

↓

Use concise labels

↓

Support taxonomy relationships

↓

Generate accessible links

↓

Support responsive layouts

↓

Respect Design Tokens

↓

Respect repository naming

Never use Tags as replacements for Buttons or Chips.

---

# Dependencies

Depends On

Typography System

↓

Icon

↓

Accessibility Rules

↓

Responsive Rules

↓

Design Tokens

---

# Usage Guidelines

Use Tags for

Blog Categories

↓

Product Categories

↓

Technologies

↓

Topics

↓

Skills

↓

Industries

↓

Authors

↓

Knowledge Base

↓

Documentation

↓

Content Discovery

Each Tag should represent one metadata classification.

---

# Anti Patterns

Never

❌ Display long sentences

❌ Mix multiple categories

❌ Replace filters with Tags

❌ Depend only on color

❌ Ignore accessibility

❌ Create oversized Tags

❌ Use Tags as primary navigation

---

# Examples

Good

```
Elementor

↓

UI Design

↓

Insurance

↓

Business

↓

WooCommerce

↓

Tutorial

↓

Featured
```

Poor

```
This article explains everything about website development

↓

Multiple unrelated labels

↓

Random decorative text
```

Tags should improve organization and content discovery.

---

# Repository Dependencies

Tag inherits

00_System

↓

01_Repository

↓

02_Design_System

↓

03_Patterns

↓

04_Rules

↓

05_Specifications

↓

06_Components

↓

Data Display

---

# AI Responsibilities

## Claude

Generate semantic, accessible Tag components following repository standards.

Always preserve taxonomy clarity, responsive behavior, and semantic relationships.

Never generate Tags that function as interactive filters unless explicitly configured.

---

## Ponytail

Index

Tag

Category

Keyword

Topic

Metadata

Taxonomy

Dependencies

Repository References

---

## Graphiti

Track

Content Relationships

Taxonomies

Metadata

Knowledge Graph

---

## GitHub

Maintain

Documentation

Implementation

Version History

Release Notes

Component Updates

---

## Figma MCP

Generate

Component Set

Variants

Auto Layout

Variables

Interactive States

Component Properties

Developer Notes

from the approved Tag specification.

---

# Repository Metadata

Document ID

CMP-DSP-018

↓

Category

Data Display

↓

Version

1.0.0

↓

Repository Version

Current

↓

Status

Approved

↓

Approval

Production Ready

---

# Validation Checklist

Before approval verify

✓ Tag Structure

✓ Semantic Meaning

✓ Taxonomy Support

✓ Responsive Behaviour

✓ Accessibility

✓ Design Tokens

✓ CSS Naming

✓ Figma Mapping

✓ AI Compliance

---

# Approval Status

Draft

↓

Review

↓

Approved

↓

Repository Standard

↓

Production Ready

---

# Success Criteria

The Tag component is successful when

• Metadata and classifications are communicated clearly.

• Tags improve content organization and discoverability.

• Accessibility and responsive behavior are integrated by default.

• Designers, developers, QA engineers, and AI systems share one standardized Tag implementation.

• Repository standards remain consistent across every Turbo Addons website, application, dashboard, and Elementor widget.

---

# Tag Statement

The Tag component is the metadata classification component of the Turbo Addons AI Design Operating System.

Its mission is to transform categories, keywords, topics, and taxonomies into reusable, scalable, accessible, and production-ready interface elements that improve organization, searchability, and content discovery across every Turbo Addons experience.

---

# End of Document
