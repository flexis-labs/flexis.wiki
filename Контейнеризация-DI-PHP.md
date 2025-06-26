# Flexis DIP Framework

Вот диаграмма классов Flexis DIP Framework в формате Mermaid:

```mermaid
classDiagram
    %% Основные классы
    class Container {
        <<PSR-11>>
        -array $aliases
        -ContainerResource[] $resources
        -ContainerInterface|null $parent
        -array $tags
        
        +get(string $resourceName) mixed
        +has(string $resourceName) bool
        +set(string $key, mixed $value, bool $shared, bool $protected) Container
        +protect(string $key, mixed $value, bool $shared) Container
        +share(string $key, mixed $value, bool $protected) Container
        +buildObject(string $resourceName, bool $shared) object|false
        +createChild() Container
        +extend(string $resourceName, callable $callable) void
    }

    class ContainerResource {
        +const SHARE
        +const NO_SHARE
        +const PROTECT
        +const NO_PROTECT
        
        -Container $container
        -mixed $instance
        -callable $factory
        -bool $shared
        -bool $protected
        
        +getInstance() mixed
        +getFactory() callable
        +reset() bool
        +isShared() bool
        +isProtected() bool
    }

    %% Интерфейсы и трейты
    class ContainerAwareInterface {
        <<interface>>
        +setContainer(Container $container) mixed
    }

    class ContainerAwareTrait {
        -Container $container
        
        +getContainer() Container
        +setContainer(Container $container) self
    }

    class ServiceProviderInterface {
        <<interface>>
        +register(Container $container) void
    }

    %% Исключения
    class KeyNotFoundException {
        <<implements>> NotFoundExceptionInterface
    }

    class ContainerNotFoundException {
        <<implements>> ContainerExceptionInterface
    }

    class ProtectedKeyException {
        <<implements>> ContainerExceptionInterface
    }

    class DependencyResolutionException {
        <<implements>> ContainerExceptionInterface
    }

    %% Связи между классами
    Container --> ContainerResource: Содержит
    Container --> ContainerInterface: Наследует
    ContainerAwareTrait ..|> ContainerAwareInterface: Реализует
    Container --> ServiceProviderInterface: Использует
    Container --> "*" Exception: Бросает
    ContainerResource --> Container: Использует
```

## Обзор

Flexis DIP Framework - это система внедрения зависимостей (Dependency Injection), реализующая контейнер для управления сервисами и их зависимостями. Фреймворк соответствует стандарту PSR-11 (Container Interface) и предоставляет расширенные возможности для работы с зависимостями.

## Основные компоненты

1. **Container** - основной класс контейнера зависимостей
2. **ContainerResource** - представление ресурса в контейнере
3. **ContainerAwareInterface** и **ContainerAwareTrait** - для внедрения контейнера в классы
4. **ServiceProviderInterface** - интерфейс для поставщиков услуг
5. Исключения:
   - ContainerNotFoundException
   - DependencyResolutionException
   - KeyNotFoundException
   - ProtectedKeyException

## Описание методов класса `Container`

### Перечисление методов
1. **Основные операции**:  
   - `get(string $resourceName): mixed`  
   - `has(string $resourceName): bool`  

2. **Управление ресурсами**:  
   - `set(string $key, mixed $value, bool $shared = false, bool $protected = false): Container`  
   - `protect(string $key, mixed $value, bool $shared = false): Container`  
   - `share(string $key, mixed $value, bool $protected = false): Container`  
   - `getResource(string $key, bool $bail = false): ?ContainerResource`  

3. **Автоматическое создание объектов**:  
   - `buildObject(string $resourceName, bool $shared = false): object|false`  
   - `buildSharedObject(string $resourceName): object|false`  

4. **Организация сервисов**:  
   - `alias(string $alias, string $key): Container`  
   - `tag(string $tag, array $keys): Container`  
   - `getTagged(string $tag): array`  

5. **Расширенные возможности**:  
   - `createChild(): Container`  
   - `extend(string $resourceName, callable $callable): void`  
   - `getNewInstance(string $key): mixed`  
   - `registerServiceProvider(ServiceProviderInterface $provider): Container`  

6. **Вспомогательные методы**:  
   - `isShared(string $resourceName): bool`  
   - `isProtected(string $resourceName): bool`  
   - `getKeys(): array`  

