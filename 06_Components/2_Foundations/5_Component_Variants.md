# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Folder:** Foundations

**File:** Component_Variants.md

**Version:** 1.0.0

---

# Purpose

This document defines the official Component Variant System for the Turbo Addons AI Design Operating System.

Variants provide multiple visual or behavioral representations of the same reusable component without changing its identity or purpose.

A Variant is **not** a new component.

It is an alternative implementation of an existing component.

Every reusable component should define its supported variants before implementation.

---

# Objective

The Component Variants Specification answers one question.

> How should a component support multiple appearances and behaviors while remaining one reusable component?

Every variant specification defines

• Variant Types

• Variant Rules

• Variant Hierarchy

• Variant Naming

• Variant Properties

• Variant Behavior

• Variant Inheritance

• AI Generation Rules

---

# Philosophy

One component.

Multiple presentations.

Never duplicate components for visual differences.

Variants improve scalability while reducing maintenance.

---

# Variant Architecture

```
Component

↓

Variant

↓

Size

↓

Theme

↓

State

↓

Property

↓

Instance
```

Variants inherit from the base component.

---

# Variant Principles

Every variant should be

Consistent

↓

Reusable

↓

Predictable

↓

Composable

↓

Accessible

↓

Responsive

↓

Repository Compliant

---

# Variant Hierarchy

Repository hierarchy

```
Component

↓

Variant

↓

Size

↓

Theme

↓

State

↓

Instance
```

Every variant inherits the base component.

---

# Variant Categories

Supported variant types

Visual Variants

↓

Behavior Variants

↓

Layout Variants

↓

Platform Variants

↓

Accessibility Variants

↓

Responsive Variants

↓

Theme Variants

---

# Visual Variants

Examples

Button

```
Primary

↓

Secondary

↓

Outline

↓

Ghost

↓

Link

↓

Danger

↓

Success

↓

Warning
```

Only appearance changes.

Purpose remains identical.

---

# Size Variants

Repository standard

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

Code aliases

```
XS

SM

MD

LG

XL
```

Every size uses Design Tokens.

---

# Shape Variants

Supported

```
Square

↓

Rounded

↓

Pill

↓

Circular
```

Shape should never change functionality.

---

# Theme Variants

Supported

```
Light

↓

Dark

↓

Auto

↓

Brand

↓

High Contrast
```

Themes inherit the same behavior.

---

# Layout Variants

Examples

Card

```
Vertical

↓

Horizontal

↓

Compact

↓

Featured

↓

Minimal
```

Only layout changes.

---

# Behavior Variants

Examples

Modal

```
Centered

↓

Drawer

↓

Fullscreen

↓

Bottom Sheet
```

Behavior changes.

Purpose remains identical.

---

# Platform Variants

Support

Desktop

↓

Tablet

↓

Mobile

↓

WordPress

↓

Elementor

↓

Turbo Addons

Platform variants should share one specification.

---

# Accessibility Variants

Support

High Contrast

↓

Reduced Motion

↓

Large Text

↓

Screen Reader Optimized

Accessibility variants should improve usability.

---

# Responsive Variants

Support

Desktop Layout

↓

Tablet Layout

↓

Mobile Layout

↓

Foldable Layout

↓

Landscape

↓

Portrait

Responsive variants should preserve content hierarchy.

---

# Variant Inheritance

Variants inherit

Structure

↓

Properties

↓

Accessibility

↓

Responsive Rules

↓

Events

↓

Documentation

Variants override only approved differences.

---

# Variant Properties

Each variant defines

Variant Name

↓

Description

↓

Supported Sizes

↓

Supported States

↓

Supported Themes

↓

Supported Icons

↓

Restrictions

---

# Variant Composition

Variants may include

Optional Slots

↓

Optional Icons

↓

Optional Actions

↓

Optional Media

↓

Optional Footer

Composition should remain predictable.

---

# Variant States

Every interactive variant supports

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

Success

↓

Warning

↓

Error

↓

Empty

State names remain identical across variants.

---

# Variant Naming

Repository standard

```
Button

↓

Primary

↓

Secondary

↓

Outline

↓

Ghost

↓

Danger
```

Avoid

```
Blue Button

↓

Big Button

↓

Cool Button
```

