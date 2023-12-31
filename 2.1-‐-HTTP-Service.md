# Orkestra HTTP Router

An HTTP Router is the core of any web application. It is responsible for receiving the request and sending the response to the client.
This document provides an example of how to use the Orkestra framework Router.
The Orkestra Router is a wrapper around the [League Route](https://route.thephpleague.com/) package. It provides a simple way to register routes and dispatch them with some additional features.

## Installation

To use the Router in your Orkestra project, you just need set your App configuration and add the provider HttpProvider to your Application:

```php
$configuration = new Configuration([
  'routes' => __DIR__ . '/config/routes.php',
]);

$app = new Orkestra\App($configuration);

$app->provider(Orkestra\Providers\HttpProvider::class);
```

Now you just need to set your routes in the configuration file:

```php
# config/routes.php

use Orkestra\Services\Http\interfaces\RouterInterface;

return function (RouterInterface $router): void {
    // Register your routes here
};
```

We recommend that you separate your routes in different files so that you can organize them better. You can do this by creating new files as the routes.php above and calling them in the main routes.php file passing the Router as a parameter:

```php
# config/routes.php

use Orkestra\Services\Http\interfaces\RouterInterface;

return function (RouterInterface $router): void {
	(require __DIR__ . '/api.php')($router);
	(require __DIR__ . '/web.php')($router);
};
```

```php
# config/api.php

use Orkestra\Services\Http\interfaces\RouterInterface;

return function (RouterInterface $router): void {
	$router->get('/api', function () {
		return 'Hello World';
	});
};
```

```php
# config/web.php

use Orkestra\Services\Http\interfaces\RouterInterface;

return function (RouterInterface $router): void {
	$router->get('/', function () {
		return 'Hello World';
	});
};
```

## Usage

The Router provides a simple way to register routes. You can register routes using the `get`, `post`, `put`, `patch`, `delete`, `head` and `options` methods. All these methods receive the same parameters:

- `$path`: The path of the route
- `$handler`: The handler of the route. It can be a callable or a string with the controller class and optionally the method separated by `::`. If no method is provided, the `__invoke` method will be used.

```php
# config/routes.php

use Orkestra\Services\Http\interfaces\RouterInterface;

return function (RouterInterface $router): void {
    $router->get('/', function () {
		return 'Hello World';
	});

	$router->get('/', App\Controllers\MyController::class);

	$router->get('/', App\Controllers\MyController::class . '::index');
};
```

```php
# config/routes.php

use Orkestra\Services\Http\interfaces\RouterInterface;

return function (RouterInterface $router): void {
	$router->get('/', App\Controllers\MyController::class . '::get');
	$router->post('/', App\Controllers\MyController::class . '::post');
	$router->put('/', App\Controllers\MyController::class . '::put');
	$router->patch('/', App\Controllers\MyController::class . '::patch');
	$router->delete('/', App\Controllers\MyController::class . '::delete');
	$router->head('/', App\Controllers\MyController::class . '::head');
	$router->options('/', App\Controllers\MyController::class . '::options');
};
```

### Route Parameters

You can define route parameters by using the `{parameter}` syntax. You can also define a type for the parameter by using the `{parameter:type}` syntax. The Router provides some default types:

- `number`: Matches any number
- `word`: Matches any word
- `alphanum_dash`: Matches any alphanumeric character, dash or underscore
- `slug`: Matches any alphanumeric character, dash, underscore or dot
- `uuid`: Matches any UUID
- Regex`: Matches any string that matches the given regular expression such as {id:[0-9]+}.

```php
# config/routes.php

use Orkestra\Services\Http\interfaces\RouterInterface;

return function (RouterInterface $router): void {
	$router->get('/user/{id}', function ($id) {
		return 'User ID: ' . $id;
	});

	$router->get('/user/{id:string}', function ($id) {
		return 'User ID: ' . $id;
	});
};
```

## Route Groups

You can group routes by using the `group` method. This method receives the same parameters as the `get`, `post`, `put`, `patch`, `delete`, `head` and `options` methods. The difference is that the `$handler` parameter should be a callable that receives a RouterGroupInterface as a parameter. This interface provides the same methods as the RouterInterface, except for the `group` method itself.

```php
# config/routes.php

use Orkestra\Services\Http\interfaces\RouterInterface;
use Orkestra\Services\Http\interfaces\RouterGroupInterface;

return function (RouterInterface $router): void {
	$router->group('/api', function (RouterGroupInterface $router) {
		$router->get('/', function () {
			return 'Hello World';
		});
	});
};
```

## Optional methods

### Names

You can name your routes by using the `setName` method. This method receives the name of the route as a parameter.

```php
# config/routes.php

use Orkestra\Services\Http\interfaces\RouterInterface;

return function (RouterInterface $router): void {
	$router->get('/user/{id}', function ($id) {
		return 'User ID: ' . $id;
	})->setName('user');

	$router->get('/user/{id}', function ($id) {
		return 'User ID: ' . $id;
	})->setName('user');

	$router->get('/user/{id}', function ($id) {
		return 'User ID: ' . $id;
	})->setName('user');
};
```

### Port

You can limit the port of the route by using the `setPort` method. This method receives the port of the route as a parameter.

```php
# config/routes.php

use Orkestra\Services\Http\interfaces\RouterInterface;

return function (RouterInterface $router): void {
	$router->get('/user/{id}', function ($id) {
		return 'User ID: ' . $id;
	})->port(8080);

	$router->get('/user/{id}', function ($id) {
		return 'User ID: ' . $id;
	})->port(3000);

	$router->get('/user/{id}', function ($id) {
		return 'User ID: ' . $id;
	})->port(8000);
};
```

### Host

You can limit a specific host of the route by using the `setHost` method. This method receives the host of the route as a parameter.

```php
# config/routes.php

use Orkestra\Services\Http\interfaces\RouterInterface;

return function (RouterInterface $router): void {
	$router->get('/', function ($id) {
		return 'User ID: ' . $id;
	})->host('mysite.com');
};
```

### Scheme

You can limit a specific scheme of the route by using the `setScheme` method. This method receives the scheme of the route as a parameter.

```php
# config/routes.php

use Orkestra\Services\Http\interfaces\RouterInterface;

return function (RouterInterface $router): void {
	$router->get('/', function ($id) {
		return 'User ID: ' . $id;
	})->setScheme('https')
};
```