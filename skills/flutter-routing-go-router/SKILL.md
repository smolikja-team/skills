---
name: flutter-routing-go-router
description: >-
  Best practices for routing and navigation in Flutter apps with go_router:
  declarative route trees, authentication guards via redirects, navigator key
  management, nested navigation (bottom nav bars, tab bars, shells), passing
  data between screens (path/query params and extra), type-safe routes, custom
  transitions, deep linking, error handling, and testing. Use this skill
  whenever you add, refactor, or debug navigation in a Flutter project — any
  time you see go_router, GoRoute, ShellRoute, StatefulShellRoute, redirect,
  Navigator, deep links, bottom navigation, tab bars, route guards, or a request
  to "add a screen", "wire up navigation", "protect a route behind login", "keep
  tab state", or "make a link open the right screen", even if go_router is not
  named explicitly.
---

# Flutter Routing with go_router

Routing is infrastructure. Built once with clear conventions, every feature
shipped afterward navigates without friction. Built carelessly, you inherit
tangled navigation logic, broken deep links, and state that vanishes on back.

This skill captures the patterns that scale. Read this file first for the mental
model and the decision frameworks, then open the matching reference file before
writing code for a specific area.

## When to apply

Apply this skill for any non-trivial navigation work in a Flutter app: defining
routes, adding screens, gating screens behind auth, building bottom/tab bars,
preserving per-tab state, passing data between screens, handling deep links, or
testing routing logic. Default to `go_router` over raw `Navigator`/`Navigator
2.0` — it sits on top of Navigator 2.0 and removes the `RouterDelegate` /
`RouteInformationParser` boilerplate while giving you declarative routes,
URL-based navigation, deep linking, redirection, and nested navigation.

If the project already uses a different router (auto_route, Beamer, raw
Navigator), match the existing convention unless the user asks to migrate.

## Setup

Add dependencies with the package manager so versions stay current rather than
hardcoded — go_router moves fast (16.x as of mid-2026; go_router_builder is on
4.x). Do not copy a pinned version from an old tutorial.

```bash
flutter pub add go_router
# For type-safe routes (optional, recommended for larger apps):
flutter pub add dev:build_runner dev:go_router_builder
```

## Core conventions (the non-negotiables)

1. **One router file.** Define the entire route tree, all navigator keys, and
   the redirect logic in a single `router.dart`. Scattering route definitions
   makes navigation flow impossible to reason about. This file is the map of the
   app.
2. **Nest routes to mirror the UI hierarchy.** A product detail screen lives at
   `/products/:id`, as a child of `/products` — not as a top-level route. The
   URL structure should read like the screen hierarchy.
3. **Keep builders thin.** A `builder` reads parameters and constructs the
   screen widget — nothing more. Push real logic into the screen.
4. **Auth lives in `redirect`, not in screens.** Centralize access control in
   the router's `redirect` callback so no screen needs to know whether the user
   is authenticated. (See `references/auth-redirects.md`.)
5. **Declare navigator keys as top-level variables**, never inside a `build`
   method, and give each a unique `debugLabel`. A key created during `build` is
   recreated every frame and breaks navigation. (See
   `references/shells-and-tabs.md`.)

## Decision framework 1 — which navigation method

| Intent | Method | Why |
|---|---|---|
| Top-level navigation, rebuild the stack to match a path | `context.go('/path')` | Recreates the full ancestor stack; the back button behaves predictably. Use for tab switches. |
| Add one screen the user should be able to pop back from (modal, detail from search) | `context.push('/path')` | Imperative push onto the current stack; returns a value via `pop`. |
| One-way transition the user must not return to (login → home) | `context.pushReplacement('/path')` | Replaces the current screen without adding to history. |

Tab switches always use `go`, never `push` — `push` stacks tabs on top of each
other and the back button cycles through every tab visited.

## Decision framework 2 — which shell type

| Scenario | Use |
|---|---|
| Tabs hold static or easily rebuilt content (news feed, settings, static list) | `ShellRoute` |
| Tabs contain scroll positions, forms, in-progress state, or media playback | `StatefulShellRoute` |
| You need independent back stacks per tab (Instagram-style) | `StatefulShellRoute` |
| Only two or three simple screens | `ShellRoute` |

