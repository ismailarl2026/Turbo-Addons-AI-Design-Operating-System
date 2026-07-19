# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Navigation

**File:** Breadcrumb.md

**Component ID:** CMP-NAV-003

**Version:** 1.0.0

---

# Purpose

The Breadcrumb component provides users with contextual navigation by displaying the hierarchical path from the homepage to the current page.

It improves orientation, reduces navigation effort, enhances discoverability, and strengthens SEO through structured navigation.

The Breadcrumb is a secondary navigation component and should never replace the primary navigation.

---

# Objective

The Breadcrumb answers one question.

> Where am I, and how can I easily return to previous levels?

Every Breadcrumb should be

Clear

↓

Contextual

↓

Accessible

↓

Responsive

↓

SEO Friendly

↓

Reusable

↓

Repository Compliant

---

# Philosophy

Users should never feel lost.

The Breadcrumb continuously communicates

Current Location

↓

Navigation Path

↓

Hierarchy

↓

Parent Pages

↓

Navigation History

Navigation should always feel predictable.

---

# Component Hierarchy

```
Layout

↓

Page Header

↓

Breadcrumb

↓

Navigation Items

↓

Current Page
```

Breadcrumb is a contextual navigation component.

---

# Component Anatomy

```
Breadcrumb

├── Home Link
├── Separator
├── Parent Page
├── Separator
├── Child Page
├── Separator
└── Current Page
```

Example

```
Home

>

Products

>

Elementor Addons

>

Turbo Addons
```

---

# Component Composition

Breadcrumb may contain

Home

↓

Category

↓

Subcategory

↓

Section

↓

Parent Page

↓

Current Page

↓

Icons (Optional)

↓

Custom Separator

---

# Component Purpose

Help users

Understand Location

↓

Navigate Up

↓

Discover Structure

↓

Reduce Clicks

↓

Improve SEO

↓

Improve Orientation

↓

Improve User Confidence

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| items | Array | ✅ | — |
| separator | Enum | No | Chevron |
| home | Boolean | No | true |
| icons | Boolean | No | false |
| truncate | Boolean | No | false |
| max_items | Number | No | Unlimited |
| schema | Boolean | No | true |
| responsive | Boolean | No | true |

---

# Supported Variants

```
Default

↓

Minimal

↓

Outlined

↓

Filled

↓

Icon

↓

Centered
```

---

# Supported Sizes

```
Small

↓

Medium

↓

Large
```

---

# Supported States

```
Default

↓

Hover

↓

Focus

↓

Active

↓

Current

↓

Disabled
```

---

# Behaviour

Display Path

↓

Navigate Parent

↓

Highlight Current Page

↓

Update Automatically

↓

Collapse Long Paths (Optional)

The current page is never clickable.

---

# Navigation Rules

Support

Static Breadcrumbs

↓

Dynamic Breadcrumbs

↓

CMS Generated

↓

WooCommerce

↓

Blog Categories

↓

Documentation

↓

Nested Pages

↓

Custom Structure

Hierarchy should always remain logical.

---

# Separator Options

Support

```
>

↓

/

↓

→

↓

•

↓

Chevron

↓

Arrow

↓

Slash

↓

Custom Icon
```

Repository default

```
Chevron
```

---

# Truncation Rules

For long navigation paths

```
Home

>

...

>

Products

>

Turbo Addons
```

Always preserve

First Item

↓

Current Item

↓

Nearest Parent

---

# Accessibility

Requirements

```html
<nav
aria-label="Breadcrumb">

<ol>

<li>

<a href="/">

Home

</a>

</li>

</ol>

</nav>
```

Support

Semantic Navigation

↓

Ordered List

↓

Screen Readers

↓

Keyboard Navigation

↓

Visible Focus

↓

ARIA Labels

↓

Touch Accessibility

WCAG 2.2 AA compliance is mandatory.

---

# SEO Rules

Support

Schema.org

↓

BreadcrumbList

↓

Structured Data

↓

Rich Results

↓

Semantic HTML

Repository should generate structured data automatically.

---

# Responsive Behaviour

Support

Desktop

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

Support

↓

Truncated Breadcrumbs

↓

Horizontal Scroll

↓

Responsive Wrapping

---

# Motion Rules

Support

Hover Animation

↓

Focus Transition

↓

Reduced Motion

Animations should remain subtle.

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
click

