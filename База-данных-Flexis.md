# Flexis Database

Компонент Flexis Database предоставляет унифицированный интерфейс для работы с различными СУБД. Основные возможности:

- Поддержка нескольких драйверов БД
- Платформо-независимый построитель запросов
- Привязка параметров для безопасности
- Управление транзакциями
- Работа со схемой базы данных
- Реализация на основе PDO

## Управление подключениями

### Подключение к различным СУБД

```php
use Flexis\Database\Database;

$db = new Database();

// MySQL
$db->connect([
    'driver'    => 'mysql',
    'host'      => 'localhost',
    'database'  => 'myapp',
    'username'  => 'root',
    'password'  => 'secret',
    'charset'   => 'utf8mb4',
    'collation' => 'utf8mb4_unicode_ci',
]);

// PostgreSQL
$db->connect([
    'driver'   => 'pgsql',
    'host'     => 'localhost',
    'port'     => 5432,
    'database' => 'myapp',
    'username' => 'postgres',
    'password' => 'secret',
    'charset'  => 'utf8',
]);

// SQL Server
$db->connect([
    'driver'   => 'sqlsrv',
    'host'     => 'localhost',
    'database' => 'myapp',
    'username' => 'sa',
    'password' => 'secret',
]);

// SQLite
$db->connect([
    'driver'   => 'sqlite',
    'database' => __DIR__.'/database.sqlite',
]);

// Azure SQL
$db->connect([
    'driver'   => 'sqlazure',
    'host'     => 'myapp.database.windows.net',
    'database' => 'myapp',
    'username' => 'admin',
    'password' => 'secret',
]);

// MySQLi
$db->connect([
    'driver'   => 'mysqli',
    'host'     => 'localhost',
    'database' => 'myapp',
    'username' => 'root',
    'password' => 'secret',
]);
```

### `disconnect(): void`
Закрывает текущее подключение к базе данных

## Выполнение запросов

### `query(string $sql, array $bindings = []): PDOStatement`
Выполняет SQL-запрос напрямую

```php
$stmt = $db->query('SELECT * FROM users WHERE age > ?', [18]);
$results = $stmt->fetchAll();
```

### `select(string $sql, array $bindings = []): array`
Выполняет SELECT-запрос и возвращает результаты

```php
$users = $db->select('SELECT * FROM users WHERE status = :status', [
    'status' => 'active'
]);
```

### `insert(string $sql, array $bindings = []): int`
Выполняет INSERT-запрос

```php
$id = $db->insert(
    'INSERT INTO users (name, email) VALUES (?, ?)',
    ['John Doe', 'john@example.com']
);
```

### `update(string $sql, array $bindings = []): int`
Выполняет UPDATE-запрос

```php
$affected = $db->update(
    'UPDATE users SET status = ? WHERE last_login < ?',
    ['inactive', '2023-01-01']
);
```

### `delete(string $sql, array $bindings = []): int`
Выполняет DELETE-запрос

```php
$deleted = $db->delete(
    'DELETE FROM logs WHERE created_at < ?',
    ['2020-01-01']
);
```

## Построитель запросов

### `table(string $table): QueryBuilder`
Создает построитель запросов для указанной таблицы

```php
$query = $db->table('users');
```

#### Методы QueryBuilder:
| Метод | Описание | Пример |
|-------|----------|--------|
| `select(...$columns)` | Выбирает столбцы | `->select('id', 'name')` |
| `where($column, $operator, $value)` | Условие WHERE | `->where('age', '>', 18)` |
| `orWhere(...)` | Условие OR WHERE | `->orWhere('status', 'pending')` |
| `join($table, $first, $operator, $second)` | JOIN таблицы | `->join('profiles', 'users.id', '=', 'profiles.user_id')` |
| `orderBy($column, $direction)` | Сортировка | `->orderBy('created_at', 'DESC')` |
| `groupBy(...$columns)` | Группировка | `->groupBy('department')` |
| `limit($limit)` | Ограничение результатов | `->limit(10)` |
| `offset($offset)` | Смещение результатов | `->offset(5)` |
| `get()` | Выполняет запрос | `->get()` |
| `first()` | Возвращает первую запись | `->first()` |
| `insert(array $data)` | Вставляет данные | `->insert(['name' => 'John'])` |
| `update(array $data)` | Обновляет данные | `->update(['status' => 'active'])` |
| `delete()` | Удаляет записи | `->delete()` |

## Транзакции

### Управление транзакциями

```php
// Начало транзакции
$db->beginTransaction();

try {
    // Выполнение операций
    $db->table('orders')->insert([...]);
    $db->table('inventory')->update([...]);
    
    // Подтверждение транзакции
    $db->commit();
} catch (Exception $e) {
    // Откат при ошибке
    $db->rollback();
    throw $e;
}
```

### Автоматические транзакции

```php
$db->transaction(function ($db) {
    $orderId = $db->table('orders')->insert([...]);
    $db->table('order_items')->insert([...]);
});
```

## Операции со схемой

