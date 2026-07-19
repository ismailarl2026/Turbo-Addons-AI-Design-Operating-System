# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Data Display

**File:** Statistic.md

**Component ID:** CMP-DSP-006

**Version:** 1.0.0

---

# Purpose

The Statistic component presents one or more key metrics in a highly readable visual format.

It is designed to highlight important numerical information such as business KPIs, analytics, financial data, performance indicators, counters, growth metrics, and achievements.

Statistics should communicate information instantly.

---

# Objective

The Statistic component answers one question.

> How should important numerical information be presented for immediate understanding?

Every Statistic should be

Clear

↓

Meaningful

↓

Scannable

↓

Accessible

↓

Responsive

↓

Reusable

↓

Repository Compliant

---

# Philosophy

Numbers tell stories.

Users should immediately understand

Primary Metric

↓

Context

↓

Trend

↓

Comparison

↓

Time Period

↓

Status

The number should always be the visual priority.

---

# Component Hierarchy

```
Data Display

↓

Statistic

↓

Statistic Card

↓

Dashboard

↓

Analytics

↓

Applications
```

Statistic is a key performance visualization component.

---

# Component Anatomy

```
Statistic

├── Eyebrow (Optional)

├── Label

├── Primary Value

├── Prefix (Optional)

├── Suffix (Optional)

├── Trend Indicator
│   ├── Icon
│   ├── Percentage
│   └── Direction

├── Comparison (Optional)

├── Description (Optional)

├── Chart (Optional)

├── Progress (Optional)

└── Footer (Optional)
```

---

# Component Composition

Statistic may contain

Number

↓

Currency

↓

Percentage

↓

Icon

↓

Trend

↓

Mini Chart

↓

Progress Bar

↓

Badge

↓

Avatar

↓

Description

↓

CTA

↓

Custom Components

---

# Component Purpose

Display

Revenue

↓

Sales

↓

Visitors

↓

Orders

↓

Subscribers

↓

Downloads

↓

Conversion Rate

↓

Profit

↓

Growth

↓

Performance

↓

Engagement

↓

System Metrics

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| value | Number | ✅ | — |
| label | String | ✅ | — |
| prefix | String | No | None |
| suffix | String | No | None |
| trend | Enum | No | None |
| comparison | String | No | None |
| icon | Boolean | No | false |
| chart | Boolean | No | false |
| progress | Boolean | No | false |
| animated | Boolean | No | true |

---

# Supported Variants

```
Default

↓

Dashboard

↓

Minimal

↓

Card

↓

Outlined

↓

Filled

↓

Analytics

↓

Financial

↓

Counter
```

---

# Supported Sizes

```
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

Loading

↓

Updating

↓

Positive

↓

Negative

↓

Neutral

↓

Disabled
```

---

# Behaviour

Load Value

↓

Format Number

↓

Display Trend

↓

Animate Counter

↓

Update Metric

↓

Refresh Data

↓

Maintain Context

The metric should remain readable during updates.

---

# Number Formatting Rules

Support

Integer

↓

Decimal

↓

Currency

↓

Percentage

↓

Compact Numbers

↓

Scientific Notation

↓

Locale Formatting

Repository should automatically respect locale formatting.

---

# Trend Rules

Support

Increase

↓

Decrease

↓

Stable

↓

Unknown

↓

Forecast

Trend indicators should always include both visual and textual meaning.

---

# Comparison Rules

Support

Previous Period

↓

Target

↓

Average

↓

Industry Benchmark

↓

Custom Reference

Examples

```
+18%

vs last month

↓

12%

above target

↓

5%

below average
```

---

# Accessibility

Requirements

```html
<section
class="ta-statistic">

<h2>

Revenue

</h2>

<p>

$128,450

</p>

</section>
```

Support

Semantic HTML

↓

Screen Readers

↓

Visible Focus

↓

Accessible Labels

↓

Readable Numbers

↓

Color Independent Trend Indicators

↓

WCAG 2.2 AA Compliance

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

Scale Typography

↓

Wrap Labels

↓

Resize Charts

↓

Stack Content

Statistics should remain readable on all devices.

---

# Motion Rules

Support

Count Up Animation

↓

Progress Animation

↓

Trend Animation

↓

Loading Skeleton

↓

Reduced Motion

Animation duration

```
500–1500ms
```

Animation should communicate updates without distracting users.

---

# Design Tokens

