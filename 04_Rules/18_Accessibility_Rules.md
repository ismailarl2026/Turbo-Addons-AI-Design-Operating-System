# Turbo Addons AI Design Operating System

**Package:** 04_Rules

**File:** Accessibility_Rules.md

**Version:** 1.0

---

# Purpose

This document defines the official Accessibility Rules for the Turbo Addons AI Design Operating System.

Accessibility is a fundamental design requirement.

It ensures every interface can be understood, navigated, and operated by the widest possible range of users, regardless of ability, device, language, or environment.

Accessibility is never optional.

Every AI-generated interface must follow these rules.

---

# Objective

The Accessibility Rules answer one question.

> Can every user successfully use this interface?

Every accessibility decision should improve

- Inclusivity
- Usability
- Readability
- Navigation
- Task Completion
- Legal Compliance
- User Confidence

---

# Philosophy

Accessibility improves design.

Accessibility improves usability.

Accessibility improves quality.

Designing for everyone creates better products for everyone.

---

# Accessibility Architecture

```
Business Goal

↓

User Needs

↓

Content

↓

Interaction

↓

Accessibility Standards

↓

Validation

↓

Production
```

Every accessibility decision follows this hierarchy.

---

# Core Principles

Every interface should be

Perceivable

Operable

Understandable

Robust

Consistent

Responsive

Production Ready

---

# Accessibility Standards

Target

WCAG 2.2 AA

Support

WCAG AAA where practical

Accessibility standards override visual preferences.

---

# Perceivable

Every user should be able to perceive

Content

Images

Icons

Controls

Status

Feedback

No information should rely on a single sensory channel.

---

# Operable

Every interface supports

Keyboard Navigation

Touch

Mouse

Assistive Technology

Voice Navigation

No interaction should require a mouse.

---

# Understandable

Content should be

Simple

Predictable

Readable

Consistent

Error tolerant

Users should always understand what happens next.

---

# Robust

Interfaces should support

Modern Browsers

Screen Readers

Accessibility APIs

Future Technologies

Semantic HTML

---

# Keyboard Navigation

Every interactive element must be

Reachable

Focusable

Operable

Visible

Keyboard order follows the visual order.

---

# Focus Management

Focus should

Remain visible

Move logically

Never become trapped

Return appropriately after dialogs close.

---

# Focus Indicator

Every focusable element requires

Visible outline

High contrast

Consistent appearance

Never remove browser focus styles without replacing them.

---

# Skip Navigation

Support

Skip to Content

Skip Navigation

Skip Search

for large pages.

---

# Semantic Structure

Use semantic elements

Header

Nav

Main

Section

Article

Aside

Footer

Avoid replacing semantics with generic containers.

---

# Heading Structure

Follow hierarchy

H1

↓

H2

↓

H3

↓

H4

↓

H5

↓

H6

Never skip heading levels.

Only one H1 per page.

---

# Landmark Regions

Support

Header

Navigation

Main

Search

Complementary

Content Info

Improve screen reader navigation.

---

# ARIA Usage

Use ARIA only when

Native HTML is insufficient.

Prefer semantic HTML over ARIA.

Never duplicate native behavior.

---

# Images

Informative images require

Meaningful alt text.

Decorative images require

Empty alt attributes.

Never place essential information inside images.

---

# Icons

Icons should

Support labels

Not replace labels

Provide accessible names when interactive.

---

# Color Accessibility

Never communicate information

Using color alone.

Support

Icons

Patterns

Labels

Text

---

# Contrast

Minimum

WCAG AA

Text

4.5:1

Large Text

3:1

UI Components

3:1

Higher contrast is preferred.

---

# Typography

Support

Readable font sizes

Comfortable spacing

Zoom to 200%

Responsive scaling

Never lock text sizes.

---

# Forms

Every form includes

Visible labels

Helper text

Validation

Error messages

Success messages

Required indicators

Labels are mandatory.

---

# Error Handling

Errors should explain

What happened

↓

Why

↓

How to fix it

Errors should never blame users.

---

# Validation

Provide

Real-time validation

Accessible announcements

Clear recovery paths

Never rely solely on color.

---

# Buttons

Buttons should

Communicate purpose

Remain keyboard accessible

Maintain visible focus

Support touch interaction

---

# Links

Links should

Describe destination

Remain distinguishable

Avoid

Click Here

Read More

without context.

---

# Tables

Tables require

Headers

Captions

Logical reading order

Accessible relationships

Avoid tables for layout.

---

# Audio

Audio requires

