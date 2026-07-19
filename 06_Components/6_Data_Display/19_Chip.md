# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Data Display

**File:** Chip.md

**Component ID:** CMP-DSP-017

**Version:** 1.0.0

---

# Purpose

The Chip component represents a compact, interactive piece of information that users can select, filter, activate, remove, or use as input.

Unlike a Badge, which is primarily informational, a Chip is interactive and participates in user workflows.

Chips are commonly used for filters, tags, search suggestions, categories, selected options, recipients, keywords, and multi-select interfaces.

---

# Objective

The Chip component answers one question.

> How should small interactive values be displayed while supporting user actions?

Every Chip should be

Interactive

↓

Compact

↓

Accessible

↓

Responsive

↓

Reusable

↓

Predictable

↓

Repository Compliant

---

# Philosophy

A Chip represents an actionable value.

Users should immediately understand

Selection State

↓

Meaning

↓

Available Action

↓

Removability

↓

Relationship

↓

Interaction

A Chip should always communicate both information and action.

---

# Component Hierarchy

```
Data Display

↓

Chip

↓

Chip Group

↓

Applications
```

Chip is the foundational interactive metadata component.

---

# Component Anatomy

```
Chip

├── Container

├── Leading Icon (Optional)

├── Avatar (Optional)

├── Label

├── Counter (Optional)

├── Status Dot (Optional)

├── Remove Button (Optional)

└── Focus Ring
```

---

# Component Composition

Chip may contain

Label

↓

Icon

↓

Avatar

↓

Counter

↓

Status Indicator

↓

Remove Button

↓

Tooltip

↓

Custom Prefix

↓

Custom Suffix

---

# Component Purpose

Represent

Filters

↓

Categories

↓

Selected Values

↓

Tags

↓

Search Suggestions

↓

Recipients

↓

Keywords

↓

Topics

↓

Skills

↓

Languages

↓

Attributes

↓

Custom Metadata

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| label | String | ✅ | — |
| variant | Enum | No | Filled |
| selectable | Boolean | No | false |
| selected | Boolean | No | false |
| removable | Boolean | No | false |
| disabled | Boolean | No | false |
| icon | Boolean | No | false |
| avatar | Boolean | No | false |
| counter | Number | No | None |
| size | Enum | No | Medium |

---

# Supported Variants

```
Filled

↓

Outlined

↓

Soft

↓

Elevated

↓

Filter

↓

Input

↓

Suggestion

↓

Choice

↓

Assist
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

Selected

↓

Pressed

↓

Disabled

↓

Loading
```

---

# Behaviour

Render Chip

↓

Receive Interaction

↓

Toggle Selection

↓

Execute Action

↓

Remove (Optional)

↓

Update State

↓

Maintain Layout

Interactive Chips should always provide immediate visual feedback.

---

# Selection Rules

Support

Single Selection

↓

Multiple Selection

↓

Toggle

↓

Filter Selection

↓

Input Selection

↓

Programmatic Selection

Repository default

```
Toggle Selection
```

---

# Removal Rules

Support

Mouse

↓

Keyboard

↓

Touch

↓

Programmatic Removal

↓

Undo (Optional)

The remove action should not trigger chip selection.

---

# Accessibility

Requirements

```html
<button
class="ta-chip"
aria-pressed="false">

Design

</button>
```

Support

Semantic HTML

↓

Keyboard Navigation

↓

Visible Focus

↓

ARIA Pressed

↓

Screen Readers

↓

Touch Accessibility

↓

44×44px Interactive Targets

↓

WCAG 2.2 AA Compliance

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

↓

Delete

↓

Backspace
```

Delete and Backspace remove removable Chips.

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

Text Truncation

↓

Touch Friendly

↓

Adaptive Padding

Chip groups should wrap naturally.

---

# Motion Rules

Support

Hover

↓

Selection

↓

Press

↓

Remove

↓

Fade

↓

Scale

↓

Reduced Motion

Animation duration

```
100–180ms
```

Motion should reinforce interaction.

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

select

↓

deselect

↓

remove

↓

hover

↓

focus

↓

blur

↓

update
```

---

# HTML Structure

```html
<button
class="ta-chip"
aria-pressed="true">

<svg>

</svg>

Design

<span
class="ta-chip__remove">

×

</span>

</button>
```

---

# CSS Architecture

```css
.ta-chip

.ta-chip__icon

.ta-chip__avatar

.ta-chip__label

.ta-chip__counter

.ta-chip__remove

.ta-chip--selected

.ta-chip--outlined

.ta-chip--filter

.ta-chip--disabled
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

Interactive Components

↓

Component Properties

↓

Developer Mode

---

# Elementor Mapping

Widget

```
Chip
```

Controls

Label

↓

Variant

↓

Selection

↓

Removable

↓

Icon

↓

Avatar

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
Turbo Chip
```

Repository Features

Interactive States

↓

Dynamic Labels

↓

Selection Logic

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

Generate semantic Chip components

↓

Support keyboard interaction

↓

Separate remove and select actions

↓

Use semantic colors

↓

Support responsive layouts

↓

Respect Design Tokens

↓

Respect repository naming

Never use Chips for long-form content.

---

# Dependencies

Depends On

Typography System

↓

Icon

↓

Avatar

↓

Button

↓

Accessibility Rules

↓

Responsive Rules

↓

Design Tokens

---

# Usage Guidelines

Use Chips for

Filters

↓

Selected Values

↓

Categories

↓

Search Suggestions

↓

Recipients

↓

Topics

↓

Keywords

↓

Skills

↓

Languages

↓

Tags

Each Chip should represent one actionable value.

---

# Anti Patterns

Never

❌ Use paragraphs inside Chips

❌ Mix unrelated actions

❌ Hide remove controls

❌ Depend only on color

❌ Ignore keyboard navigation

❌ Ignore accessibility

❌ Replace buttons with Chips

---

# Examples

Good

```
Design

↓

UI/UX

↓

React

↓

Marketing

↓

+12 Results

↓

Remove Filter
```

Poor

```
This is a very long description inside a Chip

↓

Multiple unrelated actions

↓

Large content blocks
```

Chips should remain compact, interactive, and meaningful.

---

# Repository Dependencies

Chip inherits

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

Generate semantic, accessible Chip components following repository standards.

Always preserve interaction behavior, selection logic, and responsive layouts.

Never generate Chips that behave inconsistently with repository standards.

---

## Ponytail

Index

Chip

Filter Chip

Input Chip

Choice Chip

Selection

Removal

Dependencies

Repository References

---

## Graphiti

Track

Selection State

Filter Relationships

Interactive Metadata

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

from the approved Chip specification.

---

# Repository Metadata

Document ID

CMP-DSP-017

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

✓ Chip Structure

✓ Selection Logic

✓ Remove Action

✓ Interactive States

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

The Chip component is successful when

• Interactive metadata is easy to select, remove, and manage.

• Selection, removal, and keyboard interaction remain consistent.

• Accessibility and responsive behavior are integrated by default.

• Designers, developers, QA engineers, and AI systems share one standardized Chip implementation.

• Repository standards remain consistent across every Turbo Addons website, dashboard, application, and Elementor widget.

---

# Chip Statement

The Chip component is the interactive metadata component of the Turbo Addons AI Design Operating System.

Its mission is to transform filters, selections, categories, and user input into reusable, scalable, accessible, and production-ready interface elements that improve interaction, organization, and usability across every Turbo Addons experience.

---

# End of Document
