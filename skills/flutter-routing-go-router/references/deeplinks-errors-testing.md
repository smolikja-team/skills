# Deep linking, error handling, and testing

Covers: deep link setup and testing per platform, graceful error fallbacks, and
unit/widget tests for routing logic.

## Deep linking

`go_router` handles deep links by default. Any URL that matches a defined route
resolves automatically — on web, via Android App Links, or via iOS Universal
Links.

For platform-specific setup, configure `AndroidManifest.xml` and the
`apple-app-site-association` file to route your domain's URLs to the app. Once
the OS delivers the URL, `go_router` parses it and navigates to the matching
route.

Test deep links during development:

```bash
# Android
adb shell am start -a android.intent.action.VIEW -d "https://example.com/products/42"

# iOS (simulator)
xcrun simctl openurl booted "https://example.com/products/42"
```

Two practices for robust deep linking:

1. **Validate parameters in builders.** A deep link may carry an invalid ID.
   Handle missing or malformed data gracefully — show an error screen rather than
   crashing.
2. **Match route structure to URL structure.** Deep links work because URLs map
   directly to routes. Break that mapping and deep links break with it.

## Handle errors gracefully

When a user navigates to a route that does not exist — a stale deep link, a
mistyped URL, a broken in-app link — show a helpful error screen instead of a
blank page or an unhandled exception:

```dart
final router = GoRouter(
  errorBuilder: (context, state) {
    return ErrorScreen(error: state.error);
  },
  routes: [ /* ... */ ],
);
```

The error screen should offer a clear path back: a button to the home screen, a
search bar, or a relevant suggestion.

Note: `go_router` also exposes `onException` and `errorPageBuilder` as
alternatives to `errorBuilder`. Use `errorPageBuilder` when you need a custom
transition for the error page, or `onException` when you want to handle the
failure imperatively (e.g. redirect somewhere) rather than render a screen.
Provide exactly one of the three.

## Test your routes

Routing logic deserves tests. A broken redirect or a miswired navigator key
surfaces only at runtime — often in production. Exercise the router directly.

### Test redirects

```dart
test('redirects unauthenticated users to login', () {
  final authNotifier = AuthNotifier()..setLoggedIn(false);

  final router = GoRouter(
    refreshListenable: authNotifier,
    redirect: (context, state) {
      if (!authNotifier.isLoggedIn) return '/login';
      return null;
    },
    routes: [
      GoRoute(path: '/', builder: (_, __) => const HomeScreen()),
      GoRoute(path: '/login', builder: (_, __) => const LoginScreen()),
    ],
  );

  router.go('/');
  expect(router.state.matchedLocation, '/login');
});
```

### Test parameter extraction

```dart
test('extracts product ID from path', () {
  String? capturedId;

  final router = GoRouter(
    routes: [
      GoRoute(
        path: '/products/:id',
        builder: (context, state) {
          capturedId = state.pathParameters['id'];
          return const Placeholder();
        },
      ),
    ],
  );

  router.go('/products/42');
  expect(capturedId, '42');
});
```

### Test shell navigation

Verify that tapping a tab navigates to the correct location and the shell
persists:

```dart
testWidgets('bottom nav switches tabs', (tester) async {
  await tester.pumpWidget(MaterialApp.router(routerConfig: router));
  await tester.pumpAndSettle();

  // Verify initial tab
  expect(find.byType(FeedScreen), findsOneWidget);

  // Tap search tab
  await tester.tap(find.text('Search'));
  await tester.pumpAndSettle();

  expect(find.byType(SearchScreen), findsOneWidget);

  // Bottom nav still visible
  expect(find.byType(NavigationBar), findsOneWidget);
});
```

Aim to cover, at minimum: each redirect branch (logged-in vs out, role guards),
parameter extraction for every parameterized route, and tab switching for each
shell.
