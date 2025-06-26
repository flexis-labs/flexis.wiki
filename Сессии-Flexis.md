# Flexis Session Framework

---

## **1. Инициализация сессии**
```php
use Flexis\Session\Session;
use Flexis\Session\Storage\NativeStorage;
use Flexis\Session\Handler\FilesystemHandler;

// Создание обработчика и хранилища
$handler = new FilesystemHandler();
$storage = new NativeStorage($handler);

// Инициализация сессии с настройками
$session = new Session(
    $storage,
    null, // Диспетчер событий (опционально)
    [
        'name'    => 'my_app_session', // Имя сессии
        'id'      => 'custom_id',      // Кастомный ID
        'expire'  => 1800              // Время жизни (30 мин)
    ]
);
```

---

## **2. Основные операции**
```php
// Запуск сессии
$session->start();

// Запись данных
$session->set('user.id', 42);
$session->set('user.name', 'John');

// Чтение данных
$userId = $session->get('user.id', 0); // 0 - значение по умолчанию

// Проверка наличия ключа
if ($session->has('user.name')) {
    echo "User exists!";
}

// Удаление данных
$session->remove('user.id');

// Очистка всех данных
$session->clear();

// Получение всех данных
$allData = $session->all();
```

---

## **3. Работа с токенами (CSRF-защита)**
```php
// Генерация токена
$token = $session->getToken();

// Проверка токена (например, в форме)
$isValid = $session->hasToken($_POST['token']);

// Принудительная генерация нового токена
$newToken = $session->getToken(true);
```

---

## **4. Валидация сессии**
```php
use Flexis\Input\Input;
use Flexis\Session\Validator\AddressValidator;

// Добавление валидатора IP-адреса
$input = new Input(); // Объект работы с HTTP-данными
$validator = new AddressValidator($input, $session);
$session->addValidator($validator);

// При старте сессии автоматически проверяется:
// - Соответствие IP-адреса
// - Время жизни сессии
```

---

## **5. Управление временем жизни**
```php
// Установка времени жизни (в секундах)
$session->setExpire(3600); // 1 час

// Проверка истечения срока
if ($session->getState() === SessionState::EXPIRED) {
    $session->restart(); // Перезапуск сессии
}
```

---

## **6. Перезапуск и уничтожение**
```php
// Перезапуск сессии (с сохранением данных)
$session->restart();

// Полное уничтожение сессии
$session->destroy();

// Форсированное создание новой сессии
$session->fork(true);
```

---

## **7. Работа в CLI (тестирование)**
```php
use Flexis\Session\Storage\RuntimeStorage;

// Хранилище в памяти для CLI/тестов
$storage = new RuntimeStorage();
$session = new Session($storage);

$session->start();
$session->set('test', 'CLI mode');
```

---

## **8. Обработчики хранилищ**
```php
// Пример с Redis
use Flexis\Session\Handler\RedisHandler;

$redis = new \Redis();
$redis->connect('127.0.0.1');
$handler = new RedisHandler($redis, ['ttl' => 3600]);

// Пример с базой данных
use Flexis\Session\Handler\DatabaseHandler;
use Flexis\Database\DatabaseDriver;

$db = DatabaseDriver::getInstance($options);
$handler = new DatabaseHandler($db);
$handler->createDatabaseTable(); // Создание таблицы сессий
```

---

### Подробные примеры работы с разными хранилищами сессий

#### 1. **Файловое хранилище (по умолчанию)**

```php
use Flexis\Session\Handler\FilesystemHandler;
use Flexis\Session\Storage\NativeStorage;
use Flexis\Session\Session;

// Создаем обработчик для файлового хранилища
$handler = new FilesystemHandler('/path/to/sessions'); // Путь можно не указывать (используется системный)

// Инициализируем хранилище
$storage = new NativeStorage($handler, [
    'cookie_lifetime' => 86400, // Куки на 1 день
    'use_strict_mode' => true   // Защита от фиксации сессии
]);

// Создаем сессию
$session = new Session($storage);
$session->start();

// Работа с данными
$session->set('user', ['id' => 1, 'name' => 'Admin']);
$user = $session->get('user');
```

---

#### 2. **Redis**

```php
use Flexis\Session\Handler\RedisHandler;
use Flexis\Session\Storage\NativeStorage;
use Flexis\Session\Session;

// Подключаемся к Redis
$redis = new \Redis();
$redis->connect('127.0.0.1', 6379);
$redis->auth('password'); // Если требуется

// Настройки обработчика
$handler = new RedisHandler($redis, [
    'prefix' => 'myapp_', // Префикс для ключей
    'ttl'    => 3600      // Время жизни 1 час
]);

// Инициализация
$storage = new NativeStorage($handler);
$session = new Session($storage);

// Пример использования
$session->start();
$session->set('cache.key', 'value', 600); // TTL можно переопределить
```

---

#### 3. **Memcached**

