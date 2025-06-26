# Пакет Flexis Application Framework

## Назначение пакета

Flexis Application Framework - это гибкий фреймворк для создания веб-приложений на PHP. 

Он предоставляет:

1. Базовую структуру приложения
2. Систему маршрутизации
3. Обработку HTTP-запросов и ответов
4. Работу с сессиями
5. Систему событий
6. Обнаружение клиентских устройств и браузеров
7. DI-контейнер для управления зависимостями
8. Простое взаимодействие с различными базами данных

Фреймворк следует принципам PSR (PHP Standards Recommendations) и предоставляет гибкую архитектуру для построения современных веб-приложений.

```mermaid
%%{init: {'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffdfd3', 'edgeLabelBackground':'#fff'}}}%%
flowchart TD
    subgraph Traditional["Традиционный подход"]
        A[Контроллер] -->|прямая зависимость| B[Конкретный сервис]
        style Traditional fill:#f9d5e5,stroke:#333
    end

    subgraph FlexisDIP["Flexis APP + DIP"]
        C[Контроллер] -->|зависимость через интерфейс| D[Сервисный интерфейс]
        D --> E[Реализация A]
        D --> F[Реализация B]
        G[[Контейнер DIP]] -. управляет .-> D
        style FlexisDIP fill:#e3f2fd,stroke:#333
    end

    Traditional -->|проблемы:| H["• Жесткие зависимости\n• Сложное тестирование\n• Высокая связанность"]
    FlexisDIP -->|преимущества:| I["• Гибкость замены реализаций\n• Простое тестирование\n• Низкая связанность\n• Легкое масштабирование"]

    subgraph ConfigExamples["Примеры конфигурации"]
        direction TB
        K[production] -->|"Logger: FileLogger"| L[(Файловый лог)]
        M[development] -->|"Logger: ConsoleLogger"| N[(Консоль)]
        O[testing] -->|"Logger: MockLogger"| P[(Мок-объект)]
        style ConfigExamples fill:#f0f4c3,stroke:#333
    end

    FlexisDIP --> ConfigExamples
```

## Пример создания приложения

### 1. Базовое веб-приложение

```php
<?php

use Flexis\Application\WebApplication;
use Flexis\Application\Controller\ControllerResolver;
use Flexis\Router\Router;

// Создаем маршрутизатор
$router = new Router();
$router->get('/', ['App\Controller\HomeController', 'index']);

// Создаем приложение
$app = new WebApplication(
    new ControllerResolver(),
    $router
);

// Запускаем приложение
$app->execute();
```

### 2. Приложение с контейнером зависимостей

```php
<?php

use Flexis\Application\WebApplication;
use Flexis\Application\Controller\ContainerControllerResolver;
use Flexis\Router\Router;
use Flexis\DIP\Container;

// Создаем контейнер Flexis DIP
$container = new Container();

// Регистрируем сервисы
$container->set('App\Controller\HomeController', function(Container $c) {
    return new App\Controller\HomeController(
        $c->get('SomeService')
    );
});

$container->set('SomeService', function() {
    return new App\Service\SomeService();
});

// Создаем маршрутизатор
$router = new Router();
$router->get('/', ['App\Controller\HomeController', 'index']);

// Создаем приложение с Flexis DIP
$app = new WebApplication(
    new ContainerControllerResolver($container),
    $router
);

// Настройка приложения
$app->set('site_uri', 'https://example.com');
$app->set('gzip', true); // Включить сжатие Gzip

// Запускаем приложение
$app->execute();
```

## Примеры использования

### 1. Работа с запросами и ответами

```php
// В контроллере:
public function index(WebApplication $app)
{
    // Получаем входные данные
    $input = $app->getInput();
    $name = $input->get->getString('name', 'Guest');
    
    // Устанавливаем тело ответа
    $app->setBody("Hello, $name!");
    
    // Устанавливаем заголовки
    $app->setHeader('Content-Type', 'text/plain');
    
    // Перенаправление
    if ($name === 'Admin') {
        $app->redirect('/admin');
    }
}
```

### 2. Работа с сессиями

```php
// В контроллере:
public function login(WebApplication $app)
{
    $session = $app->getSession();
    
    // Проверка токена формы
    if (!$app->checkToken()) {
        throw new \RuntimeException('Invalid CSRF token');
    }
    
    // Работа с сессией
    $session->set('user', [
        'id' => 123,
        'name' => 'John Doe'
    ]);
    
    $app->redirect('/dashboard');
}
```

### 3. Обработка ошибок через события

```php
// Регистрация обработчика ошибок
$dispatcher = $app->getDispatcher();
$dispatcher->addListener(
    ApplicationEvents::ERROR,
    function (ApplicationErrorEvent $event) {
        $error = $event->getError();
        
        // Логирование ошибки
        $event->getApplication()->getLogger()->error($error->getMessage());
        
        // Показ страницы ошибки
        $event->getApplication()
            ->setHeader('Content-Type', 'text/html')
            ->setBody('<h1>Error occurred</h1><p>' . htmlspecialchars($error->getMessage()) . '</p>');
    }
);
```

### 4. Обнаружение клиентского устройства

```php
// Получение информации о клиенте
$client = $app->client;

if ($client->mobile) {
    // Мобильное устройство
    echo "Mobile device detected: " . $client->platform;
} else {
    // Десктоп
    echo "Desktop browser: " . $client->browser . " v" . $client->browserVersion;
}

// Полная информация о клиенте
$clientInfo = $client->getAll('json');
```

## Структура пакета

Основные компоненты:

1. **AbstractApplication** - базовый класс приложения
2. **AbstractWebApplication** - базовый класс веб-приложения
3. **WebApplication** - реализация веб-приложения с поддержкой сессий
4. **ControllerResolver** - система разрешения контроллеров
5. **WebClient** - обнаружение клиентских устройств и браузеров
6. **Event system** - система событий приложения

## Рекомендации по использованию

1. Для больших приложений используйте Flexis DIP-контейнер (ContainerControllerResolver)
2. Для обработки ошибок используйте систему событий
3. Для работы с клиентскими устройствами используйте WebClient
4. Для защиты форм всегда проверяйте CSRF-токены через checkToken()
5. Для API-приложений можно расширить AbstractWebApplication и переопределить методы ответа

Фреймворк предоставляет гибкую основу для построения различных типов веб-приложений - от традиционных MVC-приложений до RESTful API.