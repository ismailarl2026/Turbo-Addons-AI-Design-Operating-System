# Turbo Addons AI Design Operating System

**Package:** 02_Widget_System

**File:** Widget_Selection_Rules.md

**Version:** 1.0

---

# Purpose

This document defines the official widget selection rules for the Turbo Addons AI Design Operating System.

It is the decision engine responsible for selecting the correct Turbo Addons widget for every page, section, component, and business scenario.

All AI systems must follow these rules before generating any design.

---

# Objective

Widget Selection Rules answer one question.

> Which official Turbo Addons widget should be used?

The goal is to maximize

- Widget Reuse
- Repository Consistency
- Elementor Compatibility
- Production Readiness

---

# Selection Philosophy

The system follows one rule

```
Business Goal

↓

Section Goal

↓

UX Goal

↓

Widget Category

↓

Widget

↓

Supporting Widgets

↓

Validation
```

Never start by choosing a widget.

Always start with the business problem.

---

# Widget Priority

Priority order

```
Official Turbo Addons Widget

↓

Official Widget Combination

↓

Repository Component

↓

Custom Component (Last Option)
```

Custom UI should only be created if no official widget can solve the problem.

---

# Decision Pipeline

```
Receive Project Context

↓

Identify Industry

↓

Identify Website Type

↓

Identify Page

↓

Identify Section

↓

Identify Business Goal

↓

Identify UX Goal

↓

Select Widget Category

↓

Select Primary Widget

↓

Select Supporting Widgets

↓

Validate Compatibility

↓

Return Widget Plan
```

---

# Rule 01

Business Goal First

Never select widgets based on appearance.

Always select widgets based on

- Lead Generation
- Product Sales
- Trust
- Conversion
- Information
- Engagement

---

# Rule 02

Industry Awareness

Example

Insurance

↓

Trust Building Widgets

Healthcare

↓

Information Widgets

SaaS

↓

Feature Showcase Widgets

WooCommerce

↓

Commerce Widgets

---

# Rule 03

Website Type

Landing Page

↓

Marketing Widgets

Corporate

↓

Content Widgets

Blog

↓

Dynamic Widgets

WooCommerce

↓

WooCommerce Widgets

---

# Rule 04

Section Based Selection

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

FAQ

↓

Accordion

---

Footer

↓

Navigation Menu

↓

Copy Right

↓

Social Bar

---

# Rule 05

Primary Widget

Every section should have

One Primary Widget

Example

Hero

↓

Hero Slider

---

Pricing

↓

Pricing Table Pro

---

FAQ

↓

Accordion

---

# Rule 06

Supporting Widgets

Supporting widgets enhance the primary widget.

Example

Hero Slider

+

Advanced Heading

+

Icon Button

+

Counter

+

Shape Divider

---

# Rule 07

Avoid Duplicate Purpose

Do not use multiple widgets serving the same purpose.

Example

❌

Accordion

+

Another FAQ Widget

Choose one solution.

---

# Rule 08

Reuse Before Create

Check

```
Existing Widget

↓

Existing Combination

↓

Repository Component

↓

Create New Component
```

---

# Rule 09

Compatibility

Verify

✓ Elementor Compatible

✓ Turbo Addons Widget

✓ Repository Documented

✓ Responsive

✓ Accessible

---

# Rule 10

Widget Combination

Maximum recommendation

Primary Widget

+

2–4 Supporting Widgets

Avoid excessive widget stacking.

---

# Rule 11

Performance

Prefer

Lightweight Widgets

↓

Reusable Widgets

↓

Low Complexity

Avoid unnecessary effects.

---

# Rule 12

Accessibility

Every selected widget must support

Keyboard Navigation

Responsive Behaviour

Readable Content

Touch Interaction

---

# Rule 13

Responsive

Every selected widget must support

Desktop

Tablet

Mobile

---

# Rule 14

Design System

Every selected widget must support

Color Tokens

Typography Tokens

Spacing Tokens

Radius Tokens

Motion Tokens

---

# Rule 15

Repository Rules

Always verify

Widget Documentation

Metadata

Compatibility

Dependencies

Validation Rules

---

# Rule 16

Business Mapping

Examples

Lead Generation

↓

Call To Action

↓

Contact Form 7

↓

Pricing Table Pro

---

Trust Building

↓

Review Archive

↓

Testimonial Slider

↓

Vision Card

---

Information

↓

Accordion

↓

Info Box

↓

Advanced Heading

---

Sales

↓

Pricing Table Pro

↓

Coupon Code

↓

Buy Now Button

---

# Rule 17

UX Mapping

Attention

↓

Hero Slider

Comparison

↓

Data Table

Trust

↓

Review Archive

Navigation

↓

Navigation Menu

Timeline

↓

Milestone Timeline

---

# Rule 18

Industry Mapping

Insurance

Hero Slider

Vision Card

Review Archive

Accordion

Pricing Table Pro

---

Healthcare

Hero Slider

Info Box

Team Slider

Accordion

Contact Form 7

---

Logistics

Hero Slider

Fancy Card

Counter

Milestone Timeline

Google Map

---

SaaS

Hero Slider

Pricing Table Pro

Counter

Accordion

Advanced Search

---

Restaurant

Food Menu

Image Carousel

Review Archive

Business Hour

Contact Info

---

# Rule 19

WooCommerce

Always prefer

Woo Product Image

↓

Woo Product Price

↓

Woo Product Rating

↓

Add To Cart

↓

Buy Now

↓

Woo Mini Cart

---

# Rule 20

Validation

Before approval verify

✓ Business Goal

✓ UX Goal

✓ Widget Exists

✓ Compatible

✓ Responsive

✓ Accessible

✓ Repository Rules

✓ Performance

---

# Decision Tree

```
Business Goal

↓

Section

↓

Category

↓

Primary Widget

↓

Supporting Widgets

↓

Validation

↓

Approved Widget Plan
```

---

# Output

Every widget decision should generate

- Primary Widget
- Supporting Widgets
- Widget Category
- Business Goal
- UX Goal
- Compatible Widgets
- Validation Status

---

# AI Responsibilities

## Claude

Make the widget selection.

Explain why each widget was chosen.

Never skip repository rules.

---

## Ponytail

Retrieve widget documentation.

Retrieve metadata.

Retrieve examples.

---

## Graphiti

Recommend

Similar Widgets

Successful Widget Patterns

Industry Widget Patterns

Widget Relationships

---

## Figma MCP

Implement only approved widgets.

Maintain widget hierarchy.

---

# Prohibited Actions

Never

❌ Invent widgets

❌ Use third-party Elementor widgets

❌ Ignore business goals

❌ Ignore repository documentation

❌ Use undocumented widget combinations

❌ Select widgets only for visual appearance

---

# Success Criteria

Widget Selection Rules are successful when

- Every widget solves a business problem.
- Widget combinations are consistent.
- Repository knowledge is respected.
- Official Turbo Addons widgets are always prioritized.
- Elementor implementation is straightforward.
- AI decisions are explainable and reproducible.

---

# Widget Selection Rules Statement

Widget Selection Rules are the decision engine of the Turbo Addons Widget System.

Their mission is to ensure every widget selection is driven by business goals, UX requirements, repository knowledge, and official Turbo Addons capabilities, producing consistent, maintainable, and production-ready Elementor templates.

---

# End of Document