```php
use Flexis\Session\Handler\MemcachedHandler;
use Flexis\Session\Storage\NativeStorage;
use Flexis\Session\Session;

$memcached = new \Memcached();
$memcached->addServer('localhost', 11211);

$handler = new MemcachedHandler($memcached, [
    'prefix' => 'sess_',
    'ttl'    => 1800
]);

$session = new Session(new NativeStorage($handler));
$session->start();

// Особенность: автоматическое удаление при истечении TTL
$session->set('temp_data', '123');
```

---

#### 4. **База данных (MySQL/PostgreSQL)**

```php
use Flexis\Session\Handler\DatabaseHandler;
use Flexis\Database\DatabaseDriver;
use Flexis\Session\Storage\NativeStorage;

// Подключение к БД
$db = DatabaseDriver::getInstance([
    'driver'   => 'mysql',
    'host'     => 'localhost',
    'user'     => 'root',
    'password' => '',
    'database' => 'myapp'
]);

// Создаем таблицу сессий (если не существует)
$handler = new DatabaseHandler($db);
$handler->createDatabaseTable();

// Инициализация
$storage = new NativeStorage($handler);
$session = new Session($storage);

// Пример работы
$session->start();
$session->set('db.stored', true); // Данные сохранятся в таблице `#__session`
```

---

#### 5. **APCu (для высоконагруженных систем)**

```php
use Flexis\Session\Handler\ApcuHandler;
use Flexis\Session\Storage\NativeStorage;

$handler = new ApcuHandler(['prefix' => 'apcu_sess_']);
$storage = new NativeStorage($handler);

$session = new Session($storage);
$session->start();

// Особенность: данные теряются при перезагрузке сервера
$session->set('flash.message', 'Данные только в памяти!');
```

---

#### 6. **Runtime (для тестирования)**

```php
use Flexis\Session\Storage\RuntimeStorage;
use Flexis\Session\Session;

// Хранилище в памяти (не сохраняется между запросами)
$storage = new RuntimeStorage();
$session = new Session($storage);

// Пример юнит-теста
public function testSession(): void {
    $session->start();
    $session->set('test', 'value');
    $this->assertEquals('value', $session->get('test'));
}
```

---

### Сравнение хранилищ

| Хранилище   | Скорость | Постоянность | Подходит для           |
|-------------|----------|--------------|------------------------|
| Filesystem  | Средняя  | Да           | Проекты любого размера |
| Redis       | Очень высокая | Да       | Высоконагруженные системы |
| Memcached   | Высокая  | Нет*         | Кэширование сессий     |
| Database    | Низкая   | Да           | Когда важно сохранение |
| APCu        | Очень высокая | Нет     | Временные данные       |
| Runtime     | Макс.    | Нет          | Тестирование           |

> *Memcached может терять данные при перезагрузке сервера.

---

### Настройка TTL (время жизни)

Для всех хранилищ, кроме Runtime, можно задать время жизни:

```php
// Глобально при инициализации
$session = new Session(null, null, ['expire' => 3600]);

// Динамически для конкретных данных (Redis/Memcached/APCu)
$session->set('key', 'value', 300); // 5 минут
```

---

### Оптимальный выбор

1. **Стандартный веб-проект**:  
   ```php
   new FilesystemHandler() + NativeStorage
   ```

2. **Кластерная архитектура**:  
   ```php
   new RedisHandler($redis) + NativeStorage
   ```

3. **Микросервисы**:  
   ```php
   new DatabaseHandler($db) // Для shared-доступа
   ```

4. **Тестирование**:  
   ```php
   new RuntimeStorage() // Изоляция тестов
   ```

---

## **9. События сессии**
```php
use Flexis\Event\Dispatcher;
use Flexis\Session\SessionEvents;

$dispatcher = new Dispatcher();
$session = new Session(null, $dispatcher);

// Слушатель события старта сессии
$dispatcher->addListener(
    SessionEvents::START,
    function ($event) {
        $session = $event->getSession();
        // Логирование или дополнительная инициализация
    }
);
```

---

# **Основные состояния сессии**
```php
SessionState::ACTIVE    // Активна
SessionState::EXPIRED   // Истек срок
SessionState::DESTROYED // Уничтожена
SessionState::CLOSED    // Закрыта
SessionState::ERROR     // Ошибка валидации
```

---

## **Особенности**
1. **Автоматический старт**: Сессия запускается при первом обращении к данным.
2. **Блокировка сессии**: Используйте `close()` для ранней записи данных и снятия блокировки.
3. **Гибкая конфигурация**: Поддержка файлов, Redis, Memcached, APCu, БД через единый интерфейс.
4. **Расширяемость**: Добавление кастомных валидаторов через `ValidatorInterface`.

> **Важно**: Для работы с HTTP-запросами используйте валидаторы `AddressValidator` и `ForwardedValidator` для защиты от хищения сессии.