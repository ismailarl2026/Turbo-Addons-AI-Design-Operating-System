# Turbo Addons AI Design Operating System

**Package:** 03_Design_System

**File:** Shadow_System.md

**Version:** 1.0

---

# Purpose

This document defines the official Shadow System for the Turbo Addons AI Design Operating System.

The Shadow System establishes the visual rendering rules for depth, separation, interaction, and hierarchy across every widget, component, layout, page, and template.

Shadows should reinforce elevation.

Shadows should never become decoration.

Every shadow must follow this system.

---

# Objective

The Shadow System answers one question.

> How should depth be visually rendered?

Shadows should improve

- Hierarchy
- Focus
- Readability
- Interaction
- Accessibility
- Visual Consistency

---

# Shadow Philosophy

Shadows communicate depth.

Depth communicates hierarchy.

Hierarchy improves usability.

Every shadow should exist because an element has elevation.

Never create shadows without elevation.

---

# Shadow Architecture

```
Elevation

↓

Shadow Types

↓

Shadow Scale

↓

Shadow Tokens

↓

Components

↓

Widgets

↓

Pages

↓

Frontend
```

---

# Shadow Principles

Every shadow should be

Consistent

Subtle

Natural

Accessible

Token Driven

Reusable

Production Ready

---

# Shadow Types

Supported

Ambient Shadow

Key Shadow

Contact Shadow

Inset Shadow

Focus Shadow

Glow Shadow (Limited)

Overlay Shadow

---

# Ambient Shadow

Purpose

Soft environmental lighting.

Recommended

Cards

Containers

Sections

Large Components

---

# Key Shadow

Purpose

Primary depth indication.

Used for

Buttons

Cards

Dropdowns

Navigation

---

# Contact Shadow

Purpose

Object touching surface.

Recommended

Floating Buttons

Cards

Images

---

# Inset Shadow

Purpose

Inner depth.

Use only for

Inputs

Search Fields

Pressed States

Avoid decorative inset shadows.

---

# Focus Shadow

Purpose

Accessibility

Keyboard Focus

Interactive Components

Should always remain visible.

---

# Glow Shadow

Allowed only for

Success

Error

Warning

Focus

Avoid decorative glowing effects.

---

# Shadow Scale

Official Shadow Levels

```
Shadow 0

Shadow 1

Shadow 2

Shadow 4

Shadow 8

Shadow 12

Shadow 16

Shadow 20

Shadow 24
```

These map directly to the Elevation System.

---

# Shadow Tokens

Every shadow becomes

```
Shadow / None

Shadow / XS

Shadow / SM

Shadow / MD

Shadow / LG

Shadow / XL

Shadow / 2XL
```

Never hardcode shadows.

---

# Multi-layer Shadows

Allowed

Ambient

+

Key

Maximum

2 Layers

Avoid complex shadow stacks.

---

# Component Shadow Rules

Cards

Shadow / SM

---

Buttons

Shadow / XS

---

Dropdown

Shadow / LG

---

Modal

Shadow / XL

---

Tooltip

Shadow / LG

---

Drawer

Shadow / XL

---

Toast

Shadow / LG

---

# Hover Shadows

Hover may increase

One Shadow Level

Example

```
Shadow / SM

↓

Hover

Shadow / MD
```

Never exaggerate hover depth.

---

# Pressed Shadows

Pressed state

Reduces

Shadow

↓

Elevation

Simulating physical interaction.

---

# Disabled Components

Disabled components

Use

Minimal

or

No Shadow

Avoid implying interaction.

---

# Dark Mode

Dark mode uses

Lower Opacity

↓

Shorter Blur

↓

Surface Contrast

Avoid bright shadows.

---

# Glass Surfaces

Optional

Use

Soft Shadow

+

Background Blur

Maintain accessibility.

---

# Blur Rules

Shadow Blur

Should remain subtle.

Avoid

Large blur radius

Heavy diffusion

Performance-heavy effects.

---

# Color Rules

Shadow colors

Should reference

Neutral Tokens

↓

Opacity Tokens

↓

Dark Mode Tokens

Never use pure black.

---

# Shadow Opacity

Recommended

Low

↓

Medium

↓

High

Never exceed repository opacity limits.

---

# Elevation Mapping

Every elevation level references

Elevation Token

↓

Shadow Token

↓

CSS Variable

↓

Figma Effect Style

↓

Elementor Shadow

---

# Motion Integration

Shadow transitions use

Motion Tokens

↓

Ease Out

↓

Transform

Avoid animating blur radius.

---

# Accessibility

Shadows should never replace

Borders

Focus Indicators

Semantic Colors

Maintain sufficient contrast.

---

# Responsive Rules

Desktop

Standard Shadows

Tablet

Same

Mobile

Reduced if necessary

Maintain hierarchy.

---

# CSS Mapping

```
Shadow Token

↓

CSS Variable

↓

box-shadow

↓

Frontend
```

---

# Figma Effect Styles

Every shadow exists as

```
Effect Style

↓

Shadow Token

↓

Component
```

Never create local effects.

---

# Elementor Mapping

Shadow Tokens map to

Container Shadow

↓

Widget Shadow

↓

Button Shadow

↓

Hover Shadow

↓

Frontend

---

# Performance Guidelines

Prefer

Single Shadow

↓

Reusable Effect Styles

↓

Token-Based Rendering

Avoid

Multiple Shadows

Large Blur

Continuous Shadow Animation

---

# AI Shadow Decision Rules

Claude evaluates

Elevation

↓

Component Type

↓

Interaction

↓

Accessibility

↓

Performance

↓

Shadow Token

Never assign shadows independently.

---

# Repository Metadata

Every shadow stores

Shadow ID

Elevation Level

Blur Radius

Spread

Opacity

Color Token

CSS Variable

Usage Rules

Version

---

# Validation Checklist

Before approval verify

✓ Shadow Type

✓ Shadow Scale

✓ Shadow Tokens

✓ Elevation Mapping

✓ Accessibility

✓ Performance

✓ Dark Mode

✓ CSS Variables

✓ Figma Effect Styles

✓ Elementor Mapping

---

# AI Responsibilities

## Claude

Use official Shadow Tokens.

Never invent shadow values.

---

## Ponytail

Index shadow documentation.

Recommend shadow usage.

---

## Graphiti

Track

Shadow Relationships

Elevation Mapping

Component Usage

Performance History

---

## GitHub

Maintain

Shadow Documentation

Version History

Migration Notes

---

## Figma MCP

Generate

Effect Styles

Shadow Variables

Component Effects

using repository standards.

---

# Prohibited Actions

Never

❌ Hardcode box-shadow

❌ Use decorative shadows

❌ Use more than two shadow layers

❌ Ignore Elevation Tokens

❌ Ignore accessibility

❌ Ignore performance

❌ Create local shadow styles

---

# Success Criteria

The Shadow System is successful when

- Every shadow represents meaningful elevation.
- Components share a consistent depth language.
- Figma and Elementor use identical shadow definitions.
- Performance remains high through token-based rendering.
- Accessibility and readability are preserved.
- AI applies shadows consistently using Elevation and Shadow Tokens.

---

# Shadow System Statement

The Shadow System is the visual depth rendering layer of the Turbo Addons AI Design Operating System.

Its mission is to provide a consistent, accessible, performance-optimized, and token-driven shadow architecture that translates Elevation Tokens into reusable visual effects across Figma, Elementor, Turbo Addons widgets, and AI-generated interfaces while maintaining production-ready quality and a unified visual language.

---

# End of Document