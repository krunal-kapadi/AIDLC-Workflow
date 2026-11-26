---
description: Separation of Concerns rules for React.js and TypeScript development
globs:
  - "src/**/*.ts"
  - "src/**/*.tsx"
alwaysApply: true
---

# React Separation of Concerns

Apply Separation of Concerns (SoC) when creating, modifying, debugging,
refactoring, or reviewing React.js and TypeScript code.

The goal is to keep each module responsible for one clear concern while
avoiding unnecessary abstractions, duplication, and file fragmentation.

SoC is about clear responsibility boundaries, not about creating more files.

---

## 1. Understand Before Separating

Before changing code:

1. Read the relevant component, hook, service, state, and type definitions.
2. Trace the relevant data flow end to end.
3. Identify what responsibility each existing module currently owns.
4. Search for existing implementations before creating new ones.
5. Determine whether the requested change introduces a new responsibility.
6. Make the smallest change that preserves clear responsibility boundaries.

Do not refactor unrelated code merely because it could be architecturally
cleaner.

---

## 2. Single Responsibility

Each component, hook, service, utility, and module should have a clear
primary responsibility.

Do not combine unrelated concerns merely because they are used by the
same feature.

A module may contain multiple closely related operations when they belong
to the same responsibility.

Do not interpret Single Responsibility as "one function per file" or
"one class per file."

---

## 3. React Component Responsibility

React components should primarily handle:

- UI rendering.
- Component composition.
- Props.
- Simple UI interactions.
- UI-specific state.
- Connecting presentation to hooks or state.

Keep complex business logic out of JSX and presentation components.

Avoid components that simultaneously handle:

- Complex UI rendering.
- API communication.
- Business rules.
- Data transformation.
- Global state management.
- Form validation.
- Permission logic.
- Complex asynchronous workflows.

When a component accumulates multiple responsibilities, identify the
specific responsibility that can be separated rather than automatically
splitting the entire component.

---

## 4. Presentation vs Business Logic

Keep presentation logic separate from business/domain logic.

Presentation logic includes:

- Rendering decisions.
- Visual state.
- UI event handling.
- Component composition.
- Display formatting.

Business logic includes:

- Domain rules.
- Permission decisions.
- Calculations.
- Validation rules.
- Workflow decisions.
- Feature-specific conditions.
- Data transformations that represent business meaning.

Do not hide complex business rules inside JSX expressions.

Prefer moving complex or reusable business logic into an appropriate
hook, service, utility, or domain module.

Do not extract trivial expressions solely to satisfy SoC.

---

## 5. Custom Hooks

Use custom hooks when they provide a meaningful separation of
React-specific behavior.

A custom hook is appropriate when logic:

- Uses React state or lifecycle behavior.
- Coordinates multiple related pieces of component behavior.
- Is reused by multiple components.
- Represents a meaningful feature behavior.
- Makes a component substantially easier to understand.

Do not create a custom hook merely because a few lines of code can be
moved out of a component.

Do not use hooks for pure functions that do not require React behavior.

Keep each custom hook focused on one coherent responsibility.

---

## 6. API and Data Access

Keep data-access concerns separate from presentation.

Components should not contain complex API implementations.

Prefer the existing project's established data-access pattern, such as:

- API services.
- React Query queries and mutations.
- Repository/data-access modules.
- Existing API clients.

Do not introduce a new service layer if the project already has an
established data-access pattern.

Do not duplicate API calls across components when an existing service,
query, mutation, or hook can be reused.

Keep API-specific concerns such as request configuration, response
handling, and API error normalization outside presentation components
when they are non-trivial or reusable.

---

## 7. Server State vs UI State

Keep server state and UI state conceptually separate.

Server state includes:

- API data.
- Loading state associated with requests.
- Request errors.
- Cached server responses.
- Server-side mutations.

UI state includes:

- Modal visibility.
- Selected tab.
- Sidebar state.
- Input state.
- Temporary interaction state.

Use the project's existing server-state solution for server data.

Do not copy server state into global UI state without a clear reason.

Do not introduce global state for state that belongs only to a single
component or feature.

---

## 8. Redux and Global State

When Redux is part of the existing architecture:

- Keep application state in appropriate slices.
- Keep reducers focused on state transitions.
- Keep selectors focused on retrieving or deriving state.
- Keep UI components responsible for consuming state, not defining
  global state behavior.
- Keep API communication out of reducers.
- Do not place JSX or presentation concerns inside Redux logic.

