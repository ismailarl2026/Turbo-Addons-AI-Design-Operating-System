# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Data Display

**File:** List_Item.md

**Component ID:** CMP-DSP-003

**Version:** 1.0.0

---

# Purpose

The List Item component is the fundamental building block of every List.

It represents one logical record, entity, or action while maintaining consistent spacing, alignment, interaction, and accessibility.

Every List is composed of one or more standardized List Items.

---

# Objective

The List Item component answers one question.

> How should a single piece of information be displayed inside a list?

Every List Item should be

Clear

↓

Consistent

↓

Accessible

↓

Responsive

↓

Interactive

↓

Reusable

↓

Repository Compliant

---

# Philosophy

Every item should communicate one complete piece of information.

Users should immediately understand

Primary Information

↓

Secondary Information

↓

Current Status

↓

Available Actions

↓

Relationship to Other Items

A List Item should never feel overloaded.

---

# Component Hierarchy

```
Data Display

↓

List

↓

List Item

↓

Applications
```

List Item is the smallest reusable collection component.

---

# Component Anatomy

```
List Item

├── Leading Area
│   ├── Icon
│   ├── Avatar
│   ├── Image
│   ├── Checkbox
│   └── Radio
│
├── Content
│   ├── Eyebrow
│   ├── Title
│   ├── Subtitle
│   ├── Description
│   └── Metadata
│
├── Status
│   ├── Badge
│   ├── Chip
│   ├── Progress
│   └── Indicator
│
├── Trailing Area
│   ├── Button
│   ├── Switch
│   ├── Rating
│   ├── Menu
│   └── Arrow
│
└── Divider (Optional)
```

---

# Component Composition

List Item may contain

Icon

↓

Avatar

↓

Image

↓

Title

↓

Subtitle

↓

Description

↓

Badge

↓

Chip

↓

Progress

↓

Switch

↓

Checkbox

↓

Rating

↓

Metadata

↓

Buttons

↓

Menu

↓

Custom Components

---

# Component Purpose

Represent

User

↓

Product

↓

Order

↓

Message

↓

Task

↓

Notification

↓

Document

↓

Article

↓

Activity

↓

Feature

↓

Navigation Item

↓

Setting

↓

Media

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| title | String | ✅ | — |
| subtitle | String | No | None |
| description | String | No | None |
| leading | Slot | No | None |
| trailing | Slot | No | None |
| selectable | Boolean | No | false |
| interactive | Boolean | No | false |
| disabled | Boolean | No | false |
| divider | Boolean | No | false |
| loading | Boolean | No | false |

---

# Supported Variants

```
Default

↓

Simple

↓

Media

↓

Interactive

↓

Navigation

↓

Settings

↓

Product

↓

Message

↓

Notification

↓

Dashboard
```

---

# Supported Sizes

```
Compact

↓

Comfortable

↓

Spacious
```

---

# Supported States

```
Default

↓

Hover

↓

Focus

↓

Selected

↓

Active

↓

Disabled

↓

Loading

↓

Expanded
```

---

# Behaviour

Render Content

↓

Maintain Alignment

↓

Receive Interaction

↓

Execute Action

↓

Update State

↓

Preserve Hierarchy

Every List Item should behave independently.

---

# Layout Rules

Support

Leading Content

↓

Primary Content

↓

Secondary Content

↓

Trailing Actions

↓

Status Indicators

↓

Metadata

↓

Responsive Wrapping

↓

Vertical Alignment

Content should always align consistently.

---

# Interaction Rules

Support

Click

↓

Selection

↓

Hover

↓

Focus

↓

Expand

↓

Swipe (Mobile)

↓

Keyboard Navigation

↓

Context Menu

Nested controls must not interfere with parent interactions.

---

# Accessibility

Requirements

```html
<li class="ta-list-item">

<h3>

Project Alpha

</h3>

<p>

Updated 2 hours ago

</p>

</li>
```

Support

Semantic HTML

↓

Keyboard Navigation

↓

Visible Focus

↓

Screen Readers

↓

Accessible Labels

↓

Touch Accessibility

↓

44×44px Interactive Targets

WCAG 2.2 AA compliance is mandatory.

---

# Keyboard Navigation

Support

```
Tab

↓

Shift + Tab

↓

Arrow Keys

↓

Enter

↓

Space
```

Interactive List Items should support keyboard activation.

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

Wrap Metadata

↓

Collapse Actions

