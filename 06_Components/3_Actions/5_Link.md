# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Actions

**File:** Link.md

**Component ID:** CMP-ACT-005

**Version:** 1.0.0

---

# Purpose

The Link component enables users to navigate between pages, sections, resources, files, applications, or external destinations.

Unlike a Button, a Link is used for navigation rather than triggering an application action.

Every Link should clearly communicate where it leads.

---

# Objective

The Link component answers one question.

> Where can the user navigate next?

Every Link should be

Clear

↓

Recognizable

↓

Accessible

↓

Responsive

↓

Consistent

↓

Reusable

↓

Repository Compliant

---

# Philosophy

Buttons perform actions.

Links perform navigation.

Never use a Button when a Link is the correct semantic choice.

Users should immediately recognize clickable navigation.

---

# Component Hierarchy

```
Primitive Component

↓

Navigation Component

↓

Link

↓

Composite Components

↓

Sections

↓

Templates

↓

Pages
```

Links are one of the repository's core navigation primitives.

---

# Component Anatomy

```
Link

├── Container
├── Leading Icon (Optional)
├── Label
├── Trailing Icon (Optional)
├── Badge (Optional)
└── External Indicator (Optional)
```

The label and destination are required.

---

# Component Composition

Links may appear inside

Navigation

↓

Cards

↓

Hero Sections

↓

Pricing Tables

↓

Feature Lists

↓

Breadcrumbs

↓

Pagination

↓

Footer

↓

Sidebar

↓

Documentation

↓

Blog Articles

---

# Component Purpose

Navigate to

Internal Pages

↓

External Websites

↓

Sections

↓

Downloads

↓

Email

↓

Phone Numbers

↓

Documentation

↓

Applications

↓

Anchors

↓

Resources

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| label | String | ✅ | — |
| href | String | ✅ | — |
| target | Enum | No | Self |
| rel | String | No | Auto |
| variant | Enum | No | Default |
| size | Enum | No | Medium |
| icon | Object | No | None |
| icon_position | Enum | No | Trailing |
| underline | Boolean | No | Auto |
| external | Boolean | No | false |
| disabled | Boolean | No | false |

---

# Supported Variants

```
Default

↓

Primary

↓

Secondary

↓

Subtle

↓

Inline

↓

Standalone

↓

Footer

↓

Navigation
```

Variants modify presentation only.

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

Focus

↓

Visited

↓

Active

↓

Disabled
```

---

# Behaviour

Navigate

↓

Focus

↓

Hover Feedback

↓

Visited Tracking

↓

External Indicator

↓

Open New Tab (Optional)

Links should never trigger destructive actions.

---

# Interaction Rules

Support

Mouse

↓

Keyboard

↓

Touch

↓

Assistive Technology

↓

Voice Navigation

Links remain predictable across all platforms.

---

# Accessibility

Requirements

Semantic HTML

```html
<a href="">
```

Support

Accessible Label

↓

Visible Focus

↓

Keyboard Navigation

↓

Screen Readers

↓

Descriptive Link Text

↓

External Link Announcement

↓

High Contrast

↓

Reduced Motion

Avoid generic labels such as

```
Click Here

Read More

Learn More
```

without context.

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

Links should remain easy to activate on touch devices.

---

# External Links

External links should

Display External Icon (Optional)

↓

Open New Tab (Optional)

↓

Use

```
rel="noopener noreferrer"
```

↓

Announce External Navigation

Users should understand when they leave the current website.

---

# Design Tokens

Use repository tokens only

Color

↓

Typography

↓

Spacing

↓

Motion

↓

Underline

↓

Focus Ring

↓

Opacity

Hardcoded values are prohibited.

---

# Events

Supported events

```
click

↓

focus

↓

blur

↓

mouseenter

↓

mouseleave

↓

keydown

↓

keyup

↓

touchstart

↓

touchend
```

---

# HTML Structure

```html
<a
href="/pricing"
class="ta-link ta-link--primary">

