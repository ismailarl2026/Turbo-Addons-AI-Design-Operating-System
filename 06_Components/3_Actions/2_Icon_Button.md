# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Actions

**File:** Icon_Button.md

**Component ID:** CMP-ACT-002

**Version:** 1.0.0

---

# Purpose

The Icon Button component provides a compact action trigger represented primarily by an icon.

It is designed for actions where the icon is universally recognizable or where interface space is limited.

Every Icon Button must include an accessible label.

---

# Objective

The Icon Button answers one question.

> How should users perform a compact action using an icon?

Every Icon Button should be

Clear

↓

Recognizable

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

Icons improve efficiency.

Icons should never reduce clarity.

If users cannot understand the action from the icon alone, provide additional context through labels, tooltips, or surrounding UI.

---

# Component Hierarchy

```
Primitive Component

↓

Action Component

↓

Button Component

↓

Icon Button

↓

Composite Components

↓

Sections

↓

Pages
```

---

# Component Anatomy

```
Icon Button

├── Container
├── Icon
├── Badge (Optional)
├── Loading Indicator (Optional)
└── Tooltip (Optional)
```

The icon is required.

Visible text is optional.

Accessible text is mandatory.

---

# Component Composition

Icon Button may appear inside

Navigation

↓

Toolbar

↓

Cards

↓

Tables

↓

Forms

↓

Modal Header

↓

Drawer Header

↓

Search Bar

↓

Pagination

↓

Dashboard Widgets

Never place interactive elements inside an Icon Button.

---

# Component Purpose

Typical actions include

Search

↓

Close

↓

Delete

↓

Edit

↓

Download

↓

Upload

↓

Share

↓

Settings

↓

Refresh

↓

Favorite

↓

Bookmark

↓

Menu

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| icon | Object | ✅ | — |
| aria_label | String | ✅ | — |
| tooltip | String | No | None |
| variant | Enum | No | Primary |
| size | Enum | No | Medium |
| shape | Enum | No | Rounded |
| loading | Boolean | No | false |
| disabled | Boolean | No | false |
| badge | String | No | None |
| href | String | No | None |
| target | Enum | No | Self |

---

# Supported Variants

```
Primary

↓

Secondary

↓

Outline

↓

Ghost

↓

Filled

↓

Danger

↓

Success
```

---

# Supported Shapes

```
Square

↓

Rounded

↓

Circle

↓

Pill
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

↓

Extra Large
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

Pressed

↓

Active

↓

Loading

↓

Disabled

↓

Selected
```

---

# Behaviour

Single Action

↓

Keyboard Activation

↓

Touch Activation

↓

Loading Feedback

↓

Disabled Prevention

↓

Accessible Announcement

One interaction performs one action.

---

# Interaction Rules

Support

Mouse

↓

Keyboard

↓

Touch

↓

Assistive Technology

↓

Voice Navigation

Interaction should remain consistent across all platforms.

---

# Accessibility

Requirements

Use

```html
<button aria-label="Search">
```

or

```html
<a role="button" aria-label="Settings">
```

Support

Accessible Name

↓

Visible Focus

↓

Keyboard Navigation

↓

44×44px Touch Target

↓

Screen Readers

↓

High Contrast

↓

Reduced Motion

An icon alone is never sufficient for accessibility.

---

# Responsive Behaviour

Support

Desktop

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

Maintain minimum touch target on all devices.

---

# Design Tokens

Use repository tokens only

Color

↓

Spacing

↓

Icon Size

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

---

# Events

Supported events

```
click

↓

focus

↓

blur

↓

keydown

↓

keyup

↓

mouseenter

↓

mouseleave

↓

touchstart

↓

touchend
```

---

# HTML Structure

```html
<button
class="ta-icon-button ta-icon-button--primary"
aria-label="Search">

<svg class="ta-icon-button__icon"></svg>

</button>
```

---

# CSS Architecture

```css
.ta-icon-button

.ta-icon-button--primary

.ta-icon-button--outline

.ta-icon-button--ghost

.ta-icon-button--danger

.ta-icon-button--loading

.ta-icon-button--disabled

.ta-icon-button--circle

.ta-icon-button--large
```

---

# Figma Implementation

Use

Component Set

↓

Variants

↓

Boolean Properties

↓

Instance Swap

↓

Variables

↓

Auto Layout

↓

Constraints

↓

Developer Mode

---

# Elementor Mapping

Widget

```
Icon Button
```

Controls

Icon

↓

Link

↓

Tooltip

↓

Shape

↓

Variant

↓

Size

↓

Colors

↓

Border

↓

Padding

↓

Hover

↓

Animation

---

# Turbo Addons Mapping

Widget

```
Turbo Icon Button
```

Supports

Global Styles

↓

Dynamic Icons

↓

Responsive Controls

↓

Accessibility

↓

Preset Library

↓

Design Tokens

---

# AI Generation Rules

AI should

Reuse Icon Button

↓

Always require aria_label

↓

Never replace text buttons unnecessarily

↓

Use repository variants

↓

Respect Design Tokens

↓

Respect Accessibility

↓

Respect Responsive Rules

---

# Dependencies

Depends On

Button Component

↓

Icon System

↓

Design Tokens

↓

Accessibility Rules

↓

Component States

↓

Component Variants

---

# Usage Guidelines

Use Icon Buttons for

Toolbar Actions

↓

Navigation Controls

↓

Utility Actions

↓

Media Controls

↓

Compact Interfaces

Prefer standard Buttons for primary actions requiring descriptive text.

---

# Anti Patterns

Never

❌ Use icon only without accessible label

❌ Use ambiguous icons

❌ Reduce touch target below 44×44px

❌ Nest buttons

❌ Hide focus indicator

❌ Replace every text button with icons

❌ Hardcode icon colors

---

# Examples

Good

```
Search

Settings

Close

Delete

Edit

Download

Refresh

Favorite
```

Poor

```
Unknown Icon

Random Shape

Decorative Icon

Unlabeled Action
```

---

# Repository Dependencies

Icon Button inherits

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

Actions

---

# AI Responsibilities

## Claude

Generate accessible Icon Buttons.

Always require accessible names.

Prefer repository icons and variants.

---

## Ponytail

Index

Icon Button

Variants

States

Properties

Dependencies

---

## Graphiti

Track

Usage

Variants

Relationships

Knowledge Graph

---

## GitHub

Maintain

Documentation

Implementation

Version History

Release Notes

---

## Figma MCP

Generate

Component Set

Variants

Properties

Variables

Developer Notes

Auto Layout

---

# Repository Metadata

Document ID

CMP-ACT-002

↓

Category

Actions

↓

Version

1.0.0

↓

Status

Approved

↓

Repository

Production Ready

---

# Validation Checklist

Before approval verify

✓ Icon

✓ Accessible Label

✓ Variants

✓ States

✓ Properties

✓ Accessibility

✓ Responsive Behaviour

✓ Design Tokens

✓ HTML Structure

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

The Icon Button component is successful when

• Users immediately recognize the intended action.

• Every interaction is fully accessible.

• The component remains compact without sacrificing usability.

• Designers, developers, QA engineers, and AI systems use one consistent implementation.

• Repository standards are maintained across all projects.

---

# Icon Button Statement

The Icon Button component is the compact action component of the Turbo Addons AI Design Operating System.

Its mission is to transform common user actions, repository standards, Design Tokens, accessibility requirements, responsive behavior, and implementation rules into a reusable, scalable, and production-ready icon-based interaction component that delivers efficient, accessible, and consistent actions across every Turbo Addons interface.

---

# End of Document