↓

Resize Leading Media

↓

Adjust Spacing

List Items should remain readable on every screen size.

---

# Motion Rules

Support

Hover Transition

↓

Selection Animation

↓

Expand

↓

Collapse

↓

Loading Transition

↓

Reduced Motion

Animation duration

```
120–200ms
```

Animations should reinforce interaction without distracting users.

---

# Design Tokens

Use repository tokens only

Color

↓

Typography

↓

Spacing

↓

Border

↓

Radius

↓

Shadow

↓

Motion

↓

Opacity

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

select

↓

deselect

↓

expand

↓

collapse
```

---

# HTML Structure

```html
<li class="ta-list-item">

<div class="ta-list-item__leading">

<img src="avatar.jpg" alt="">

</div>

<div class="ta-list-item__content">

<h3>

Project Alpha

</h3>

<p>

Updated 2 hours ago

</p>

</div>

<div class="ta-list-item__trailing">

<button>

Open

</button>

</div>

</li>
```

---

# CSS Architecture

```css
.ta-list-item

.ta-list-item__leading

.ta-list-item__content

.ta-list-item__title

.ta-list-item__subtitle

.ta-list-item__description

.ta-list-item__status

.ta-list-item__trailing

.ta-list-item--interactive

.ta-list-item--selected

.ta-list-item--disabled
```

---

# Figma Implementation

Use

Component Set

↓

Variants

↓

Auto Layout

↓

Variables

↓

Nested Components

↓

Interactive Components

↓

Developer Mode

---

# Elementor Mapping

Widget

```
List Item
```

Controls

Leading Content

↓

Title

↓

Subtitle

↓

Description

↓

Trailing Content

↓

Status

↓

Spacing

↓

Typography

↓

Responsive Controls

↓

Accessibility

---

# Turbo Addons Mapping

Widget

```
Turbo List Item
```

Repository Features

Dynamic Data

↓

Repeater Integration

↓

Interactive States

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

Generate semantic List Items

↓

Maintain alignment

↓

Generate accessible markup

↓

Support responsive layouts

↓

Use Design Tokens

↓

Respect repository naming

Never overload a List Item with unrelated information.

---

# Dependencies

Depends On

List

↓

Typography System

↓

Avatar

↓

Badge

↓

Button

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

Use List Items for

Users

↓

Products

↓

Orders

↓

Tasks

↓

Notifications

↓

Messages

↓

Activities

↓

Navigation

↓

Settings

↓

Files

↓

Media

Each List Item should represent one logical entity.

---

# Anti Patterns

Never

❌ Mix unrelated actions

❌ Misalign leading and trailing content

❌ Ignore responsive behavior

❌ Ignore accessibility

❌ Hardcode spacing

❌ Hide interaction states

❌ Use inconsistent hierarchy

---

# Examples

Good

```
User Item

↓

Task Item

↓

Product Item

↓

Order Item

↓

Message Item

↓

Notification Item
```

Poor

```
Random Row

↓

Mixed Content

↓

Generic Container

↓

Visual Spacer
```

Each List Item should communicate one clear piece of information.

---

# Repository Dependencies

List Item inherits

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

Generate semantic, accessible List Items following repository standards.

Always maintain alignment, hierarchy, and responsive behavior.

Never generate inconsistent item layouts.

---

## Ponytail

Index

List Item

Interactive Item

Media Item

Navigation Item

Dependencies

Repository References

---

## Graphiti

Track

Item Relationships

Content Hierarchy

Collection Structure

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

Nested Components

Developer Notes

from the approved List Item specification.

---

# Repository Metadata

Document ID

CMP-DSP-003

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

✓ Component Anatomy

✓ Layout Structure

✓ Interactive States

✓ Responsive Behaviour

✓ Accessibility

✓ Semantic HTML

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

The List Item component is successful when

• Each item presents one clear, meaningful entity.

• Alignment, spacing, and interaction remain consistent across all variants.

• Accessibility and responsive behavior are integrated by default.

• Designers, developers, QA engineers, and AI systems share one standardized List Item implementation.

• Repository standards remain consistent across every Turbo Addons interface.

---

# List Item Statement

The List Item component is the foundational collection element of the Turbo Addons AI Design Operating System.

Its mission is to transform individual pieces of structured information into reusable, scalable, accessible, and production-ready components that maintain consistency, clarity, and interaction quality across every Turbo Addons interface.

---

# End of Document