Pricing

</a>
```

External Link

```html
<a
href="https://example.com"
target="_blank"
rel="noopener noreferrer">

Documentation

</a>
```

---

# CSS Architecture

```css
.ta-link

.ta-link--primary

.ta-link--secondary

.ta-link--inline

.ta-link--footer

.ta-link--navigation

.ta-link--disabled

.ta-link--visited
```

---

# Figma Implementation

Use

Component Set

↓

Variants

↓

Boolean Properties

↓

Text Properties

↓

Instance Swap

↓

Variables

↓

Auto Layout

↓

Developer Mode

---

# Elementor Mapping

Widget

```
Link
```

Controls

Text

↓

URL

↓

Target

↓

Variant

↓

Typography

↓

Colors

↓

Hover

↓

Underline

↓

Icons

↓

Responsive Controls

---

# Turbo Addons Mapping

Widget

```
Turbo Link
```

Repository Features

Global Styles

↓

Dynamic Links

↓

Icons

↓

Responsive Controls

↓

Accessibility

↓

Preset Library

↓

Design Tokens

---

# AI Generation Rules

AI should

Use Link for navigation

↓

Use Button for actions

↓

Always require descriptive labels

↓

Respect repository variants

↓

Respect Design Tokens

↓

Respect Accessibility

↓

Respect Responsive Rules

↓

Respect semantic HTML

---

# Dependencies

Depends On

Typography System

↓

Color System

↓

Icon System

↓

Accessibility Rules

↓

Responsive Rules

↓

Design Tokens

---

# Usage Guidelines

Use Links for

Navigation

↓

Documentation

↓

Downloads

↓

Contact Methods

↓

External Resources

↓

Anchor Navigation

Do not use Links for

Submitting Forms

↓

Deleting Content

↓

Saving Changes

↓

Purchasing

↓

Application Commands

---

# Anti Patterns

Never

❌ Use Links to submit forms

❌ Use Buttons for page navigation

❌ Hide link styling

❌ Remove focus indicators

❌ Use vague labels

❌ Omit destination URLs

❌ Hardcode colors

---

# Examples

Good

```
View Pricing

Read Documentation

Download Brochure

Contact Sales

Privacy Policy

View All Features
```

Poor

```
Click Here

Read More

Open

Next

Go
```

Labels should communicate destination clearly.

---

# Repository Dependencies

Link inherits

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

Actions

---

# AI Responsibilities

## Claude

Generate semantic Links for navigation.

Never replace navigation with Buttons.

Always generate descriptive link text.

Maintain accessibility and repository compliance.

---

## Ponytail

Index

Link

Variants

States

Properties

Dependencies

Repository References

---

## Graphiti

Track

Navigation Relationships

Usage

Knowledge Graph

Component Evolution

---

## GitHub

Maintain

Documentation

Implementation

Version History

Release Notes

Migration Records

---

## Figma MCP

Generate

Component Set

Variants

Properties

Variables

Developer Notes

Auto Layout

from the approved Link specification.

---

# Repository Metadata

Document ID

CMP-ACT-005

↓

Category

Actions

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

✓ Label

✓ Destination

✓ Variants

✓ States

✓ Accessibility

✓ Responsive Behaviour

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

The Link component is successful when

• Users immediately understand where navigation will take them.

• Navigation remains accessible across all devices and assistive technologies.

• Designers, developers, QA engineers, and AI systems share one consistent Link implementation.

• Repository standards remain consistent across all Turbo Addons projects.

• Semantic HTML and accessibility best practices are always preserved.

---

# Link Statement

The Link component is the primary navigation component of the Turbo Addons AI Design Operating System.

Its mission is to transform navigation requirements, repository standards, Design Tokens, accessibility principles, responsive behavior, and semantic HTML into a reusable, scalable, and production-ready navigation component that provides clear, accessible, and consistent movement between pages, resources, sections, and applications across the entire Turbo Addons ecosystem.

---

# End of Document
