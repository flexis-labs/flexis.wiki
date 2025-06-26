# Flexis Router Framework

```mermaid
flowchart TD
  A[HTTP Request] --> B{Method + URI}
  B --> C[Static Routes Cache]
  C -->|Cache Hit| D[Execute Handler]
  C -->|Cache Miss| E{Match Dynamic Routes?}
  E -->|Yes| F[Resolve Parameters]
  F --> G[Middleware Pipeline]
  G --> D
  E -->|No| H[Check Fallback Routes]
  H -->|Route Found| G
  H -->|Not Found| I[404 Error]
  D --> J[Send Response]
  I --> K[Execute Error Handler]
  K --> J


  style A stroke:#2ecc71,stroke-width:2px
  style I stroke:#e74c3c,stroke-width:2px
```

---

## **Обзор**

Flexis Router Framework — это PHP-библиотека для управления маршрутизацией HTTP-запросов. Она позволяет связывать URL-шаблоны с контроллерами, обрабатывать параметры маршрутов и валидировать HTTP-методы. Библиотека состоит из нескольких ключевых компонентов:
1. **Route**: Определение маршрута.
2. **Router**: Основной маршрутизатор.
3. **ResolvedRoute**: Результат разрешения маршрута.
4. **Исключения**: Обработка ошибок (404, 405).

---

# **1. Класс `Route`**
**Назначение**: Описывает параметры маршрута: шаблон URL, HTTP-методы, контроллер, правила валидации.

## **Параметры конструктора**:
```php
public function __construct(
    array $methods,      // HTTP-методы (например, ['GET', 'POST'])
    string $pattern,     // Шаблон URL (например, '/user/:id')
    mixed $controller,   // Контроллер (класс, функция, замыкание)
    array $rules = [],   // Правила валидации (например, ['id' => '\d+'])
    array $defaults = [] // Значения по умолчанию
)
```

## **Пример использования**:
```php
use Flexis\Router\Route;

// Маршрут для просмотра профиля пользователя
$userRoute = new Route(
    ['GET'], 
    '/user/:id', 
    'UserController::show',
    ['id' => '\d+'], // ID должен быть числом
    ['role' => 'guest'] // Значение по умолчанию
);
```

---

# **2. Класс `Router`**
**Назначение**: Управляет коллекцией маршрутов, обрабатывает запросы и возвращает результат.

## **Основные методы**:
- `addRoute(Route $route)`: Добавляет маршрут.
- `parseRoute(string $route, string $method)`: Разрешает URL.
- HTTP-методы (`get()`, `post()`, `all()` и т.д.): Быстрое создание маршрутов.

## **Пример использования**:
```php
use Flexis\Router\Router;

$router = new Router();

// Регистрация маршрутов
$router->get('/blog', 'BlogController::index');
$router->post('/blog', 'BlogController::store');
$router->get('/blog/:slug', 'BlogController::show', ['slug' => '[a-z\-]+']);

// Обработка запроса
try {
    $resolved = $router->parseRoute('/blog/hello-world', 'GET');
    $controller = $resolved->getController(); // 'BlogController::show'
    $params = $resolved->getRouteVariables(); // ['slug' => 'hello-world']
} catch (Exception $e) {
    // Обработка ошибок
}
```

---

# **3. Класс `ResolvedRoute`**
**Назначение**: Хранит результат разрешения маршрута.

## **Методы**:
- `getController()`: Возвращает контроллер.
- `getRouteVariables()`: Возвращает параметры URL.
- `getUri()`: Возвращает исходный URI.

## **Пример**:
```php
$resolved = new ResolvedRoute(
    'UserController::profile', 
    ['id' => 42], 
    '/user/42'
);

echo $resolved->getController(); // 'UserController::profile'
print_r($resolved->getRouteVariables()); // ['id' => 42]
```

---

# **4. Исключения**
- **`RouteNotFoundException`** (404): Маршрут не найден.
- **`MethodNotAllowedException`** (405): Метод не поддерживается.

## **Пример обработки**:
```php
try {
    $router->parseRoute('/unknown-route', 'GET');
} catch (RouteNotFoundException $e) {
    http_response_code(404);
    echo "Страница не найдена!";
} catch (MethodNotAllowedException $e) {
    http_response_code(405);
    echo "Метод не разрешен! Разрешены: " . implode(', ', $e->getAllowedMethods());
}
```

---

# **Примеры применения**
## **1. Блог-платформа**
```php
$router = new Router();

// Главная страница
$router->get('/', 'HomeController::index');

// Просмотр статьи
$router->get('/post/:id', 'PostController::show', ['id' => '\d+']);

// Создание статьи (только для админов)
$router->post('/admin/post', 'AdminPostController::create');
```

## **2. RESTful API**
```php
$router->get('/api/users', 'UserApiController::index');
$router->post('/api/users', 'UserApiController::create');
$router->put('/api/users/:id', 'UserApiController::update');
$router->delete('/api/users/:id', 'UserApiController::delete');
```

## **3. Обработка форм**
```php
// Показ формы
$router->get('/contact', 'ContactController::form');

// Отправка формы
$router->post('/contact', 'ContactController::submit');
```

---

# **Особенности**
1. **Валидация параметров**:  
   Правила на основе regex (`['id' => '\d+']`).
2. **Гибкие контроллеры**:  
   Поддерживаются классы, функции, замыкания.
3. **Сессиализация**:  
   Маршруты можно кешировать через `serialize()`.
4. **Поддержка всех HTTP-методов**:  
   `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD`, `OPTIONS`, `TRACE`.

---

# **Типичный workflow**
1. **Регистрация маршрутов**:
   ```php
   $router = new Router();
   $router->get('/product/:id', 'ProductController::detail');
   ```
2. **Обработка запроса**:
   ```php
   $resolved = $router->parseRoute($_SERVER['REQUEST_URI'], $_SERVER['REQUEST_METHOD']);
   ```
3. **Вызов контроллера**:
   ```php
   call_user_func_array($resolved->getController(), $resolved->getRouteVariables());
   ```

---

# **Зависимости**
- Требуется PHP 8.0+.
- Для сериализации замыканий: `opis/closure`.
