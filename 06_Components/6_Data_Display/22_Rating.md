# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Data Display

**File:** Rating.md

**Component ID:** CMP-DSP-020

**Version:** 1.0.0

---

# Purpose

The Rating component visually communicates qualitative evaluation using icons, numbers, percentages, or progress indicators.

It enables users to quickly understand customer satisfaction, product quality, service performance, reviews, rankings, and feedback across websites and applications.

The Rating component is essential for WooCommerce products, testimonials, reviews, service listings, courses, blogs, and marketing pages.

---

# Objective

The Rating component answers one question.

> How should scores and evaluations be displayed consistently and intuitively?

Every Rating should be

Clear

↓

Trustworthy

↓

Accessible

↓

Responsive

↓

Scalable

↓

Reusable

↓

Repository Compliant

---

# Philosophy

Ratings help users make decisions.

Users should immediately understand

Overall Score

↓

Maximum Score

↓

Review Count

↓

Quality Level

↓

Confidence

↓

Comparison

A Rating should communicate quality instantly.

---

# Component Hierarchy

```
Data Display

↓

Rating

↓

Applications
```

Rating is the standard evaluation component.

---

# Component Anatomy

```
Rating

├── Container

├── Rating Icons
│   ├── Filled
│   ├── Half
│   └── Empty
│
├── Numeric Score
│
├── Maximum Score
│
├── Review Count
│
├── Label (Optional)
│
└── Tooltip (Optional)
```

---

# Component Composition

Rating may contain

Stars

↓

Hearts

↓

Thumbs

↓

Numbers

↓

Percentage

↓

Review Count

↓

Badge

↓

Tooltip

↓

Custom Icons

↓

Progress Indicator

---

# Component Purpose

Display

Product Ratings

↓

Customer Reviews

↓

Course Ratings

↓

Testimonials

↓

Service Quality

↓

Restaurant Reviews

↓

Hotel Ratings

↓

Skill Levels

↓

Performance Scores

↓

Rankings

↓

User Reputation

↓

Content Quality

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| value | Number | Yes | — |
| max | Number | No | 5 |
| icon | Enum | No | Star |
| show_number | Boolean | No | true |
| show_reviews | Boolean | No | false |
| reviews | Number | No | 0 |
| readonly | Boolean | No | true |
| allow_half | Boolean | No | true |
| interactive | Boolean | No | false |

---

# Supported Variants

```
Stars

↓

Hearts

↓

Thumbs

↓

Numeric

↓

Percentage

↓

Circular

↓

Progress

↓

Minimal

↓

Review Summary
```

---

# Supported Sizes

```
Extra Small

↓

Small

↓

Medium

↓

Large

↓

Extra Large
```

---

# Supported States

```
Default

↓

Hover

↓

Focused

↓

Selected

↓

Readonly

↓

Disabled

↓

Loading
```

---

# Behaviour

Load Rating

↓

Render Icons

↓

Display Score

↓

Display Review Count

↓

Handle Interaction

↓

Update Rating

↓

Maintain Precision

Readonly Ratings should never appear interactive.

---

# Value Rules

Support

Whole Numbers

↓

Half Values

↓

Decimal Values

↓

Percentage

↓

Custom Scale

↓

Weighted Average

Repository default

```
5 Point Scale
```

---

# Review Rules

Support

No Reviews

↓

Single Review

↓

Multiple Reviews

↓

Large Counts

↓

Hidden Counts

Examples

```
★★★★★

4.8

(327 Reviews)

↓

★★★★☆

4.2

(18)

↓

No Reviews Yet
```

---

# Accessibility

Requirements

```html
<div
class="ta-rating"
aria-label="Rated 4.8 out of 5">

★★★★★

<span>

4.8

</span>

</div>
```

Support

Semantic HTML

↓

ARIA Labels

↓

Keyboard Navigation

↓

Visible Focus

↓

Screen Readers

↓

Color Independent Meaning

↓

WCAG 2.2 AA Compliance

Ratings should always include a textual representation.

---

# Keyboard Navigation

Interactive Ratings support

```
Tab

↓

Shift + Tab

↓

Arrow Left

↓

Arrow Right

↓

Home

↓

End

↓

Enter

↓

Space
```

Readonly Ratings require no keyboard interaction.

---

# Responsive Behaviour

Support

Desktop

↓

Laptop

↓

Tablet

↓

Mobile

↓

Foldables

↓

Landscape

↓

Portrait

Responsive Adaptation

↓

Scale Icons

↓

Adaptive Typography

↓

Compact Review Count

↓

Flexible Layout

Ratings should remain readable across every device.

---

# Motion Rules

Support

Hover

↓

Selection

↓

Icon Fill

↓

Scale

↓

Reduced Motion

Animation duration

```
100–180ms
```

Animations should reinforce user feedback without distraction.

---

# Design Tokens

Use repository tokens only

Color

↓

Typography

↓

Spacing

↓

Radius

↓

Border

↓

Shadow

↓

Opacity

↓

Motion

↓

Focus Ring

Hardcoded values are prohibited.

---

# Events

Supported events

