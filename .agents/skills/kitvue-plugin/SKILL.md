---
name: kitvue-plugin
description: Implement Bullion Bank CMS Vue screens, components, modals, bottomsheets, and responsive layouts from Figma MCP using kitvue-public components and --g-kit design tokens. Use when the user asks to implement or revise a Figma design in the Bullion Bank CMS repo, match a Figma node, reuse kitvue-public, inspect design tokens, avoid custom components before checking the library, or convert Figma MCP output into Vue code for this CMS style system. Do not use for generic Vue projects that do not use kitvue-public or Bullion Bank CMS conventions.
---

# Kitvue Plugin

## Overview

Use this skill to turn Figma MCP designs into Vue implementation that stays aligned with `kitvue-public` and the Bullion Bank CMS conventions. Always inspect Figma variables and map raw values to `--g-kit-*` tokens before writing CSS.

## Core Workflow

1. Read the target project structure and identify existing aliases in `src/components.ts`.
2. For a Figma URL or node, get design context, variable definitions, and screenshot before coding.
3. Match typography, color, status, border, and state values to `kitvue-public` design tokens.
4. Search `kitvue-public/src/components` before creating any new component.
5. Prefer existing aliases such as `GButton`, `GInputText`, `GDropdown`, `GAlert`, `GTablePagination`, `GBreadcrumb`, `GNavBackNavigator`, and `GBerandaHeader`.
6. Use scoped CSS only for project layout wrappers and responsive composition.
7. Keep internal component restyling minimal; use props, slots, and wrapper classes first.
8. Verify desktop and mobile behavior, especially tables, modals, bottom sheets, sticky nav, and sticky action/footer areas.
9. Keep generated folders and component names aligned with the requested feature name.
10. Run `vue-tsc --noEmit` and the project build after code changes unless the user explicitly asks not to.

## Figma MCP Requirements

When a Figma design is supplied:

- Use Figma MCP design context for structure and code hints.
- Use Figma MCP variable definitions to recover token names or raw values.
- Use a Figma screenshot as the visual reference.
- If Figma returns raw values, map them to the closest `--g-kit-*` token from `kitvue-public`.
- If the requested task is design-to-code only, do not write back to Figma unless the user explicitly asks.
- If the Figma screenshot disagrees with generated code hints, prioritize the screenshot for visual layout and use the code hints for structure and measurements.

## Reference Files

Read these only when needed:

- `references/frontend-implementation-rules.md`: full implementation checklist, responsive rules, and Figma MCP workflow.
- `references/kitvue-public-design-system.md`: token inventory, component aliases, and token/component mapping.

## Token Rules

Use CSS variables instead of hardcoded values:

- Text primary: `var(--g-kit-black-80)`
- Text secondary: `var(--g-kit-black-60)`
- Placeholder: `var(--g-kit-black-50)`
- Border: `var(--g-kit-black-20)`
- Primary/success: `var(--g-kit-lime-50)`
- Pending/warning: `var(--g-kit-orange-50)`
- Failed/danger: `var(--g-kit-red-50)`
- Info: `var(--g-kit-blue-50)`

Official font weight tokens:

- `var(--g-kit-font-weight-normal)` = `600`
- `var(--g-kit-font-weight-bold)` = `800`

Do not use undefined weight tokens such as `--g-kit-font-weight-semibold` or `--g-kit-font-weight-extrabold`.

## Component Rules

Before creating UI from scratch, check:

1. `src/components.ts`
2. `node_modules/kitvue-public/src/components`
3. project docs such as `design.md` and `docs/*`

If a component exists in `kitvue-public` but has no alias, add an alias in `src/components.ts` instead of repeatedly importing long paths in Vue files.

## Team Usage Rules

- Keep changes scoped to the requested screen or component.
- Do not rewrite shared layout, router, or token files unless required for the requested implementation.
- Preserve user-authored uncommitted changes and work with the current branch state.
- Use project mock data files under `src/utils/data` for realistic placeholder data instead of hardcoding complex datasets in Vue files.
- Prefer admin/team-friendly defaults: routes, labels, and menu items should not navigate to unrelated existing user flows unless the user asks for linking.

## Definition Of Done

Finish implementation only after:

- Figma design context, variables, and screenshot have been checked.
- `kitvue-public` components and tokens have been checked.
- The implementation uses `--g-kit-*` token variables where possible.
- Mobile popup/modal behavior uses bottomsheet patterns where required.
- Basic interactions such as copy, preview, open/close, export, and alerts are provided when relevant.
- TypeScript check and build are run when code changes are made.
