# Modern PHP

Prefer modern PHP language features (8.0+) — strict checks, null-coalescing, the null-safe operator, `match`, named arguments, array functions — to write more concise code with less mental overhead than the verbose branching they replace.

## Prefer strict checking

Use `===`/`!==`, never `==`/`!=`. Loose comparison juggles types (`"1337" == 1337` is `true`; any truthy value passes `== true`), causing subtle bugs. Strict comparison restricts code to its intended type. Pass `true` as the third argument of `in_array()` and `array_search()` for the same reason.

```php
if ($variable === true) { // certain it's boolean true, not just truthy
```

## Check substrings with `str_contains`

Use `str_contains()` (PHP 8.0), not `strpos(...) !== false` — the latter's name and `false`-vs-`0` return are non-obvious.

```php
if (str_contains($sentence, $word)) { // was: strpos($sentence, $word) !== false
```

## Null-safe operator

Use `?->` instead of a null guard before a method or property call.

```php
$user?->save(); // was: if (! is_null($user)) { $user->save(); }
```

## Named arguments to skip optional params

Pass args by name to omit intervening optional args, removing the noise of placeholder values. Renaming a parameter then breaks its callers, and [Laravel doesn't promise to keep its parameter names](https://laravel.com/docs/13.x/releases#named-arguments), so be careful with framework methods.

```php
$request = Request::create(uri: '/my-url', method: 'POST', content: 'my content');
// was: Request::create('/my-url', 'POST', [], [], [], [], 'my content');
```

## Null coalescing operator

Use `??` to supply a fallback when the left side is `null` or unset. Chain it for multiple fallbacks (each on its own line). It also safely reaches nested array keys without checking each level. It also hides a misspelled variable, key or property, so don't add it where a value must exist.

```php
$publishDate = $blogPost->publish_date ?? Date::now();

return $page->title
    ?? $page->category->title
    ?? 'Missing page title';

$result = $data['deeply']['nested']['array']['value'] ?? 'default';
```

## Null coalescing assignment operator

Use `??=` to assign a default only when the variable is currently `null`/unset.

```php
$object ??= new MyClass(); // was: $object = $object ?? new MyClass();
```

Mark nullable parameters with `?`. Leaving it out is deprecated since PHP 8.4. If `null` only means "use the default", put the default in the signature instead.

```php
function report(?Logger $logger = null) {}        // not: Logger $logger = null
function report(Logger $logger = new NullLogger) {} // never null
```

## Null coalesce in array iteration

Use `?? []` to iterate optional array keys without nested `isset()` checks.

```php
foreach ($myArray[$key] ?? [] as $items) {
    foreach ($items[$anotherKey] ?? [] as $deeperItems) {
        // ...
    }
}
```

## Array destructuring

Destructure array elements directly in `foreach` (works for associative and numeric keys) instead of manual assignments.

```php
foreach ($products as ['id' => $id, 'name' => $name]) { /* ... */ }
foreach ($products as [$id, $name, $price]) { /* ... */ }
```

Spread an associative array into a function with `...` when its keys match the parameter names. An extra key throws an `Error`, so only do this with arrays you control.

```php
foreach ($products as $productProperties) {
    processProduct(...$productProperties); // keys id/name/price map to $id/$name/$price
}
```

## Use `array_map` to transform

Use `array_map` instead of a `foreach` that builds a result array — it drops the temp variable and guarantees output count equals input count. Prefer a short arrow closure `fn()`; a string function name or first-class callable (PHP 8.1) works when no wrapping is needed.

```php
$upperCasedNames = array_map(fn (string $name) => strtoupper($name), $names);
$upperCasedNames = array_map('strtoupper', $names);      // string name
$upperCasedNames = array_map(strtoupper(...), $names);   // first-class callable (8.1)
```

## Use `array_filter` to exclude

Use `array_filter` instead of a `foreach` with an `if` to drop items — the result has equal-or-fewer items. Callable returns truthy to keep the item; omit the callable to strip all falsy values, including `0` and `'0'`. It keeps the original keys, so a `foreach` that appended to a list isn't equivalent unless you wrap the result in `array_values()`.

```php
$names = array_filter($namesAndEmptyValues, fn (string $name) => $name !== '');
$names = array_values($names); // keys 0, 1, 2 again
```

## Search arrays with the dedicated function

Use these instead of a `foreach` with a `break`, or `array_filter` plus `reset()`.

```php
array_find($users, fn (User $user) => $user->isAdmin()); // first match or null (8.4)
array_any($users, $callback);                            // bool (8.4)
array_all($users, $callback);                            // bool (8.4)
array_first($users);                                     // first item or null (8.5)
array_last($users);                                      // last item or null (8.5)
```

## Chain functions with the pipe operator

From PHP 8.5, `|>` replaces nested calls and temporary variables with steps in reading order. In PHP 8.6, a `?` leaves one argument open and turns the call into a closure. On 8.5, use an arrow function in parentheses for that step.

```php
$slug = $title
    |> trim(...)
    |> strtolower(...)
    |> str_replace(' ', '-', ?); // 8.5: |> (fn (string $text) => str_replace(' ', '-', $text))
```

## Replace repeated `if` blocks with `match`

Collapse repeated equality `if`/return chains into a `match` expression (one line per path; group cases with commas; `default` for the fallback). `match` compares with `===` and throws `UnhandledMatchError` when nothing fits. For a fixed set of values, match on an enum and leave out `default`: PHPStan then reports any case you forget.

```php
return match ($status) {
    'ok' => 'bg-green-100',
    'failed', 'crashed' => 'bg-red-100',
    default => 'bg-white',
};
```

## The value of `void`

Add `: void` to functions that return nothing. It documents that no value should be returned or captured, resolving ambiguity for callers.

```php
function setName(User $user, string $name): void
{
    $user->name = $name;
}

setName($user, 'John Doe'); // no return value to capture
```

## Formatting numbers

Use `_` digit separators in numeric literals (the compiler ignores them). Express derived constants as math with the unit in the variable name rather than a magic number. For currency, store cents and use `_` as a decimal separator. Use scientific notation (`E`) for scientific magnitudes.

```php
$largeNumber = 45_697_512;
$timeoutInSeconds = 60 * 60 * 24;   // clearer than 86_400
$dollarPriceInCents = 5_30;         // $5.30
$avogadrosNumber = 6.022E23;
```
