# Meadow Survey Annotation Protocol (fictional)

> Demo document. The survey, the rules and the numbers below are invented for testing a review tool.

## 1. Purpose and scope

Lorem ipsum dolor sit amet, consectetur adipiscing elit. This protocol describes how annotators mark
**wildflowers**, **pollinators** and **weather conditions** on photographs taken along the imaginary
*Lorem Meadow* transect. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. test edit

The protocol is split into parts, one per annotation scope:

| Part | Document | Annotated on |
|---|---|---|
| Common rules | [Common rules](common/index.md) | every photograph |
| Flower and pollinator counts | [Counting](counting/index.md) | photographs with at least one flower |
| Weather | [Weather](weather/index.md) | the first photograph of each walk |
| Tool usage | [Annotation tool](../tool/index.md) | — |

## 2. Workflow

Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris. Each photograph goes through the steps below.

```mermaid
flowchart LR
    A[Photograph imported] --> B{Usable?}
    B -- no --> X[Mark as rejected]
    B -- yes --> C[Common rules]
    C --> D[Counting]
    D --> E{First of the walk?}
    E -- yes --> F[Weather]
    E -- no --> G[Done]
    F --> G
```

1. Open the next photograph in the [annotation tool](../tool/index.md).
2. Decide whether it is usable (see [Common rules](common/index.md), section 2).
3. Annotate the scopes that apply, in the order of the table above.
4. Submit. Duis aute irure dolor in reprehenderit in voluptate velit esse.

## 3. Roles

- **Annotator**: marks flowers, pollinators and weather. Excepteur sint occaecat cupidatat non proident.
- **Reviewer**: checks a random 10 % of the photographs and resolves disagreements.
- **Protocol owner**: answers questions and maintains this document.

## 4. Quality targets

| Measure | Target | Notes |
|---|---|---|
| Flower count agreement between two annotators | ≥ 90 % | within ±1 flower per photograph |
| Pollinator species agreement | ≥ 80 % | genus level is enough |
| Rejected photographs | ≤ 5 % | lorem ipsum dolor sit amet |

## 5. Open questions

- Should partly hidden flowers count as one or as half? Sunt in culpa qui officia deserunt mollit anim.
- Do we annotate photographs taken after sunset at all?
