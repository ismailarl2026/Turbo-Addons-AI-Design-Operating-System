# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Folder:** Foundations

**File:** Component_Naming.md

**Version:** 1.0.0

---

# Purpose

This document defines the official Component Naming Standards for the Turbo Addons AI Design Operating System.

Naming is one of the most important foundations of a scalable Design System.

A predictable naming system enables designers, developers, QA engineers, documentation writers, and AI systems to understand, locate, reuse, and maintain components efficiently.

Every reusable component in the repository must follow these naming standards.

---

# Objective

The Component Naming Specification answers one question.

> How should every component be named so that it remains consistent, scalable, searchable, and AI-friendly?

Every naming rule should define

• Component Names

• Variant Names

• Property Names

• State Names

• Layer Names

• Asset Names

• File Names

• Folder Names

• Code References

• AI References

---

# Philosophy

Good naming removes ambiguity.

A component name should describe

What it is

↓

What it does

↓

Where it belongs

Never name components based on appearance.

Always name them by purpose.

---

# Naming Architecture

```
Repository

↓

Category

↓

Component

↓

Variant

↓

Property

↓

State

↓

Instance
```

Naming should follow this hierarchy.

---

# Naming Principles

Every name should be

Clear

↓

Consistent

↓

Descriptive

↓

Scalable

↓

Reusable

↓

Searchable

↓

Repository Compliant

---

# Principle 01

## Name by Purpose

Correct

```
Primary_Button

Pricing_Card

Navigation_Menu

Feature_Card

Search_Box
```

Incorrect

```
Blue_Button

Rounded_Box

Large_Box

Cool_Button

Fancy_Card
```

Appearance changes.

Purpose remains.

---

# Principle 02

## Use Pascal Case

Repository standard

```
Primary_Button

Feature_Card

Pricing_Table

Hero_Section

Navigation_Menu
```

Avoid

```
primarybutton

primary-button

PRIMARYBUTTON

primaryButton
```

---

# Principle 03

## Use Singular Names

Correct

```
Button

Card

Avatar

Badge

Modal

Toast
```

Avoid

```
Buttons

Cards

Badges

Inputs
```

A component represents one reusable object.

---

# Principle 04

## Be Specific

Correct

```
Pricing_Card

Testimonial_Card

User_Avatar

Profile_Menu

Product_Image
```

Avoid

```
Card

Menu

Image

Section

Box
```

Specific names improve discoverability.

---

# Principle 05

## Category First

Repository structure

```
Navigation

↓

Navbar

↓

Navbar_Link

↓

Navbar_Menu

↓

Navbar_Button
```

Components should inherit category context.

---

# Principle 06

## Avoid Abbreviations

Correct

```
Navigation

Accordion

Breadcrumb

Comparison_Table
```

Avoid

```
Nav

Acc

BC

CompTbl
```

Use complete words whenever possible.

---

# Principle 07

## Variant Naming

Variants describe appearance or behavior.

Example

```
Button

Primary

Secondary

Outline

Ghost

Danger

Success

Link
```

Do not create new component names for variants.

---

# Principle 08

## Size Naming

Repository standard

```
Extra_Small

Small

Medium

Large

Extra_Large
```

Code aliases

```
XS

SM

MD

LG

XL
```

Never invent custom size names.

---

# Principle 09

## State Naming

Repository standard

```
Default

Hover

Focus

Pressed

Active

Disabled

Loading

Success

Warning

Error

Empty
```

Every interactive component uses these names.

---

# Principle 10

## Property Naming

Properties should describe functionality.

Examples

```
label

icon

size

variant

disabled

loading

required

readonly

placeholder
```

Avoid

```
button1

text2

optionX

data123
```

---

# Principle 11

## Slot Naming

Slots should describe content.

Examples

```
Header

Body

Content

Actions

Media

Footer

Sidebar

Icon

Title
```

Avoid generic names.

---

# Principle 12

## Layer Naming (Figma)

Recommended

```
Button

├── Icon

├── Label

└── Background
```

Avoid

```
Rectangle 22

Frame 188

Vector 9

Text 4
```

Every layer should have meaning.

---

# Principle 13

## Component Set Naming

Example

```
Button

↓

Button / Primary

↓

Button / Secondary

↓

Button / Ghost

↓

Button / Outline
```

Use Figma Component Sets consistently.

---

# Principle 14

## Property Naming (Figma)

