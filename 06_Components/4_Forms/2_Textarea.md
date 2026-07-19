# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Forms

**File:** Textarea.md

**Component ID:** CMP-FRM-002

**Version:** 1.0.0

---

# Purpose

The Textarea component enables users to enter, edit, and review multi-line textual content.

Unlike the Input component, Textarea is designed for long-form information, comments, descriptions, messages, notes, and other extended content.

Every Textarea should provide a comfortable writing experience while maintaining accessibility, responsiveness, and validation.

---

# Objective

The Textarea component answers one question.

> How should users enter long-form text efficiently and accurately?

Every Textarea should be

Comfortable

↓

Accessible

↓

Validated

↓

Responsive

↓

Predictable

↓

Reusable

↓

Repository Compliant

---

# Philosophy

Writing should never feel difficult.

A Textarea should encourage users to complete longer content by providing enough space, clear guidance, helpful feedback, and consistent behavior.

---

# Component Hierarchy

```
Primitive Component

↓

Textarea Component

↓

Form Components

↓

Contact Forms

↓

Support Forms

↓

Review Forms

↓

Applications
```

Textarea extends the Input component with multi-line capabilities.

---

# Component Anatomy

```
Textarea

├── Label
├── Required Indicator (Optional)
├── Textarea Container
│   ├── Placeholder
│   ├── User Content
│   └── Resize Handle (Optional)
├── Character Counter (Optional)
├── Helper Text (Optional)
├── Validation Message
└── Status Icon (Optional)
```

---

# Component Composition

Textarea may appear inside

Contact Forms

↓

Support Tickets

↓

Reviews

↓

Comments

↓

Product Descriptions

↓

Blog Editors

↓

CRM Systems

↓

Documentation

↓

Feedback Forms

↓

AI Prompt Editors

---

# Component Purpose

Capture

Comments

↓

Descriptions

↓

Messages

↓

Notes

↓

Feedback

↓

Support Requests

↓

Prompt Instructions

↓

Article Content

↓

Long-form Text

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| label | String | ✅ | — |
| name | String | ✅ | — |
| value | String | No | Empty |
| placeholder | String | No | None |
| rows | Number | No | 4 |
| max_rows | Number | No | None |
| min_rows | Number | No | 3 |
| auto_resize | Boolean | No | true |
| resize | Enum | No | Vertical |
| required | Boolean | No | false |
| disabled | Boolean | No | false |
| readonly | Boolean | No | false |
| helper_text | String | No | None |
| error_message | String | No | None |
| success_message | String | No | None |
| max_length | Number | No | None |
| min_length | Number | No | None |
| show_counter | Boolean | No | false |

---

# Supported Variants

```
Default

↓

Outlined

↓

Filled

↓

Underlined

↓

Ghost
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

Typing

↓

Filled

↓

Success

↓

Warning

↓

Error

↓

Disabled

↓

Read Only
```

---

# Behaviour

Receive Focus

↓

Accept Multiple Lines

↓

Wrap Text

↓

Validate Content

↓

Display Feedback

↓

Submit Value

↓

Blur

↓

Optional Auto Resize

The Textarea should preserve user formatting whenever possible.

---

# Validation Rules

Support

Required Validation

↓

Minimum Length

↓

Maximum Length

↓

Pattern Validation

↓

Profanity Filter (Optional)

↓

Custom Validation

↓

Live Validation (Optional)

Validation should guide users without interrupting writing.

---

# Character Counter

Optional support

```
0 / 500

↓

120 / 500

↓

500 / 500
```

The counter should update in real time.

---

# Resize Behaviour

Supported modes

```
None

↓

Vertical

↓

Horizontal

↓

Both

↓

Auto Resize
```

Repository default

```
Vertical
```

---

# Accessibility

Requirements

```html
<label for="message">

Message

</label>

<textarea
id="message"
rows="5"
required>

</textarea>
```

Support

Visible Label

↓

Accessible Name

↓

Keyboard Navigation

↓

Screen Readers

↓

Visible Focus

↓

ARIA Description

↓

Validation Announcement

↓

Touch Accessibility

Placeholders never replace labels.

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

Adaptation

Fluid Width

↓

Responsive Height

↓

Responsive Padding

↓

Larger Touch Targets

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

Shadow

↓

Motion

↓

Focus Ring

↓

Opacity

Hardcoded values are prohibited.

---

