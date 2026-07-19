# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Actions

**File:** Split_Button.md

**Component ID:** CMP-ACT-004

**Version:** 1.0.0

---

# Purpose

The Split Button component combines a primary action with a secondary action menu.

It enables users to execute the default action immediately while providing quick access to alternative actions without requiring additional interface space.

The primary action should represent the most common user choice.

---

# Objective

The Split Button answers one question.

> How can users quickly perform the primary action while still accessing related alternatives?

Every Split Button should be

Clear

↓

Efficient

↓

Accessible

↓

Predictable

↓

Responsive

↓

Reusable

↓

Repository Compliant

---

# Philosophy

One component.

One primary action.

Multiple secondary actions.

The default action should always be obvious.

Secondary actions should never compete with the primary action.

---

# Component Hierarchy

```
Primitive Component

↓

Button Component

↓

Split Button

↓

Composite Components

↓

Sections

↓

Pages
```

---

# Component Anatomy

```
Split Button

├── Primary Action Button
├── Divider
├── Dropdown Toggle
├── Dropdown Icon
├── Menu
│   ├── Menu Item
│   ├── Menu Item
│   └── Menu Item
└── Loading Indicator (Optional)
```

The primary action and menu toggle are required.

---

# Component Composition

Split Button may appear inside

Toolbars

↓

Forms

↓

Data Tables

↓

Dashboard Widgets

↓

Editors

↓

Management Panels

↓

Action Groups

↓

Application Headers

It should not be used for unrelated actions.

---

# Component Purpose

Typical actions include

Save

↓

Save As

↓

Save Draft

↓

Publish

↓

Export

↓

Duplicate

↓

Download

↓

Print

↓

Share

↓

Run

The primary action should be the most frequently used option.

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| label | String | ✅ | — |
| menu_items | Array | ✅ | — |
| variant | Enum | No | Primary |
| size | Enum | No | Medium |
| icon | Object | No | None |
| loading | Boolean | No | false |
| disabled | Boolean | No | false |
| menu_position | Enum | No | Bottom Start |
| full_width | Boolean | No | false |
| primary_action | Function | ✅ | — |

---

# Supported Variants

```
Primary

↓

Secondary

↓

Outline

↓

Ghost

↓

Danger

↓

Success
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

Focus

↓

Pressed

↓

Expanded

↓

Collapsed

↓

Loading

↓

Disabled
```

---

# Behaviour

Primary Click

↓

Execute Default Action

↓

Toggle Click

↓

Open Menu

↓

Menu Selection

↓

Execute Selected Action

↓

Close Menu

Only the dropdown toggle should open the menu.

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

Users should clearly distinguish between the primary action and the menu toggle.

---

# Accessibility

Requirements

```html
<button aria-label="Save"></button>

<button
aria-haspopup="menu"
aria-expanded="false"
aria-label="More save options">
</button>
```

Support

Accessible Labels

↓

Visible Focus

↓

Keyboard Navigation

↓

44×44px Touch Targets

↓

Screen Readers

↓

High Contrast

↓

Reduced Motion

↓

Escape to Close Menu

WCAG 2.2 AA compliance is mandatory.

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

On smaller screens

↓

Menu remains fully accessible

↓

Touch targets remain compliant

---

# Menu Behaviour

Support

Open

↓

Close

↓

Keyboard Navigation

↓

Arrow Navigation

↓

Escape

↓

Click Outside

↓

Focus Return

Menu should never remain open after action selection unless explicitly configured.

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

Elevation

↓

Motion

↓

Opacity

Hardcoded values are prohibited.

---

# Events

Supported events

```
primary_click

↓

toggle_click

↓

menu_open

↓

menu_close

↓

menu_select

↓

focus

↓

blur

↓

keydown

↓

touchstart
```

---

# HTML Structure

```html
<div class="ta-split-button">

<button class="ta-split-button__primary">
Save
</button>

<button
class="ta-split-button__toggle"
aria-haspopup="menu"
aria-expanded="false">

<svg></svg>

</button>

</div>
```

---

# CSS Architecture

```css
.ta-split-button

.ta-split-button__primary

.ta-split-button__toggle

.ta-split-button__menu

.ta-split-button__item

.ta-split-button--primary

.ta-split-button--outline

.ta-split-button--loading

.ta-split-button--disabled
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
Split Button
```

Controls

Primary Label

↓

Primary Link

↓

Menu Items

↓

Variant

↓

Size

↓

Icon

↓

Menu Position

↓

Colors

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
Turbo Split Button
```

Repository Features

Dynamic Menu

↓

Global Styles

↓

Responsive Controls

↓

Accessibility

↓

Motion Presets

↓

Design Tokens

↓

Preset Library

---

# AI Generation Rules

AI should

Reuse Split Button for grouped actions

↓

Use normal Button for single actions

↓

Always define one primary action

↓

Limit menu to related actions

↓

Respect Design Tokens

↓

Respect Accessibility

↓

Respect Responsive Rules

↓

Respect Repository Naming

---

# Dependencies

Depends On

Button Component

↓

Dropdown Menu

↓

Icon System

↓

Design Tokens

↓

Accessibility Rules

↓

Component States

↓

Component Variants

---

# Usage Guidelines

Use Split Buttons for

Save Options

↓

Export Options

↓

Download Formats

↓

Publish Actions

↓

Run Configurations

↓

Related Administrative Actions

Avoid using Split Buttons for unrelated or destructive actions.

---

# Anti Patterns

Never

❌ Place unrelated actions in the dropdown

❌ Hide the primary action

❌ Open the menu from the primary button

❌ Remove keyboard support

❌ Omit accessible labels

❌ Overload the menu with excessive options

❌ Hardcode styling

---

# Examples

Good

```
Save

▼

Save As

Save Draft

Export PDF
```

```
Export

▼

PDF

Word

Excel
```

Poor

```
Settings

▼

Delete

Help

Logout

Create User
```

Menu items should relate directly to the primary action.

---

# Repository Dependencies

Split Button inherits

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

Generate Split Buttons only when multiple related actions exist.

Maintain one clear default action.

Always preserve accessibility and repository standards.

---

## Ponytail

Index

Split Button

Menu Items

Variants

States

Dependencies

Repository References

---

## Graphiti

Track

Action Relationships

Menu Structure

Component Usage

Knowledge Graph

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

Auto Layout

Developer Notes

Menu Structure

from the approved Split Button specification.

---

# Repository Metadata

Document ID

CMP-ACT-004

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

✓ Primary Action

✓ Menu Items

✓ Variants

✓ States

✓ Accessibility

✓ Keyboard Navigation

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

The Split Button component is successful when

• Users can execute the default action immediately.

• Alternative actions are clearly organized and easily accessible.

• Keyboard, touch, and screen reader interactions are fully supported.

• Designers, developers, QA engineers, and AI systems implement one consistent Split Button specification.

• Repository standards remain consistent across all Turbo Addons projects.

---

# Split Button Statement

The Split Button component is the grouped action component of the Turbo Addons AI Design Operating System.

Its mission is to transform related user actions, repository standards, Design Tokens, accessibility requirements, responsive behavior, and implementation rules into a reusable, scalable, and production-ready action component that combines immediate execution with structured secondary actions across every Turbo Addons interface.

---

# End of Document
