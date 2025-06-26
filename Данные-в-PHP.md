# Пакет Flexis Data Framework

**Для чего это нужно?**  
Flexis Data Framework предоставляет удобные инструменты для работы с данными в PHP:  
- **`DataObject`** — позволяет работать с данными как со свойствами объекта, поддерживает рекурсивное преобразование в массивы/JSON.  
- **`DataSet`** — коллекция для управления множеством `DataObject` с возможностью пакетных операций.  

**Где можно использовать?**  
1. **ORM и базы данных** – для представления записей БД в виде объектов.  
2. **API и веб-разработка** – сериализация данных в JSON, работа с REST/SOAP.  
3. **Конфигурации** – хранение настроек в объектах с удобным доступом.  
4. **Коллекции данных** – обработка списков (фильтрация, массовое обновление).  
5. **Тестирование** – создание mock-объектов с гибкой структурой.  

**Примеры:**  
- Данные пользователя (`DataObject`).  
- Список товаров в корзине (`DataSet`).  
- Конфигурация приложения (`DataObject` с вложенными свойствами).  

Фреймворк упрощает работу с данными, избегая ручного преобразования типов и обеспечивая чистый ООП-стиль.

---

## **1. DumpableInterface**
Интерфейс для объектов, поддерживающих рекурсивное преобразование в `stdClass` или массив.

**Методы:**
```php
public function dump(int $depth = 3, ?SplObjectStorage $dumped = null): stdClass|array;
```
- **`depth`**: Глубина рекурсии (0 = без рекурсии).
- **`dumped`**: Хранилище обработанных объектов для избежания циклов.

---

## **2. DataObject**
Класс для работы с данными через свойства объекта. Реализует `DumpableInterface`, `IteratorAggregate`, `JsonSerializable`, `Countable`.

**Основные методы:**
```php
public function __construct(mixed $properties = []);
public function bind(mixed $properties, bool $updateNulls = true): self;
public function dump(int $depth = 3, SplObjectStorage $dumped = null): \stdClass;
public function jsonSerialize(): \stdClass;
public function count(): int;
```

**Примеры использования:**
```php
use Flexis\Data\DataObject;

// Создание объекта
$user = new DataObject(['name' => 'John', 'age' => 30]);

// Доступ к свойствам
echo $user->name; // "John"
$user->email = 'john@example.com';

// Привязка данных
$user->bind(['age' => 31, 'city' => 'New York']);

// Рекурсивный дамп
$dump = $user->dump(2);

// JSON-сериализация
$json = json_encode($user);

// Итерация по свойствам
foreach ($user as $key => $value) {
    echo "$key: $value\n";
}

// Подсчёт свойств
echo count($user); // 3
```

---

## **3. DataSet**
Класс-коллекция объектов `DataObject`. Реализует `DumpableInterface`, `ArrayAccess`, `Countable`, `Iterator`.

**Основные методы:**
```php
public function __construct(array $objects = []);
public function toArray(bool $associative = true, ...$keys): array;
public function dump(int $depth = 3, SplObjectStorage $dumped = null): array;
public function jsonSerialize(): array;
public function clear(): DataSet;
public function getObjectsKeys(string $type = 'all'): array;
```

**Примеры использования:**
```php
use Flexis\Data\DataObject;
use Flexis\Data\DataSet;

// Создание коллекции
$users = new DataSet([
    new DataObject(['id' => 1, 'name' => 'John']),
    new DataObject(['id' => 2, 'name' => 'Jane'])
]);

// Доступ к объектам
echo $users[0]->name; // "John"
$users[] = new DataObject(['id' => 3, 'name' => 'Doe']);

// Вызов метода для всех объектов
$names = $users->__call('getName', []); // Вызывает getName() для каждого

// Установка свойства для всех
$users->status = 'active'; // Устанавливает свойство `status`

// Преобразование в массив
$array = $users->toArray(true, 'id', 'name');

// JSON-сериализация
$json = json_encode($users);

// Фильтрация ключей
$commonKeys = $users->getObjectsKeys('common'); // Ключи, существующие во всех объектах

// Очистка коллекции
$users->clear();
```

---

## **Особенности**
1. **DataObject**:
   - Автоматическая обработка свойств через магические методы.
   - Рекурсивное преобразование вложенных объектов при дампе.
   - Поддержка JSON-сериализации.

2. **DataSet**:
   - Работа с коллекцией как с массивом (`ArrayAccess`).
   - Пакетные операции над объектами (установка свойств, вызов методов).
   - Гибкое преобразование в массивы с выбором свойств.

---

**Примечание**: Для корректной работы убедитесь, что все объекты в `DataSet` являются экземплярами `DataObject`.