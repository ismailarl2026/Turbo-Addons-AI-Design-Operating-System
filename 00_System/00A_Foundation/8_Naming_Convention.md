# Turbo Addons AI Design Operating System

**File:** Naming_Convention.md

**Version:** 1.0

---

# Purpose

This document defines the official naming standards for the Turbo Addons AI Design Operating System.

Every file, folder, component, section, widget, layout, template, dataset, script, and Figma layer must follow these conventions.

Consistent naming improves:

- Repository organization
- AI understanding
- Graphiti relationships
- Ponytail retrieval
- Figma organization
- Team collaboration

---

# Naming Principles

Every name should be:

- Clear
- Descriptive
- Predictable
- Searchable
- Reusable
- Human-readable
- AI-readable

Avoid clever names.

Avoid abbreviations.

Avoid unnecessary words.

---

# Language

The entire repository must use English.

Do not mix multiple languages.

---

# Case Style

## Folders

Use PascalCase.

Example

```
Design_System
Widget_System
Knowledge_Base
Landing_Page
WooCommerce
```

---

## Markdown Files

Use PascalCase.

Examples

```
Advanced_Heading.md

Hero_Slider.md

Pricing_Table_Pro.md

Insurance_Homepage.md

Section_Library.md
```

---

## Python Files

Use snake_case.

Examples

```
graphiti_sync.py

widget_mapper.py

validate_templates.py

export_figma.py
```

---

## JSON Files

Use PascalCase.

Examples

```
Widget_Metadata.json

Design_Tokens.json

Template_Metadata.json
```

---

## YAML Files

Use snake_case.

Examples

```
graphiti_config.yaml

widget_mapping.yaml

claude_rules.yaml
```

---

# Folder Naming

Folders represent categories.

Examples

```
Content

Creative

Marketing

Layouts

Sections

Patterns

Components

Templates

Foundations

Typography

Spacing
```

---

# Widget Naming

Every Turbo Addons widget keeps its official plugin name.

Examples

```
Hero Slider

Advanced Heading

Pricing Table Pro

Coupon Code

Review Star

Icon Card

Logo Carousel
```

Never rename widgets.

---

# Figma Naming

Every layer must have a descriptive name.

---

## Pages

```
Desktop

Tablet

Mobile

Components

Templates

Assets
```

---

## Sections

Use

```
Section / Hero

Section / Features

Section / Pricing

Section / FAQ

Section / Footer
```

---

## Widgets

Use

```
Widget / Hero Slider

Widget / Advanced Heading

Widget / Pricing Table Pro

Widget / Coupon Code
```

---

## Components

Use

```
Component / Primary Button

Component / Pricing Card

Component / Testimonial Card

Component / Navigation
```

---

## Layouts

Use

```
Layout / SaaS Hero

Layout / Insurance Landing

Layout / Pricing Two Column
```

---

## Variants

Use

```
Primary

Secondary

Outline

Light

Dark

Large

Small
```

---

# Design Tokens

Use

```
Color / Primary

Color / Secondary

Color / Accent

Spacing / XL

Spacing / L

Radius / Medium

Shadow / Card

Font / Heading

Font / Body
```

---

# Template Naming

Use

```
Insurance Homepage

Healthcare Landing Page

Agency Website

Corporate Website

WooCommerce Store

SaaS Landing Page
```

Avoid

```
Homepage 2

Landing New

Design 5

Template Final

Homepage Latest
```

---

# Documentation Naming

Examples

```
Widget_Mapping.md

Component_System.md

Design_System.md

Knowledge_Graph.md

Accessibility_Guidelines.md
```

---

# Dataset Naming

Examples

```
Widget_Metadata.json

Section_Metadata.json

Component_Metadata.json

Template_Metadata.json
```

---

# Script Naming

Use action-based names.

Examples

```
build_templates.py

sync_graphiti.py

generate_metadata.py

export_figma.py

validate_design_system.py
```

---

# Git Branch Naming

Examples

```
feature/widget-system

feature/design-system

feature/insurance-template

fix/widget-mapping

docs/repository-guidelines
```

---

# Commit Naming

Use imperative mood.

Examples

```
Add Healthcare Hero template

Update Widget Mapping

Improve Design Tokens

Fix Navigation component

Add Insurance Layout
```

Avoid

```
update

changes

fixed

test

new file
```

---

# Layer Naming Rules

Every Figma layer must have a purpose.

Allowed

```
Section / Hero

Widget / Hero Slider

Component / CTA Button

Image / Hero

Icon / Arrow

Shape / Background
```

Not Allowed

```
Rectangle 55

Frame 12

Copy

Group 7

Layer

Test

New
```

---

# Graphiti Entity Naming

Entities should use singular nouns.

Examples

```
Widget

Section

Layout

Template

Pattern

Component

Token
```

---

# Ponytail Context Naming

Context names should match repository names exactly.

Never create aliases.

---

# Global Rules

Always prefer:

- Consistency over creativity.
- Readability over brevity.
- Official widget names over custom names.
- Descriptive names over generic names.

---

# Validation Checklist

Every new file should answer:

- Is the name descriptive?
- Does it follow repository standards?
- Can Claude understand it?
- Can Ponytail find it?
- Can Graphiti relate it?
- Can developers recognize it instantly?

If any answer is "No", rename the file.

---

# End of Document