# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Data Display

**File:** Avatar.md

**Component ID:** CMP-DSP-014

**Version:** 1.0.0

---

# Purpose

The Avatar component visually represents a person, organization, team, or digital identity using an image, initials, icon, or placeholder.

It provides immediate visual recognition while maintaining consistency, accessibility, responsiveness, and scalability across the Turbo Addons Design Operating System.

The Avatar component is used throughout dashboards, blogs, comments, testimonials, author profiles, teams, user accounts, messaging, CRM systems, and WooCommerce applications.

---

# Objective

The Avatar component answers one question.

> How should users and identities be represented consistently throughout the interface?

Every Avatar should be

Recognizable

↓

Accessible

↓

Responsive

↓

Consistent

↓

Scalable

↓

Reusable

↓

Repository Compliant

---

# Philosophy

Identity should be instantly recognizable.

Users should immediately understand

Person

↓

Organization

↓

Current Status

↓

Role

↓

Presence

↓

Relationship

An Avatar should improve recognition while minimizing interface clutter.

---

# Component Hierarchy

```
Identity

↓

Avatar

↓

Avatar Variants

↓

Avatar Group

↓

Applications
```

Avatar is the foundational identity component.

---

# Component Anatomy

```
Avatar

├── Container

├── Media
│   ├── Image
│   ├── Initials
│   ├── Icon
│   └── Placeholder
│
├── Status Indicator (Optional)
│
├── Badge (Optional)
│
├── Presence Ring (Optional)
│
└── Tooltip (Optional)
```

---

# Component Composition

Avatar may contain

Image

↓

Initials

↓

User Icon

↓

Organization Logo

↓

Presence Indicator

↓

Verification Badge

↓

Role Badge

↓

Tooltip

↓

Border

↓

Gradient Ring

↓

Custom Overlay

---

# Component Purpose

Represent

Users

↓

Authors

↓

Customers

↓

Employees

↓

Teams

↓

Organizations

↓

Contributors

↓

Administrators

↓

Support Agents

↓

Reviewers

↓

Members

↓

Communities

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| image | URL | No | None |
| initials | String | No | Auto |
| icon | Icon | No | User |
| alt | String | Yes | User |
| size | Token | No | Medium |
| shape | Enum | No | Circle |
| status | Enum | No | None |
| badge | Boolean | No | false |
| bordered | Boolean | No | false |
| interactive | Boolean | No | false |

---

# Supported Variants

```
Image

↓

Initials

↓

Icon

↓

Placeholder

↓

Verified

↓

Bordered

↓

Gradient

↓

Profile

↓

Minimal
```

---

# Supported Shapes

```
Circle

↓

Rounded

↓

Square
```

Repository default

```
Circle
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

↓

2XL

↓

3XL
```

---

# Supported Status Indicators

```
Online

↓

Offline

↓

Away

↓

Busy

↓

Invisible

↓

Custom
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

Disabled

↓

Loading

↓

Error
```

---

# Behaviour

Load Image

↓

Fallback to Initials

↓

Fallback to Icon

↓

Display Status

↓

Update Presence

↓

Maintain Shape

↓

Support Interaction

The Avatar should always display a recognizable identity.

---

# Fallback Rules

Priority

```
Image

↓

Initials

↓

Icon

↓

Placeholder
```

The Avatar should never appear empty.

---

# Presence Rules

Support

Online

↓

Offline

↓

Away

↓

Busy

↓

Invisible

↓

Custom Presence

Presence indicators should never rely only on color.

---

# Badge Rules

Support

Verification

↓

Role

↓

Notification

↓

Membership

↓

Achievement

↓

Custom Badge

Badges should remain visually secondary to the Avatar.

---

# Accessibility

Requirements

```html
<img
class="ta-avatar"
src="user.webp"
alt="John Smith">
```

Support

Meaningful Alt Text

↓

Keyboard Navigation

↓

Visible Focus

↓

Screen Readers

↓

Touch Accessibility

↓

44×44px Interactive Targets

↓

WCAG 2.2 AA Compliance

Decorative Avatars should use

```
alt=""
```

