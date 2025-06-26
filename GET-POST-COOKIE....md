### Flexis Input Framework

---

#### **Преимущества фреймворка**
1. **Унифицированный интерфейс** - единый подход к работе со всеми типами входных данных (GET, POST, COOKIE, JSON и др.)
2. **Безопасность по умолчанию** - автоматическая фильтрация всех входных данных
3. **Гибкая конфигурация** - настраиваемые фильтры и параметры обработки
4. **Совместимость** - поддержка старых версий PHP (включая адаптацию для setcookie)
5. **Расширяемость** - простая интеграция кастомных фильтров и обработчиков
6. **Автоматическая обработка** - интеллектуальное декодирование JSON и структуризация файлов
7. **Статическая типизация** - строгая типизация методов для предотвращения ошибок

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

### Класс `Input`

#### **Ключевые методы:**
1. **`get(string $name, mixed $default = null, string $filter = 'cmd'): mixed`**  
   ```php
   $input = new Input($_POST);
   $email = $input->get('email', 'default@example.com', 'email');
   ```

2. **`getArray(array $vars = [], mixed $datasource = null): array`**  
   Рекурсивная фильтрация сложных структур.  
   ```php
   $data = $input->getArray([
       'id' => 'int',
       'profile' => [
           'name' => 'string',
           'age' => 'uint'
       ],
       'tags' => ['array']
   ]);
   ```

3. **`getInputForRequestMethod(): self`**  
   ```php
   $request = $input->getInputForRequestMethod();
   if ($input->getMethod() === 'POST') {
       $data = $request->getArray(['content' => 'html']);
   }
   ```

4. **Динамические фильтры через магические методы**  
   ```php
   $id = $input->getInt('id');        // Фильтр integer
   $price = $input->getFloat('price'); // Фильтр float
   $html = $input->getHtml('content'); // Фильтр HTML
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