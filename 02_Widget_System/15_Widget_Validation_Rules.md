# Turbo Addons AI Design Operating System

**Package:** 02_Widget_System

**File:** Widget_Validation_Rules.md

**Version:** 1.0

---

# Purpose

This document defines the official validation rules for every Turbo Addons widget used by the AI Design Operating System.

Widget Validation ensures that every selected widget is officially supported, correctly configured, compatible with the Design System, and ready for Elementor implementation.

No widget should reach production without passing validation.

---

# Objective

Widget Validation answers one question.

> Is this widget correctly selected and ready for production?

Only validated widgets may proceed to Design Generation.

---

# Validation Philosophy

Every widget must prove

- Correct Purpose
- Correct Placement
- Correct Compatibility
- Correct Configuration
- Correct Performance

Never assume a widget is correct.

Always validate.

---

# Validation Pipeline

```
Widget Selected

↓

Widget Exists

↓

Category Validation

↓

Business Validation

↓

Section Validation

↓

Compatibility Validation

↓

Dependency Validation

↓

Responsive Validation

↓

Accessibility Validation

↓

Performance Validation

↓

Repository Validation

↓

PASS
```

---

# Validation Categories

Every widget must pass

- Identity Validation
- Category Validation
- Business Validation
- UX Validation
- Section Validation
- Compatibility Validation
- Dependency Validation
- Responsive Validation
- Accessibility Validation
- Performance Validation
- Documentation Validation

---

# Rule 01

Widget Identity

Verify

✓ Widget ID

✓ Widget Name

✓ Category

✓ Repository Path

✓ Current Version

Reject unknown widgets.

---

# Rule 02

Documentation

Verify

✓ Documentation Exists

✓ Metadata Exists

✓ Examples Exist

✓ Validation Rules Exist

---

# Rule 03

Business Validation

Verify

Widget supports

- Business Goal

- Conversion Goal

- Target Audience

- Website Type

---

# Rule 04

Section Validation

Verify

Widget supports

Hero

Features

Services

Pricing

Testimonials

FAQ

CTA

Footer

Contact

Reject invalid section placement.

---

# Rule 05

Category Validation

Verify widget belongs to exactly one category.

Allowed

Content

Creative

Dynamic

Marketing

Social

WooCommerce

---

# Rule 06

Compatibility Validation

Verify

✓ Elementor Version

✓ Turbo Addons Version

✓ Compatible Widgets

✓ Design System

✓ Repository Rules

---

# Rule 07

Dependency Validation

Verify

Required Widgets

Required Assets

Required Components

Required Tokens

Dependencies must exist.

---

# Rule 08

Widget Combination Validation

Verify

Primary Widget

Supporting Widgets

Maximum

```
1 Primary

+

4 Supporting Widgets
```

Avoid unnecessary combinations.

---

# Rule 09

Design System Validation

Verify

✓ Colors

✓ Typography

✓ Spacing

✓ Radius

✓ Motion

✓ Variables

Hardcoded values are prohibited.

---

# Rule 10

Responsive Validation

Verify

Desktop

Tablet

Mobile

Widget behavior must remain consistent.

---

# Rule 11

Accessibility Validation

Verify

✓ Keyboard Support

✓ Focus State

✓ Touch Targets

✓ Contrast

✓ Reading Order

✓ Screen Reader Support

---

# Rule 12

Performance Validation

Verify

Layer Count

Animation Cost

Rendering Complexity

Component Reuse

Widget Complexity

Prefer lightweight widgets.

---

# Rule 13

Layer Validation

Verify

```
Widget / Name

Component / Name

Element / Name
```

Unnamed layers are rejected.

---

# Rule 14

Metadata Validation

Verify

✓ Graphiti Metadata

✓ Ponytail Metadata

✓ Search Keywords

✓ Relationships

✓ Tags

---

# Rule 15

Output Validation

Verify

Widget Mapping

Layer Mapping

Elementor Mapping

Figma Mapping

Documentation

---

# Validation Scoring

Identity

10%

Business

15%

Section

10%

Compatibility

15%

Design System

15%

Responsive

10%

Accessibility

10%

Performance

10%

Documentation

5%

Metadata

5%

Total

100%

---

# Validation Grades

```
95–100

Production Ready

90–94

Excellent

80–89

Good

70–79

Needs Revision

Below 70

Rejected
```

---

# Validation Report

Generate

Widget Name

Widget ID

Validation Score

Failed Rules

Warnings

Recommendations

Approval Status

---

# AI Responsibilities

## Claude

Validate logical widget usage.

Explain validation failures.

---

## Ponytail

Validate repository documentation.

Validate metadata.

---

## Graphiti

Validate

Relationships

Compatibility

Similarity

Dependencies

---

## Figma MCP

Validate

Layer Naming

Components

Auto Layout

Variables

---

# Validation Checklist

Before approval

✓ Identity

✓ Documentation

✓ Business Goal

✓ Section

✓ Category

✓ Compatibility

✓ Dependencies

✓ Responsive

✓ Accessibility

✓ Performance

✓ Layer Naming

✓ Metadata

---

# Failure Handling

If validation fails

Return

- Failed Rule
- Reason
- Severity
- Suggested Fix

Design Generation must not continue until critical failures are resolved.

---

# Prohibited Actions

Never

❌ Skip validation

❌ Ignore failed rules

❌ Use undocumented widgets

❌ Ignore dependencies

❌ Ignore accessibility

❌ Ignore responsive behavior

❌ Ignore repository standards

---

# Success Criteria

Widget Validation Rules are successful when

- Every widget is officially supported.
- Every widget matches its business purpose.
- Every widget follows repository standards.
- Every widget is compatible with Elementor and Turbo Addons.
- Every widget is responsive, accessible, and production-ready.
- AI validation is consistent and reproducible.

---

# Widget Validation Rules Statement

Widget Validation Rules are the quality assurance layer of the Turbo Addons Widget System.

Their mission is to verify that every selected widget complies with repository standards, Design System requirements, accessibility guidelines, responsive behavior, and official Turbo Addons implementation rules before being included in any generated template.

---

# End of Document