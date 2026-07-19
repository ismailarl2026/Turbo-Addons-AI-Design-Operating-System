# Turbo Addons AI Design Operating System

**Package:** 04_Rules

**File:** Responsive_Rules.md

**Version:** 1.0

---

# Purpose

This document defines the official Responsive Rules for the Turbo Addons AI Design Operating System.

Responsive design is not simply resizing layouts.

Responsive design adapts the entire user experience to different devices, screen sizes, orientations, input methods, and viewing conditions.

Every AI-generated interface must remain usable, accessible, performant, and conversion-focused on every supported device.

---

# Objective

The Responsive Rules answer one question.

> How should AI adapt interfaces for every screen and device?

Every responsive decision should improve

- Usability
- Readability
- Accessibility
- Performance
- Conversion
- Navigation
- User Experience

---

# Philosophy

Users should never learn a different interface simply because they changed devices.

Content changes.

Layout adapts.

Experience remains consistent.

---

# Responsive Architecture

```
Business Goal

↓

User Context

↓

Device Type

↓

Viewport

↓

Responsive Tokens

↓

Layout

↓

Components

↓

Interactions

↓

Validation
```

Every responsive decision follows this hierarchy.

---

# Core Principles

Every responsive interface should be

Consistent

Flexible

Accessible

Efficient

Scalable

Touch Friendly

Production Ready

---

# Device Categories

Supported

Desktop

Laptop

Tablet

Large Tablet

Foldable

Large Mobile

Mobile

Landscape Mobile

Portrait Mobile

Future Devices

The repository should never rely on fixed screen sizes.

---

# Breakpoint Strategy

Responsive behavior should be based on

Viewport Width

↓

Content Needs

↓

Component Behavior

↓

Available Space

Never optimize only for one device.

---

# Content Priority

Content order never changes.

Only layout changes.

Priority remains

Primary Message

↓

Primary CTA

↓

Benefits

↓

Features

↓

Supporting Content

---

# Layout Adaptation

Desktop

Multi-column

↓

Tablet

Reduced Columns

↓

Mobile

Single Column

Maintain reading flow.

---

# Grid Adaptation

Desktop

12 Columns

↓

Tablet

8 Columns

↓

Mobile

4 Columns

All layouts inherit Grid Tokens.

---

# Container Rules

Containers should

Resize automatically

Maintain padding

Preserve alignment

Never use fixed widths.

---

# Typography Scaling

Typography scales using

Typography Tokens

↓

Responsive Tokens

↓

Viewport Rules

Never manually resize typography.

---

# Spacing Adaptation

Spacing should reduce gradually

Desktop

Generous

↓

Tablet

Balanced

↓

Mobile

Compact

Never remove breathing room.

---

# Navigation

Desktop

Horizontal Navigation

↓

Tablet

Collapsed Navigation

↓

Mobile

Drawer Navigation

Navigation should remain discoverable.

---

# Hero Sections

Desktop

Content + Visual

↓

Tablet

Balanced Stack

↓

Mobile

Vertical Layout

CTA remains immediately visible.

---

# Cards

Desktop

Multiple Columns

↓

Tablet

2 Columns

↓

Mobile

1 Column

Maintain equal spacing.

---

# Images

Images should

Scale proportionally

Maintain focal points

Load optimized sizes

Avoid unnecessary cropping.

---

# Video

Videos should

Scale responsively

Maintain aspect ratio

Support touch controls

Never overflow containers.

---

# Forms

Forms should

Expand to available width

Maintain readable spacing

Support touch input

Reduce typing effort

---

# Buttons

Buttons should

Remain visible

Support touch targets

Maintain hierarchy

Minimum touch area

44 × 44 px

Recommended

48 × 48 px

---

# Tables

Large tables should

Scroll horizontally

or

Transform into cards

Never break readability.

---

# Sidebar Behavior

Desktop

Visible Sidebar

↓

Tablet

Collapsible Sidebar

↓

Mobile

Hidden Drawer

Content remains the priority.

---

# Modal Behavior

Modals should

Resize automatically

Avoid full-screen when unnecessary

Become full-screen on small devices if required.

---

# Responsive Images

Support

AVIF

↓

WebP

↓