---

### Подробное описание методов

#### **Основные операции**
| Метод       | Описание                                                                 |
|-------------|--------------------------------------------------------------------------|
| **get()**   | Возвращает ресурс по имени. Выбрасывает `KeyNotFoundException`, если ресурс отсутствует. |
| **has()**   | Проверяет наличие ресурса в контейнере. Возвращает `true`/`false`.       |

#### **Управление ресурсами**
| Метод           | Описание                                                                 |
|-----------------|--------------------------------------------------------------------------|
| **set()**       | Регистрирует ресурс:<br>- `$key`: Имя ресурса<br>- `$value`: Значение или фабрика<br>- `$shared`: Ресурс будет общим (синглтон)<br>- `$protected`: Запрещает перезапись. Бросает `ProtectedKeyException` при конфликте. |
| **protect()**   | Краткая форма `set()` с активированной защитой (`$protected = true`).    |
| **share()**     | Краткая форма `set()` для общего ресурса (`$shared = true`).             |
| **getResource()**| Возвращает внутренний объект `ContainerResource`:<br>- `$bail = true`: Бросает `KeyNotFoundException` вместо возврата `null`. |

#### **Автоматическое создание объектов**
| Метод                 | Описание                                                                 |
|-----------------------|--------------------------------------------------------------------------|
| **buildObject()**     | Создает объект класса `$resourceName` с автозаполнением зависимостей. Параметр `$shared` определяет тип ресурса. |
| **buildSharedObject()**| Краткая форма `buildObject()` для общего ресурса (`$shared = true`).     |

#### **Организация сервисов**
| Метод         | Описание                                                                 |
|---------------|--------------------------------------------------------------------------|
| **alias()**   | Связывает псевдоним (`$alias`) с существующим ресурсом (`$key`).         |
| **tag()**     | Группирует ресурсы (`$keys`) по тегу (`$tag`).                           |
| **getTagged()**| Возвращает массив всех ресурсов с указанным тегом.                       |

#### **Расширенные возможности**
| Метод                      | Описание                                                                 |
|----------------------------|--------------------------------------------------------------------------|
| **createChild()**          | Создает дочерний контейнер, наследующий ресурсы родителя.                |
| **extend()**               | Модифицирует существующий сервис с помощью функции `$callable`.          |
| **getNewInstance()**       | Принудительно создает новый экземпляр shared-ресурса (игнорирует кеш).   |
| **registerServiceProvider()**| Регистрирует сервисы из поставщика (`ServiceProviderInterface`).         |

#### **Вспомогательные методы**
| Метод              | Описание                                     |
|--------------------|---------------------------------------------|
| **isShared()**     | Проверяет, является ли ресурс общим (shared). |
| **isProtected()**  | Проверяет, защищен ли ресурс от перезаписи.  |
| **getKeys()**      | Возвращает все зарегистрированные ключи.     |

## Быстрое подключение

```php
require 'vendor/autoload.php';
use Flexis\DIP\Container;

$container = new Container();
```

## Базовое использование

### Регистрация простых значений

```php
// Регистрация скалярного значения
$container->set('app.name', 'My Application');

// Получение значения
echo $container->get('app.name'); // Вывод: My Application
```

### Регистрация объектов

```php
class Logger {
    public function log($message) {
        echo $message;
    }
}

// Регистрация объекта
$container->set('logger', new Logger());

// Использование
$logger = $container->get('logger');
$logger->log('Hello World!');
```

## Типы ресурсов

### Общие ресурсы (Shared)

```php
// Регистрация общего ресурса
$container->share('db.connection', function($c) {
    return new PDO('mysql:host=localhost;dbname=test', 'user', 'pass');
});

// Первый вызов создает соединение
$db1 = $container->get('db.connection');

// Второй вызов возвращает тот же экземпляр
$db2 = $container->get('db.connection');

var_dump($db1 === $db2); // bool(true)
```

### Защищенные ресурсы (Protected)

```php
// Регистрация защищенного ресурса
$container->protect('config', [
    'debug' => true,
    'env' => 'production'
]);

// Попытка перезаписи вызовет исключение
try {
    $container->set('config', []); // Выбросит ProtectedKeyException
} catch (ProtectedKeyException $e) {
    echo $e->getMessage();
}
```

