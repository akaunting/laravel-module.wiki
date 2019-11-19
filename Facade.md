Get all of the modules.

```php
$all = Module::all();
```

Get all the cached modules.

```php
$cached = Module::getCached()
```

Get ordered modules. The modules will be ordered by the `priority` key in `module.json` file.

```php
$ordered = Module::getOrdered();
```

Get scanned modules.

```php
$scanned = Module::scan();
```

Get the instance of a specific module.

```php
$blog = Module::get('my-blog');
```

In case the module is not found, `Nwidart\Modules\Exeptions\ModuleNotFoundException` will be thrown.

```php
$blog = Module::findOrFail('my-blog');
```

Get scanned paths.

```php
Module::getScanPaths();
```

Get all modules as a collection instance.

```php
$collection = Module::toCollection();
```

Get modules by status. 1 for active and 0 for inactive.

```php
Module::getByStatus(1);
```

Check the specified module. If exists, it will return `true`, otherwise `false`.

```php
$has = Module::has('my-blog');
```

Get all enabled modules.

```php
$enabled = Module::allEnabled();
```

Get all disabled modules.

```php
$disabled = Module::allDisabled();
```

Get the number of all modules.

```php
$number = Module::count();
```

Get the module path.

```php
$path = Module::getPath();
```

Register the modules.

```php
Module::register();
```

Boot all available modules.

```php
Module::boot();
```

Get all enabled modules as a collection instance.

```php
$collection = Module::collections();
```

Get the module path from the specified module.

```php
$module_path = Module::getModulePath('my-blog');
```

Get the assets path from the specified module.

```php
$asset_path = Module::assetPath('my-blog');
```

Get config value from this package.

```php
Module::config('my-blog.name');
```

Get used storage path.

```php
Module::getUsedStoragePath();
```

Get the used module for the CLI session.

```php
Module::getUsedNow();
// OR
Module::getUsed();
```

Set the used module for the CLI session.

```php
Module::setUsed('my-blog');
```

Get the modules' assets path.

```php
Module::getAssetsPath();
```

Get an asset URL from a specific module.

```php
$url = Module::asset('my-blog:img/logo.img');
```

Install the specified module by the given module alias.

```php
Module::install('my-blog');
```

Update dependencies for the specified module.

```php
Module::update('my-blog');
```

Add a macro to the module repository.

```php
Module::macro('hello', function() {
    echo "I'm a macro";
});
```

Call a macro from the module repository.

```php
Module::hello();
```

Get all required modules of a module

```php
$requirements = Module::getRequirements('my-blog');
```