# Authentication, redirects, and reactive refresh

Covers: router-level redirects, route-level guards, preventing redirect loops,
and re-evaluating redirects reactively with `refreshListenable`.

## Guard routes with a router-level redirect

Authentication checks belong in a redirect, not scattered across screens.
`go_router` evaluates the `redirect` callback on every navigation event, so
every route passes through the same check and no screen needs to know whether the
user is authenticated.

```dart
final router = GoRouter(
  redirect: (context, state) {
    final isLoggedIn = AuthService.of(context).isLoggedIn;
    final isLoggingIn = state.matchedLocation == '/login';

    if (!isLoggedIn && !isLoggingIn) return '/login';
    if (isLoggedIn && isLoggingIn) return '/';

    return null; // No redirect needed.
  },
  routes: [ /* ... */ ],
);
```

Two guidelines:

1. **Return `null` to allow navigation.** Any non-null return triggers a
   redirect to that path.
2. **Guard against redirect loops.** Always check whether the user is already
   heading to the redirect target. Without the `isLoggingIn` check above, an
   unauthenticated user triggers an infinite loop: `/login` redirects to
   `/login` redirects to `/login`.

## Route-level guards

For a guard that applies to one route (e.g. an admin-only section), put a
`redirect` on the individual `GoRoute`:

```dart
GoRoute(
  path: '/admin',
  redirect: (context, state) {
    final isAdmin = AuthService.of(context).isAdmin;
    if (!isAdmin) return '/';
    return null;
  },
  builder: (context, state) => const AdminScreen(),
),
```

Route-level redirects run after the top-level redirect and only for the matched
route and its subtree, which keeps narrow rules close to the route they protect.

## Refresh routes reactively

Authentication state, locale, or theme can change while the app runs. When they
do, `go_router` must re-evaluate its redirects. Pass a `Listenable` to
`refreshListenable`:

```dart
final authNotifier = AuthNotifier(); // extends ChangeNotifier

final router = GoRouter(
  refreshListenable: authNotifier,
  redirect: (context, state) {
    if (!authNotifier.isLoggedIn) return '/login';
    return null;
  },
  routes: [ /* ... */ ],
);
```

When `authNotifier` calls `notifyListeners()`, the router re-runs its `redirect`
callback. A user whose session expires is sent to `/login` automatically — no
manual check required.

Combine multiple listenables when several sources can trigger a re-evaluation:

```dart
final refreshNotifier = Listenable.merge([
  authNotifier,
  localeNotifier,
  onboardingNotifier,
]);

final router = GoRouter(
  refreshListenable: refreshNotifier,
  redirect: (context, state) {
    if (!authNotifier.isLoggedIn) return '/login';
    if (!onboardingNotifier.isComplete) return '/onboarding';
    return null;
  },
  routes: [ /* ... */ ],
);
```

Order matters in a redirect with multiple conditions: evaluate the highest-
priority gate first (auth before onboarding before feature flags), and remember
each non-null return short-circuits the rest.
