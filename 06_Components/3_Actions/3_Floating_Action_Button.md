# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Actions

**File:** Floating_Action_Button.md

**Component ID:** CMP-ACT-003

**Version:** 1.0.0

---

# Purpose

The Floating Action Button (FAB) component provides a persistent, high-priority action that remains visible while users navigate a page or application.

It is designed to promote the single most important action within a screen.

A Floating Action Button should never compete with other primary actions.

---

# Objective

The Floating Action Button answers one question.

> What is the single most important action the user should perform from this screen?

Every Floating Action Button should be

Visible

↓

Persistent

↓

Accessible

↓

Responsive

↓

Recognizable

↓

Repository Compliant

---

# Philosophy

One screen.

One primary floating action.

A Floating Action Button should reduce effort by keeping the most important action immediately available.

It should never become visual clutter.

---

# Component Hierarchy

```
Primitive Component

↓

Button Component

↓

Floating Action Button

↓

Layout Components

↓

Pages

↓

Applications
```

---

# Component Anatomy

```
Floating Action Button

├── Container
├── Icon
├── Label (Optional)
├── Badge (Optional)
├── Ripple Effect (Optional)
└── Tooltip (Optional)
```

The icon is required.

The label is optional but recommended for extended variants.

---

# Component Composition

Floating Action Button may appear inside

Application Layouts

↓

Dashboards

↓

Mobile Interfaces

↓

Messaging Apps

↓

Task Managers

↓

Content Editors

↓

Media Applications

↓

E-commerce

It should remain independent of page content.

---

# Component Purpose

Typical actions include

Create

↓

Add

↓

Compose

↓

Start

↓

Scan

↓

Chat

↓

Upload

↓

Capture

↓

Purchase

↓

Contact

Only one primary action should be emphasized.

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| icon | Object | ✅ | — |
| aria_label | String | ✅ | — |
| variant | Enum | No | Primary |
| size | Enum | No | Large |
| extended | Boolean | No | false |
| label | String | No | None |
| position | Enum | No | Bottom Right |
| badge | String | No | None |
| tooltip | String | No | None |
| loading | Boolean | No | false |
| disabled | Boolean | No | false |
| elevation | Enum | No | Default |

---

# Supported Variants

```
Primary

↓

Secondary

↓

Extended

↓

Surface

↓

Success

↓

Danger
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

# Supported Positions

```
Bottom Right

↓

Bottom Left

↓

Bottom Center

↓

Top Right

↓

Top Left
```

Repository default

```
Bottom Right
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

Pressed

↓

Active

↓

Loading

↓

Disabled

↓

Hidden

↓

Extended
```

---

# Behaviour

Remain Visible

↓

Float Above Content

↓

Single Primary Action

↓

Optional Auto Hide

↓

Optional Expand

↓

Optional Tooltip

↓

Accessible Focus

The Floating Action Button should never obstruct essential content.

---

# Interaction Rules

Support

Mouse

↓

Keyboard

↓

Touch

↓

Screen Readers

↓

Voice Navigation

Interaction remains identical across devices.

---

# Accessibility

Requirements

```html
<button aria-label="Create New Task">
```

Support

Accessible Name

↓

Visible Focus

↓

Keyboard Navigation

↓

44×44px Minimum Touch Target

↓

Screen Reader Support

↓

High Contrast

↓

Reduced Motion

Every Floating Action Button requires an accessible label.

---

# Responsive Behaviour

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

Adaptation

Desktop

Large Floating Button

↓

Mobile

Compact Floating Button

↓

Small Screens

Avoid covering important UI elements.

---

# Positioning Rules

Repository recommendations

Bottom Offset

↓

Side Offset

↓

Safe Area Support

↓

Navigation Avoidance

↓

Keyboard Avoidance

↓

Floating Layer

Position should respect operating system safe areas.

---

# Elevation Rules

Floating Action Buttons remain above

Cards

↓

Content

↓

Lists

↓

Forms

↓

Images

Below

Modal

↓

Dialog

↓

Alert

↓

Toast

↓

System Overlay

Layer hierarchy should remain consistent.

---

# Animation Rules

Support

Appear

↓

Disappear

↓

Expand

↓

Collapse

↓

Ripple

↓

Hover Elevation

Respect

Reduced Motion

↓

Performance Budget

---

# Design Tokens

Use

Color Tokens

↓

Spacing Tokens

↓

Elevation Tokens

↓

Radius Tokens

↓

Shadow Tokens

↓

Motion Tokens

↓

Opacity Tokens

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

keydown

↓

keyup

↓

touchstart

↓

touchend

↓

show

↓

hide

↓

expand

↓

collapse
```