### Работа со структурой БД

```php
$schema = $db->schema();

// Создание таблицы
$schema->create('users', function ($table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->timestamps();
});

// Изменение таблицы
$schema->table('users', function ($table) {
    $table->string('phone')->after('email');
});

// Удаление таблицы
$schema->drop('old_users');
```

#### Методы Table Blueprint:
| Метод | Описание | Пример |
|-------|----------|--------|
| `id()` | Автоинкрементный ID | `$table->id()` |
| `string($name, $length)` | Строковый столбец | `$table->string('email')` |
| `integer($name)` | Целочисленный столбец | `$table->integer('age')` |
| `text($name)` | Текстовый столбец | `$table->text('bio')` |
| `timestamp($name)` | Метка времени | `$table->timestamp('created_at')` |
| `foreign($column)` | Внешний ключ | `$table->foreign('user_id')` |
| `unique(...$columns)` | Уникальное ограничение | `$table->unique('email')` |
| `index(...$columns)` | Индекс | `$table->index('last_name')` |

## Примеры

### Сложный запрос с построителем

```php
$results = $db->table('orders')
    ->select('orders.id', 'customers.name', 'orders.total')
    ->join('customers', 'orders.customer_id', '=', 'customers.id')
    ->where('orders.status', 'completed')
    ->whereBetween('orders.created_at', ['2023-01-01', '2023-12-31'])
    ->orderBy('orders.total', 'DESC')
    ->limit(10)
    ->get();
```

### Пакетная вставка данных

```php
$data = [
    ['name' => 'Alice', 'email' => 'alice@example.com'],
    ['name' => 'Bob', 'email' => 'bob@example.com'],
    ['name' => 'Charlie', 'email' => 'charlie@example.com'],
];

$db->table('users')->insert($data);
```

### Агрегатные функции

```php
$stats = $db->table('orders')
    ->selectRaw('COUNT(*) as total_orders')
    ->selectRaw('SUM(total) as total_revenue')
    ->selectRaw('AVG(total) as average_order')
    ->where('status', 'completed')
    ->first();
```

## Исключения

Компонент использует стандартные PDO-исключения и дополняет их:

### `Flexis\Database\Exceptions\ConnectionException`
**Возникает при:**  
- Ошибках подключения к базе данных
- Неверных параметрах подключения
- Недоступности сервера БД

**Пример обработки:**
```php
try {
    $db->connect([...]);
} catch (ConnectionException $e) {
    // Логирование и уведомление администратора
    error_log("Database connection failed: " . $e->getMessage());
    sendAlertToAdmin($e);
}
```

### `Flexis\Database\Exceptions\QueryException`
**Возникает при:**  
- Синтаксических ошибках в SQL-запросах
- Нарушении ограничений БД (уникальность, внешние ключи)
- Попытке доступа к несуществующей таблице или столбцу

**Пример обработки:**
```php
try {
    $db->query('INVALID SQL QUERY');
} catch (QueryException $e) {
    // Пользовательское сообщение об ошибке
    echo "Ошибка выполнения запроса: " . $e->getMessage();
    
    // Дополнительная информация для разработчика
    error_log("SQL error: " . $e->getSql());
}
```

### `Flexis\Database\Exceptions\TransactionException`
**Возникает при:**  
- Конфликтах транзакций (deadlocks)
- Попытке подтвердить или откатить несуществующую транзакцию
- Ошибках фиксации транзакции

**Пример обработки:**
```php
try {
    $db->beginTransaction();
    // Критичные операции
    $db->commit();
} catch (TransactionException $e) {
    $db->rollback();
    echo "Транзакция не выполнена: " . $e->getMessage();
}
```

### Особенности обработки:
1. Все исключения наследуют от `\PDOException`
2. Содержат дополнительную диагностическую информацию:
   - Текст SQL-запроса
   - Привязанные параметры
   - Код ошибки СУБД
3. Поддерживают цепочки исключений:
```php
try {
    // Код, работающий с БД
} catch (QueryException $e) {
    throw new AppException("Database operation failed", 0, $e);
}
```

## Лучшие практики

### Безопасность
```php
// ❌ Уязвимо к SQL-инъекциям
$db->query("SELECT * FROM users WHERE email = '$email'");

// ✅ Безопасно с привязкой параметров
$db->select("SELECT * FROM users WHERE email = :email", ['email' => $email]);
```

### Производительность
```php
// Используйте транзакции для групповых операций
$db->transaction(function ($db) use ($largeDataset) {
    foreach ($largeDataset as $record) {
        $db->table('records')->insert($record);
    }
});
```

### Совместимость
```php
// Используйте построитель запросов для кросс-платформенных запросов
$db->table('users')
    ->where('created_at', '>', '2023-01-01')
    ->update(['status' => 'active']);

// Вместо специфичного SQL
// SQLite: UPDATE users SET status = 'active' WHERE created_at > '2023-01-01'
// MySQL:  UPDATE `users` SET `status` = 'active' WHERE `created_at` > '2023-01-01'
```