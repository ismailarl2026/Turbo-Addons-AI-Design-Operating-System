# Turbo Addons AI Design Operating System

**Package:** 01_Workflow

**File:** Widget_Selection.md

**Version:** 1.0

---

# Purpose

This document defines the official Widget Selection workflow for the Turbo Addons AI Design Operating System.

Widget Selection is responsible for choosing the most appropriate official Turbo Addons widgets for every page, section, and component.

Every generated template must be directly implementable inside Elementor using Turbo Addons.

---

# Objective

Widget Selection answers one question.

> Which Turbo Addons widget should build this section?

Only official Turbo Addons widgets may be selected.

---

# Workflow Position

```
Knowledge Retrieval

↓

Widget Selection

↓

Page Planning

↓

Section Planning
```

---

# Widget First Philosophy

The system follows one mandatory rule.

```
Official Widget

↓

Official Widget Combination

↓

Existing Component

↓

Custom Component (Last Option)
```

Custom UI should be avoided whenever an official widget can solve the problem.

---

# Widget Selection Pipeline

```
Receive Project Context

↓

Receive Section

↓

Determine Section Purpose

↓

Search Widget Library

↓

Evaluate Compatible Widgets

↓

Select Primary Widget

↓

Select Supporting Widgets

↓

Validate Mapping

↓

Return Widget Plan
```

---

# Widget Sources

Widgets must come only from

```
02_Widget_System
```

Never invent widgets.

Never rename widgets.

Never assume undocumented capabilities.

---

# Widget Categories

Search in

Content

Creative

Dynamic Content

Marketing Elements

Social

WooCommerce

Each section should use the appropriate category.

---

# Widget Priority

Priority order

```
Official Turbo Addons Widget

↓

Official Widget Combination

↓

Existing Repository Component

↓

Custom Component
```

---

# Section Mapping

Example

Hero

↓

Hero Slider

↓

Advanced Heading

↓

Icon Button

↓

Shape Divider

---

Features

↓

Fancy Card

↓

Icon Card

↓

Image Icon Card

---

Services

↓

Fancy Card

↓

Icon List

↓

Info Box

---

Pricing

↓

Pricing Table Pro

↓

Coupon Code

↓

Call To Action

---

Testimonials

↓

Testimonial Slider

↓

Review Star

↓

Single Testimonial

---

Team

↓

Team Slider

↓

Contact Info

---

FAQ

↓

Accordion

↓

Icon Button

---

Contact

↓

Contact Form 7

↓

Google Map

↓

Contact Info

---

Footer

↓

Navigation Menu

↓

Social Bar

↓

Copy Right

---

# Widget Combination Rules

Every section may contain

Primary Widget

+

Supporting Widgets

Example

```
Hero Slider

+

Advanced Heading

+

Icon Button

+

Shape Divider
```

Avoid excessive widget combinations.

---

# Widget Compatibility

Before selecting widgets verify

✓ Compatible with Elementor

✓ Official Turbo Addons widget

✓ Suitable for the section

✓ Responsive

✓ Repository documented

---

# Widget Reuse

Prefer widgets already used in

- Similar Templates
- Same Industry
- Same Layout

Repository consistency improves quality.

---

# Widget Limitations

Never use a widget outside its intended purpose.

Example

Do not use

Pricing Table

for

Testimonials

Always respect widget documentation.

---

# Widget Metadata

Load

- Widget Documentation
- Widget Metadata
- Compatible Widgets
- Examples

Metadata improves selection accuracy.

---

# Industry Examples

Insurance

Hero Slider

Advanced Heading

Icon Button

Vision Card

Review Archive

Accordion

Pricing Table Pro

---

Healthcare

Hero Slider

Info Box

Image Icon Card

Accordion

Team Slider

Contact Form 7

---

Logistics

Hero Slider

Fancy Card

Counter

Milestone Timeline

Call To Action

Google Map

---

SaaS

Hero Slider

Pricing Table Pro

Fancy Card

Counter

Advanced Search

Accordion

---

# Validation

Before returning verify

✓ Widget exists

✓ Widget documented

✓ Widget compatible

✓ Widget category correct

✓ Widget mapping complete

---

# Output

Widget Selection produces

- Primary Widget
- Supporting Widgets
- Widget Category
- Widget Purpose
- Widget Order

This output becomes the input for Page Planning.

---

# AI Responsibilities

## Ponytail

Retrieve widget documentation.

---

## Graphiti

Retrieve related widget patterns.

---

## Claude

Select widgets.

Explain widget selection.

---

## Figma MCP

Implement selected widgets.

---

# Prohibited Actions

Never

❌ Invent widgets

❌ Rename widgets

❌ Ignore widget documentation

❌ Ignore widget limitations

❌ Use third-party widgets

❌ Use unsupported Elementor widgets

---

# Success Criteria

Widget Selection is successful when

- Every section is mapped to official Turbo Addons widgets.
- Widget combinations remain logical.
- Repository documentation is respected.
- Templates are directly implementable in Elementor.
- No unsupported widgets appear in the final design.

---

# Widget Selection Statement

Widget Selection is the implementation bridge between repository knowledge and UI generation.

Its mission is to ensure every section of every template is built using official Turbo Addons widgets, producing consistent, reusable, maintainable, and production-ready Elementor designs.

---

# End of Document