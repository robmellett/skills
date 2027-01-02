# Code structure

Optimize code for logical interpretation, not just appearance. Reduce nesting, simplify conditions, and eliminate redundant paths so a method reads top-to-bottom as a sequence of clear steps.

## Avoid `else`

Rewrite `if`/`else` as early returns so paths stay linear instead of nested. Invert the condition and `return` early.

```php
// ❌
if ($conditionA) {
    if ($conditionB) { /* A and B */ }
    else { /* A passed, B failed */ }
} else { /* A failed */ }

// ✅
if (! $conditionA) {
    return;
}

if (! $conditionB) {
    return;
}

// A and B passed
```

## Group boolean return values

When a function returns booleans across multiple paths, order all `false` returns first and `true` last (reverse conditions as needed) so the false/true boundary is visible at a glance.

```php
if ($this->someCondition()) {
    return false;
}

if ($user->hasSubscription()) {
    return false;
}

if (! $this->anotherCondition()) { // reversed to keep false grouped
    return false;
}

return true;
```

## Order functions logically

Order methods by call order (a caller appears before the methods it calls) or, for objects with a lifecycle, by that lifecycle.

```php
public function create();
public function update();
public function delete();
```

## Refactor complex conditionals

Split combined/negated `&&`/`||` conditions into separate early-return `if`s. Extract a hard-to-read comparison into a named boolean method.

```php
// ❌ combined and negated — hard to parse
return ! ($this->shipping_country === 'GB' && $this->status === 'Valid');

// ✅ one guard per condition
if ($this->shipping_country !== 'GB') {
    return true;
}

if ($this->status !== 'Valid') {
    return true;
}

return false;
```

`!` applies before `===`: `! $country === 'GB'` means `(! $country) === 'GB'`, which is always `false`. Write `$country !== 'GB'`. If you find this in existing code, fixing it changes behavior, so say so instead of treating it as a refactor.

Keep the result the same for every combination of inputs. It is easy to invert a branch by accident; check all of them, ideally with a test.

```php
// ❌  if (! in_array($this->item->address->country, $europeanCountries, true)) { ... }
// ✅
if ($this->isItemCountryOutsideOfEurope()) { ... }
```

For deeply nested `if` blocks: extract to a function with early returns, one guard per condition. Keep a high-level feature test suite to confirm the paths survive the refactor.

## Put variables close to where they are used

Declare a variable immediately before its use and group related lines together — easier to refactor and produces cleaner diffs.

```php
$owners = $this->getOwners();
$this->process($owners);

$admins = $this->getAdmins();
$this->process($admins);
```

## Make boolean parameters readable

Bare boolean arguments hide intent at the call site. Use PHP 8 named arguments, or better, expose dedicated methods.

```php
$this->getPrice(true);                    // ❌ unclear
$this->getPrice(includingTaxes: true);    // ✅ named arg
$this->getPriceIncludingTax();            // ✅ better: dedicated method
```

## Use `ensure` and `guard` methods

Extract precondition/preparation checks out of a function into a helper so the core logic stands alone. Prefix with `ensure` (may fix the problem) or `guard` (throws when something is wrong) by convention.

```php
public function writeToDisk(Disk $disk, string $path, string $content): void
{
    $this->ensureWritable($disk, $path);

    $disk->write($path, $content);
}
```

Flatten a guard by inverting its check and returning early rather than wrapping the body in an `if`.

```php
if (in_array($mimeType, $allowedMimeTypes, true)) {
    return;
}

throw MimeTypeNotAllowed::make($mimeType, $allowedMimeTypes);
```

Check the data you are about to use. To guard content before writing it, inspect the content, not whatever file is already at the path: `new finfo(FILEINFO_MIME_TYPE)->buffer($content)` (without the extra parentheses from PHP 8.4).

## Use custom exceptions

Replace generic `Exception` with a named custom exception class, and build the message in a static `make()` factory to keep the throwing method clean. Named classes can be caught higher up for friendly handling.

```php
class MimeTypeNotAllowed extends Exception
{
    /** @param list<string> $allowedMimeTypes */
    public static function make(string $mimeType, array $allowedMimeTypes): self
    {
        $allowed = implode(', ', $allowedMimeTypes);

        return new self("Files of type `{$mimeType}` are not allowed. Use one of: {$allowed}.");
    }
}
```

## Consider single-use traits

Extract a cohesive group of methods (often the ones already separated by a comment banner) from a large class into a trait, even if only one class uses it — the host class becomes smaller and scannable. Add `@mixin` so IDEs resolve `$this` to the host class.

```php
class User
{
    use HasSubscription;
}

/** @mixin User */
trait HasSubscription
{
    public function hasSubscription(): bool { /* ... */ }
    public function subscribe(): self { /* ... */ }
}
```

## Assign a variable in a small check

When a call's result is needed both in the condition and afterward, assign inside the `if`. Use sparingly — in large function bodies it obscures where the variable is introduced. Don't use it where `0`, `''` or `[]` is a valid result, because those count as missing too.

```php
if (! $invoice = $this->getInvoice()) {
    return;
}

$this->mailInvoice($invoice);
```
