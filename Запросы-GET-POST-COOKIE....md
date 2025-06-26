## Flexis Input Framework

---

### Класс `Input`  
**Базовый класс для работы с входными данными**  
Абстрактный слой для унифицированного доступа и обработки данных из различных источников (GET, POST, COOKIE и др.). Реализует интерфейс `Countable`.

---

#### **Свойства (динамическое создание объектов):**
```php
// Доступ к подсистемам через свойства
$input->get;     // Объект для GET-параметров
$input->post;    // Объект для POST-данных
$input->cookie;  // Объект для работы с cookie
$input->files;   // Объект для загруженных файлов
$input->json;    // Объект для JSON-данных
$input->server;  // Объект для серверных переменных
$input->env;     // Объект для переменных окружения
```

---

#### **Фильтрующие методы (магические вызовы):**
```php
// Базовый синтаксис: 
// $input->get{FilterType}('param_name', $default = null);

// Примеры использования:
$id        = $input->getInt('id', 0);          // Целое число: 42
$age       = $input->getUint('age', 18);        // Беззнаковое целое: 25
$price     = $input->getFloat('price', 0.0);    // Число с плавающей точкой: 19.99
$isActive  = $input->getBool('active', false);  // Булево значение: true
$username  = $input->getUsername('login', '');  // Логин пользователя: "john_doe123"
$rawData   = $input->getRaw('payload', null);   // Нефильтрованные данные
```

**Поддерживаемые фильтры:**
| Метод               | Фильтр     | Возвращаемый тип | Пример значения       |
|---------------------|------------|------------------|-----------------------|
| `getInt()`          | `int`      | integer          | `-15`, `0`, `42`     |
| `getUint()`         | `uint`     | integer          | `0`, `100`           |
| `getFloat()`        | `float`    | float            | `3.14`, `-0.5`       |
| `getBool()`         | `bool`     | boolean          | `true`, `false`      |
| `getWord()`         | `word`     | string           | "Hello"              |
| `getAlnum()`        | `alnum`    | string           | "abc123"             |
| `getCmd()`          | `cmd`      | string           | "my-command_v1"      |
| `getBase64()`       | `base64`   | string           | "SGVsbG8gd29ybGQ="   |
| `getString()`       | `string`   | string           | "Any text"           |
| `getHtml()`         | `html`     | string           | `<b>Safe</b> HTML`   |
| `getPath()`         | `path`     | string           | "/home/user/file.txt"|
| `getUsername()`     | `username` | string           | "user_42"            |
| `getRaw()`          | -          | mixed            | Исходное значение    |

---

#### **Основные методы:**

1. **`get(string $name, mixed $default = null, string $filter = 'cmd'): mixed`**  
   Возвращает отфильтрованное значение.  
   ```php
   // Получить email с валидацией
   $email = $input->get('email', 'default@example.com', 'email');
   
   // Эквивалентно:
   $email = $input->getString('email', 'default@example.com');
   ```

2. **`set(string $name, mixed $value): void`**  
   Устанавливает значение в источник данных.  
   ```php
   $input->set('page', 1); // Установка значения
   ```

3. **`def(string $name, mixed $value): void`**  
   Устанавливает значение по умолчанию, если параметр отсутствует.  
   ```php
   $input->def('items_per_page', 25); // Установит 25, если параметр не передан
   ```

4. **`exists(string $name): bool` | `has(string $name): bool`**  
   Проверяет наличие параметра.  
   ```php
   if ($input->has('auth_token')) {
       // Логика обработки токена
   }
   ```

5. **`getArray(array $vars = [], mixed $datasource = null): array`**  
   Рекурсивная фильтрация сложных структур.  
   ```php
   $data = $input->getArray([
       'id' => 'int',
       'profile' => [
           'name' => 'string',
           'age' => 'uint'
       ],
       'tags' => ['array'] // Фильтр для массива
   ]);
   ```

6. **`getInputForRequestMethod(): self`**  
   Возвращает объект для текущего HTTP-метода.  
   ```php
   $requestData = $input->getInputForRequestMethod();
   if ($requestData->getMethod() === 'POST') {
       $form = $requestData->getArray(['title' => 'string']);
   }
   ```

7. **`getMethod(): string`**  
   Возвращает HTTP-метод запроса в верхнем регистре.  
   ```php
   $method = $input->getMethod(); // 'GET', 'POST', 'PUT', etc.
   ```

---

#### **Примеры использования:**

**Обработка формы:**
```php
// Инициализация
$input = new Input();

// Безопасное получение данных
$formData = $input->post->getArray([
    'name' => 'string',
    'email' => 'email',
    'age' => 'uint',
    'interests' => ['array'] // Массив строк
]);

// Установка cookie
$input->cookie->set('form_submitted', 1, [
    'expires' => time() + 3600,
    'httponly' => true
]);
```

**REST API обработчик:**
```php
$apiInput = $input->getInputForRequestMethod();

switch ($apiInput->getMethod()) {
    case 'GET':
        $data = $apiInput->get->getArray(['id' => 'int']);
        break;
    case 'POST':
        $data = $apiInput->json->getArray(['title' => 'string']);
        break;
    case 'DELETE':
        $id = $apiInput->get->getInt('id');
        // Логика удаления
        break;
}
```

**Работа с файлами:**
```php
if ($file = $input->files->get('document')) {
    if ($file['error'] === UPLOAD_ERR_OK) {
        $filename = $input->filter->clean($file['name'], 'path');
        move_uploaded_file($file['tmp_name'], "/uploads/{$filename}");
    }
}
```

---