---

# HTML Structure

```html
<button
class="ta-fab ta-fab--primary"
aria-label="Create">

<svg class="ta-fab__icon"></svg>

</button>
```

Extended FAB

```html
<button class="ta-fab ta-fab--extended">

<svg></svg>

<span>Create Task</span>

</button>
```

---

# CSS Architecture

```css
.ta-fab

.ta-fab--primary

.ta-fab--extended

.ta-fab--small

.ta-fab--large

.ta-fab--loading

.ta-fab--disabled

.ta-fab--bottom-right

.ta-fab--bottom-left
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

Instance Swap

↓

Variables

↓

Auto Layout

↓

Constraints

↓

Developer Mode

---

# Elementor Mapping

Widget

```
Floating Action Button
```

Controls

Icon

↓

Label

↓

Extended

↓

Position

↓

Spacing

↓

Offset

↓

Tooltip

↓

Animation

↓

Responsive Controls

↓

Accessibility

---

# Turbo Addons Mapping

Widget

```
Turbo Floating Action Button
```

Repository Features

Global Styles

↓

Design Tokens

↓

Dynamic Icons

↓

Responsive Controls

↓

Motion Presets

↓

Accessibility

↓

Preset Library

---

# AI Generation Rules

AI should

Generate only one Floating Action Button per screen unless explicitly required

↓

Prefer Extended FAB only when additional clarity is needed

↓

Always require an accessible label

↓

Respect safe areas

↓

Avoid overlapping important interface elements

↓

Respect Design Tokens

↓

Respect Accessibility

↓

Respect Responsive Rules

---

# Dependencies

Depends On

Button Component

↓

Icon System

↓

Elevation System

↓

Motion System

↓

Design Tokens

↓

Accessibility Rules

↓

Responsive Rules

---

# Usage Guidelines

Use Floating Action Buttons for

Create New Item

↓

Compose Message

↓

Add Record

↓

Capture Content

↓

Primary Mobile Action

↓

Quick Contact

Avoid using Floating Action Buttons for secondary or destructive actions.

---

# Anti Patterns

Never

❌ Display multiple Floating Action Buttons without a clear hierarchy

❌ Cover essential content

❌ Replace navigation with a Floating Action Button

❌ Use decorative icons without meaning

❌ Remove keyboard accessibility

❌ Ignore safe area insets

❌ Hardcode positioning

❌ Use for destructive actions by default

---

# Examples

Good

```
Create Task

Compose Email

New Project

Start Chat

Add Product

Scan QR Code
```

Poor

```
Settings

Help

About

Privacy Policy

Terms

Random Action
```

A Floating Action Button should represent the highest-priority action.

---

# Repository Dependencies

Floating Action Button inherits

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

Generate one clear primary Floating Action Button.

Always respect accessibility, safe areas, and repository positioning rules.

Never generate multiple competing FABs unless explicitly required.

---

## Ponytail

Index

Floating Action Button

Properties

Variants

Position

Dependencies

Repository References

---

## Graphiti

Track

Usage Patterns

Component Relationships

Positioning Rules

Knowledge Graph

---

## GitHub

Maintain

Documentation

Version History

Implementation

Release Notes

Migration Records

---

## Figma MCP

Generate

Component Set

Variants

Properties

Variables

Auto Layout

Constraints

Developer Notes

from the approved Floating Action Button specification.

---

# Repository Metadata

Document ID

CMP-ACT-003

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

✓ Icon

✓ Accessible Label

✓ Variants

✓ States

✓ Position

✓ Safe Area Support

✓ Accessibility

✓ Responsive Behaviour

✓ Design Tokens

✓ HTML Structure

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

The Floating Action Button component is successful when

• Users immediately recognize the highest-priority action.

• The component remains visible without obstructing content.

• Accessibility and responsive behavior are fully maintained.

• Designers, developers, QA engineers, and AI systems implement one consistent Floating Action Button specification.

• Repository standards are preserved across every project.

---

# Floating Action Button Statement

The Floating Action Button component is the persistent primary action component of the Turbo Addons AI Design Operating System.

Its mission is to transform high-priority user actions, repository standards, Design Tokens, accessibility requirements, responsive behavior, elevation principles, and implementation rules into a reusable, scalable, and production-ready floating action component that provides immediate, accessible, and consistent interaction across every Turbo Addons interface.

---

# End of Document
