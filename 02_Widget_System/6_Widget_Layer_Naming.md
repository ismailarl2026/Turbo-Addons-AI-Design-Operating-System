# Turbo Addons AI Design Operating System

**Package:** 02_Widget_System

**File:** Widget_Layer_Naming.md

**Version:** 1.0

---

# Purpose

This document defines the official layer naming architecture for every Turbo Addons widget.

Its purpose is to create a one-to-one relationship between

- Figma
- Elementor
- Turbo Addons Widgets
- Repository Documentation
- AI Systems

Every generated design should have predictable, readable, and reusable layer names.

---

# Objective

Widget Layer Naming answers one question.

> How should every widget be organized inside Figma and mapped to Elementor?

Every generated layer should have one purpose and one official name.

---

# Philosophy

Layer names are documentation.

Layer names are implementation.

Layer names are repository knowledge.

Good layer naming allows

- Designers
- Developers
- Claude
- Graphiti
- Ponytail
- Figma MCP

to understand a design instantly.

---

# Layer Hierarchy

Every project follows

```
Page

↓

Section

↓

Container

↓

Widget

↓

Component

↓

Variant

↓

Element
```

Nothing should exist outside this hierarchy.

---

# Standard Structure

```
Page / Home

    Section / Hero

        Container / Main

            Widget / Hero Slider

                Component / Hero Content

                    Variant / Default

                        Element / Heading

                        Element / Description

                        Element / CTA

                        Element / Image
```

---

# Layer Naming Rules

Every layer should

✓ Be readable

✓ Be descriptive

✓ Be unique

✓ Use Title Case

✓ Use "/" hierarchy

Never use random names.

---

# Page Naming

Examples

```
Page / Home

Page / About

Page / Services

Page / Pricing

Page / Contact

Page / Blog

Page / Shop
```

---

# Section Naming

Examples

```
Section / Hero

Section / Features

Section / Benefits

Section / Pricing

Section / Testimonials

Section / FAQ

Section / Contact

Section / Footer
```

---

# Container Naming

Examples

```
Container / Main

Container / Left

Container / Right

Container / Content

Container / Media

Container / Grid

Container / Wrapper
```

---

# Widget Naming

Always use the official Turbo Addons widget name.

Examples

```
Widget / Hero Slider

Widget / Advanced Heading

Widget / Fancy Card

Widget / Pricing Table Pro

Widget / Accordion

Widget / Contact Form 7
```

Never abbreviate widget names.

---

# Component Naming

Examples

```
Component / Primary Button

Component / Feature Card

Component / Pricing Card

Component / Testimonial Card

Component / Team Member

Component / Contact Item
```

---

# Variant Naming

Supported variants

```
Variant / Default

Variant / Hover

Variant / Active

Variant / Focused

Variant / Disabled

Variant / Loading

Variant / Error

Variant / Success

Variant / Dark

Variant / Light
```

---

# Element Naming

Examples

```
Element / Heading

Element / Description

Element / Image

Element / Icon

Element / Badge

Element / Price

Element / Label

Element / Divider

Element / Background
```

---

# Auto Layout Naming

Examples

```
Auto Layout / Vertical

Auto Layout / Horizontal

Auto Layout / Grid

Auto Layout / Stack
```

---

# Asset Naming

Images

```
Image / Hero

Image / Product

Image / Team

Image / Testimonial
```

Icons

```
Icon / Arrow

Icon / Check

Icon / Location

Icon / Phone
```

Illustrations

```
Illustration / Hero

Illustration / Empty State
```

---

# Design Token Naming

Variables

```
Color / Primary

Color / Surface

Typography / H1

Spacing / XL

Radius / Large

Shadow / Medium

Motion / Fast
```

---

# Elementor Mapping

Every Figma widget maps directly.

Example

```
Widget / Hero Slider

↓

Turbo Addons Hero Slider

↓

Elementor Widget

↓

Frontend Output
```

---

# Layer Traceability

Every layer should support

```
Layer

↓

Widget

↓

Section

↓

Page

↓

Repository Documentation
```

Developers should always identify the originating widget.

---

# Naming Restrictions

Never use

```
Frame 1

Frame 2

Rectangle

Group

Group Copy

Copy

New

Temp

Test

Final Final

Layer 34
```

Unnamed layers are prohibited.

---

# Naming Format

Always

```
Type / Name
```

Examples

```
Section / Hero

Widget / Accordion

Component / FAQ Item

Element / Icon
```

---

# Figma Page Structure

```
Pages

↓

Desktop

Tablet

Mobile

Components

Variables

Assets
```

---

# Figma Component Structure

```
Component

↓

Variant

↓

State

↓

Elements
```

---

# Elementor Structure

```
Section

↓

Container

↓

Widget

↓

Content

↓

Style

↓

Advanced
```

Layer names should reflect this hierarchy.

---

# Widget Mapping Example

Hero Section

```
Section / Hero

Container / Main

Widget / Hero Slider

Component / Hero Content

Variant / Default

Element / Heading

Element / Description

Element / CTA

Element / Image
```

---

Pricing Section

```
Section / Pricing

Container / Grid

Widget / Pricing Table Pro

Component / Pricing Card

Variant / Premium

Element / Title

Element / Price

Element / Features

Element / Button
```

---

FAQ Section

```
Section / FAQ

Container / Main

Widget / Accordion

Component / FAQ Item

Variant / Expanded

Element / Question

Element / Answer

Element / Icon
```

---

# Validation Checklist

Before approval verify

✓ Page Naming

✓ Section Naming

✓ Container Naming

✓ Widget Naming

✓ Component Naming

✓ Variant Naming

✓ Element Naming

✓ Asset Naming

✓ Token Naming

✓ Elementor Mapping

✓ Repository Compliance

---

# AI Responsibilities

## Claude

Generate official layer names.

Never invent naming styles.

---

## Ponytail

Index layer naming.

Retrieve naming standards.

---

## Graphiti

Create relationships between

Layers

↓

Widgets

↓

Components

↓

Templates

---

## GitHub

Maintain naming documentation.

Track changes.

---

## Figma MCP

Generate

Pages

Sections

Containers

Widgets

Components

Variants

Elements

using official repository naming.

---

# Prohibited Actions

Never

❌ Use unnamed layers

❌ Use duplicate names

❌ Use abbreviations

❌ Break hierarchy

❌ Rename official widgets

❌ Mix naming styles

❌ Ignore Elementor mapping

---

# Success Criteria

Widget Layer Naming is successful when

- Every generated Figma file follows one naming system.
- Layer names directly map to Elementor.
- Repository search can identify every widget.
- Developers understand every structure immediately.
- AI systems share a common implementation language.
- Production files remain clean, scalable, and maintainable.

---

# Widget Layer Naming Statement

Widget Layer Naming is the structural language of the Turbo Addons Widget System.

Its mission is to create a universal naming convention that unifies Figma layers, Turbo Addons widgets, Elementor implementation, repository documentation, and AI reasoning into a single, predictable, and production-ready architecture.

---

# End of Document