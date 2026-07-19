# Turbo Addons AI Design Operating System

**File:** Folder_Standards.md

**Version:** 1.0

---

# Purpose

This document defines the official folder standards for the Turbo Addons AI Design Operating System.

Every folder inside the repository must follow these standards to ensure:

- Predictable organization
- AI-friendly navigation
- Faster retrieval
- Better maintainability
- Long-term scalability

Folders are considered logical packages, not simple storage locations.

---

# Folder Philosophy

Each folder must have one responsibility.

Each folder should answer one question.

Example

```
02_Widget_System

↓

Everything related to Turbo Addons widgets.
```

Do not mix unrelated knowledge inside one folder.

---

# Repository Root

The repository root should remain clean.

Allowed

```
README.md

LICENSE

CHANGELOG.md

CLAUDE.md

00_System/

01_Workflow/

02_Widget_System/

03_Design_System/

...
```

Not Allowed

```
test/

temp/

backup/

new/

Untitled Folder/
```

---

# Standard Folder Structure

```
00_System/

01_Workflow/

02_Widget_System/

03_Design_System/

04_Rules/

05_Specifications/

06_Templates/

07_Knowledge_Base/

08_AI/

09_Automation/

10_Scripts/

11_Datasets/

12_Graph/
```

Do not change folder numbering without a major repository version.

---

# Folder Naming

Folders must use

- English
- Pascal Case
- Descriptive names

Examples

```
Widget_System

Design_System

Knowledge_Base

Landing_Page

Insurance
```

Avoid

```
new

temp

misc

test

folder2
```

---

# Maximum Folder Depth

Recommended

```
4 Levels
```

Example

```
03_Design_System

↓

Components

↓

Cards

↓

Pricing
```

Avoid structures deeper than four levels unless technically required.

---

# Folder Ownership

Each folder owns one domain.

| Folder | Responsibility |
|---------|----------------|
| 00_System | Repository architecture |
| 01_Workflow | AI workflow |
| 02_Widget_System | Turbo Addons widgets |
| 03_Design_System | Design language |
| 04_Rules | Global rules |
| 05_Specifications | Technical specifications |
| 06_Templates | Website templates |
| 07_Knowledge_Base | UX knowledge |
| 08_AI | AI integrations |
| 09_Automation | Automation |
| 10_Scripts | Python utilities |
| 11_Datasets | Metadata |
| 12_Graph | Graphiti knowledge graph |

No folder should duplicate another folder's responsibility.

---

# README Requirement

Every major folder must include

```
README.md
```

The README must explain

- Purpose
- Contents
- Dependencies
- Rules
- Update process

---

# Folder Organization

Every folder should contain

```
README.md

Documentation

Resources

Examples

Configuration (if required)
```

Folders should remain predictable.

---

# Widget Folder Standard

```
02_Widget_System/

README.md

Content/

Creative/

Dynamic_Content/

Marketing/

Social/

WooCommerce/

Widget_Metadata/

Widget_Mapping/

Widget_Patterns/

Widget_Traceability/
```

Every widget belongs to exactly one category.

---

# Design System Folder Standard

```
03_Design_System/

README.md

Foundations/

Colors/

Typography/

Spacing/

Tokens/

Variables/

Components/

Layouts/

Patterns/

Sections/

Templates/

Responsive/
```

Never place Templates inside Components.

---

# Template Folder Standard

Templates are organized by industry.

```
Insurance/

Healthcare/

Agency/

Corporate/

Logistics/

WooCommerce/

Education/

SaaS/
```

---

# AI Folder Standard

```
08_AI/

README.md

Claude/

Ponytail/

Graphiti/

Figma_MCP/

Prompts/

Agents/

Memory/
```

Each AI tool has its own folder.

---

# Script Folder Standard

Only executable scripts belong here.

```
graphiti_sync.py

widget_mapper.py

export_figma.py

validate_repository.py
```

Documentation must never be stored here.

---

# Dataset Folder Standard

Contains structured data only.

Examples

```
Widget_Metadata.json

Component_Metadata.json

Section_Metadata.json

Template_Metadata.json
```

---

# Graph Folder Standard

Contains Graphiti resources.

```
Entities/

Relationships/

Schemas/

Embeddings/

Cache/
```

---

# Archive Policy

Deprecated resources should move to

```
Archive/
```

Do not keep deprecated files beside active files.

---

# Temporary Files

Never commit

```
.DS_Store

Thumbs.db

node_modules/

__pycache__/

.cache/

temp/

backup/
```

---

# Folder Dependencies

Dependencies always flow downward.

```
00_System

↓

01_Workflow

↓

02_Widget_System

↓

03_Design_System

↓

04_Rules

↓

05_Specifications

↓

06_Templates

↓

07_Knowledge_Base

↓

08_AI
```

Reverse dependencies should be avoided.

---

# Scalability Rules

Folders must support

- New widgets
- New template categories
- New AI tools
- New datasets
- New automation
- Future expansion

without restructuring the repository.

---

# Validation Checklist

Before creating a new folder verify

- Does a similar folder already exist?
- Does the folder have one responsibility?
- Does the folder follow naming standards?
- Will Claude understand its purpose?
- Will Ponytail find it easily?
- Will Graphiti index it correctly?

If any answer is "No", redesign the folder.

---

# Success Criteria

The folder structure is successful when

- Every folder has one responsibility.
- Repository navigation is predictable.
- AI retrieves the correct knowledge.
- Contributors understand the structure immediately.
- Repository growth remains organized.
- No duplicate folder purpose exists.

---

# End of Document