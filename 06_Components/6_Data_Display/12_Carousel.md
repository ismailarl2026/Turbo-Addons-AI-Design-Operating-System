# Turbo Addons AI Design Operating System

**Package:** 06_Components

**Category:** Data Display

**File:** Carousel.md

**Component ID:** CMP-DSP-010

**Version:** 1.0.0

---

# Purpose

The Carousel component presents multiple pieces of content within a single viewport by allowing users to navigate horizontally between slides.

It is designed to showcase related content without consuming excessive page space while maintaining smooth interaction, accessibility, and responsive behavior.

Carousels are commonly used for hero banners, testimonials, portfolios, products, image galleries, logos, blog posts, and promotional content.

---

# Objective

The Carousel component answers one question.

> How should multiple related pieces of content be displayed within a limited space while preserving usability?

Every Carousel should be

Intuitive

↓

Accessible

↓

Responsive

↓

Performant

↓

Predictable

↓

Reusable

↓

Repository Compliant

---

# Philosophy

Users should control movement.

Automatic movement should never interrupt reading or interaction.

Users should immediately understand

Current Slide

↓

Total Slides

↓

Navigation Controls

↓

Available Content

↓

Progress

↓

Interaction Methods

A Carousel should enhance content discovery rather than hide information.

---

# Component Hierarchy

```
Data Display

↓

Carousel

↓

Viewport

↓

Track

↓

Slide

↓

Navigation

↓

Pagination

↓

Applications
```

Carousel is a horizontal content presentation component.

---

# Component Anatomy

```
Carousel

├── Container

├── Viewport

├── Track

├── Slide
│   ├── Media
│   ├── Content
│   ├── CTA
│   └── Metadata

├── Previous Button

├── Next Button

├── Pagination

├── Progress Indicator

└── Auto Play Controller
```

---

# Component Composition

Carousel may contain

Images

↓

Cards

↓

Products

↓

Testimonials

↓

Videos

↓

Articles

↓

Icons

↓

Statistics

↓

Pricing Cards

↓

Custom Components

---

# Component Purpose

Display

Hero Slides

↓

Testimonials

↓

Products

↓

Projects

↓

Portfolio

↓

Logos

↓

Gallery

↓

Case Studies

↓

Blog Posts

↓

Videos

↓

Promotions

↓

Announcements

---

# Component Properties

| Property | Type | Required | Default |
|----------|------|----------|---------|
| slides | Array | ✅ | — |
| autoplay | Boolean | No | false |
| interval | Number | No | 5000ms |
| loop | Boolean | No | true |
| draggable | Boolean | No | true |
| navigation | Boolean | No | true |
| pagination | Boolean | No | true |
| progress | Boolean | No | false |
| slides_per_view | Number | No | 1 |
| spacing | Number | No | Token |

---

# Supported Variants

```
Default

↓

Hero

↓

Cards

↓

Products

↓

Gallery

↓

Testimonials

↓

Logo

↓

Coverflow

↓

Centered

↓

Multi Item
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

Fullscreen
```

---

# Supported States

```
Idle

↓

Hover

↓

Dragging

↓

Focused

↓

Playing

↓

Paused

↓

Loading

↓

Disabled
```

---

# Behaviour

Load Slides

↓

Render Viewport

↓

Navigate

↓

Animate Transition

↓

Update Pagination

↓

Update Progress

↓

Loop (Optional)

↓

Pause Auto Play

↓

Resume Auto Play

Users should always be able to manually control navigation.

---

# Navigation Rules

Support

Previous

↓

Next

↓

Swipe

↓

Drag

↓

Keyboard

↓

Pagination Click

↓

Mouse Wheel (Optional)

↓

Programmatic Navigation

Repository default

```
Navigation Buttons

+

Pagination
```

---

# Auto Play Rules

Support

Start Automatically

↓

Pause On Hover

↓

Pause On Focus

↓

Pause On Interaction

↓

Resume

↓

Disable

Repository default

```
Auto Play

Disabled
```

Auto play should never interfere with reading.

---

# Slide Rules

Support

Single Slide

↓

Multiple Slides

↓

Variable Width

↓

Equal Height

↓

Lazy Loading

↓

Infinite Loop

↓

Virtual Slides

---

# Accessibility

Requirements

```html
<section
class="ta-carousel"
aria-label="Featured Content">

<div
role="group"
aria-roledescription="slide">

Slide Content

</div>

</section>
```

Support

Semantic HTML

↓

Keyboard Navigation

↓

Visible Focus

↓

Screen Readers

↓

ARIA Labels

↓

ARIA Live

↓

Pause Controls

↓

Touch Accessibility

↓

44×44px Interactive Targets

WCAG 2.2 AA compliance is mandatory.

---

# Keyboard Navigation

Support

```
Tab

↓

Shift + Tab

↓

Arrow Left

↓

Arrow Right

↓

Home

↓

End

↓

Enter

↓

Space
```

