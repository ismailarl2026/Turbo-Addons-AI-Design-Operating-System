# Turbo Addons AI Design Operating System

**Package:** 02_Widget_System

**File:** Widget_Responsive.md

**Version:** 1.0

---

# Purpose

This document defines the official responsive behavior for every Turbo Addons widget.

Widget Responsive ensures every widget adapts consistently across supported devices while maintaining usability, accessibility, and Design System standards.

Every widget must define its responsive behavior before implementation.

---

# Objective

Widget Responsive answers one question.

> How should this widget behave on different screen sizes?

Every widget must adapt without breaking layout, usability, or visual hierarchy.

---

# Philosophy

Responsive design is adaptation.

Not scaling.

Widgets should adapt to the available space while preserving their purpose.

---

# Responsive Lifecycle

```
Widget

↓

Desktop Layout

↓

Tablet Layout

↓

Mobile Layout

↓

Validation

↓

Production
```

---

# Supported Devices

Every widget must support

Desktop

Laptop

Tablet Landscape

Tablet Portrait

Mobile Large

Mobile Small

---

# Breakpoints

Use only repository Design System breakpoints.

Never define custom breakpoints inside widget documentation.

Breakpoints are inherited from

03_Design_System

↓

Responsive Tokens

---

# Responsive Categories

Every widget defines

Layout

Spacing

Typography

Images

Icons

Buttons

Containers

Interactions

Visibility

---

# Layout Behaviour

Desktop

Multi-column

Tablet

Adaptive columns

Mobile

Single column

Widgets should never cause horizontal scrolling.

---

# Width Behaviour

Support

Fixed Width

Fluid Width

Fill Container

Hug Content

Use Auto Layout whenever possible.

---

# Height Behaviour

Widgets should

Expand naturally

Avoid fixed heights

Support dynamic content

---

# Typography Behaviour

Every widget should define

Desktop

Display

Heading

Body

Tablet

Reduced Heading

Mobile

Readable Typography

Never reduce readability.

---

# Button Behaviour

Desktop

Standard Width

Tablet

Adaptive Width

Mobile

Full Width when appropriate

Touch targets must remain usable.

---

# Image Behaviour

Images should

Maintain aspect ratio

Crop safely

Support responsive loading

Avoid distortion

---

# Icon Behaviour

Icons should

Scale proportionally

Maintain stroke consistency

Remain readable

---

# Card Behaviour

Cards should

Stack naturally

Maintain spacing

Preserve hierarchy

Avoid overcrowding

---

# Table Behaviour

Desktop

Table Layout

Tablet

Scrollable if necessary

Mobile

Stacked or optimized layout

Avoid unusable tables.

---

# Carousel Behaviour

Desktop

Multiple visible items

Tablet

Reduced items

Mobile

Single item

Navigation must remain touch-friendly.

---

# Form Behaviour

Desktop

Multi-column

Tablet

Adaptive layout

Mobile

Single column

Inputs should remain easy to interact with.

---

# Navigation Behaviour

Desktop

Horizontal Navigation

Tablet

Compact Navigation

Mobile

Hamburger Navigation

Navigation should remain accessible.

---

# WooCommerce Behaviour

Desktop

Grid Layout

Tablet

Reduced Grid

Mobile

Single Column

Purchase flow should remain uninterrupted.

---

# Visibility Rules

Widgets may define

Always Visible

Desktop Only

Tablet Only

Mobile Only

Hidden

Use visibility sparingly.

---

# Touch Behaviour

Minimum touch target

44 × 44 px

Maintain spacing between interactive elements.

---

# Responsive Assets

Support

Responsive Images

SVG

Optimized Icons

Adaptive Backgrounds

Avoid oversized assets.

---

# Responsive Animations

Desktop

Full Motion

Tablet

Reduced Motion

Mobile

Minimal Motion

Respect reduced motion preferences.

---

# Responsive Design Tokens

Every widget should inherit

Spacing Tokens

Typography Tokens

Grid Tokens

Container Tokens

Radius Tokens

Motion Tokens

Never override Design System tokens.

---

# Elementor Behaviour

Support

Flexbox Containers

Grid Containers

Nested Containers

Responsive Controls

Container Width

Gap Controls

---

# Validation Checklist

Before approval verify

✓ Desktop Layout

✓ Tablet Layout

✓ Mobile Layout

✓ Widget Scaling

✓ Typography

✓ Images

✓ Buttons

✓ Forms

✓ Navigation

✓ WooCommerce

✓ Touch Targets

✓ Auto Layout

---

# AI Responsibilities

## Claude

Evaluate widget responsiveness before selection.

Reject widgets that do not satisfy responsive requirements.

---

## Ponytail

Index responsive metadata.

Retrieve responsive examples.

---

## Graphiti

Learn responsive widget patterns.

Recommend responsive layouts.

Track responsive success.

---

## GitHub

Maintain responsive documentation.

Track responsive improvements.

---

## Figma MCP

Generate responsive frames.

Apply Auto Layout.

Maintain responsive constraints.

---

# Prohibited Actions

Never

❌ Use fixed-width widgets on mobile

❌ Break responsive grids

❌ Distort images

❌ Create horizontal scrolling

❌ Ignore touch optimization

❌ Ignore Design System responsive tokens

---

# Success Criteria

Widget Responsive is successful when

- Every widget adapts correctly across supported devices.
- Layout integrity is preserved.
- Typography remains readable.
- Touch interaction is optimized.
- Elementor responsive controls map directly to the design.
- AI generates predictable responsive widget behavior.

---

# Widget Responsive Statement

Widget Responsive is the adaptive behavior layer of the Turbo Addons Widget System.

Its mission is to define consistent, reusable, and production-ready responsive behavior for every official Turbo Addons widget, ensuring seamless adaptation across devices while preserving usability, accessibility, Design System integrity, and Elementor compatibility.

---

# End of Document