## Работа с зависимостями

### Автоматическое разрешение

```php
class Mailer {
    private Logger $logger;
    
    public function __construct(Logger $logger) {
        $this->logger = $logger;
    }
    
    public function send($message) {
        $this->logger->log("Sending: $message");
    }
}

// Не требуется явная регистрация зависимостей
$mailer = $container->buildObject(Mailer::class);
$mailer->send('Test message');
```

### Ручное связывание интерфейсов

```php
interface CacheInterface {
    public function get($key);
}

class RedisCache implements CacheInterface {
    public function get($key) { /* ... */ }
}

// Связывание интерфейса с реализацией
$container->set(CacheInterface::class, new RedisCache());

class Repository {
    public function __construct(CacheInterface $cache) { /* ... */ }
}

// Автоматически внедрит RedisCache
$repo = $container->buildObject(Repository::class);
```

## Продвинутые возможности

### Расширение сервисов

```php
// Базовая регистрация сервиса
$container->set('formatter', function() {
    return new BasicFormatter();
});

// Расширение функционала
$container->extend('formatter', function($formatter, $c) {
    $formatter->setOption('timezone', 'UTC');
    return $formatter;
});

$formatter = $container->get('formatter');
```

### Работа с тегами

```php
// Регистрация обработчиков событий
$container->set('user.created.handler', fn() => new UserCreatedHandler());
$container->set('order.placed.handler', fn() => new OrderPlacedHandler());

// Группировка по тегу
$container->tag('event.handlers', [
    'user.created.handler',
    'order.placed.handler'
]);

// Получение всех обработчиков
foreach ($container->getTagged('event.handlers') as $handler) {
    $handler->handle($event);
}
```

### Иерархические контейнеры

```php
$parent = new Container();
$parent->set('config', ['debug' => true]);

$child = $parent->createChild();
$child->set('config', ['debug' => false]); // Переопределение

echo $child->get('config')['debug']; // false
echo $parent->get('config')['debug']; // true
```

## Исключения

| Исключение | Когда возникает | Пример обработки |
|------------|-----------------|------------------|
| `KeyNotFoundException` | При попытке получить несуществующий ключ | `try { $container->get('unknown'); } catch (KeyNotFoundException $e) { ... }` |
| `ProtectedKeyException` | При попытке перезаписать защищенный ресурс | `try { $container->set('protected.key', 'new'); } catch (ProtectedKeyException $e) { ... }` |
| `DependencyResolutionException` | При ошибке разрешения зависимостей | `try { $container->buildObject('Unresolvable'); } catch (DependencyResolutionException $e) { ... }` |

## Лучшие практики

1. **Регистрация сервисов через провайдеров**:
```php
class AppServiceProvider implements ServiceProviderInterface {
    public function register(Container $container) {
        $container->share('db', fn() => new DatabaseConnection());
        $container->set('mailer', Mailer::class);
    }
}

$container->registerServiceProvider(new AppServiceProvider());
```

2. **Использование интерфейсов**:
```php
$container->set(LoggerInterface::class, FileLogger::class);
// Вместо конкретной реализации
```

3. **Разделение конфигурации**:
```php
// config.php
return [
    'db.host' => 'localhost',
    'db.name' => 'app_db'
];

// Регистрация
$container->protect('config', require 'config.php');
```

4. **Оптимальное использование shared**:
```php
// Общие ресурсы для тяжелых объектов
$container->share('cache', fn() => new RedisCache());

// Не общие для объектов с состоянием
$container->set('request', fn() => new HttpRequest());
```

## Подробный пример использования Flexis DIP Container