↓

hover

↓

focus

↓

blur

↓

navigate
```

---

# HTML Structure

```html
<nav
class="ta-breadcrumb"
aria-label="Breadcrumb">

<ol>

<li>

<a href="/">

Home

</a>

</li>

<li>

Products

</li>

</ol>

</nav>
```

---

# CSS Architecture

```css
.ta-breadcrumb

.ta-breadcrumb__list

.ta-breadcrumb__item

.ta-breadcrumb__separator

.ta-breadcrumb__link

.ta-breadcrumb__current

.ta-breadcrumb--minimal

.ta-breadcrumb--filled
```

---

# Figma Implementation

Use

Component Set

↓

Variants

↓

Auto Layout

↓

Variables

↓

Component Properties

↓

Interactive States

↓

Developer Mode

---

# Elementor Mapping

Widget

```
Breadcrumb
```

Controls

Items

↓

Separator

↓

Icons

↓

Typography

↓

Spacing

↓

Colors

↓

Alignment

↓

Responsive Controls

↓

Schema

---

# Turbo Addons Mapping

Widget

```
Turbo Breadcrumb
```

Repository Features

Dynamic Breadcrumbs

↓

WooCommerce Support

↓

Blog Support

↓

Schema.org

↓

Accessibility

↓

Responsive Behaviour

↓

Preset Library

↓

Design Tokens

---

# AI Generation Rules

AI should

Generate semantic breadcrumbs

↓

Never make the current page clickable

↓

Maintain logical hierarchy

↓

Generate structured data

↓

Support responsive layouts

↓

Respect accessibility

↓

Respect repository naming

---

# Dependencies

Depends On

Navigation

↓

Link

↓

Icon

↓

Typography System

↓

SEO System

↓

Accessibility Rules

↓

Design Tokens

---

# Usage Guidelines

Use Breadcrumbs for

Documentation

↓

E-commerce

↓

CMS

↓

Knowledge Base

↓

Blog

↓

Nested Pages

↓

Dashboards

Avoid Breadcrumbs on shallow websites with only one navigation level.

---

# Anti Patterns

Never

❌ Display incorrect hierarchy

❌ Make the current page clickable

❌ Hide parent pages

❌ Ignore structured data

❌ Ignore accessibility

❌ Use inconsistent separators

❌ Hardcode navigation paths

---

# Examples

Good

```
Home

>

Documentation

>

Widgets

>

Turbo Addons
```

```
Home

>

Shop

>

Elementor

>

Turbo Addons
```

Poor

```
Home

>

Turbo Addons

>

Products

>

Documentation
```

Hierarchy should always match the actual page structure.

---

# Repository Dependencies

Breadcrumb inherits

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

Navigation

---

# AI Responsibilities

## Claude

Generate semantic Breadcrumbs using the repository hierarchy.

Always preserve page structure and accessibility.

Never generate misleading navigation paths.

---

## Ponytail

Index

Breadcrumb

Hierarchy

Schema

Navigation

Dependencies

Repository References

---

## Graphiti

Track

Navigation Hierarchy

Page Relationships

SEO Structure

Knowledge Graph

---

## GitHub

Maintain

Documentation

Implementation

Version History

Release Notes

SEO Updates

---

## Figma MCP

Generate

Component Set

Responsive Variants

Auto Layout

Variables

Interactive States

Developer Notes

from the approved Breadcrumb specification.

---

# Repository Metadata

Document ID

CMP-NAV-003

↓

Category

Navigation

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

✓ Navigation Hierarchy

✓ Current Page

✓ Responsive Behaviour

✓ Schema.org Support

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

The Breadcrumb component is successful when

• Users always understand their location within the site hierarchy.

• Navigation back to parent pages is effortless.

• SEO structured data is generated automatically.

• Accessibility and responsive behavior are integrated by default.

• Designers, developers, QA engineers, and AI systems share one standardized Breadcrumb implementation.

---

# Breadcrumb Statement

The Breadcrumb component is the contextual navigation component of the Turbo Addons AI Design Operating System.

Its mission is to transform page hierarchy, repository standards, Design Tokens, accessibility principles, SEO structured data, responsive behavior, and semantic HTML into a reusable, scalable, and production-ready navigation component that enables intuitive orientation and efficient navigation across every Turbo Addons interface.

---

# End of Document