---

# Keyboard Navigation

Support

```
Tab

↓

Shift + Tab

↓

Enter

↓

Space
```

Interactive Avatars should behave like buttons or links.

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

Responsive Sizes

↓

Adaptive Borders

↓

Touch Friendly

↓

Scalable Status Indicator

Avatar proportions should remain consistent across all devices.

---

# Motion Rules

Support

Fade

↓

Scale

↓

Hover Elevation

↓

Status Transition

↓

Reduced Motion

Animation duration

```
120–200ms
```

Animations should subtly reinforce interaction.

---

# Design Tokens

Use repository tokens only

Color

↓

Typography

↓

Border

↓

Radius

↓

Shadow

↓

Spacing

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

click

↓

status-change

↓

error
```

---

# HTML Structure

```html
<div class="ta-avatar">

<img
src="avatar.webp"
alt="John Smith">

<span
class="ta-avatar__status">

</span>

</div>
```

---

# CSS Architecture

```css
.ta-avatar

.ta-avatar__image

.ta-avatar__initials

.ta-avatar__icon

.ta-avatar__status

.ta-avatar__badge

.ta-avatar--circle

.ta-avatar--rounded

.ta-avatar--online

.ta-avatar--loading

.ta-avatar--interactive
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
Avatar
```

Controls

Image

↓

Initials

↓

Shape

↓

Status

↓

Badge

↓

Border

↓

Size

↓

Typography

↓

Responsive Controls

↓

Accessibility

---

# Turbo Addons Mapping

Widget

```
Turbo Avatar
```

Repository Features

Dynamic User Data

↓

Fallback Initials

↓

Presence Status

↓

Responsive Sizes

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

Generate semantic Avatar components

↓

Generate meaningful alternative text

↓

Respect fallback priority

↓

Maintain consistent proportions

↓

Support responsive layouts

↓

Respect Design Tokens

↓

Respect repository naming

Never display an empty Avatar.

---

# Dependencies

Depends On

Image

↓

Icon

↓

Badge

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

Use Avatars for

User Profiles

↓

Authors

↓

Teams

↓

Testimonials

↓

Comments

↓

Customers

↓

Employees

↓

Communities

↓

Messaging

↓

Support Agents

Each Avatar should represent one identity.

---

# Anti Patterns

Never

❌ Stretch Avatar images

❌ Remove fallback support

❌ Use missing images without placeholders

❌ Ignore accessibility

❌ Use oversized badges

❌ Display presence using color only

❌ Distort aspect ratio

---

# Examples

Good

```
Profile Picture

↓

Author Avatar

↓

Customer Image

↓

Support Agent

↓

Team Member

↓

Reviewer
```

Poor

```
Broken Image

↓

Empty Circle

↓

Distorted Photo

↓

Missing Alt Text
```

Every Avatar should clearly represent a single identity.

---

# Repository Dependencies

Avatar inherits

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

Generate semantic, accessible Avatar components following repository standards.

Always preserve identity recognition, fallback behavior, and responsive consistency.

Never generate inaccessible or empty Avatar components.

---

## Ponytail

Index

Avatar

Profile Image

Status

Badge

Identity

Dependencies

Repository References

---

## Graphiti

Track

User Identity

Presence State

Avatar Relationships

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

from the approved Avatar specification.

---

# Repository Metadata

Document ID

CMP-DSP-014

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

✓ Avatar Structure

✓ Image Fallback

✓ Status Indicator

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

The Avatar component is successful when

• Every identity is represented clearly and consistently.

• Image fallbacks ensure no empty visual states.

• Accessibility and responsive behavior are integrated by default.

• Designers, developers, QA engineers, and AI systems share one standardized Avatar implementation.

• Repository standards remain consistent across every Turbo Addons website, dashboard, application, and Elementor widget.

---

# Avatar Statement

The Avatar component is the foundational identity representation component of the Turbo Addons AI Design Operating System.

Its mission is to transform user and organizational identities into reusable, scalable, accessible, and production-ready visual components that improve recognition, communication, and interface consistency across every Turbo Addons experience.

---

# End of Document