# Events

Supported events

```
focus

↓

blur

↓

input

↓

change

↓

keydown

↓

keyup

↓

paste

↓

copy

↓

cut

↓

invalid

↓

resize
```

---

# HTML Structure

```html
<div class="ta-textarea">

<label for="message">

Message

</label>

<textarea
id="message"
rows="5"
placeholder="Write your message...">

</textarea>

<p class="ta-textarea__helper">

Maximum 500 characters

</p>

</div>
```

---

# CSS Architecture

```css
.ta-textarea

.ta-textarea__label

.ta-textarea__field

.ta-textarea__helper

.ta-textarea__counter

.ta-textarea__error

.ta-textarea__success

.ta-textarea--outlined

.ta-textarea--filled

.ta-textarea--error

.ta-textarea--disabled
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

Variables

↓

Auto Layout

↓

Constraints

↓

Interactive States

↓

Developer Mode

---

# Elementor Mapping

Widget

```
Textarea
```

Controls

Label

↓

Placeholder

↓

Rows

↓

Auto Resize

↓

Validation

↓

Character Counter

↓

Typography

↓

Spacing

↓

Border

↓

Colors

↓

Responsive Controls

↓

Accessibility

---

# Turbo Addons Mapping

Widget

```
Turbo Textarea
```

Repository Features

Global Styles

↓

Validation Engine

↓

Auto Resize

↓

Character Counter

↓

Responsive Controls

↓

Accessibility

↓

Design Tokens

↓

Preset Library

---

# AI Generation Rules

AI should

Generate semantic Textarea elements

↓

Always include labels

↓

Enable auto resize unless disabled

↓

Respect validation rules

↓

Respect accessibility

↓

Respect responsive behaviour

↓

Support character counting when configured

---

# Dependencies

Depends On

Input Component

↓

Typography System

↓

Spacing System

↓

Validation Rules

↓

Accessibility Rules

↓

Design Tokens

---

# Usage Guidelines

Use Textarea for

Messages

↓

Comments

↓

Descriptions

↓

Support Requests

↓

Product Reviews

↓

Notes

↓

AI Prompts

↓

Blog Content

Avoid using Textarea for single-line input.

---

# Anti Patterns

Never

❌ Replace Input with Textarea unnecessarily

❌ Use placeholder instead of label

❌ Remove focus indicators

❌ Disable resizing without justification

❌ Hide validation messages

❌ Ignore character limits

❌ Ignore accessibility

❌ Hardcode sizing

---

# Examples

Good

```
Message

↓

Project Description

↓

Leave a Review

↓

Additional Notes

↓

Support Request

↓

Prompt Instructions
```

Poor

```
Text

↓

Information

↓

Content

↓

Write Here

↓

Message Box
```

Labels should clearly describe the expected content.

---

# Repository Dependencies

Textarea inherits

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

Forms

---

# AI Responsibilities

## Claude

Generate accessible Textareas with labels, validation, and semantic HTML.

Prefer Textarea only for multi-line content.

Always preserve repository standards.

---

## Ponytail

Index

Textarea

Variants

States

Validation

Properties

Dependencies

Repository References

---

## Graphiti

Track

Textarea Relationships

Validation Rules

Usage Patterns

Knowledge Graph

---

## GitHub

Maintain

Documentation

Implementation

Version History

Release Notes

Validation Changes

---

## Figma MCP

Generate

Component Set

Variants

Properties

Variables

Auto Layout

Interactive States

Developer Notes

from the approved Textarea specification.

---

# Repository Metadata

Document ID

CMP-FRM-002

↓

Category

Forms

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

✓ Rows

✓ Validation

✓ Character Counter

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

The Textarea component is successful when

• Users can comfortably enter long-form content.

• Validation provides clear guidance without interrupting writing.

• Accessibility and responsive behavior are integrated by default.

• Designers, developers, QA engineers, and AI systems share one consistent Textarea implementation.

• Repository standards remain consistent across all Turbo Addons forms.

---

# Textarea Statement

The Textarea component is the multi-line text entry component of the Turbo Addons AI Design Operating System.

Its mission is to transform long-form user input requirements, repository standards, Design Tokens, accessibility principles, validation rules, responsive behavior, and semantic HTML into a reusable, scalable, and production-ready form component that enables efficient, accurate, and accessible content creation across every Turbo Addons interface.

---

# End of Document