```php
<?php

require 'vendor/autoload.php';

use Flexis\DIP\Container;
use Flexis\DIP\Exception\KeyNotFoundException;

// Создание контейнера
$container = new Container();

// 1. Регистрация простых значений
$container->set('app.name', 'My Awesome App');
$container->set('app.version', '1.0.0');

// 2. Регистрация сервисов
$container->share('logger', function($c) {
    $logger = new Monolog\Logger('app');
    $logger->pushHandler(new Monolog\Handler\StreamHandler('app.log'));
    return $logger;
});

// 3. Регистрация с автоматическим разрешением зависимостей
$container->share('mailer', function($c) {
    return new class($c->get('logger'), $c->get('app.name')) {
        private $logger;
        private $appName;
        
        public function __construct($logger, $appName) {
            $this->logger = $logger;
            $this->appName = $appName;
        }
        
        public function send($email, $message) {
            $this->logger->info("Sending email to $email from {$this->appName}");
            // Реальная логика отправки
            return true;
        }
    };
});

// 4. Использование псевдонимов
$container->alias('log', 'logger');
$container->alias('emailer', 'mailer');

// 5. Работа с тегами
$container->set('report.weekly', fn() => new WeeklyReport());
$container->set('report.monthly', fn() => new MonthlyReport());
$container->tag('reports', ['report.weekly', 'report.monthly']);

// 6. Создание дочернего контейнера
$childContainer = $container->createChild();
$childContainer->set('app.name', 'Child App');

// 7. Расширение существующего сервиса
$container->extend('logger', function($logger, $c) {
    $logger->pushHandler(new Monolog\Handler\FirePHPHandler());
    return $logger;
});

// ============ Использование ============ 

try {
    // Получение значений
    echo $container->get('app.name'); // My Awesome App
    echo $childContainer->get('app.name'); // Child App
    
    // Использование сервиса
    $logger = $container->get('log'); // Псевдоним для 'logger'
    $logger->info('Application started');
    
    // Отправка email
    $mailer = $container->get('emailer'); // Псевдоним для 'mailer'
    $mailer->send('user@example.com', 'Welcome!');
    
    // Получение всех отчетов по тегу
    foreach ($container->getTagged('reports') as $report) {
        $report->generate();
    }
    
    // Автоматическое создание контроллера с зависимостями
    $controller = $container->buildObject(UserController::class);
    $controller->index();
    
} catch (KeyNotFoundException $e) {
    die("Service error: " . $e->getMessage());
}

// ============ Вспомогательные классы ============ 

class WeeklyReport {
    public function generate() {
        echo "Generating weekly report...\n";
    }
}

class MonthlyReport {
    public function generate() {
        echo "Generating monthly report...\n";
    }
}

class UserController {
    private $logger;
    private $mailer;
    
    public function __construct(Monolog\Logger $logger, $mailer) {
        $this->logger = $logger;
        $this->mailer = $mailer;
    }
    
    public function index() {
        $this->logger->info('UserController::index called');
        $this->mailer->send('admin@example.com', 'Controller action executed');
    }
}
```

## Пояснение примера

### 1. Регистрация простых значений
```php
$container->set('app.name', 'My Awesome App');
$container->set('app.version', '1.0.0');
```
- Регистрируются строковые значения
- Доступны через `get()`

### 2. Регистрация сервисов с замыканиями
```php
$container->share('logger', function($c) {
    $logger = new Monolog\Logger('app');
    $logger->pushHandler(new StreamHandler('app.log'));
    return $logger;
});
```
- Используется `share()` для создания общего экземпляра
- `$c` - ссылка на сам контейнер

### 3. Автоматическое разрешение зависимостей
```php
$container->share('mailer', function($c) {
    return new class($c->get('logger'), $c->get('app.name')) {
        // ...
    };
});
```
- Сервис получает зависимости через контейнер
- Использует ранее зарегистрированные сервисы

### 4. Работа с псевдонимами
```php
$container->alias('log', 'logger');
$container->alias('emailer', 'mailer');
```
- Создаются альтернативные имена для сервисов
- Позволяют использовать разные имена для одного сервиса

### 5. Организация сервисов по тегам
```php
$container->tag('reports', ['report.weekly', 'report.monthly']);
```
- Группирует связанные сервисы
- Позволяет получить все сразу через `getTagged()`

### 6. Создание дочернего контейнера
```php
$childContainer = $container->createChild();
$childContainer->set('app.name', 'Child App');
```
- Наследует все сервисы родителя
- Позволяет переопределять сервисы в новой области видимости

### 7. Расширение функционала сервисов
```php
$container->extend('logger', function($logger, $c) {
    $logger->pushHandler(new FirePHPHandler());
    return $logger;
});
```
- Модифицирует существующий сервис
- Не требует изменения исходного кода сервиса

