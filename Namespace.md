When you create a new module, it also registers new namespace based on your alias. You can use that namespace to call translation, view, and config. Check out the following examples:

### Translation

```php
trans('my-blog::group.name');
```

### View

```php
view('my-blog::index')

view('my-blog::partials.sidebar')
```

### Config

```php
config('my-blog.name')
```