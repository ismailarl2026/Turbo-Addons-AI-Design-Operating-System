# Turbo Addons AI Design Operating System

**Package:** 03_Design_System

**File:** Color_System.md

**Version:** 1.0

---

# Purpose

This document defines the official Color System for the Turbo Addons AI Design Operating System.

The Color System establishes a unified, scalable, accessible, and token-driven approach to color usage across every widget, component, layout, page, and template.

No color should exist outside this system.

---

# Objective

The Color System answers one question.

> Which color should be used and why?

Every color must have a semantic purpose.

---

# Philosophy

Color communicates meaning.

Color should never be decorative only.

Every color must support

Business Goals

↓

Visual Hierarchy

↓

Accessibility

↓

Usability

↓

Brand Identity

---

# Color Architecture

```
Brand Colors

↓

Semantic Colors

↓

Neutral Colors

↓

Surface Colors

↓

Component Colors

↓

Interactive Colors

↓

State Colors

↓

Design Tokens
```

Everything references Color Tokens.

---

# Color Categories

The repository supports

Primary

Secondary

Accent

Neutral

Surface

Border

Text

State

Overlay

Gradient

---

# Brand Colors

Brand colors define identity.

Generate

Primary Brand

Secondary Brand

Accent Brand

Support Colors

Brand colors should appear consistently.

---

# Semantic Colors

Every semantic color has one meaning.

```
Success

Warning

Error

Information

Primary Action

Secondary Action

Disabled

Focus
```

Never reuse semantic colors for unrelated purposes.

---

# Neutral Palette

The neutral palette supports readability.

```
Neutral 50

Neutral 100

Neutral 200

Neutral 300

Neutral 400

Neutral 500

Neutral 600

Neutral 700

Neutral 800

Neutral 900
```

Neutrals are used for

Backgrounds

Borders

Typography

Cards

Containers

---

# Surface Colors

Surface colors define elevation.

```
Surface Primary

Surface Secondary

Surface Tertiary

Surface Elevated

Surface Overlay
```

---

# Background Colors

Allowed backgrounds

Primary Background

Secondary Background

Muted Background

Dark Background

Light Background

Transparent

---

# Text Colors

Every text element uses

Primary Text

Secondary Text

Muted Text

Inverse Text

Disabled Text

Never use arbitrary text colors.

---

# Border Colors

Define

Light Border

Default Border

Strong Border

Focus Border

Error Border

Success Border

---

# Interactive Colors

Buttons

Links

Inputs

Navigation

Cards

Hover States

Focus States

Pressed States

---

# State Colors

Supported

Default

Hover

Focused

Active

Disabled

Loading

Success

Warning

Error

---

# Overlay Colors

Support

Modal Overlay

Image Overlay

Hero Overlay

Gradient Overlay

Never reduce readability.

---

# Gradient System

Allowed gradients

Linear

Radial

Mesh (Limited)

Hero Gradient

CTA Gradient

Decorative Gradient

Gradients should support branding.

---

# Color Tokens

Every color becomes

```
Color / Brand / Primary

Color / Brand / Secondary

Color / Text / Primary

Color / Surface / Primary

Color / Border / Default

Color / State / Success

Color / State / Error
```

Never hardcode hexadecimal values.

---

# Component Mapping

Buttons

↓

Primary Token

Cards

↓

Surface Token

Navigation

↓

Surface Token

Forms

↓

Border Token

Badges

↓

Semantic Token

---

# Widget Mapping

Every widget inherits

Brand Tokens

↓

Surface Tokens

↓

Typography Tokens

↓

State Tokens

Widgets never define colors independently.

---

# Accessibility

Contrast should satisfy

WCAG 2.2 AA

Verify

Text

Buttons

Links

Cards

Forms

Icons

---

# Dark Mode

Support

Background

Surface

Text

Border

Primary

Accent

Semantic Colors

Dark mode uses dedicated tokens.

---

# Color Usage Rules

Always

✓ Use Tokens

✓ Use Semantic Meaning

✓ Maintain Contrast

✓ Maintain Consistency

Never

❌ Use Random Colors

❌ Hardcode Values

❌ Mix Multiple Brand Colors

❌ Use Color Alone to Communicate Meaning

---

# Figma Variables

Every color should exist as a variable.

Example

```
Color / Brand / Primary

Color / Surface / Secondary

Color / Text / Primary

Color / State / Success
```

---

# Elementor Mapping

Figma Variables

↓

Design Tokens

↓

Elementor Global Colors

↓

Turbo Addons Widgets

↓

Frontend CSS Variables

---

# Repository Integration

Every color stores

Token Name

HEX

RGB

HSL

Semantic Purpose

Usage Rules

Accessibility Rating

Version

---

# AI Responsibilities

## Claude

Use only official Color Tokens.

Never invent colors.

---

## Ponytail

Index color documentation.

Retrieve token metadata.

---

## Graphiti

Create color relationships.

Recommend color usage patterns.

---

## GitHub

Track

Palette Versions

Token Changes

Migration History

---

## Figma MCP

Generate

Variables

Styles

Components

using official Color Tokens.

---

# Validation Checklist

Before approval verify

✓ Brand Colors

✓ Semantic Colors

✓ Neutral Palette

✓ Surface Colors

✓ Typography Colors

✓ Borders

✓ States

✓ Accessibility

✓ Variables

✓ Repository Compliance

---

# Success Criteria

The Color System is successful when

- Every visual element uses semantic color tokens.
- Brand consistency is preserved.
- Accessibility standards are satisfied.
- Figma and Elementor share the same color definitions.
- AI systems generate consistent color usage across all templates.

---

# Color System Statement

The Color System is the chromatic foundation of the Turbo Addons AI Design Operating System.

Its mission is to provide a scalable, semantic, accessible, and token-driven color architecture that ensures consistency across Figma, Elementor, Turbo Addons widgets, repository documentation, and AI-generated templates while preserving brand identity and production readiness.

---

# End of Document