Variants describe function, not appearance.

---

# Design Token Integration

Variants use

Color Tokens

↓

Spacing Tokens

↓

Typography Tokens

↓

Radius Tokens

↓

Shadow Tokens

↓

Motion Tokens

↓

Border Tokens

↓

Opacity Tokens

Never hardcode styling.

---

# Figma Implementation

Every variant should use

Component Set

↓

Variant Property

↓

Boolean Property

↓

Instance Swap

↓

Variables

↓

Auto Layout

↓

Constraints

Do not create separate components for variants.

---

# HTML Implementation

Variants should use

Shared HTML Structure

↓

Shared Accessibility

↓

Shared Events

↓

Modifier Classes

Example

```html
<button class="ta-button ta-button--primary"></button>

<button class="ta-button ta-button--ghost"></button>

<button class="ta-button ta-button--outline"></button>
```

Structure remains identical.

---

# CSS Architecture

Repository convention

```
.ta-button

↓

.ta-button--primary

↓

.ta-button--secondary

↓

.ta-button--outline

↓

.ta-button--ghost

↓

.ta-button--danger
```

Variants extend the base component.

---

# AI Variant Rules

AI should

Reuse existing variants

↓

Never create duplicate variants

↓

Prefer configuration over duplication

↓

Respect repository naming

↓

Respect Design Tokens

↓

Maintain inheritance

Variants should remain repository compliant.

---

# Variant Decision Rules

When generating UI

If

Only appearance changes

↓

Use Variant

If

Purpose changes

↓

Create New Component

This is the most important rule.

---

# Examples

## Correct

```
Button

Primary

Secondary

Outline

Ghost

Danger
```

One component

Five variants

---

## Incorrect

```
Primary_Button

Secondary_Button

Ghost_Button

Danger_Button
```

Four duplicated components.

---

# Repository Dependencies

Component Variants inherit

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

Variants follow repository governance.

---

# AI Responsibilities

## Claude

Always prefer variants before creating new components.

Reuse repository variants whenever possible.

Maintain inheritance.

Never duplicate functionality.

---

## Ponytail

Index

Variants

Variant Properties

Component Relationships

Repository References

---

## Graphiti

Track

Variant Evolution

Reuse Graph

Knowledge Relationships

Component Dependencies

---

## GitHub

Maintain

Variant Documentation

Version History

Migration Notes

Change History

---

## Figma MCP

Generate

Component Sets

Variants

Boolean Properties

Instance Swaps

Variables

Developer Notes

from approved Variant Specifications.

---

# Repository Metadata

Every Component Variant document stores

Document ID

Variant Version

Repository Version

Status

Dependencies

Approval Status

Last Updated

---

# Validation Checklist

Before approval verify

✓ Variant Hierarchy

✓ Variant Naming

✓ Variant Inheritance

✓ Shared Structure

✓ Shared Accessibility

✓ Shared States

✓ Design Tokens

✓ CSS Architecture

✓ AI Rules

✓ Repository Alignment

---

# Approval Status

Every Component Variant progresses through

Draft

↓

Review

↓

Approved

↓

Repository Standard

↓

Active

↓

Released

---

# Prohibited Actions

Never

❌ Duplicate components for style changes

❌ Create undocumented variants

❌ Break inheritance

❌ Hardcode styling

❌ Ignore Design Tokens

❌ Rename variants inconsistently

❌ Create platform-specific duplicate components

❌ Break repository standards

---

# Success Criteria

The Component Variants Specification is successful when

• Every component supports configurable variations without duplication.

• Variants inherit from a single base component.

• Design, development, and AI systems share identical variant definitions.

• Repository growth introduces new variants rather than unnecessary components.

• Component maintenance becomes simpler through shared architecture.

• Every variant remains accessible, responsive, and repository compliant.

---

# Component Variants Statement

The Component Variants Specification is the configuration framework of the Turbo Addons AI Design Operating System.

Its mission is to transform repository standards, Design System principles, component architecture, Design Tokens, accessibility requirements, responsive behavior, and implementation rules into a unified, scalable, and production-ready variant system that enables every reusable UI component to support multiple visual and behavioral representations through inheritance, configuration, and composition rather than duplication.

---

# End of Document
