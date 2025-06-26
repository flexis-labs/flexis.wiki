# Flexis Uri Framework

## Назначение
Flexis Uri Framework предоставляет набор классов для работы с URI (Uniform Resource Identifier) в PHP-приложениях. 

Ключевые возможности:
- Разбор URI на компоненты (схема, хост, путь, параметры и т.д.)
- Генерация строки URI из компонентов
- Управление параметрами запроса
- Поддержка изменяемых и неизменяемых URI
- Безопасная обработка UTF-8

---

## Классы
1. AbstractUri - абстрактный базовый класс, реализующий общую логику работы с URI.
2. Uri - изменяемый класс, наследующий от AbstractUri и добавляющий методы для изменения URI.
3. UriImmutable - неизменяемая версия AbstractUri.
4. UriHelper - вспомогательный класс с безопасной версией parse_url для UTF-8.
5. UriInterface - интерфейс, который реализуют все классы URI.

```php
// Создание URI из строки и получение его частей
    $uri = new Uri('https://user:pass@example.com:8080/path?arg=value#anchor');
    echo $uri->getScheme(); // 'https'
    echo $uri->getUser();   // 'user'
    echo $uri->getPass();   // 'pass'
    echo $uri->getHost();   // 'example.com'
    echo $uri->getPort();   // 8080
    echo $uri->getPath();   // '/path'
    echo $uri->getQuery();  // 'arg=value'
    echo $uri->getFragment(); // 'anchor'
```

---

# Класс `AbstractUri`
**Назначение**: Базовый класс для работы с URI. Реализует общую логику разбора, валидации и генерации URI.

## Ключевые методы:
1. **`__construct(?string $uri = null)`**  
   Инициализирует объект URI. При передаче строки автоматически вызывает парсинг.
   ```php
   $uri = new AbstractUri('https://example.com/path?param=value');
   ```

2. **`__toString(): string`**  
   Возвращает полную строку URI (аналогично `toString()`).
   ```php
   echo $uri; // https://example.com/path?param=value
   ```

3. **`toString(array $parts): string`**  
   Генерирует URI, включая только указанные части.
   ```php
   echo $uri->toString(['scheme', 'host']); // https://example.com
   ```

4. **`getQuery(bool $toArray): string|array`**  
   Возвращает строку запроса или массив параметров.
   ```php
   $uri->getQuery(); // 'param=value'
   $uri->getQuery(true); // ['param' => 'value']
   ```

5. **`cleanPath(string $path): string`**  
   Нормализует путь (удаляет `//`, `/./`, `/../`).
   ```php
   $this->cleanPath('/foo//bar/../baz'); // /foo/baz
   ```

---

# Класс `Uri` (Изменяемый)
**Назначение**: Расширяет `AbstractUri`, добавляя методы для изменения компонентов URI.

## Ключевые методы:
1. **`setVar(string $name, string $value): ?string`**  
   Устанавливает параметр запроса. Возвращает старое значение.
   ```php
   $uri->setVar('page', 2); // ?param=value&page=2
   ```

2. **`setQuery(array|string $query): void`**  
   Заменяет все параметры запроса.
   ```php
   $uri->setQuery(['new' => 'data']); // ?new=data
   ```

3. **Методы изменения компонентов**  
   Возвращают `$this` для цепочки вызовов.
   ```php
   $uri->setScheme('http')
       ->setHost('test.com')
       ->setPath('/new-path');
   ```

---

# Класс `UriImmutable` (Неизменяемый)
**Назначение**: Реализует иммутабельную версию URI. Запрещает изменение свойств после создания.

## Особенности:
- При попытке изменения выбрасывает `BadMethodCallException`.
- Наследует всю функциональность `AbstractUri`.
- Гарантирует целостность данных в многопоточной среде.

```php
$immutableUri = new UriImmutable('https://example.com');
$immutableUri->setHost('test'); // Ошибка! Объект неизменяем.
```

---

# Класс `UriHelper`
**Назначение**: Вспомогательные методы для безопасной работы с UTF-8 в URI.

## Ключевой метод:
**`parse_url(string $url): array|false`**  
Аналог стандартного `parse_url()` с поддержкой UTF-8 и резервированных символов.
```php
$parts = UriHelper::parse_url('https://пример.рф/path');
// ['scheme' => 'https', 'host' => 'пример.рф', 'path' => '/path']
```

---

# Интерфейс `UriInterface`
**Назначение**: Определяет контракт для всех классов URI. Содержит:
- Константы для частей URI (например, `SCHEME`, `QUERY`).
- Методы для чтения компонентов URI (`getScheme()`, `getQuery()`).
- Метод проверки SSL (`isSsl()`).

```php
interface UriInterface {
    public const SCHEME = 1;
    public const QUERY = 64;
    public function getScheme(): ?string;
    public function isSsl(): bool;
    // ...
}
```

---

# Примеры использования
## Создание и изменение URI
```php
// Создание изменяемого URI
$uri = new Uri('https://user:pass@example.com:8080/path?param=value#frag');
$uri->setScheme('http')
    ->setPort(null)
    ->setVar('new', 'data');

echo $uri; // http://user:pass@example.com/path?param=value&new=data#frag
```

## Работа с параметрами
```php
// Получение параметра
$param = $uri->getVar('param', 'default'); // 'value'

// Удаление параметра
$uri->delVar('param');
```

## Генерация части URI
```php
echo $uri->toString(['scheme', 'host']); // http://example.com
```

## Безопасный разбор UTF-8 URI
```php
$parts = UriHelper::parse_url('https://сайт.рф/путь?ключ=знач');
// [
//   'scheme' => 'https',
//   'host' => 'сайт.рф',
//   'path' => '/путь',
//   'query' => 'ключ=знач'
// ]
```

---

# Примечания
1. **Изменяемость vs Неизменяемость**:
   - Для динамической модификации URI используйте `Uri`.
   - Для передачи данных без риска изменения используйте `UriImmutable`.
2. **Безопасность**:
   - `UriHelper` корректно обрабатывает спецсимволы (`#`, `?`, `&`) и UTF-8.
3. **Нормализация путей**:
   - Автоматическая очистка путей через `cleanPath()`:
     ```php
     $uri->setPath('/foo//bar/../baz'); // Станет /foo/baz
     ```