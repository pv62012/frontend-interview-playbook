# Design System Phase A — Fundamentals

[Phase A progress and session handover](PROGRESS.md)

## 1. What is a Design System?

A design system provides shared foundations, components, documentation, and governance for building and evolving products. Foundations define decisions such as typography, spacing, and semantic color. Components apply those decisions to reusable interactions. Documentation explains usage, supported states, and accessibility expectations. Governance defines who owns changes, reviews contributions, and communicates releases and migrations.

For example, a shared dialog combines a component API with focus management, keyboard interaction, and usage guidance. Product teams still supply meaningful titles and choose when a dialog is appropriate.

## 2. Design System vs Component Library vs UI Library vs Style Guide

| Artifact | Responsibility |
| --- | --- |
| Design system | Coordinates design decisions, implementation, usage guidance, ownership, and adoption. |
| Component library | Ships reusable components and their public APIs. |
| UI library | Supplies implementation primitives or prebuilt components, often as a third-party dependency. |
| Style guide | Describes visual and content conventions and shows how to apply them. |

Terminology varies across organizations. A team can build its component library on third-party primitives while owning its public API, accessibility expectations, and visual tokens. For example, an organization-owned dialog can expose domain-appropriate props while delegating focus management to a vendor primitive. This adds maintenance at the boundary and gives the team control over what consumers depend on. Wrap vendor behavior where that control has a concrete payoff.

## 3. Why organizations need Design Systems

A shared component lets teams amortize the cost of design, engineering, testing, and accessibility fixes. It reduces design drift and technical debt from repeated local implementations. A stable organization-owned API can absorb vendor changes and let product teams develop and release independently, provided package versions and migrations are explicit.

A system often matures from shared styles to maintained components and documented patterns, then to a contribution and release process that supports multiple teams. Track adoption through measures such as the share of eligible screens using maintained components, version lag, duplicate components, and time to deliver recurring UI work. Pair adoption with outcomes such as accessibility regressions and migration effort.

A small team with standard UI needs can start with a maintained UI library and a shared theme. A custom system becomes easier to justify when multiple teams repeatedly solve the same problems or need shared behavior and brand decisions that the existing library cannot express economically.

## 4. Single Source of Truth

Give each category of design information an authoritative owner and make downstream copies traceable. Figma-first workflows author design values in Figma and export them into a build pipeline. Code-first workflows review token changes in version control and synchronize them into design tools. A shared token platform can distribute the same approved definitions to both, with additional integration and operational costs.

```mermaid
flowchart LR
    A[Authoritative token definitions] --> B[Validate, resolve aliases, and transform]
    B --> C[Versioned packages]
    B --> D[Runtime themes]
    C --> E[Component library]
    D --> E
    E --> F[Product applications]
    E --> G[Storybook documentation]
```

Transform semantic aliases such as `color.text.default` into platform outputs such as CSS custom properties. Storybook can show the resulting components, themes, and usage guidance. The token definitions and component source remain authoritative for their respective changes.

| Distribution | Trade-off |
| --- | --- |
| Build-time package | Consumers pin versions and get reproducible builds. Adoption requires consumer updates and releases. |
| Runtime theming | A shared theme can switch at runtime. Consumers need a stable token contract and predictable fallback behavior. |
| Hybrid | A versioned baseline provides defaults while runtime overrides handle supported variations. Both layers need compatibility rules. |

In micro-frontends, independently deployed modules may load different versions or compete over global styles. A host can own theme delivery while modules consume documented semantic tokens with defaults. Introduce new tokens compatibly and retire old names after consumers migrate.

## 5. Design Principles

- **Consistency and reusability.** Share semantic decisions and repeated interactions. Document when a pattern applies so teams can use it consistently.
- **Composition and separation of concerns.** Prefer composing focused components to inheriting from a base class. Keep interaction behavior, styling, and product-specific data ownership distinct where they change independently.
- **Accessibility by default.** Build keyboard navigation, focus behavior, and semantic markup into shared components. Surface required context, such as an accessible name, through the API.
- **Predictable APIs and encapsulation.** Use consistent prop names and state conventions. Keep internal DOM and styling details private so implementations can evolve.
- **Extensibility and simplicity.** Provide slots or variants for demonstrated needs. Apply DRY to stable shared concepts, KISS to API design, and YAGNI to speculative hooks and variants.
- **Scalability and backward compatibility.** Treat public APIs and documented tokens as contracts. Version breaking changes and give consumers migration guidance.
- **SOLID in frontend architecture.** Give components focused responsibilities, keep interchangeable implementations compatible with the same contract, expose focused interfaces, and depend on stable contracts where implementations need to vary. Use composition to extend established behavior.

For example, a dialog can own focus management and dismissal while a product composes its form and actions inside it. A documented API lets the dialog change its internal markup without requiring product code to rely on DOM selectors.