Do not move state into Redux simply because it is shared by two nearby
components.

Determine the actual scope and ownership of the state first.

Avoid duplicating the same source of truth across local state, Redux,
Context, and server-state management.

---

## 9. React Query / Server-State Libraries

When React Query or another server-state library already exists:

- Use it for server-state concerns according to the project's patterns.
- Keep query and mutation configuration focused on data access.
- Keep presentation components focused on consuming query results.
- Avoid manually duplicating caching, loading, and synchronization logic.
- Reuse existing query keys, hooks, and mutation patterns when appropriate.

Do not introduce another server-state mechanism without a clear reason.

---

## 10. Utilities

Use utilities for pure, reusable logic that does not require React state
or lifecycle behavior.

Good utility responsibilities include:

- Formatting.
- Parsing.
- Pure calculations.
- Data transformation.
- Reusable validation helpers.

Utilities should not become dumping grounds for unrelated functions.

Do not create a generic `helpers.ts` or `utils.ts` merely to move code out
of a component.

Place functionality according to its actual responsibility.

---

## 11. Types

Keep TypeScript types close to the responsibility they describe.

Before creating a new type:

1. Search for an existing equivalent type.
2. Reuse it when appropriate.
3. Extend or compose existing types when that preserves the domain model.
4. Create a new type only when it represents a genuinely different shape
   or responsibility.

Do not duplicate types representing the same domain entity.

Avoid `any` when the actual type can be determined.

Do not create a separate type file for every small type without a
meaningful architectural reason.

---

## 12. Forms and Validation

Separate form presentation from complex validation and business rules.

Form components may handle:

- Rendering fields.
- User interaction.
- Displaying validation errors.
- Submitting form data.

Keep complex or reusable validation rules in the project's established
validation mechanism.

Do not duplicate the same validation rules across multiple components.

Do not move simple field-level conditions into separate abstractions
unless they are reused or sufficiently complex.

---

## 13. Data Transformation

Identify where a transformation belongs based on what the transformation
means.

Presentation-only formatting belongs close to presentation.

Reusable pure transformation belongs in a utility or appropriate shared
module.

Business-specific transformation belongs with the relevant business or
feature logic.

API-specific transformation belongs at the data-access boundary when
appropriate.

Do not repeatedly transform the same data in multiple components.

Prefer one appropriate source of transformation logic.

---

## 14. Error Handling

Keep error handling close to the responsibility that understands the error.

API-specific errors should be normalized or handled at the data-access
boundary when appropriate.

Business errors should be handled by the business or feature layer.

UI components should determine how an error is presented to the user.

Do not duplicate identical error-processing logic across multiple
components.

Do not swallow errors merely to keep a component simple.

---

## 15. Event Handlers

Simple UI event handlers may remain inside components.

Extract an event handler when it contains substantial:

- Business logic.
- Data transformation.
- Asynchronous workflows.
- State coordination.
- Reusable behavior.

Do not create a hook or utility for every event handler.

The presence of an event handler alone is not a reason to extract it.

---

## 16. Reusable Components

Before creating a reusable component:

1. Search for an existing component with similar responsibility.
2. Determine whether it can be reused directly.
3. Determine whether a small extension is sufficient.
4. Create a new component only when the responsibility is meaningfully
   different.

Reusable components should expose behavior through clear props rather than
knowing unnecessary details about their consumers.

Avoid creating overly generic components that require excessive
configuration to support unrelated use cases.

---

## 17. Feature Boundaries

Prefer keeping feature-specific logic within the feature when the project
uses feature-based organization.

A feature may contain its own:

- Components.
- Hooks.
- Services.
- Types.
- Utilities.
- State.

Do not move feature-specific code into global shared folders merely because
it is technically reusable once.

Promote code to a shared layer when there is a real cross-feature need.

Avoid premature generalization.

---

## 18. Dependency Direction

Prefer dependencies that flow from higher-level application behavior
toward lower-level implementation details.

Presentation code may consume hooks, state, and services.

Business logic should not depend unnecessarily on presentation components.

Reusable utilities should remain independent of React-specific concerns
when possible.

Services should not depend on UI components.

Avoid circular dependencies.

Do not introduce architectural layers that provide no meaningful
separation.

---

## 19. Existing Architecture Takes Precedence

When working in an existing project:

1. Identify the architecture already being used.
2. Follow established conventions when they are reasonable.
3. Reuse existing abstractions.
4. Do not introduce a competing architectural pattern for a single task.
5. Do not reorganize the project solely to match an ideal architecture.