JPEG

Use

Responsive Sources

Lazy Loading

Modern Formats

---

# Orientation

Support

Portrait

Landscape

Folded

Expanded

Layouts should adapt naturally.

---

# Touch Interaction

Support

Tap

Swipe

Drag

Long Press

Avoid hover-only interactions.

---

# Hover States

Hover should enhance

Desktop

Never replace essential functionality on touch devices.

---

# Keyboard Support

Responsive interfaces should preserve

Keyboard Navigation

Focus Order

Accessibility

Across every breakpoint.

---

# Motion Adaptation

Reduce

Large animations

Parallax

Heavy transitions

on smaller devices.

---

# Accessibility

Maintain

Contrast

Readable Typography

Touch Targets

Keyboard Navigation

Screen Reader Support

Across every device.

---

# Performance

Optimize

Images

Fonts

Scripts

Widgets

Animations

For every viewport.

---

# Foldable Devices

Support

Single Screen

Dual Screen

Fold Transition

Content should never disappear behind folds.

---

# Density Rules

Desktop

Medium Density

↓

Tablet

Medium Density

↓

Mobile

Low Density

Increase readability as space decreases.

---

# Industry Adaptation

Insurance

Simple vertical flow

↓

Quote CTA

---

Healthcare

Large touch targets

↓

Appointment flow

---

SaaS

Dashboard adaptation

↓

Responsive widgets

---

WooCommerce

Product gallery optimization

↓

Mobile checkout

---

Agency

Portfolio adaptation

↓

Responsive showcase

---

Education

Course readability

↓

Progress tracking

---

# Responsive Validation

Verify

Desktop

Laptop

Tablet

Large Tablet

Foldable

Large Mobile

Mobile

Landscape

Portrait

---

# Repository Metadata

Every responsive rule stores

Rule ID

Breakpoint

Device Type

Priority

Dependencies

Validation Status

Version

---

# Validation Checklist

Before approval verify

✓ Grid Adaptation

✓ Layout Scaling

✓ Typography Scaling

✓ Responsive Images

✓ Navigation

✓ Forms

✓ Buttons

✓ Accessibility

✓ Performance

✓ Conversion Flow

---

# AI Responsive Decision Rules

Claude evaluates

Business Goal

↓

User Context

↓

Device Type

↓

Viewport

↓

Responsive Tokens

↓

Layout Rules

↓

Validation

Never hide important content simply to fit smaller screens.

---

# AI Responsibilities

## Claude

Design mobile-first while preserving desktop quality.

Maintain consistent user experience across every supported device.

Never compromise accessibility or conversion during responsive adaptation.

---

## Ponytail

Index

Responsive layouts

Breakpoints

Device behaviors

Component adaptations

Industry patterns

---

## Graphiti

Track

Responsive relationships

Device mappings

Layout transformations

Component adaptations

Accessibility dependencies

---

## GitHub

Maintain

Responsive documentation

Version history

Breakpoint updates

Migration notes

---

## Figma MCP

Generate

Responsive frames

Auto Layout

Breakpoint variants

Responsive components

Device previews

using repository standards.

---

# Prohibited Actions

Never

❌ Hide important CTAs on mobile

❌ Use fixed-width layouts

❌ Ignore touch interactions

❌ Break reading order

❌ Remove accessibility features

❌ Ignore foldable devices

❌ Create inconsistent responsive behavior

---

# Success Criteria

The Responsive Rules are successful when

- Every interface provides a consistent experience across devices.
- Layouts adapt without changing content priority.
- Components remain accessible and touch-friendly.
- Performance is optimized for every viewport.
- Responsive behavior is driven by Design Tokens and repository standards.
- AI consistently generates scalable, accessible, and production-ready responsive interfaces.

---

# Responsive Rules Statement

The Responsive Rules are the adaptive experience framework of the Turbo Addons AI Design Operating System.

Its mission is to transform responsive tokens, layout systems, accessibility standards, performance budgets, and business objectives into a unified adaptive strategy that delivers consistent, accessible, and conversion-focused experiences across desktops, laptops, tablets, foldable devices, mobile phones, Figma, Elementor, Turbo Addons widgets, and AI-generated interfaces.

---

# End of Document