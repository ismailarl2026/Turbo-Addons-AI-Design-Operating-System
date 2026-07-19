# Turbo Addons AI Design Operating System

**Package:** 03_Design_System

**File:** Spacing_System.md

**Version:** 1.0

---

# Purpose

This document defines the official Spacing System for the Turbo Addons AI Design Operating System.

The Spacing System establishes a consistent spacing methodology across every widget, component, section, layout, page, and template.

Every spacing decision must originate from Design Tokens.

Spacing should never be arbitrary.

---

# Objective

Spacing System answers one question.

> How much space should exist between interface elements?

Spacing should improve

- Readability
- Visual Hierarchy
- Consistency
- Scannability
- Responsiveness
- Accessibility

---

# Philosophy

Whitespace is a design element.

Spacing creates structure.

Spacing creates rhythm.

Spacing creates clarity.

Every spacing value should communicate hierarchy.

---

# Architecture

```
Spacing Principles

↓

Spacing Scale

↓

Spacing Tokens

↓

Component Spacing

↓

Section Spacing

↓

Layout Spacing

↓

Responsive Spacing

↓

Figma Variables

↓

Elementor Global Spacing
```

---

# Spacing Principles

Spacing should be

Consistent

Predictable

Scalable

Responsive

Token Driven

Accessible

---

# Base Unit

Use

```
8px Base Grid
```

Allowed values

```
4

8

12

16

20

24

32

40

48

56

64

72

80

96

120

160
```

Avoid random spacing values.

---

# Spacing Scale

Supported Scale

```
XS

SM

MD

LG

XL

2XL

3XL

4XL

5XL
```

Each token maps to the Design Token System.

---

# Spacing Tokens

Every spacing value becomes

```
Spacing / XS

Spacing / SM

Spacing / MD

Spacing / LG

Spacing / XL

Spacing / 2XL

Spacing / 3XL

Spacing / 4XL

Spacing / 5XL
```

Never hardcode spacing.

---

# Margin Rules

Margins define space outside an element.

Margins should

Separate Components

Separate Sections

Separate Layout Blocks

Margins should never compensate for poor layout.

---

# Padding Rules

Padding defines space inside an element.

Padding should

Improve readability

Increase touch comfort

Create breathing room

Maintain hierarchy

---

# Gap Rules

Auto Layout should use Gap instead of manual spacing.

Supported

Horizontal Gap

Vertical Gap

Grid Gap

Component Gap

---

# Component Spacing

Every component should define

Internal Padding

Element Gap

Icon Gap

Button Gap

Content Gap

---

# Section Spacing

Recommended

Hero

Large Vertical Space

Features

Medium Vertical Space

Pricing

Large Vertical Space

FAQ

Medium Vertical Space

Footer

Comfortable Padding

Every section should have visual separation.

---

# Container Spacing

Containers define

Horizontal Padding

Vertical Padding

Maximum Width

Internal Gap

---

# Grid Spacing

Support

Column Gap

Row Gap

Container Gap

Grid spacing should remain consistent.

---

# Card Spacing

Cards should define

Outer Margin

Internal Padding

Element Gap

Button Spacing

Badge Spacing

---

# Form Spacing

Inputs

Labels

Buttons

Validation Messages

Helper Text

should maintain consistent spacing.

---

# Navigation Spacing

Spacing should define

Logo Gap

Menu Gap

Button Gap

Dropdown Gap

Navigation should remain uncluttered.

---

# Typography Spacing

Define

Paragraph Spacing

Heading Margin

List Spacing

Caption Gap

Text spacing should improve readability.

---

# Responsive Spacing

Desktop

Generous spacing

Tablet

Reduced spacing

Mobile

Compact spacing

Hierarchy should remain unchanged.

---

# Touch Spacing

Maintain

Comfortable tap targets

Adequate spacing between controls

Avoid accidental taps.

---

# Accessibility

Spacing should improve

Reading Comfort

Touch Interaction

Visual Separation

Content Hierarchy

Accessibility should never be compromised.

---

# Figma Variables

Generate

```
Spacing / XS

Spacing / SM

Spacing / MD

Spacing / LG

Spacing / XL

Spacing / 2XL

Spacing / 3XL
```

Use Variables only.

---

# Elementor Mapping

Spacing Tokens

↓

Figma Variables

↓

Elementor Global Spacing

↓

Turbo Addons Widgets

↓

Frontend CSS Variables

---

# Widget Integration

Every widget inherits

Spacing Tokens

Widgets should never define custom spacing.

---

# Performance

Consistent spacing

Improves

Component Reuse

Auto Layout

Maintenance

Design Scalability

---

# Validation Checklist

Before approval verify

✓ Base Grid

✓ Spacing Scale

✓ Margins

✓ Padding

✓ Gap

✓ Responsive Spacing

✓ Accessibility

✓ Variables

✓ Elementor Mapping

---

# AI Responsibilities

## Claude

Use only official Spacing Tokens.

Never invent spacing values.

---

## Ponytail

Index spacing documentation.

Retrieve spacing metadata.

---

## Graphiti

Track spacing relationships.

Recommend spacing patterns.

---

## GitHub

Maintain spacing documentation.

Track spacing revisions.

---

## Figma MCP

Generate

Auto Layout

Padding

Gap

Variables

using official spacing tokens.

---

# Prohibited Actions

Never

❌ Use arbitrary spacing

❌ Hardcode margins

❌ Hardcode padding

❌ Mix spacing scales

❌ Ignore responsive spacing

❌ Ignore Design Tokens

---

# Success Criteria

The Spacing System is successful when

- Every layout follows a consistent spacing scale.
- Components align predictably.
- Auto Layout uses spacing tokens.
- Responsive layouts preserve hierarchy.
- Accessibility is improved through appropriate spacing.
- Figma and Elementor share identical spacing definitions.

---

# Spacing System Statement

The Spacing System is the structural rhythm of the Turbo Addons AI Design Operating System.

Its mission is to provide a scalable, token-driven spacing architecture that ensures consistent alignment, visual hierarchy, responsive adaptation, accessibility, and production-ready implementation across Figma, Elementor, Turbo Addons widgets, and the entire repository.

---

# End of Document