### Преимущества класса:
1. **Единый интерфейс** для всех типов входных данных
2. **Автоматическая фильтрация** против XSS и инъекций
3. **Динамическое создание** объектов-источников (GET/POST/etc.)
4. **Поддержка сложных структур** через рекурсивную фильтрацию
5. **Гибкая настройка** через кастомные фильтры
6. **Совместимость** с различными форматами данных (JSON, формы, файлы)
7. **Безопасные значения по умолчанию** через `def()`

---

### Класс `Cookie`

#### **Методы:**
1. **`__construct(?array $source = null, array $options = [])`**  
   Инициализирует объект cookie.  
   ```php
   $cookie = new Cookie(); // Использует $_COOKIE
   $customCookie = new Cookie(['test' => 'value'], ['filter' => new CustomFilter()]);
   ```

2. **`set(string $name, mixed $value, array $options = []): void`**  
   Устанавливает cookie с поддержкой современных параметров.  
   ```php
   $cookie->set('session', 'a1b2c3', [
       'expires' => time() + 86400,
       'path' => '/admin',
       'samesite' => 'Strict',
       'httponly' => true
   ]);
   ```

---

### Класс `Files`

#### **Методы:**
1. **`__construct(?array $source = null, array $options = [])`**  
   ```php
   $files = new Files(); // Использует $_FILES
   ```

2. **`get(string $name, mixed $default = null, string $filter = 'cmd'): mixed`**  
   Автоматически нормализует структуру файлов.  
   ```php
   // Для одиночной загрузки
   $avatar = $files->get('avatar');
   
   // Для множественных файлов
   $gallery = $files->get('gallery');
   /* Возвращает:
   [
       [
           'name' => 'photo1.jpg',
           'type' => 'image/jpeg',
           'tmp_name' => '/tmp/php123.tmp',
           'error' => 0,
           'size' => 10240
       ],
       [
           'name' => 'photo2.png',
           ...
       ]
   ]
   */
   ```

---

### Класс `Json`

#### **Методы:**
1. **`__construct(?array $source = null, array $options = [])`**  
   Автоматическое декодирование JSON-запросов.  
   ```php
   $json = new Json(); // Автоматически обрабатывает php://input
   ```

2. **`getRaw(): string`**  
   ```php
   $rawData = $json->getRaw();
   // '{"user":{"id":123,"email":"test@example.com"}}'
   ```

---

### Пример комплексного использования

```php
// Инициализация
$input = new Input();

// Работа с разными источниками
$search = $input->get->getString('q', '');
$authToken = $input->cookie->get('token', '', 'alnum');
$userData = $input->json->getArray(['id' => 'int', 'email' => 'email']);

// Обработка файлов
if ($input->files->has('avatar')) {
    $avatar = $input->files->get('avatar');
    if ($avatar['error'] === UPLOAD_ERR_OK) {
        move_uploaded_file($avatar['tmp_name'], '/uploads/'.$avatar['name']);
    }
}

// Безопасная установка cookie
$input->cookie->set('last_action', time(), [
    'expires' => time() + 3600,
    'httponly' => true,
    'samesite' => 'Lax'
]);

// Автоматическая обработка запроса
$requestHandler = $input->getInputForRequestMethod();
$params = match($requestHandler->getMethod()) {
    'GET' => $requestHandler->getArray(['page' => 'int']),
    'POST' => $requestHandler->getArray(['data' => 'json']),
    default => []
};
```

---

### Сравнение с нативным подходом

**Обычный PHP:**
```php
$id = isset($_GET['id']) ? (int) $_GET['id'] : 0;
$cookie = $_COOKIE['test'] ?? '';
$file = $_FILES['doc'] ?? null;

// JSON обработка
$json = json_decode(file_get_contents('php://input'), true);
$email = filter_var($json['email'] ?? '', FILTER_VALIDATE_EMAIL);
```

**С Flexis Input:**
```php
$id = $input->get->getInt('id');
$cookie = $input->cookie->get('test', '', 'cmd');
$file = $input->files->get('doc');
$email = $input->json->get('email', '', 'email');
```

**Преимущества:**
1. Единообразный синтаксис для всех источников данных
2. Автоматическая фильтрация и валидация
3. Безопасная обработка сложных структур
4. Встроенная поддержка современных стандартов (SameSite для cookie)
5. Централизованное управление источниками данных

---

### Рекомендации по использованию

1. **Для веб-форм:**  
   ```php
   $formData = $input->post->getArray([
       'name' => 'string',
       'email' => 'email',
       'preferences' => ['array']
   ]);
   ```

2. **Для API:**  
   ```php
   $apiInput = $input->getInputForRequestMethod();
   $data = $apiInput->getArray($this->getValidationSchema());
   ```

3. **Пользовательские фильтры:**  
   ```php
   class CustomFilter extends InputFilter {
       public function clean($value, $filter) {
           if ($filter === 'custom') {
               return $this->customSanitization($value);
           }
           return parent::clean($value, $filter);
       }
   }
   
   $input = new Input(null, ['filter' => new CustomFilter()]);
   $value = $input->get('param', null, 'custom');
   ```

4. **Безопасное использование файлов:**  
   ```php
   if ($file = $input->files->get('document')) {
       if ($file['error'] === UPLOAD_ERR_OK) {
           $ext = pathinfo($file['name'], PATHINFO_EXTENSION);
           if (in_array($ext, ['pdf', 'docx'])) {
               // Обработка файла
           }
       }
   }
   ```

Фреймворк обеспечивает промышленные стандарты безопасности при работе с входными данными, значительно сокращая boilerplate-код и предотвращая распространенные уязвимости.