```
load

↓

hover

↓

focus

↓

blur

↓

select

↓

change

↓

reset
```

Interactive events apply only when `interactive=true`.

---

# HTML Structure

```html
<div
class="ta-rating"
aria-label="Rated 4.8 out of 5">

<div class="ta-rating__icons">

★★★★★

</div>

<span class="ta-rating__value">

4.8

</span>

<span class="ta-rating__reviews">

(327 Reviews)

</span>

</div>
```

---

# CSS Architecture

```css
.ta-rating

.ta-rating__icons

.ta-rating__icon

.ta-rating__value

.ta-rating__reviews

.ta-rating--readonly

.ta-rating--interactive

.ta-rating--selected

.ta-rating--disabled

.ta-rating--loading
```

---

# Figma Implementation

Use

Component Set

↓

Variants

↓

Variables

↓

Auto Layout

↓

Component Properties

↓

Interactive Components

↓

Developer Mode

---

# Elementor Mapping

Widget

```
Rating
```

Controls

Value

↓

Maximum Score

↓

Icon Type

↓

Review Count

↓

Interactive

↓

Typography

↓

Spacing

↓

Color

↓

Responsive Controls

↓

Accessibility

---

# Turbo Addons Mapping

Widget

```
Turbo Rating
```

Repository Features

Dynamic Ratings

↓

WooCommerce Reviews

↓

Half Ratings

↓

Custom Icons

↓

Responsive Layout

↓

Accessibility

↓

Design Tokens

↓

Preset Library

↓

Global Styles

---

# AI Generation Rules

AI should

Generate semantic Rating components

↓

Display both visual and textual values

↓

Support half ratings

↓

Generate accessible markup

↓

Support responsive layouts

↓

Respect Design Tokens

↓

Respect repository naming

Never communicate ratings using icons alone.

---

# Dependencies

Depends On

Icon

↓

Typography System

↓

Tooltip

↓

Accessibility Rules

↓

Responsive Rules

↓

Design Tokens

---

# Usage Guidelines

Use Ratings for

Products

↓

Testimonials

↓

Courses

↓

Hotels

↓

Restaurants

↓

Services

↓

Reviews

↓

Rankings

↓

Performance Scores

↓

User Reputation

Each Rating should communicate one measurable evaluation.

---

# Anti Patterns

Never

❌ Use ratings without numbers

❌ Depend only on icon color

❌ Display inconsistent scales

❌ Ignore accessibility

❌ Stretch rating icons

❌ Mix different scoring systems

❌ Misrepresent review counts

---

# Examples

Good

```
★★★★★

4.9

(2,438 Reviews)

↓

★★★★☆

4.2

(85 Reviews)

↓

92%

Recommended
```

Poor

```
★★★★★

↓

Yellow Stars Only

↓

No Score

↓

No Context
```

Ratings should always communicate measurable and trustworthy evaluations.

---

# Repository Dependencies

Rating inherits

00_System

↓

01_Repository

↓

02_Design_System

↓

03_Patterns

↓

04_Rules

↓

05_Specifications

↓

06_Components

↓

Data Display

---

# AI Responsibilities

## Claude

Generate semantic, accessible Rating components following repository standards.

Always preserve scoring accuracy, readability, and responsive behavior.

Never generate ambiguous or inaccessible rating displays.

---

## Ponytail

Index

Rating

Stars

Review Count

Score

Interactive Rating

Dependencies

Repository References

---

## Graphiti

Track

Rating Values

Review Relationships

Quality Metrics

Knowledge Graph

---

## GitHub

Maintain

Documentation

Implementation

Version History

Release Notes

Component Updates

---

## Figma MCP

Generate

Component Set

Variants

Auto Layout

Variables

Interactive States

Component Properties

Developer Notes

from the approved Rating specification.

---

# Repository Metadata

Document ID

CMP-DSP-020

↓

Category

Data Display

↓

Version

1.0.0

↓

Repository Version

Current

↓

Status

Approved

↓

Approval

Production Ready

---

# Validation Checklist

Before approval verify

✓ Rating Structure

✓ Score Accuracy

✓ Review Count

✓ Responsive Behaviour

✓ Accessibility

✓ Semantic HTML

✓ Design Tokens

✓ CSS Naming

✓ Figma Mapping

✓ AI Compliance

---

# Approval Status

Draft

↓

Review

↓

Approved

↓

Repository Standard

↓

Production Ready

---

# Success Criteria

The Rating component is successful when

• Users can understand quality and reputation immediately.

• Visual scores, numeric values, and review counts remain synchronized.

• Accessibility and responsive behavior are integrated by default.

• Designers, developers, QA engineers, and AI systems share one standardized Rating implementation.

• Repository standards remain consistent across every Turbo Addons website, WooCommerce store, application, and Elementor widget.

---

# Rating Statement

The Rating component is the evaluation and reputation component of the Turbo Addons AI Design Operating System.

Its mission is to transform reviews, scores, rankings, and quality indicators into reusable, scalable, accessible, and production-ready interface elements that improve trust, decision making, and user confidence across every Turbo Addons experience.

---

# End of Document