Keyboard users should have complete control over slide navigation.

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

Slides Per View

↓

Adaptive Width

↓

Hidden Navigation

↓

Touch Gestures

↓

Responsive Spacing

Carousels should remain usable on every device.

---

# Motion Rules

Support

Slide

↓

Fade

↓

Scale

↓

Coverflow

↓

Progress Animation

↓

Reduced Motion

Animation duration

```
250–500ms
```

Animations should reinforce navigation rather than distract users.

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

Elevation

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
load

↓

next

↓

previous

↓

change

↓

drag

↓

play

↓

pause

↓

focus

↓

blur
```

---

# HTML Structure

```html
<section class="ta-carousel">

<div class="ta-carousel__viewport">

<div class="ta-carousel__track">

<article class="ta-carousel__slide">

Content

</article>

</div>

</div>

<button class="ta-carousel__prev">

Previous

</button>

<button class="ta-carousel__next">

Next

</button>

<div class="ta-carousel__pagination">

•••

</div>

</section>
```

---

# CSS Architecture

```css
.ta-carousel

.ta-carousel__viewport

.ta-carousel__track

.ta-carousel__slide

.ta-carousel__prev

.ta-carousel__next

.ta-carousel__pagination

.ta-carousel__progress

.ta-carousel--autoplay

.ta-carousel--dragging

.ta-carousel--loading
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

Interactive Components

↓

Component Properties

↓

Developer Mode

---

# Elementor Mapping

Widget

```
Carousel
```

Controls

Slides

↓

Navigation

↓

Pagination

↓

Auto Play

↓

Loop

↓

Transition

↓

Slides Per View

↓

Spacing

↓

Responsive Controls

↓

Accessibility

---

# Turbo Addons Mapping

Widget

```
Turbo Carousel
```

Repository Features

Dynamic Content

↓

Loop

↓

Lazy Loading

↓

Touch Gestures

↓

Responsive Layout

↓

Accessibility

↓

Design Tokens

↓

Preset Library

↓

Global Styles

↓

Container Queries

---

# AI Generation Rules

AI should

Generate semantic Carousel components

↓

Prioritize manual navigation

↓

Generate accessible controls

↓

Support responsive layouts

↓

Respect Design Tokens

↓

Respect repository naming

Never hide essential content exclusively inside automatically rotating slides.

---

# Dependencies

Depends On

Card

↓

Image

↓

Button

↓

Typography System

↓

Motion System

↓

Accessibility Rules

↓

Responsive Rules

↓

Design Tokens

---

# Usage Guidelines

Use Carousels for

Hero Sections

↓

Testimonials

↓

Products

↓

Portfolio

↓

Image Gallery

↓

Logo Showcase

↓

Blog Posts

↓

Case Studies

↓

Featured Content

↓

Promotional Banners

Each Carousel should display one logical collection.

---

# Anti Patterns

Never

❌ Auto play without pause controls

❌ Hide critical information

❌ Rotate slides too quickly

❌ Ignore keyboard navigation

❌ Ignore accessibility

❌ Place unrelated content together

❌ Use excessive animations

---

# Examples

Good

```
Hero Slider

↓

Product Showcase

↓

Customer Testimonials

↓

Portfolio Gallery

↓

Brand Logos

↓

Featured Articles
```

Poor

```
Primary Navigation

↓

Long Documentation

↓

Entire Homepage

↓

Critical System Alerts
```

A Carousel should enhance discovery, not replace structured navigation.

---

# Repository Dependencies

Carousel inherits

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

Generate semantic, accessible Carousel components following repository standards.

Always prioritize usability, manual control, and responsive behavior.

Never rely on automatic transitions as the only navigation method.

---

## Ponytail

Index

Carousel

Slides

Navigation

Pagination

Auto Play

Responsive Layout

Dependencies

Repository References

---

## Graphiti

Track

Slide Relationships

Navigation Flow

Content Collections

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

from the approved Carousel specification.

---

# Repository Metadata

Document ID

CMP-DSP-010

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

✓ Carousel Structure

✓ Navigation Controls

✓ Pagination

✓ Auto Play Behavior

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

The Carousel component is successful when

• Users can browse multiple pieces of content efficiently.

• Navigation remains intuitive across mouse, keyboard, and touch devices.

• Accessibility and responsive behavior are integrated by default.

• Designers, developers, QA engineers, and AI systems share one standardized Carousel implementation.

• Repository standards remain consistent across every Turbo Addons website, application, and Elementor widget.

---

# Carousel Statement

The Carousel component is the horizontal content presentation component of the Turbo Addons AI Design Operating System.

Its mission is to transform collections of related content into reusable, scalable, accessible, and production-ready interactive presentations that improve content discovery while preserving usability, accessibility, and responsive behavior across every Turbo Addons interface.

---

# End of Document
