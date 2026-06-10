# Route setup, navigation, transitions, and type-safe routes

Covers: declarative route configuration, the three navigation methods, custom
transition animations, and code-generated type-safe routes.

## Configure routes declaratively

Define the route tree as a single readable structure. Each `GoRoute` maps a URL
path to a widget builder. Nest child routes to mirror the UI hierarchy.

```dart
final router = GoRouter(
  initialLocation: '/',
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => const HomeScreen(),
      routes: [
        GoRoute(
          path: 'products',
          builder: (context, state) => const ProductsScreen(),
          routes: [
            GoRoute(
              path: ':id',
              builder: (context, state) {
                final id = state.pathParameters['id']!;
                return ProductDetailScreen(productId: id);
              },
            ),
          ],
        ),
      ],
    ),
  ],
);
```

Three rules keep the tree maintainable:

1. **Nest routes to reflect hierarchy.** A product detail screen lives under
   `/products/:id`, not as a top-level route. The URL mirrors the UI.
2. **Keep builders thin.** Read parameters and pass them; extract widget
   construction into the screen itself.
3. **Define the tree in one file.** A single `router.dart` acts as a map of the
   entire app.

Note: child `path` segments are relative and must not start with `/` (e.g.
`'products'`, `':id'`). Only top-level routes use a leading slash.

## Navigate with go, push, and pushReplacement

```dart
// Replaces the entire navigation stack. Use for top-level navigation.
context.go('/products');

// Pushes onto the stack. Use when the user should be able to pop back.
context.push('/products/42');

// Replaces the current screen without adding to the stack.
context.pushReplacement('/login');
```

- **`go`** — declarative. Rebuilds the stack to match the target path.
  Navigating to `/products/42` produces `[Home, Products, ProductDetail]`; every
  ancestor route appears automatically. Use for top-level navigation and tab
  switches.
- **`push`** — imperative. Adds a single screen on top of the current stack.
  Suits flows where the user must return to the exact screen they came from
  (opening a modal, a detail view from a search result). Can return a value via
  `pop` (see `passing-data.md`).
- **`pushReplacement`** — one-off transitions. A login screen that transitions to
  home should replace, not push, so the user cannot navigate back to the form.

## Custom transition animations

`go_router` uses platform-default transitions. To customize, use `pageBuilder`
instead of `builder` and return a `CustomTransitionPage`:

```dart
GoRoute(
  path: '/details/:id',
  pageBuilder: (context, state) {
    return CustomTransitionPage(
      key: state.pageKey,
      child: DetailScreen(id: state.pathParameters['id']!),
      transitionsBuilder: (context, animation, secondaryAnimation, child) {
        return FadeTransition(opacity: animation, child: child);
      },
    );
  },
),
```

Three guidelines:

1. **Always pass `state.pageKey` as the page key.** This lets `go_router`
   distinguish between pages and trigger the correct animation. Omitting it
   leaves stale pages lingering in the navigator.
2. **Match transitions to the navigation pattern.** Forward navigation (push)
   suits slide-in; lateral navigation (tab switch) suits fade or none; modal
   presentation suits slide-up.
3. **Disable transitions for tab switches.** Within a bottom bar or tab bar,
   instant swaps feel correct; animating between tabs feels sluggish. Use
   `NoTransitionPage`:

```dart
pageBuilder: (context, state) {
  return const NoTransitionPage(child: FeedScreen());
},
```

## Type-safe routes (go_router_builder)

String-based paths are prone to typos and refactoring hazards. For larger apps,
prefer code-generated, type-safe routes via `go_router_builder`. Add it (and
`build_runner`) as dev dependencies with `flutter pub add dev:build_runner
dev:go_router_builder` — do not hardcode versions.

Define routes as classes annotated with `@TypedGoRoute` and add a `part`
directive for the generated file:

```dart
part 'routes.g.dart';

@TypedGoRoute<HomeRoute>(
  path: '/',
  routes: [
    TypedGoRoute<ProductsRoute>(
      path: 'products',
      routes: [
        TypedGoRoute<ProductDetailRoute>(path: ':id'),
      ],
    ),
  ],
)
class HomeRoute extends GoRouteData {
  const HomeRoute();

  @override
  Widget build(BuildContext context, GoRouterState state) {
    return const HomeScreen();
  }
}

class ProductsRoute extends GoRouteData {
  const ProductsRoute();

  @override
  Widget build(BuildContext context, GoRouterState state) {
    return const ProductsScreen();
  }
}

class ProductDetailRoute extends GoRouteData {
  const ProductDetailRoute({required this.id});

  final String id;

  @override
  Widget build(BuildContext context, GoRouterState state) {
    return ProductDetailScreen(productId: id);
  }
}
```

Generate the routing code:

```bash
dart run build_runner build --delete-conflicting-outputs
```

Navigate with type-checked constructors instead of raw strings:

```dart
// Type-safe — the compiler catches errors.
const ProductDetailRoute(id: '42').go(context);

// String-based — typos compile fine and fail at runtime.
context.go('/products/42');
```

Path parameters become constructor arguments. Rename a parameter and the
compiler flags every call site, eliminating an entire category of bugs.

Version note: `go_router_builder` 4.x changed how navigator keys are handled for
typed shell routes (they are no longer set via the annotation). When wiring
type-safe shells, check the current `go_router_builder` README on pub.dev for the
exact `$navigatorKey` / shell-data pattern for the installed version rather than
relying on older tutorials.
