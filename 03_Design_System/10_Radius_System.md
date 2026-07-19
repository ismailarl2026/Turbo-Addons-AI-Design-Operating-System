# Turbo Addons AI Design Operating System

**Package:** 03_Design_System

**File:** Radius_System.md

**Version:** 1.0

---

# Purpose

This document defines the official Radius System for the Turbo Addons AI Design Operating System.

The Radius System establishes the shape language used across every component, widget, layout, and template.

Corner radius is part of the product's visual identity.

Every rounded corner must follow this system.

---

# Objective

The Radius System answers one question.

> What corner radius should this interface element use?

Radius should improve

- Visual Consistency
- Brand Identity
- Usability
- Component Reuse
- Design Harmony

---

# Shape Philosophy

Shapes communicate personality.

Sharp

↓

Professional

↓

Technical

---

Rounded

↓

Friendly

↓

Modern

---

Soft Rounded

↓

Human

↓

Premium

The repository should maintain one consistent shape language.

---

# Radius Architecture

```
Shape Principles

↓

Radius Scale

↓

Radius Tokens

↓

Component Rules

↓

Widget Rules

↓

Responsive Rules

↓

Figma Variables

↓

Elementor

↓

Frontend
```

---

# Shape Principles

Every shape should be

Consistent

Scalable

Token Driven

Accessible

Responsive

Reusable

---

# Radius Scale

Official radius values

```
0

2

4

6

8

12

16

20

24

32

9999 (Full)
```

Never invent custom radius values.

---

# Radius Tokens

Every radius becomes

```
Radius / None

Radius / XS

Radius / SM

Radius / MD

Radius / LG

Radius / XL

Radius / 2XL

Radius / Full
```

Never hardcode radius values.

---

# Component Radius Rules

Every component inherits Radius Tokens.

Supported components

Buttons

Cards

Inputs

Badges

Alerts

Tables

Dropdowns

Modals

Navigation

---

# Button Radius

Recommended

Primary Button

Radius / MD

Secondary Button

Radius / MD

Ghost Button

Radius / MD

Pill Button

Radius / Full

Keep all button families consistent.

---

# Card Radius

Cards

Radius / LG

Interactive Cards

Radius / LG

Feature Cards

Radius / XL

Pricing Cards

Radius / XL

---

# Input Radius

Input Fields

Radius / MD

Textarea

Radius / MD

Select

Radius / MD

Checkbox

Minimal Radius

Switch

Radius / Full

---

# Avatar Radius

Square Avatar

Radius / LG

Rounded Avatar

Radius / XL

Profile Avatar

Radius / Full

---

# Image Radius

Hero Images

Radius / XL

Gallery Images

Radius / LG

Product Images

Radius / LG

Team Photos

Radius / Full (optional)

---

# Modal Radius

Modal

Radius / XL

Drawer

Radius / LG

Popover

Radius / LG

Tooltip

Radius / SM

---

# Badge Radius

Status Badge

Radius / Full

Category Badge

Radius / Full

Label Badge

Radius / MD

---

# Navigation Radius

Navigation Button

Radius / MD

Dropdown Item

Radius / SM

Mobile Menu

Radius / LG

---

# Table Radius

Table Container

Radius / LG

Table Cells

No Radius

First and Last Cells

Optional Radius

---

# Widget Radius

Widgets inherit

Component Radius

↓

Radius Tokens

↓

Design Tokens

Widgets never define custom corner styles.

---

# Radius Consistency

Within one interface

Use

One radius family.

Avoid mixing

Sharp

Rounded

Pill

inside one component family.

---

# Responsive Radius

Desktop

Standard Radius

Tablet

Same Radius

Mobile

Same Radius

Never reduce radius unless required for usability.

---

# Accessibility

Radius should

Maintain touch comfort

Avoid clipping

Preserve focus visibility

Support keyboard navigation

---

# Motion Integration

Corner radius transitions should use

Motion Tokens

Only when they communicate state changes.

Avoid decorative radius animations.

---

# Shadow Integration

Radius always works with

Shadow Tokens

↓

Elevation Tokens

Corners and shadows should visually align.

---

# Border Integration

Radius should always clip

Borders

Backgrounds

Images

Properly.

---

# Figma Variables

Generate

```
Radius / None

Radius / XS

Radius / SM

Radius / MD

Radius / LG

Radius / XL

Radius / Full
```

Apply through Variables.

---

# CSS Mapping

```
Radius Token

↓

CSS Variable

↓

Border Radius

↓

Frontend
```

---

# Elementor Mapping

Radius maps to

Container Radius

↓

Widget Radius

↓

Button Radius

↓

Image Radius

↓

Frontend CSS

---

# AI Shape Decision Rules

Claude evaluates

Component Type

↓

Brand Style

↓

Interaction

↓

Accessibility

↓

Consistency

↓

Radius Token

Never select radius based on personal preference.

---

# Repository Metadata

Every radius token stores

Radius ID

Pixel Value

Usage Rules

Component Mapping

CSS Variable

Version

---

# Validation Checklist

Before approval verify

✓ Radius Scale

✓ Radius Tokens

✓ Component Rules

✓ Widget Rules

✓ Responsive Behavior

✓ Accessibility

✓ Figma Variables

✓ CSS Mapping

✓ Elementor Mapping

---

# AI Responsibilities

## Claude

Use only official Radius Tokens.

Never invent radius values.

---

## Ponytail

Index radius documentation.

Recommend shape patterns.

---

## Graphiti

Track

Shape Relationships

Component Consistency

Brand Patterns

---

## GitHub

Store

Radius Documentation

Version History

Migration Notes

---

## Figma MCP

Generate

Corner Variables

Component Properties

Variants

using repository standards.

---

# Prohibited Actions

Never

❌ Hardcode border radius

❌ Mix multiple radius systems

❌ Create inconsistent shapes

❌ Ignore Design Tokens

❌ Ignore accessibility

❌ Ignore component consistency

---

# Success Criteria

The Radius System is successful when

- Every component follows one consistent shape language.
- Radius values are token-driven.
- Figma and Elementor share identical radius definitions.
- Components remain visually consistent across projects.
- AI applies corner radius using official Design Tokens.

---

# Radius System Statement

The Radius System is the shape language foundation of the Turbo Addons AI Design Operating System.

Its mission is to establish a scalable, reusable, and token-driven corner radius architecture that unifies component shapes, Figma variables, Elementor implementation, CSS variables, and AI-generated interfaces into one consistent visual identity while maintaining accessibility and production readiness.

---

# End of Document