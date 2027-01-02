# Laravel

Use Laravel's built-in features deliberately to improve readability — prefer the framework's expressive path over generic or string-based ones. (For correctness, performance, and security patterns, use the `laravel-best-practices` skill; this file is about clarity.)

## Split routes across multiple files

When one routes file grows unwieldy, group related routes (e.g. webhooks) into separate files and register them in `bootstrap/app.php`. `RouteServiceProvider` is gone from new apps since Laravel 11; in an app that still has one, register them there.

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
    then: function (): void {
        Route::middleware('api') // the web group's CSRF protection rejects webhooks
            ->prefix('webhooks')
            ->name('webhooks.')
            ->group(base_path('routes/webhooks.php'));
    },
)
```

## Put each chained call on its own line

In a large method chain, place every `->method()` on its own line so adding or removing a call edits only whole new lines instead of splicing an existing one.

```php
// ❌ collect($items)->filter(fn () => ...)->map(fn () => ...)->each(fn () => ...);

// ✅
collect($items)
    ->filter(fn () => /* ... */)
    ->map(fn () => /* ... */)
    ->each(fn () => /* ... */);
```

## Use custom Eloquent collections

Move reusable collection logic into a named method on a `Collection` subclass, then attach it to the model with `#[CollectedBy]`. Turns opaque closures into intent-revealing calls. Older code may override `newCollection()` instead, which still works.

```php
/** @extends Collection<int, BlogPost> */
class BlogPostCollection extends Collection
{
    public function areAllPublished(): bool
    {
        return $this->every(fn (BlogPost $post) => $post->isPublished());
    }
}

#[CollectedBy(BlogPostCollection::class)] // Illuminate\Database\Eloquent\Attributes
class BlogPost extends Model
{
    // ...
}

// $blogPosts->areAllPublished()  instead of an inline every(...) closure
```

This is for models that are already loaded. If you only need the answer, query for it.

## Avoid strings where possible

Use FQCN class references instead of string identifiers so refactoring and IDE tooling work and columns are inferred.

```php
// Routes
Route::get('/', [VideoController::class, 'get']); // refactorable
Route::get('/', VideoController::class);           // best: invokes __invoke

// Relationships
return $this->belongsTo(Client::class);            // this table has client_id; not 'App\Client'

// Migrations
$table->foreignIdFor(Product::class)->constrained(); // not unsignedBigInteger('product_id')
```

Before you drop explicit column names, check that the defaults match them. `hasOne(Client::class, 'id', 'client_id')` is really a `belongsTo`; shortening it to `hasOne(Client::class)` changes the columns it uses.

## Prefer Laravel's more descriptive methods

When Laravel offers a dedicated expressive method for a task, use it over a generic method with a magic argument.

```php
$response->assertOk();            // not assertStatus(200)
$response->assertCreated();       // 201
$response->assertNotFound();      // 404
$response->assertUnauthorized();  // 401
$response->assertForbidden();     // 403
$response->assertUnprocessable(); // 422

$user = User::firstOrNew(['email' => request('email')]); // not where()->first() + null check
```

```blade
@auth
    {{-- authenticated --}}
@endauth
{{-- not @if(auth()->user()) --}}
```

## Leverage form requests

Move validation (`rules()`), authorization (`authorize()`), and request-data helpers out of the controller into a `FormRequest`; type-hint it so Laravel auto-validates and authorizes. Keeps the controller focused on its one job.

```php
class UpdateInvoiceRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()?->can('update', $this->route('invoice')) ?? false;
    }

    /** @return array<string, list<string>> */
    public function rules(): array
    {
        return [
            'title' => ['required', 'string'],
            'amount' => ['integer'],
            'vat_id' => ['required', 'string'],
        ];
    }

    public function hasUnverifiedVatId(): bool
    {
        return VerifiedVatId::where('vat_id', $this->validated('vat_id'))->doesntExist();
    }
}

class UpdateInvoiceController extends Controller
{
    public function __invoke(UpdateInvoiceRequest $request, Invoice $invoice): RedirectResponse
    {
        $invoice->update($request->validated());

        if ($request->hasUnverifiedVatId()) {
            VerifyVatId::dispatch($invoice->vat_id);
        }

        return back();
    }
}
```

- Helpers that read an optional field must allow for `null`. `validated('vat_id')` is `null` when the field wasn't sent.
- Dispatch with `Job::dispatch()`. The base controller in new apps has no `$this->dispatch()`.

## Use macros to clean up code

Extend a Laravel class (`Collection`, `Str`, Eloquent builder, etc.) with a `macro` to add a method that doesn't exist yet. Check Laravel's own methods first: a chain that needs to handle an empty collection already has `whenEmpty()`.

```php
$game->players
    ->whenEmpty(fn () => throw new GameHasNoPlayers)
    ->each(fn (Player $player) => $player->invite());
```

Register macros in a service provider's `boot()` (usually `AppServiceProvider`). Keep them few and in one place, because readers won't find them in the class or in Laravel's docs.

```php
Str::macro('invoiceNumber', fn (int $id): string => 'INV-'.Str::padLeft((string) $id, 6, '0'));

Str::invoiceNumber(42); // INV-000042
```

## Build queries conditionally with `when()`

Replace manual `if` mutation of a query builder with `when()`; the callback runs only when the first argument is truthy, keeping the chain unbroken. `0`, `'0'` and `''` skip the callback, so compare explicitly (`$rating !== null`) when one of those is a valid filter.

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::query()
    ->when($latestFirst, fn (Builder $query) => $query->latest())
    ->get();
```

## Embrace factories (states + relationships)

Define named factory `state` methods to hide how a model state is built, and use `has()` for related models. Tests then read as intent, not setup.

```php
// UserFactory
public function withCancelledSubscription(): static
{
    return $this->state(['subscription_cancelled_at' => now()]);
}

// test
$user = User::factory()
    ->withCancelledSubscription()
    ->has(Invoice::factory())
    ->create();
```

## Use the `old()` helper short form

Pass the Eloquent model itself as the default; `old()` infers the property from the field name — no `->name` needed (Laravel 9.8+).

```blade
<input name="name" value="{{ old('name', $user) }}"> {{-- not old('name', $user->name) --}}
```

## Avoid `optional()` on modern PHP

On PHP 8.0+, replace the `optional()` helper with the null-safe operator `?->`.

```php
$user?->delete(); // not optional($user)->delete()
```
