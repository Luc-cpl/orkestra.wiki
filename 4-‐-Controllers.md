## Basics
Your controllers are one of the most important parts of your application. They are responsible for handling requests and returning responses to your users.
Orkestra HTTP Service provides two types of base controllers to make easier to handle http requests. You can extend your controllers with this base controllers to evaluate the methods and properties that they provide.

By default our routes will evaluate the `__invoke` method of your controllers. This method will receive the request and the arguments passed to the route as parameters. You can use the `__invoke` method to handle the request and return a response.

```php
# config/routes.php
<?php

use Orkestra\Services\Http\interfaces\RouterInterface;
use App\Controllers\HomeController;

return function (RouterInterface $router) {
	$router->get('/', HomeController::class);
};
```

```php
# App/Controllers/HomeController.php
<?php

namespace App\Controllers;

use Psr\Http\Message\ServerRequestInterface;

class HomeController
{
	public function __invoke(ServerRequestInterface $request, array $args)
	{
		return 'Hello World';
	}
}
```

You can also define your own methods in your controllers and use them in your routes.

```php
# config/routes.php
<?php

use Orkestra\Services\Http\interfaces\RouterInterface;
use App\Controllers\HomeController;

return function (RouterInterface $router) {
	$router->get('/', HomeController::class . '::index');
};
```

```php
# App/Controllers/HomeController.php
<?php

namespace App\Controllers;

use Psr\Http\Message\ServerRequestInterface;

class HomeController
{
	public function index(ServerRequestInterface $request, array $args)
	{
		return 'Hello World';
	}
}
```


## HTML Controller

When you need to return a view as a response to a request, you can extend your controller with the `Orkestra\Services\Http\Controllers\BaseHtmlController` class. This class provides a `render` method that you can use to return a view as a response to a request. This method will use your registered view service to render the view and return it as a response.

```php
<?php

namespace App\Controllers;

use Orkestra\Services\Http\Controllers\BaseHtmlController;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;

class HomeController extends BaseHtmlController
{
	public function __invoke(ServerRequestInterface $request, array $args): ResponseInterface
	{
		return $this->render('home');
	}
}
```

You can also use the `render` method to pass data to your view.

```php
<?php

namespace App\Controllers;

use Orkestra\Services\Http\Controllers\BaseHtmlController;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;

class HomeController extends BaseHtmlController
{
	public function __invoke(ServerRequestInterface $request, array $args): ResponseInterface
	{
		return $this->render('home', ['name' => 'John Doe']);
	}
}
```


## API Controller

When you need to return a REST API response to a request, you can extend your controller with the `Orkestra\Services\Http\Controllers\BaseApiController` class. This class implements the ErrorResponseTrait, which provides a `errorResponse` method that you can use to return an error response to a request. This method will return a JSON response with the error message and the status code if the request includes the `Accept: application/json` header. This method accepts several parameters to customize the error response.

The `errorResponse` method accepts the following parameters:

- `request`: The request object
- `error`: The error string code
- `message`: The error message
- `description`: The error description
- `errors`: An array of errors
- `code`: The status code of the response


```php
<?php

namespace App\Controllers;

use Orkestra\Services\Http\Controllers\BaseApiController;

class HomeController extends BaseApiController
{
	public function __invoke(ServerRequestInterface $request, array $args): ResponseInterface
	{
		return $this->errorResponse(
			request: $request,
			error: 'invalid_request',
			message: 'The request is invalid',
			description: 'Please, check the request and try again',
			errors: [
				'username' => 'The username is required',
				'password' => 'The password is required',
			],
			code: 400
		);
	}
}
```