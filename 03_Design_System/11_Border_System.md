# Turbo Addons AI Design Operating System

**Package:** 03_Design_System

**File:** Border_System.md

**Version:** 1.0

---

# Purpose

This document defines the official Border System for the Turbo Addons AI Design Operating System.

The Border System establishes the standards for outlines, dividers, strokes, separators, and boundary visualization across every widget, component, layout, and template.

Borders should improve structure.

Borders should never create unnecessary visual noise.

---

# Objective

The Border System answers one question.

> When should an interface element use a border, and how should it be styled?

Borders should improve

- Structure
- Hierarchy
- Readability
- Accessibility
- Consistency

---

# Border Philosophy

Borders communicate boundaries.

Boundaries create understanding.

Borders should

Separate

↓

Organize

↓

Support Interaction

↓

Improve Readability

Never use borders only for decoration.

---

# Border Architecture

```
Border Principles

↓

Border Scale

↓

Border Tokens

↓

Component Rules

↓

State Rules

↓

Accessibility

↓

Design Tokens

↓

Implementation
```

---

# Border Principles

Every border should be

Consistent

Minimal

Purposeful

Accessible

Token Driven

Reusable

Production Ready

---

# Border Categories

Supported

Container Border

Card Border

Input Border

Button Border

Divider

Table Border

Image Border

Avatar Border

Focus Border

Selection Border

Outline Border

---

# Border Scale

Official border widths

```
0px

1px

2px

3px

4px
```

Never create custom border widths.

---

# Border Tokens

Every border becomes

```
Border / None

Border / Thin

Border / Medium

Border / Thick

Border / Focus
```

Never hardcode border widths.

---

# Border Styles

Supported

Solid

Dashed

Dotted

Double (Limited)

Recommended

Solid

for production interfaces.

---

# Border Colors

Borders inherit

Border Tokens

↓

Semantic Colors

↓

Surface Colors

↓

State Colors

Never define colors independently.

---

# Component Rules

Buttons

Thin Border

↓

Cards

Thin Border (Optional)

↓

Forms

Thin Border

↓

Tables

Thin Border

↓

Navigation

Minimal Border

---

# Card Borders

Cards may use

No Border

or

Thin Border

Avoid combining heavy borders with heavy shadows.

---

# Input Borders

Inputs should define

Default

Hover

Focused

Error

Success

Disabled

Focus state should always be visible.

---

# Button Borders

Outlined Buttons

Use border

Filled Buttons

Border optional

Ghost Buttons

Minimal border

---

# Divider Rules

Supported

Horizontal Divider

Vertical Divider

Section Divider

Content Divider

Dividers should improve content grouping.

---

# Table Borders

Tables support

Outer Border

Header Border

Row Divider

Column Divider

Avoid excessive grid lines.

---

# Image Borders

Use borders only when

Improving contrast

Separating images

Supporting layouts

Avoid decorative borders.

---

# Avatar Borders

Optional

Light Border

Brand Border

Status Ring

Never use thick decorative borders.

---

# Focus Borders

Every interactive component supports

Visible Focus Border

↓

Accessible Contrast

↓

Consistent Thickness

Never remove focus borders.

---

# Selection Borders

Selected items should communicate

State

↓

Priority

↓

Interaction

Use semantic colors.

---

# Responsive Borders

Border widths remain

Consistent

Across

Desktop

Tablet

Mobile

Never increase border width for smaller screens.

---

# Accessibility

Borders should

Improve visibility

Support focus

Maintain contrast

Differentiate states

Support WCAG 2.2 AA

---

# Motion Integration

Borders may animate

Color

Opacity

Thickness (Limited)

Avoid distracting border animations.

---

# Radius Integration

Borders inherit

Radius Tokens

↓

Shape Language

Corners should remain consistent.

---

# Shadow Integration

Borders and shadows should complement each other.

Avoid

Heavy Border

+

Heavy Shadow

Together.

---

# Design Tokens

Borders inherit

Border Tokens

Radius Tokens

Color Tokens

Motion Tokens

Never hardcode border properties.

---

# Figma Standards

Generate

```
Border Tokens

↓

Stroke Styles

↓

Variables

↓

Component Properties
```

---

# CSS Mapping

```
Border Token

↓

CSS Variable

↓

Border Property

↓

Frontend
```

---

# Elementor Mapping

Borders map to

Container Border

↓

Widget Border

↓

Button Border

↓

Form Border

↓

Advanced Styling

---

# AI Border Decision Rules

Claude evaluates

Component Type

↓

Interaction

↓

Accessibility

↓

Hierarchy

↓

Design Tokens

Never add borders without purpose.

---

# Repository Metadata

Every border token stores

Border ID

Width

Style

Color Token

Usage Rules

Version

---

# Validation Checklist

Before approval verify

✓ Border Scale

✓ Border Tokens

✓ Border Styles

✓ Component Rules

✓ Focus States

✓ Accessibility

✓ Radius Integration

✓ CSS Mapping

✓ Elementor Mapping

---

# AI Responsibilities

## Claude

Use official Border Tokens.

Never invent border styles.

---

## Ponytail

Index border documentation.

Recommend border patterns.

---

## Graphiti

Track

Border Relationships

Component Usage

Accessibility Patterns

---

## GitHub

Store

Border Documentation

Version History

Migration Notes

---

## Figma MCP

Generate

Stroke Styles

Variables

Component Properties

using repository standards.

---

# Prohibited Actions

Never

❌ Hardcode border widths

❌ Mix border styles unnecessarily

❌ Remove focus borders

❌ Use decorative borders excessively

❌ Ignore Design Tokens

❌ Ignore accessibility

---

# Success Criteria

The Border System is successful when

- Borders consistently communicate structure and interaction.
- Components share unified border styles.
- Focus states remain accessible.
- Figma and Elementor use identical border definitions.
- AI applies borders only when they improve usability.

---

# Border System Statement

The Border System is the boundary language of the Turbo Addons AI Design Operating System.

Its mission is to establish a consistent, accessible, and token-driven border architecture that defines visual separation, interaction states, and component structure across Figma, Elementor, Turbo Addons widgets, and AI-generated interfaces while maintaining production-ready quality.

---

# End of Document