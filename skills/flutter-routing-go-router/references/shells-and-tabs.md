# Navigator keys, shells, bottom navigation, and tab bars

The largest area. Read the relevant section for the structure you are building.

## Contents

1. [Navigator keys](#navigator-keys) — required before any nested navigation
2. [Bottom navigation with ShellRoute (stateless)](#bottom-navigation-with-shellroute-stateless)
3. [Bottom navigation with StatefulShellRoute (stateful)](#bottom-navigation-with-statefulshellroute-stateful)
4. [Choosing ShellRoute vs StatefulShellRoute](#choosing-shellroute-vs-statefulshellroute)
5. [Tab bar navigation](#tab-bar-navigation)
6. [Nesting shells inside shells](#nesting-shells-inside-shells)

---

## Navigator keys

Every navigator in the app — root and nested — needs a unique
`GlobalKey<NavigatorState>`. These keys determine where a route renders.

```dart
final rootNavigatorKey = GlobalKey<NavigatorState>(debugLabel: 'root');
final shellNavigatorKey = GlobalKey<NavigatorState>(debugLabel: 'shell');
final feedNavigatorKey = GlobalKey<NavigatorState>(debugLabel: 'feed');
final searchNavigatorKey = GlobalKey<NavigatorState>(debugLabel: 'search');
final profileNavigatorKey = GlobalKey<NavigatorState>(debugLabel: 'profile');
```

Declare all keys at the top of `router.dart`, before the router definition. Give
each a `debugLabel` — it appears in error messages and DevTools and saves you
from guessing which navigator threw.

Three rules:

1. **The root key goes on `GoRouter`.** This is the top-level navigator that owns
   the entire screen; every route renders here unless directed elsewhere.

   ```dart
   final router = GoRouter(
     navigatorKey: rootNavigatorKey,
     routes: [ /* ... */ ],
   );
   ```

2. **Shell keys go on `ShellRoute` or `StatefulShellBranch`.** Each shell or
   branch creates a nested navigator; assign it a key so child routes can
   reference it — or escape it.

3. **`parentNavigatorKey` controls where a route renders.** By default a route
   renders in the nearest enclosing navigator. Set `parentNavigatorKey` to
   override: point at the root key to break out of a shell (full-screen route),
   or at a specific branch key to render within that branch.

   ```dart
   // Renders inside the shell (default behavior).
   GoRoute(
     path: 'settings',
     builder: (context, state) => const SettingsScreen(),
   ),

   // Renders on the root navigator, outside the shell (covers the bottom bar).
   GoRoute(
     path: 'checkout',
     parentNavigatorKey: rootNavigatorKey,
     builder: (context, state) => const CheckoutScreen(),
   ),
   ```

### Common navigator key mistakes

- **Reusing one key for two navigators.** Sharing a key between a `ShellRoute`
  and a `StatefulShellBranch` triggers a runtime assertion. Each must be unique.
- **Forgetting to pass the root key to `GoRouter`.** Without it you cannot
  reference the root navigator from nested routes, and `parentNavigatorKey` has
  nothing to point at.
- **Creating keys inside `build`.** A `GlobalKey` created during `build` is
  recreated every frame. Declare keys as top-level variables or static fields so
  they persist across rebuilds.

---

## Bottom navigation with ShellRoute (stateless)

Use `ShellRoute` when tabs hold simple, read-only content that can rebuild
without consequence — a news feed, a settings menu, a static list. The bar
persists across tabs; the content area swaps.

```dart
final rootNavigatorKey = GlobalKey<NavigatorState>(debugLabel: 'root');

final router = GoRouter(
  navigatorKey: rootNavigatorKey,
  initialLocation: '/feed',
  routes: [
    ShellRoute(
      builder: (context, state, child) {
        return ScaffoldWithBottomNav(child: child);
      },
      routes: [
        GoRoute(
          path: '/feed',
          builder: (context, state) => const FeedScreen(),
          routes: [
            GoRoute(
              path: ':postId',
              // Escapes the shell so the detail covers the bottom bar.
              parentNavigatorKey: rootNavigatorKey,
              builder: (context, state) => PostDetailScreen(
                postId: state.pathParameters['postId']!,
              ),
            ),
          ],
        ),
        GoRoute(
          path: '/search',
          builder: (context, state) => const SearchScreen(),
        ),
        GoRoute(
          path: '/profile',
          builder: (context, state) => const ProfileScreen(),
        ),
      ],
    ),
  ],
);
```

The scaffold reads the current location to highlight the active tab and switches
tabs with `context.go`:

```dart
class ScaffoldWithBottomNav extends StatelessWidget {
  const ScaffoldWithBottomNav({required this.child, super.key});

  final Widget child;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: child,
      bottomNavigationBar: NavigationBar(
        selectedIndex: _calculateSelectedIndex(context),
        onDestinationSelected: (index) => _onTap(context, index),
        destinations: const [
          NavigationDestination(icon: Icon(Icons.home), label: 'Feed'),
          NavigationDestination(icon: Icon(Icons.search), label: 'Search'),
          NavigationDestination(icon: Icon(Icons.person), label: 'Profile'),
        ],
      ),
    );
  }

  int _calculateSelectedIndex(BuildContext context) {
    final location = GoRouterState.of(context).matchedLocation;
    if (location.startsWith('/feed')) return 0;
    if (location.startsWith('/search')) return 1;
    if (location.startsWith('/profile')) return 2;
    return 0;
  }

  void _onTap(BuildContext context, int index) {
    switch (index) {
      case 0:
        context.go('/feed');
        break;
      case 1:
        context.go('/search');
        break;
      case 2:
        context.go('/profile');
        break;
    }
  }
}
```

**Tab switching uses `context.go`, not `context.push`.** `go` resets the stack
for that path; `push` would stack screens on top of each other and the back
button would cycle through every tab visited.

A plain `ShellRoute` does **not** preserve per-tab state: switching away and back
rebuilds the tab from scratch. If that matters, use `StatefulShellRoute`.

---

## Bottom navigation with StatefulShellRoute (stateful)

Use `StatefulShellRoute` when tabs contain scroll positions, form input, or
in-progress state that must survive switches. Each branch maintains its own
navigator and widget tree.

```dart
final rootNavigatorKey = GlobalKey<NavigatorState>(debugLabel: 'root');

final router = GoRouter(
  navigatorKey: rootNavigatorKey,
  initialLocation: '/feed',
  routes: [
    StatefulShellRoute.indexedStack(
      builder: (context, state, navigationShell) {
        return ScaffoldWithStatefulNav(navigationShell: navigationShell);
      },
      branches: [
        StatefulShellBranch(
          navigatorKey: GlobalKey<NavigatorState>(debugLabel: 'feed'),
          routes: [
            GoRoute(
              path: '/feed',
              builder: (context, state) => const FeedScreen(),
              routes: [
                GoRoute(
                  path: 'details/:id',
                  builder: (context, state) => FeedDetailScreen(
                    id: state.pathParameters['id']!,
                  ),
                ),
              ],
            ),
          ],
        ),
        StatefulShellBranch(
          navigatorKey: GlobalKey<NavigatorState>(debugLabel: 'search'),
          routes: [
            GoRoute(
              path: '/search',
              builder: (context, state) => const SearchScreen(),
            ),
          ],
        ),
        StatefulShellBranch(
          navigatorKey: GlobalKey<NavigatorState>(debugLabel: 'profile'),
          routes: [
            GoRoute(
              path: '/profile',
              builder: (context, state) => const ProfileScreen(),
            ),
          ],
        ),
      ],
    ),
  ],
);
```

The scaffold takes a `StatefulNavigationShell` instead of a raw `child`. The
shell exposes `goBranch` for tab switching and `currentIndex` for highlighting:

```dart
class ScaffoldWithStatefulNav extends StatelessWidget {
  const ScaffoldWithStatefulNav({
    required this.navigationShell,
    super.key,
  });

  final StatefulNavigationShell navigationShell;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: navigationShell,
      bottomNavigationBar: NavigationBar(
        selectedIndex: navigationShell.currentIndex,
        onDestinationSelected: (index) {
          navigationShell.goBranch(
            index,
            // Reset the branch to its initial location if the user
            // taps the already-active tab again.
            initialLocation: index == navigationShell.currentIndex,
          );
        },
        destinations: const [
          NavigationDestination(icon: Icon(Icons.home), label: 'Feed'),
          NavigationDestination(icon: Icon(Icons.search), label: 'Search'),
          NavigationDestination(icon: Icon(Icons.person), label: 'Profile'),
        ],
      ),
    );
  }
}
```

The `initialLocation` flag on `goBranch` handles a common UX pattern: tapping the
already-active tab resets it to the root screen. A user deep inside
`/feed/details/42` taps the feed tab and returns to `/feed`. Without the flag,
the tap does nothing.

---

## Choosing ShellRoute vs StatefulShellRoute

| Scenario | Use |
|---|---|
| Tabs hold static or easily rebuilt content | `ShellRoute` |
| Tabs contain scroll positions, forms, or media playback | `StatefulShellRoute` |
| You need independent back stacks per tab (Instagram-style) | `StatefulShellRoute` |
| Only two or three simple screens | `ShellRoute` |

---

## Tab bar navigation

A `TabBar` inside an `AppBar` differs in structure from bottom navigation but
follows the same routing principles: the tabs live inside a screen that is itself
a route, and each tab panel maps to a sub-route.

### Tabs as sub-routes (stateless)

Define the tabbed screen as a `ShellRoute` whose builder provides the
`TabController` and `TabBar`. Each tab panel is a child route:

```dart
final tabNavigatorKey = GlobalKey<NavigatorState>(debugLabel: 'tabs');

ShellRoute(
  navigatorKey: tabNavigatorKey,
  builder: (context, state, child) {
    return DashboardScreen(child: child);
  },
  routes: [
    GoRoute(
      path: '/dashboard/overview',
      builder: (context, state) => const OverviewTab(),
    ),
    GoRoute(
      path: '/dashboard/analytics',
      builder: (context, state) => const AnalyticsTab(),
    ),
    GoRoute(
      path: '/dashboard/reports',
      builder: (context, state) => const ReportsTab(),
    ),
  ],
),
```

The `DashboardScreen` manages the `TabBar` and maps tab indices to routes:

```dart
class DashboardScreen extends StatelessWidget {
  const DashboardScreen({required this.child, super.key});

  final Widget child;

  @override
  Widget build(BuildContext context) {
    return DefaultTabController(
      length: 3,
      child: Scaffold(
        appBar: AppBar(
          title: const Text('Dashboard'),
          bottom: TabBar(
            onTap: (index) => _onTabTapped(context, index),
            tabs: const [
              Tab(text: 'Overview'),
              Tab(text: 'Analytics'),
              Tab(text: 'Reports'),
            ],
          ),
        ),
        body: child,
      ),
    );
  }

  void _onTabTapped(BuildContext context, int index) {
    switch (index) {
      case 0:
        context.go('/dashboard/overview');
        break;
      case 1:
        context.go('/dashboard/analytics');
        break;
      case 2:
        context.go('/dashboard/reports');
        break;
    }
  }
}
```

### Tabs with preserved state

For tabs that must retain state — a zoomed chart, a partially filled form — wrap
the tab routes in a `StatefulShellRoute` nested inside the parent shell. Branches
can have their own sub-routes (e.g. a metric detail under analytics):

```dart
StatefulShellRoute.indexedStack(
  builder: (context, state, navigationShell) {
    return DashboardScreen(navigationShell: navigationShell);
  },
  branches: [
    StatefulShellBranch(
      routes: [
        GoRoute(
          path: '/dashboard/overview',
          builder: (context, state) => const OverviewTab(),
        ),
      ],
    ),
    StatefulShellBranch(
      routes: [
        GoRoute(
          path: '/dashboard/analytics',
          builder: (context, state) => const AnalyticsTab(),
          routes: [
            GoRoute(
              path: ':metricId',
              builder: (context, state) => MetricDetailScreen(
                metricId: state.pathParameters['metricId']!,
              ),
            ),
          ],
        ),
      ],
    ),
    StatefulShellBranch(
      routes: [
        GoRoute(
          path: '/dashboard/reports',
          builder: (context, state) => const ReportsTab(),
        ),
      ],
    ),
  ],
),
```

A user drills into `/dashboard/analytics/conversion-rate`, switches to Reports,
switches back — the metric detail screen is still there, scroll position intact.

---

## Nesting shells inside shells

Real apps combine bottom navigation with tab bars, sidebars with detail panels,
or drawers with nested tab views. `go_router` supports this through shell
nesting.

Four rules:

1. **Each shell must own a distinct navigator.** Assign separate `GlobalKey`s;
   two shells sharing a key will conflict.
2. **The outermost shell controls persistence.** If the outer shell is a
   `StatefulShellRoute`, inner branches survive tab switches. If it is a plain
   `ShellRoute`, they rebuild.
3. **Full-screen routes sit outside all shells.** Place onboarding, login, or
   media viewers as siblings of the outermost shell and point them at
   `rootNavigatorKey`.
4. **Limit nesting depth to two.** Three or more nested shells become hard to
   debug. If you need a third level, reconsider whether the UX is too complex.

Example: a bottom nav bar where the dashboard tab itself contains a `TabBar`.

```dart
final rootNavigatorKey = GlobalKey<NavigatorState>(debugLabel: 'root');

final router = GoRouter(
  navigatorKey: rootNavigatorKey,
  initialLocation: '/home',
  routes: [
    StatefulShellRoute.indexedStack(
      builder: (context, state, navigationShell) {
        return MainScaffold(navigationShell: navigationShell);
      },
      branches: [
        // Tab 1: Home (simple screen)
        StatefulShellBranch(
          routes: [
            GoRoute(
              path: '/home',
              builder: (context, state) => const HomeScreen(),
            ),
          ],
        ),
        // Tab 2: Dashboard (contains its own TabBar)
        StatefulShellBranch(
          routes: [
            ShellRoute(
              builder: (context, state, child) {
                return DashboardScreen(child: child);
              },
              routes: [
                GoRoute(
                  path: '/dashboard/overview',
                  builder: (context, state) => const OverviewTab(),
                ),
                GoRoute(
                  path: '/dashboard/analytics',
                  builder: (context, state) => const AnalyticsTab(),
                ),
              ],
            ),
          ],
        ),
        // Tab 3: Settings (simple screen)
        StatefulShellBranch(
          routes: [
            GoRoute(
              path: '/settings',
              builder: (context, state) => const SettingsScreen(),
            ),
          ],
        ),
      ],
    ),
    // Full-screen routes that cover everything
    GoRoute(
      path: '/onboarding',
      parentNavigatorKey: rootNavigatorKey,
      builder: (context, state) => const OnboardingScreen(),
    ),
  ],
);
```

The outer `StatefulShellRoute` manages the bottom bar; the inner `ShellRoute`
manages the dashboard's `TabBar`. Each layer owns its own navigator. The user's
position in the dashboard tabs survives switching to Home and back, because the
outer shell preserves the branch state.
