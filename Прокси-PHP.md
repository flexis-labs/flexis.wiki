### Flexis Proxy Framework

---

#### **Назначение Flexis Proxy Framework**
Библиотека предоставляет инструменты для создания прокси-объектов, контролирующих доступ к данным:
- **Изменяемые прокси**: Позволяют читать/модифицировать исходные данные.
- **Прокси только для чтения**: Блокируют модификацию данных, включая вложенные структуры.

---

#### **Ключевые компоненты**

##### 1. **Базовые интерфейсы**
- `ProxyInterface`: Маркерный интерфейс для всех прокси-классов.
- `ReadOnlyProxyInterface`: Наследуется от `ProxyInterface`, маркирует прокси "только для чтения".

##### 2. **Прокси для массивов**
- **`ArrayProxy`** (изменяемый):  
  Обертка для массивов с поддержкой интерфейсов `ArrayAccess`, `Countable`, `Iterator`.  
  ```php
  $data = ['name' => 'Alice'];
  $proxy = new ArrayProxy($data);
  
  $proxy['age'] = 30; // Изменяет исходный $data
  echo count($proxy); // 2
  ```

- **`ArrayReadOnlyProxy`** (только чтение):  
  Наследует `ArrayProxy`, блокирует модификацию. Рекурсивно оборачивает вложенные структуры.  
  ```php
  $data = ['profile' => ['role' => 'admin']];
  $proxy = new ArrayReadOnlyProxy($data);
  
  echo $proxy['profile']['role']; // 'admin'
  $proxy['profile']['role'] = 'user'; // RuntimeException
  ```

##### 3. **Прокси для объектов**
- **`ObjectProxy`** (изменяемый):  
  Обеспечивает доступ к свойствам объекта и итерацию по публичным свойствам.  
  ```php
  $obj = new \stdClass();
  $obj->id = 100;
  $proxy = new ObjectProxy($obj);
  
  $proxy->name = 'Bob'; // Изменяет исходный объект
  ```

- **`ObjectReadOnlyProxy`** (только чтение):  
  Блокирует запись, рекурсивно оборачивает вложенные объекты/массивы.  
  ```php
  $obj = new \stdClass();
  $obj->settings = ['theme' => 'dark'];
  $proxy = new ObjectReadOnlyProxy($obj);
  
  echo $proxy->settings['theme']; // 'dark'
  $proxy->settings['theme'] = 'light'; // RuntimeException
  ```

---

#### **Особенности поведения**
1. **Рекурсивное проксирование** (только для чтения):
   - При доступе к вложенным массивам/объектам автоматически создаются прокси.
   - Гарантирует, что любые попытки модификации вложенных данных вызовут исключение.

2. **Типы данных**:
   - Скаляры и `null` возвращаются как есть.
   - Объекты оборачиваются в `ObjectReadOnlyProxy`.
   - Массивы оборачиваются в `ArrayReadOnlyProxy`.

3. **Исключения**:
   - При попытке модификации в режиме "только чтение" генерируется `\RuntimeException`.

---

#### **Примеры использования**
**Сценарий 1: Защита конфигурации**
```php
$config = ['db' => ['host' => 'localhost']];
$readOnlyConfig = new ArrayReadOnlyProxy($config);

// Чтение разрешено
echo $readOnlyConfig['db']['host']; // 'localhost'

// Запись заблокирована
$readOnlyConfig['db']['host'] = '127.0.0.1'; // RuntimeException
```

**Сценарий 2: Безопасный API-ответ**
```php
$apiResponse = new \stdClass();
$apiResponse->data = ['users' => [/* ... */]];
$safeResponse = new ObjectReadOnlyProxy($apiResponse);

// Данные доступны, но защищены от изменений
foreach ($safeResponse->data['users'] as $user) { ... }
```

**Сценарий 3: Изменяемый контекст**
```php
$session = [];
$sessionProxy = new ArrayProxy($session);

// Свободная модификация данных
$sessionProxy['user_id'] = 123;
unset($sessionProxy['temp_data']);
```

---

#### **Принципы работы**
- **Передача по ссылке**:  
  `ArrayProxy` принимает массив по ссылке — изменения затрагивают исходные данные.
- **Ленивая инициализация**:  
  Прокси для вложенных структур создаются только при обращении.
- **Совместимость с интерфейсами PHP**:  
  Поддержка `ArrayAccess`, `Iterator`, `Countable` обеспечивает привычное взаимодействие.

---

#### **Ограничения**
- Для объектов итерируются только **публичные свойства**.
- Изменяемые прокси не рекурсивны: вложенные структуры не автоматизируются.