Examples

```
Variant

↓

Size

↓

State

↓

Icon

↓

Theme

↓

Elevation
```

Property names should remain short.

---

# Principle 15

## Variable Naming

Repository standard

```
color.primary

color.surface

space.md

radius.lg

font.heading

shadow.md

motion.fast
```

Never hardcode values.

---

# Principle 16

## File Naming

Markdown

```
Button.md

Input.md

Hero.md

Pricing_Card.md
```

PHP

```
class-button.php

class-pricing-card.php
```

CSS

```
button.css

hero.css
```

JavaScript

```
button.js

modal.js
```

Naming should remain predictable.

---

# Principle 17

## Asset Naming

Examples

```
icon-search.svg

logo-primary.svg

hero-image.webp

avatar-default.webp

feature-ai.webp
```

Avoid

```
image1.png

icon2.svg

photo-final-final.png
```

---

# Principle 18

## CSS Class Naming

Repository standard

```
ta-button

ta-card

ta-modal

ta-navbar

ta-pricing-card
```

Element naming

```
ta-button__icon

ta-button__label

ta-card__body
```

Modifier naming

```
ta-button--primary

ta-button--large

ta-button--loading
```

Follow a BEM-inspired structure.

---

# Principle 19

## HTML ID Naming

Examples

```
hero-section

pricing-section

contact-form

login-modal
```

IDs should remain unique.

---

# Principle 20

## AI Naming

Every component should expose

Component Name

↓

Purpose

↓

Category

↓

Properties

↓

Variants

↓

States

↓

Dependencies

↓

Aliases

AI should recognize every component consistently.

---

# Reserved Names

Never reuse

```
Button

Input

Card

Modal

Alert

Badge

Avatar

Navbar

Hero

Footer
```

for unrelated components.

---

# Naming Examples

Good

```
Pricing_Card

Feature_Card

Comparison_Table

Logo_Cloud

Search_Box

Floating_Action_Button
```

Poor

```
Card2

FinalButton

HeroNew

NewNavbar

SectionBlue
```

---

# Repository Dependencies

Component Naming inherits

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

Naming standards apply repository-wide.

---

# AI Responsibilities

## Claude

Always use repository naming conventions.

Prefer existing component names over creating new ones.

Never invent inconsistent naming patterns.

---

## Ponytail

Index

Component Names

Aliases

Variants

Properties

Repository Relationships

---

## Graphiti

Track

Naming Relationships

Component Evolution

Repository Graph

Knowledge Mapping

---

## GitHub

Maintain

Naming History

Rename Records

Version History

Migration Notes

---

## Figma MCP

Generate

Component Names

Variants

Properties

Layer Names

Variables

Developer Notes

using repository naming standards.

---

# Repository Metadata

Every Component Naming document stores

Document ID

Naming Version

Repository Version

Status

Dependencies

Approval Status

Last Updated

---

# Validation Checklist

Before approval verify

✓ Purpose-Based Naming

✓ Pascal Case

✓ Singular Names

✓ Variant Naming

✓ Property Naming

✓ State Naming

✓ Layer Naming

✓ Asset Naming

✓ File Naming

✓ CSS Naming

✓ Repository Alignment

---

# Approval Status

Every Component Naming document progresses through

Draft

↓

Review

↓

Approved

↓

Repository Standard

↓

Active

↓

Released

---

# Prohibited Actions

Never

❌ Name by color

❌ Name by shape

❌ Use abbreviations

❌ Use duplicate names

❌ Use temporary names

❌ Hardcode version numbers into names

❌ Break repository naming conventions

❌ Invent undocumented aliases

---

# Success Criteria

The Component Naming Specification is successful when

• Every component has a unique, descriptive, and reusable name.

• Naming remains consistent across design, development, documentation, and AI workflows.

• Designers, developers, QA engineers, and AI systems reference the same component vocabulary.

• Components are easy to search, reuse, maintain, and evolve.

• Repository growth does not introduce naming conflicts or ambiguity.

---

# Component Naming Statement

The Component Naming Specification is the identification framework of the Turbo Addons AI Design Operating System.

Its mission is to transform repository standards, Design System principles, component architecture, implementation requirements, and AI workflows into a unified, scalable, and production-ready naming system that governs every component, variant, property, state, asset, file, layer, and implementation artifact across the Turbo Addons ecosystem.

---

# End of Document
