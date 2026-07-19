# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Data Display

**File:** Badge.md

**Component ID:** CMP-DSP-016

**Version:** 1.0.0

---

# Purpose

The Badge component displays concise status, category, notification, verification, or contextual information in a compact visual form.

Badges provide immediate recognition without interrupting content flow and are commonly used in dashboards, WooCommerce stores, SaaS applications, blogs, user profiles, pricing tables, cards, and Elementor widgets.

---

# Objective

The Badge component answers one question.

> How should small pieces of important contextual information be displayed consistently?

Every Badge should be

Clear

↓

Recognizable

↓

Accessible

↓

Responsive

↓

Compact

↓

Reusable

↓

Repository Compliant

---

# Philosophy

Badges provide context, not primary content.

Users should immediately understand

Status

↓

Category

↓

Priority

↓

Verification

↓

Availability

↓

Notification

A Badge should communicate meaning within seconds.

---

# Component Hierarchy

```
Data Display

↓

Badge

↓

Applications
```

Badge is a contextual information component.

---

# Component Anatomy

```
Badge

├── Container

├── Label

├── Leading Icon (Optional)

├── Trailing Icon (Optional)

├── Counter (Optional)

└── Dot Indicator (Optional)
```

---

# Component Composition

Badge may contain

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

Custom Indicator

---

# Component Purpose

Display

Status

↓

Category

↓

Notifications

↓

Verification

↓

Availability

↓

Priority

↓

New Content

↓

Discount

↓

Role

↓

Tags

↓

System State

↓

Custom Labels

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| label | String | Yes | — |
| variant | Enum | No | Solid |
| color | Token | No | Primary |
| size | Enum | No | Medium |
| icon | Boolean | No | false |
| dot | Boolean | No | false |
| removable | Boolean | No | false |
| rounded | Boolean | No | true |
| disabled | Boolean | No | false |

---

# Supported Variants

```
Solid

↓

Soft

↓

Outlined

↓

Ghost

↓

Gradient

↓

Notification

↓

Status

↓

Counter

↓

Dot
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

Focus

↓

Disabled

↓

Selected

↓

Loading
```

---

# Behaviour

Render Badge

↓

Display Context

↓

Update Label

↓

Update Status

↓

Handle Interaction

↓

Maintain Visibility

Badges should never obscure surrounding content.

---

# Content Rules

Badges should contain

One Word

↓

Short Phrase

↓

Short Number

↓

Status

↓

Category

↓

Role

↓

Priority

Recommended length

```
1–20 characters
```

---

# Accessibility

Requirements

```html
<span
class="ta-badge">

New

</span>
```

Support

Semantic HTML

↓

Visible Focus

↓

Screen Readers

↓

Accessible Labels

↓

Color Independent Meaning

↓

WCAG 2.2 AA Compliance

Badges that communicate status must not rely on color alone.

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

Interactive badges should behave as buttons or links.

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

Adaptive Padding

↓

Responsive Typography

↓

Flexible Width

↓

Touch Friendly

Badges should remain legible on all devices.

---

# Motion Rules

Support

Fade

↓

Scale

↓

Color Transition

↓

Notification Pulse

↓

Reduced Motion

Animation duration

```
120–180ms
```

Animations should emphasize meaning without distraction.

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
load

↓

click

↓

hover

↓

focus

↓

blur

↓

remove

↓

update
```

---

# HTML Structure

```html
<span class="ta-badge">

<svg>

</svg>

Verified

</span>
```

---

# CSS Architecture

```css
.ta-badge

.ta-badge__icon

.ta-badge__label

.ta-badge__counter

.ta-badge__dot

.ta-badge--solid

.ta-badge--outlined

.ta-badge--success

.ta-badge--warning

.ta-badge--danger

.ta-badge--disabled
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
Badge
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

Counter

↓

Size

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
Turbo Badge
```

Repository Features

Dynamic Labels

↓

Status Indicators

↓

Counters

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

Generate semantic Badge components

↓

Keep labels concise

↓

Use semantic colors

↓

Support accessibility

↓

Respect responsive layouts

↓

Respect Design Tokens

↓

Respect repository naming

Never use a Badge for long-form content.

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

Use Badges for

Status

↓

Verification

↓

Notifications

↓

Discounts

↓

Categories

↓

Roles

↓

Priorities

↓

Availability

↓

Release Labels

↓

System States

Each Badge should communicate one contextual meaning.

---

# Anti Patterns

Never

❌ Display long paragraphs

❌ Depend only on color

❌ Stretch Badge height

❌ Ignore accessibility

❌ Mix multiple meanings

❌ Use oversized icons

❌ Replace buttons with Badges

---

# Examples

Good

```
New

↓

Verified

↓

Sale

↓

Premium

↓

Admin

↓

99+

↓

Online
```

Poor

```
This product is available for purchase now

↓

Very Long Category Name

↓

Random Decorative Label
```

Badges should remain concise and immediately understandable.

---

# Repository Dependencies

Badge inherits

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

Generate semantic, accessible Badge components following repository standards.

Always preserve clarity, consistency, and responsive behavior.

Never generate oversized or ambiguous badges.

---

## Ponytail

Index

Badge

Status

Notification

Counter

Verification

Dependencies

Repository References

---

## Graphiti

Track

Status Relationships

Semantic Meaning

Notification States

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

Developer Notes

from the approved Badge specification.

---

# Repository Metadata

Document ID

CMP-DSP-016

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

✓ Badge Structure

✓ Semantic Colors

✓ Typography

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

The Badge component is successful when

• Contextual information is communicated instantly.

• Size, spacing, and semantic meaning remain consistent.

• Accessibility and responsive behavior are integrated by default.

• Designers, developers, QA engineers, and AI systems share one standardized Badge implementation.

• Repository standards remain consistent across every Turbo Addons interface.

---

# Badge Statement

The Badge component is the contextual information indicator of the Turbo Addons AI Design Operating System.

Its mission is to transform statuses, categories, notifications, and labels into reusable, scalable, accessible, and production-ready visual indicators that improve recognition and interface clarity across every Turbo Addons experience.

---

# End of Document