Use repository tokens only

Color

↓

Typography

↓

Spacing

↓

Border

↓

Radius

↓

Elevation

↓

Shadow

↓

Motion

↓

Opacity

↓

Focus Ring

Hardcoded values are prohibited.

---

# Events

Supported events

```
load

↓

update

↓

refresh

↓

animate

↓

focus

↓

blur
```

---

# HTML Structure

```html
<section class="ta-statistic">

<p class="ta-statistic__label">

Revenue

</p>

<h2 class="ta-statistic__value">

$128,450

</h2>

<div class="ta-statistic__trend">

+18%

</div>

</section>
```

---

# CSS Architecture

```css
.ta-statistic

.ta-statistic__label

.ta-statistic__value

.ta-statistic__prefix

.ta-statistic__suffix

.ta-statistic__trend

.ta-statistic__comparison

.ta-statistic__chart

.ta-statistic--positive

.ta-statistic--negative

.ta-statistic--loading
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

Interactive Components

↓

Component Properties

↓

Developer Mode

---

# Elementor Mapping

Widget

```
Statistic
```

Controls

Value

↓

Label

↓

Prefix

↓

Suffix

↓

Trend

↓

Chart

↓

Progress

↓

Animation

↓

Typography

↓

Spacing

↓

Responsive Controls

↓

Accessibility

---

# Turbo Addons Mapping

Widget

```
Turbo Statistic
```

Repository Features

Dynamic Data

↓

Animated Counter

↓

Trend Indicator

↓

Mini Charts

↓

Progress Support

↓

Responsive Layout

↓

Accessibility

↓

Design Tokens

↓

Preset Library

---

# AI Generation Rules

AI should

Generate semantic Statistic components

↓

Prioritize the primary value

↓

Generate meaningful trend indicators

↓

Use locale-aware formatting

↓

Support responsive layouts

↓

Respect accessibility

↓

Respect repository naming

Never display metrics without labels or context.

---

# Dependencies

Depends On

Typography System

↓

Badge

↓

Progress

↓

Chart

↓

Icon

↓

Accessibility Rules

↓

Responsive Rules

↓

Design Tokens

---

# Usage Guidelines

Use Statistics for

Analytics Dashboards

↓

Business KPIs

↓

Sales Metrics

↓

Financial Reports

↓

Marketing Performance

↓

Website Analytics

↓

User Growth

↓

System Monitoring

↓

Project Progress

↓

Executive Dashboards

Each Statistic should communicate one primary metric.

---

# Anti Patterns

Never

❌ Display numbers without labels

❌ Use color alone for trends

❌ Animate continuously

❌ Hardcode number formats

❌ Ignore accessibility

❌ Overload one statistic with multiple KPIs

❌ Hide comparison context

---

# Examples

Good

```
Revenue

$128,450

+18% vs last month

↓

Conversion Rate

6.8%

+0.9%

↓

New Customers

1,245

+102 today

↓

Active Users

18,492
```

Poor

```
128450

↓

18%

↓

1234

↓

9999
```

Statistics should always provide context and meaning.

---

# Repository Dependencies

Statistic inherits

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

Generate semantic, accessible Statistic components following repository standards.

Always preserve hierarchy, formatting, and responsive behavior.

Never generate isolated numbers without descriptive context.

---

## Ponytail

Index

Statistic

Counter

Trend

Comparison

Analytics

Dependencies

Repository References

---

## Graphiti

Track

Metric Relationships

Business KPIs

Trend Analysis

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

Developer Notes

from the approved Statistic specification.

---

# Repository Metadata

Document ID

CMP-DSP-006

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

✓ Primary Metric

✓ Number Formatting

✓ Trend Indicator

✓ Comparison Data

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

The Statistic component is successful when

• Users understand key metrics within seconds.

• Numbers, trends, and comparisons remain clear across all devices.

• Accessibility and responsive behavior are integrated by default.

• Designers, developers, QA engineers, and AI systems share one standardized Statistic implementation.

• Repository standards remain consistent across every Turbo Addons dashboard, website, and application.

---

# Statistic Statement

The Statistic component is the key metric visualization component of the Turbo Addons AI Design Operating System.

Its mission is to transform business metrics, analytics, financial data, and performance indicators into reusable, scalable, accessible, and production-ready visual components that communicate meaningful insights across every Turbo Addons interface.

---

# End of Document