Controls

Captions

Transcripts

Never autoplay audio.

---

# Video

Videos require

Captions

Transcripts

Controls

Pause

Stop

Accessible playback

---

# Motion

Respect

prefers-reduced-motion

Disable

Parallax

Large transitions

Continuous movement

Accessibility overrides animation.

---

# Flashing Content

Never exceed

3 flashes per second.

Avoid seizure-inducing effects.

---

# Touch Targets

Minimum size

44 × 44 px

Recommended

48 × 48 px

Maintain adequate spacing.

---

# Responsive Accessibility

Accessibility remains identical across

Desktop

Tablet

Mobile

Never remove accessible functionality on smaller screens.

---

# Zoom Support

Interfaces should remain usable

At

200%

and

400%

without horizontal scrolling where practical.

---

# Cognitive Accessibility

Reduce

Complex language

Memory requirements

Decision fatigue

Unexpected behavior

Support progressive disclosure.

---

# Language

Every page defines

Document language

Language changes

Pronunciation when required

Support multilingual experiences.

---

# Screen Readers

Support

Logical reading order

Accessible labels

ARIA where necessary

Announcements

Status updates

Meaningful navigation.

---

# Status Messages

Dynamic updates should be announced.

Examples

Success

Error

Loading

Notifications

Do not require focus changes.

---

# Authentication

Support accessible authentication.

Avoid

Visual-only CAPTCHA

Memory-only challenges

Prefer accessible alternatives.

---

# Accessibility Testing

Verify

Keyboard

Screen Reader

Zoom

Contrast

Reduced Motion

Touch Targets

ARIA

Semantic HTML

Accessibility testing is mandatory.

---

# Industry Adaptation

Insurance

Trust

Simple language

Readable forms

---

Healthcare

High readability

Accessible appointments

Clear terminology

---

SaaS

Keyboard-first

Dashboard accessibility

Efficient workflows

---

WooCommerce

Accessible checkout

Product accessibility

Order confirmation

---

Education

Learning accessibility

Readable lessons

Keyboard navigation

---

Finance

Accessible data tables

Charts

Secure authentication

---

# Repository Metadata

Every accessibility rule stores

Rule ID

Category

WCAG Reference

Priority

Dependencies

Validation Status

Version

---

# Validation Checklist

Before approval verify

✓ WCAG AA

✓ Keyboard Navigation

✓ Focus Visibility

✓ Heading Structure

✓ Semantic HTML

✓ ARIA Usage

✓ Contrast

✓ Forms

✓ Motion

✓ Screen Reader Support

✓ Zoom Support

✓ Touch Targets

---

# AI Accessibility Decision Rules

Claude evaluates

Business Goal

↓

User Needs

↓

Accessibility Standards

↓

Design System

↓

Interaction

↓

Validation

Accessibility always overrides visual preference.

---

# AI Responsibilities

## Claude

Generate accessible experiences by default.

Never treat accessibility as an optional enhancement.

---

## Ponytail

Index

Accessibility standards

WCAG mappings

Component accessibility

Industry guidance

---

## Graphiti

Track

Accessibility relationships

Component compliance

WCAG mappings

Validation history

---

## GitHub

Maintain

Accessibility documentation

Version history

Compliance updates

Migration notes

---

## Figma MCP

Generate

Accessible components

Focus states

ARIA documentation

Keyboard flows

Accessible annotations

using repository standards.

---

# Prohibited Actions

Never

❌ Remove visible focus indicators

❌ Use color alone to communicate meaning

❌ Skip form labels

❌ Break heading hierarchy

❌ Ignore keyboard navigation

❌ Ignore reduced motion

❌ Ignore semantic HTML

❌ Ship without accessibility validation

---

# Success Criteria

The Accessibility Rules are successful when

- Every interface is usable with keyboard only.
- Screen readers correctly interpret content and navigation.
- Color, motion, and typography remain accessible.
- Forms, media, and interactive components support diverse users.
- Accessibility is integrated throughout the design process rather than added later.
- AI consistently generates inclusive, standards-compliant, production-ready interfaces.

---

# Accessibility Rules Statement

The Accessibility Rules are the inclusive experience framework of the Turbo Addons AI Design Operating System.

Its mission is to transform WCAG standards, semantic structure, accessibility tokens, interaction patterns, responsive behavior, and inclusive design principles into a unified accessibility strategy that ensures every interface is perceivable, operable, understandable, and robust across Figma, Elementor, Turbo Addons widgets, and AI-generated experiences.

---

# End of Document