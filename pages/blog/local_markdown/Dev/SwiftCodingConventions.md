---
title: Dreblow Designs Swift Style Guide
description: "Coding conventions for Swift projects at Dreblow Designs. This draft covers MVVM, source organization, computed properties, and shared styling."
keywords: Swift, SwiftUI, MVVM, Swift Style Guide, Coding Conventions, Dreblow Designs
author: Derek Dreblow
version: 2026-12-28
machine: macOS
categories:
  - Swift
tags:
  - Swift
  - SwiftUI
  - MVVM
  - Coding Conventions
---

# Dreblow Designs Swift Style Guide

> **Early draft · December 28, 2026**
>
> This edition is WIP (of course). Many sections are still open. Only numbered rules apply during code review.

## Scope

Use this guide when writing or reviewing Swift code for Dreblow Designs. The architecture and styling rules apply to application interfaces. The source organization and property rules apply wherever the corresponding Swift constructs appear.

Each rule has a stable identifier so a review can cite a specific convention even as the guide grows. For example, `PROP-02` refers to accessor formatting. Identifiers such as `RIB-04` in code examples refer to features in a project's Software Requirements Document (SRD).

## Current requirements

| ID | Requirement |
| --- | --- |
| ARCH-01 | Separate application data, view model access, and temporary view state. |
| ORG-01 | Group related declarations under descriptive section headings. |
| ORG-02 | Maintain consistent spacing between logical sections. |
| PROP-01 | Declare both accessors for read-write computed properties. |
| PROP-02 | Format each accessor independently. |
| NM-01 | Standardize constant naming and eliminate magic numbers. | |

## Design principles

Prefer explicit syntax when it makes behavior easier to follow. Favor readability over brevity. Introduce an abstraction once the code shows which behavior it needs to share.

## Architecture

### ARCH-01 — Assign state ownership by layer

Follow Model-View-ViewModel (MVVM). Give each value a single owner. The following example illustrates the separation of responsibilities for a fill button with a default color.

| Layer | Responsibility | Example |
| --- | --- | --- |
| Model | Store application data and define its default values. | A shape’s fill color and its initial value. |
| ViewModel | Expose model data through computed properties and coordinate related updates. | A `fillColor` property that reads and writes the model. |
| View | Own temporary presentation state. | Whether the pointer is hovering over the fill button. |

For example, a change to the fill color should survive the button disappearing and reappearing. The button’s hover state can disappear with it.

## Source organization

### ORG-01 — Group declarations by responsibility

Use `// MARK: -` to separate logical sections. When a section implements an SRD requirement, include its identifier and title in the heading. Separate them with an em dash. Follow the spacing conventions defined in `ORG-02`.

```swift
// MARK: - RIB-04 — Text Alignment
```

For code without a corresponding micro specific SRD requirement, use the standard class layout when more than 20 lines are consumed:

```swift
// MARK: - Private Constants
// MARK: - Public Constants

// MARK: - Private Stored Properties
// MARK: - Public Stored Properties

// MARK: - Private Initializers
// MARK: - Public Initializers
// MARK: - Deinitializer

// MARK: - Type Aliases
// MARK: - Event Handlers

// MARK: - Private Enums
// MARK: - Public Enums

// MARK: - Protocol Conformance

// MARK: - Private Computed Properties
// MARK: - Public Computed Properties

// MARK: - Private Subscripts
// MARK: - Public Subscripts

// MARK: - Public Static Methods
// MARK: - Public Methods
// MARK: - Private Static Methods
// MARK: - Private Methods

// MARK: - Private Nested Structures
// MARK: - Public Nested Structures

// MARK: - Private Nested Classes
// MARK: - Public Nested Classes

// MARK: - Extensions
```

### ORG-02 — Spacing

* Do not insert a blank line between a `// MARK: -` heading and its first declaration.
* Insert exactly two blank lines between the final declaration of a section and the next `// MARK: -` heading.

```swift
// MARK: - Private Constants
private let STANDARD_GRAVITY : Double = 9.80665 // m/s^2


// MARK: - Public Constants
public let PUBLIC_STANDARD_GRAVITY : Double = 9.8 // m/s^2
```


## Properties

### PROP-01 — Declare read-write accessors explicitly

Write both `get` and `set` for a read-write computed property, including one that forwards directly to the model. This rule does not require a setter on a read-only property.

```swift
// MARK: - RIB-04 — Text Alignment
var textAlignment: RibbonTextAlignment {
    get { model.textAlignment }
    set { model.textAlignment = newValue }
}
```


### PROP-02 — Format each accessor independently

Keep a simple read or assignment on one line, including the braces. Expand an accessor when it contains multiple statements or complex logic. Place each statement on its own line.

```swift
// MARK: - RIB-05 — Drawing Tools
var selectedTool: RibbonSelectionMode {
    get { model.selectionMode }
    set {
        model.selectionMode = newValue
        model.selectedTool = .areaSelection
    }
}
```

The getter reads a single value. The setter updates the selection mode and resets the drawing tool. Only the setter expands.

## Naming

### NM-01 — Constants

* Use `UPPER_SNAKE_CASE` for named constants regardless of access level.
* Separate words with a single underscore.
* Document engineering units using an inline comment where applicable.
* Avoid magic numbers. Define reusable numeric values as named constants or establish default values within Model classes.

```swift
private let STANDARD_GRAVITY : Double = 9.80665 // m/s^2
```

---


## Planned sections

The following topics have no requirements yet. The questions define the scope of future revisions.

| Section | Open questions |
| --- | --- |
| Files and modules | When should a type or extension move into its own file? How should imports be grouped? |
| Formatting | Which indentation, line wrapping, whitespace, and trailing comma conventions apply? |
| Access control | Which declarations should be visible outside a type, file, or module? |
| Types and protocols | When should a design use a structure, class, enumeration, or protocol? |
| Initialization | How should initializers express required inputs, dependencies, and failure? |
| Functions and closures | How should signatures, trailing closures, and capture lists be formatted? |
| Optionals and control flow | When should code use optional binding, early returns, or a fallback value? |
| Error handling | Where should errors be thrown, translated, handled, or presented to the user? |
| Memory management | How should ownership and closure lifetimes be expressed? |
| Concurrency | How should code express actor isolation, task ownership, and cancellation? |
| SwiftUI | When should a view be split into components? How should bindings and modifiers be organized? |
| Documentation | Which APIs need documentation comments? When should comments explain design decisions? |
| Testing | How should tests be named, organized, and supplied with test data? |
| Tooling | Which rules can a formatter or linter enforce consistently? |
