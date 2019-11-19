Your module may require event listeners. You can create these classes manually, or with the following helpers:

``` bash
php artisan module:make-listener NotifyAdminOfNewLogin blog
```

Once those are created you need to register them in Laravel. This can be done in 2 ways:

### Main Service Provider

You can register the event using the Laravel method called `listen` that is available in the `Main` service provider class.

```php
$this->app['events']->listen(Illuminate\Auth\Events\Login::class, NotifyAdminOfNewLogin::class);
```

### Event Service Provider

Create a new class called `Event` in the `Modules/Blog/Providers` folder that extends the `EventServiceProvider` of Laravel. This class will look like this:

```php
<?php

namespace Modules\Blog\Providers;

use Illuminate\Foundation\Support\Providers\EventServiceProvider as ServiceProvider;
use Modules\Blog\Listeners\NotifyAdminOfNewLogin;

class Event extends ServiceProvider
{
    protected $listen = [
        Illuminate\Auth\Events\Login::class => [
            NotifyAdminOfNewLogin::class,
        ],
    ];
}
```

The last thing to do is to add it to the module.json file:

```json
    ...
    "providers": [
        "Modules\\Blog\\Providers\\Main",
        "Modules\\Blog\\Providers\\Event"
    ],
    ...
```