When in doubt and tab state matters at all, prefer `StatefulShellRoute` — losing
a half-filled form on a tab switch is a common, avoidable bug.

## Decision framework 3 — how to pass data

| Question | Path param | Query param | `extra` |
|---|---|---|---|
| Does it identify *which* resource the screen shows? | ✅ | | |
| Should the URL work as a deep link / bookmark? | ✅ | ✅ | |
| Is it optional — the screen works without it? | | ✅ | |
| Is it a filter, sort, or pagination value? | | ✅ | |
| Is it an in-memory object with no URL representation (bytes, file handle, complex model)? | | | ✅ |
| Does it exist only during a single in-app navigation flow? | | | ✅ |
| Must it survive a browser refresh? | ✅ | ✅ | |

`extra` is a last resort: it does not survive refresh, deep links, or URL
sharing. If you use it, always provide a fallback that fetches the data when
`extra` is null. (See `references/passing-data.md`.)

## Common mistakes to avoid

- Creating a `GlobalKey` inside `build` — it resets every frame. Declare keys at
  top level.
- Reusing one key for two navigators — each navigator (root, shell, branch) needs
  a unique key, or you get a runtime assertion.
- Forgetting to pass the root key to `GoRouter`, leaving `parentNavigatorKey` on
  child routes with nothing to point at.
- A redirect that loops: redirecting an unauthenticated user to `/login` without
  first checking whether they are already heading to `/login`.
- Using `push` for tab switches instead of `go`.
- Nesting shells more than two levels deep — if you need a third, the UX is
  probably too complex.
- Relying on `extra` for data that must survive a refresh or deep link.
- Omitting `state.pageKey` in a `pageBuilder`, which leaves stale pages in the
  navigator.

## Reference map

Open the relevant file before writing code for that area. Each contains
canonical, copy-ready patterns.

- **`references/route-setup.md`** — declarative route tree, the `go`/`push`/
  `pushReplacement` methods, custom transitions (`pageBuilder` +
  `CustomTransitionPage`), and type-safe routes with `go_router_builder`.
- **`references/auth-redirects.md`** — global and route-level redirects, guarding
  against redirect loops, and reactive re-evaluation with `refreshListenable`.
- **`references/shells-and-tabs.md`** — navigator key rules, bottom navigation
  with `ShellRoute` and `StatefulShellRoute`, tab bars, and nesting shells. Start
  here for any persistent navigation UI.
- **`references/passing-data.md`** — path parameters, query parameters, and
  `extra`, with worked scenarios and how to return a value from a pushed screen.
- **`references/deeplinks-errors-testing.md`** — deep linking setup and testing
  per platform, `errorBuilder`/`onException` fallbacks, and unit/widget tests for
  redirects, parameter extraction, and shell navigation.

## Pre-ship checklist

Before considering the routing layer done, verify:

- [ ] All routes and navigator keys live in a single file
- [ ] Every navigator key has a unique `debugLabel` and is declared top-level
- [ ] `redirect` handles authentication at the router level
- [ ] `refreshListenable` re-evaluates redirects when auth/locale/onboarding state changes
- [ ] Redirect callbacks guard against infinite loops
- [ ] `ShellRoute` or `StatefulShellRoute` wraps persistent navigation UI
- [ ] `StatefulShellRoute` used wherever tab state must survive switches
- [ ] Full-screen overlays use `parentNavigatorKey` to escape the shell
- [ ] Nested shells limited to two levels
- [ ] Tab switches use `go` (or `goBranch`), not `push`
- [ ] `goBranch` with `initialLocation` resets a tab to root on re-tap
- [ ] Path params for resource identifiers; query params for optional filters/sort
- [ ] `extra` used sparingly, with a fallback fetch
- [ ] Type-safe routes replace string paths in larger apps
- [ ] `pageBuilder` with `state.pageKey` used for custom transitions
- [ ] Deep links tested on Android, iOS, and web
- [ ] `errorBuilder`/`onException` provides a graceful fallback for unknown routes
- [ ] Redirect, parameter, and shell navigation covered by tests
