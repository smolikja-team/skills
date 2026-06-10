# Passing data between routes

`go_router` provides three mechanisms. Pick by answering: does the value
*identify* the resource, *modify* the view, or carry *in-memory* data?

| Question | Path param | Query param | `extra` |
|---|---|---|---|
| Does it identify *which* resource the screen shows? | ✅ | | |
| Should the URL work as a deep link / bookmark? | ✅ | ✅ | |
| Is it optional — the screen works without it? | | ✅ | |
| Is it a filter, sort, or pagination value? | | ✅ | |
| Is it an in-memory object with no URL representation? | | | ✅ |
| Does it exist only during a single navigation flow? | | | ✅ |
| Must it survive a browser refresh? | ✅ | ✅ | |

## Path parameters

Use when the value **identifies the resource** and must survive deep links,
refreshes, and URL sharing.

```dart
GoRoute(
  path: '/orders/:orderId',
  builder: (context, state) {
    final orderId = state.pathParameters['orderId']!;
    return OrderDetailScreen(orderId: orderId);
  },
),

// From a notification handler:
context.go('/orders/98712');
```

The same URL works when a support agent pastes it into chat, when a user
bookmarks it on web, or when the browser reloads — even if the app was killed in
the background. The URL alone carries enough to reconstruct the screen.

Another example — a profile opened by tapping a username anywhere (comment, like,
mention):

```dart
GoRoute(
  path: '/users/:username',
  builder: (context, state) {
    final username = state.pathParameters['username']!;
    return ProfileScreen(username: username);
  },
),

context.go('/users/dash_flutter');
```

`/users/dash_flutter` is shareable, indexable on Flutter web, and works as a deep
link from email or SMS.

## Query parameters

Use when the value **modifies how a screen behaves but is optional** — the screen
renders without it, and sharing the URL preserves the customization (filters,
sort, pagination).

```dart
GoRoute(
  path: '/products',
  builder: (context, state) {
    final category = state.uri.queryParameters['category'];
    final sort = state.uri.queryParameters['sort'] ?? 'relevance';
    final minPrice = state.uri.queryParameters['min'];
    return ProductListScreen(
      category: category,
      sort: sort,
      minPrice: minPrice != null ? double.tryParse(minPrice) : null,
    );
  },
),

// With filters applied:
context.go('/products?category=shoes&sort=price_asc&min=50');

// Without filters — still works:
context.go('/products');
```

Removing every query parameter still loads the screen (all products, default
sort). That optionality is what distinguishes query params from path params.

Pagination example:

```dart
GoRoute(
  path: '/search',
  builder: (context, state) {
    final query = state.uri.queryParameters['q'] ?? '';
    final page = int.tryParse(state.uri.queryParameters['page'] ?? '') ?? 1;
    return SearchScreen(query: query, page: page);
  },
),

context.go('/search?q=go_router+deep+linking&page=3');
```

## extra

Use when you need to pass **data that cannot serialize to a URL** — an in-memory
object, a file handle, raw bytes, or a complex model that already exists in the
widget tree.

Multi-step form wizard (pass a validated object forward):

```dart
GoRoute(
  path: '/checkout/confirm',
  builder: (context, state) {
    final address = state.extra! as ShippingAddress;
    return ConfirmationScreen(address: address);
  },
),

// After the user fills the address form:
context.push('/checkout/confirm', extra: validatedAddress);
```

This works because the user reached the screen through in-app navigation — they
did not type the URL, will not share the link, and the data's lifetime matches
the flow.

Local photo editing (raw bytes have no URL representation):

```dart
GoRoute(
  path: '/editor',
  builder: (context, state) {
    final imageBytes = state.extra! as Uint8List;
    return PhotoEditorScreen(imageBytes: imageBytes);
  },
),

final bytes = await picker.pickImage();
if (bytes != null) {
  context.push('/editor', extra: bytes);
}
```

Returning a selection (push and await a popped value):

```dart
// In the address picker, when the user taps an address:
context.pop(selectedAddress);

// In the checkout screen, capturing the result:
final address = await context.push<Address>('/addresses/pick');
if (address != null) {
  setState(() => _selectedAddress = address);
}
```

**Treat `extra` as a last resort.** Data passed via `extra` does not survive
browser refreshes, deep links, or URL sharing — it vanishes when the user copies
the URL or hits F5. If you rely on `extra`, provide a fallback: fetch the data
from a repository when `extra` is null, keyed off whatever path/query data is
available.