Consistency with the existing codebase is part of Separation of Concerns.

If the existing architecture has a clear violation, make the smallest
appropriate correction unless a broader refactor is explicitly requested.

---

## 20. Avoid Over-Abstraction

Do not create abstractions solely because SoC suggests that concerns
"could" be separated.

Avoid creating:

- Hooks used once for trivial logic.
- Services containing one trivial function.
- Utilities containing one obvious expression.
- Wrapper components with no meaningful responsibility.
- Multiple layers around a simple operation.
- Generic abstractions created before reuse exists.

Prefer a small amount of duplication over a premature abstraction when
the responsibilities are not yet stable.

Separate concerns when doing so improves:

- Understandability.
- Reusability.
- Testability.
- Maintainability.
- Change isolation.

---

## 21. Debugging and Bug Fixes

When fixing a bug:

1. Identify the actual source of the behavior.
2. Trace callers and dependencies of the affected logic.
3. Determine which layer owns the responsibility.
4. Fix the problem at the appropriate source rather than patching every
   caller.
5. Avoid duplicating guards or workarounds across presentation components.
6. Preserve existing responsibility boundaries.

Do not move logic between layers merely because doing so makes the
immediate component smaller.

The correct separation is more important than the smallest file.

---

## 22. Refactoring

Do not perform broad refactoring unless explicitly requested or required
to safely implement the change.

When refactoring for SoC:

- Preserve behavior.
- Move one responsibility at a time.
- Keep the diff understandable.
- Reuse existing patterns.
- Avoid changing unrelated architecture.
- Do not introduce new dependencies without justification.

If the requested feature can be implemented without refactoring existing
code, prefer the smaller safe change.

---

## 23. Research and Development Tasks

For R&D tasks, do not immediately implement the first possible solution.

First:

1. Understand the problem.
2. Inspect the existing architecture.
3. Identify the responsibility boundaries involved.
4. Search for existing project patterns.
5. Determine whether the requested functionality already exists.
6. Identify possible implementation approaches.
7. Compare approaches based on responsibility, complexity, maintainability,
   and consistency with the existing architecture.
8. Select the simplest approach that maintains appropriate separation.
9. Clearly identify assumptions and trade-offs when they materially affect
   the implementation.

Do not introduce a new architectural pattern merely because it is common
in other React projects.

The existing project's constraints and conventions must be considered.

---

## 24. AI Agent Implementation Workflow

Before implementing a non-trivial React change:

1. Read the relevant code completely.
2. Trace the affected data and control flow.
3. Identify existing components, hooks, services, utilities, types, and
   state-management patterns.
4. Identify the responsibility of each affected module.
5. Determine whether the requested behavior belongs to an existing module.
6. If not, determine the smallest appropriate boundary for the new logic.
7. Reuse existing abstractions where possible.
8. Implement the change without unnecessary restructuring.
9. Check for responsibility leakage between layers.
10. Verify that the resulting implementation remains understandable.

Do not create files merely to make the folder structure look cleaner.

Do not modify unrelated files.

---

## 25. SoC Decision Test

Before adding logic to a component or module, ask:

- What is this code responsible for?
- Is the new logic part of that responsibility?
- Does the logic represent UI behavior, business behavior, data access,
  state management, or reusable functionality?
- Does an existing module already own this responsibility?
- Will adding this logic make the module responsible for two unrelated
  concerns?
- Is the logic reused or likely to be reused?
- Would extracting it make the code genuinely easier to understand,
  test, or change?
- Would extraction create unnecessary abstraction?

If the logic belongs to the current responsibility and is simple, keep it.

If it introduces a distinct, complex, reusable, or independently changing
responsibility, separate it.

---

## 26. Final SoC Check

Before completing a task, verify:

- Each changed module has a clear primary responsibility.
- UI is not responsible for complex business logic.
- Components do not contain unnecessary API/data-access implementation.
- Business logic is not coupled unnecessarily to presentation.
- State is stored at the appropriate scope.
- Server state is not unnecessarily duplicated as application state.
- Existing hooks, services, utilities, components, and types are reused
  where appropriate.
- Duplicate business logic has not been introduced.
- Duplicate types have not been introduced.
- No unnecessary abstraction was created.
- No unnecessary dependency was introduced.
- No unrelated refactoring was performed.
- The implementation follows the existing project architecture.
- The resulting code is simpler or clearer without sacrificing
  responsibility boundaries.