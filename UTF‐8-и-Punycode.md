# Пакет Flexis Framework String

**Назначение пакета:**  
Предоставляет набор инструментов для работы со строками, включая поддержку UTF-8, преобразование регистров, нормализацию, работу с Punycode, словоизменение (инфлексию) и манипуляции с URL/email. Решает задачи:
- Безопасная обработка многобайтовых строк (UTF-8).
- Трансформация стилей написания (camelCase, snake_case и др.).
- Конвертация доменов и email между UTF-8 и Punycode.
- Определение форм слов (единственное/множественное число).

---

# Класс `Inflector`
**Назначение:** Управление словоформами (единственное/множественное число) и проверка свойств слов.

## Основные методы:
1. **`addCountableRule(mixed $data)`**  
   Добавляет слова, которые считаются "счётными" (не изменяются по числам).  
   ```php
   $inflector->addCountableRule('downloads'); // Теперь "downloads" не склоняется
   ```

2. **`isCountable(string $word): bool`**  
   Проверяет, является ли слово счётным.  
   ```php
   $inflector->isCountable('id'); // true
   ```

3. **`isPlural(string $word): bool`**  
   Определяет, стоит ли слово во множественном числе.  
   ```php
   $inflector->isPlural('books'); // true (если 'book' → 'books')
   ```

4. **`isSingular(string $word): bool`**  
   Проверяет форму единственного числа.  
   ```php
   $inflector->isSingular('book'); // true
   ```

---

# Класс `Normalise`
**Назначение:** Преобразование строк между разными стилями написания.

## Основные методы:
1. **`fromCamelCase(string $input, bool $grouped)`**  
   Разбивает camelCase на слова.  
   ```php
   Normalise::fromCamelCase('helloWorld', true); // ['hello', 'World']
   ```

2. **`toCamelCase(string $input)`**  
   Конвертирует строку в camelCase.  
   ```php
   Normalise::toCamelCase('hello world'); // 'HelloWorld'
   ```

3. **`toDashSeparated(string $input)`**  
   Преобразует в kebab-case.  
   ```php
   Normalise::toDashSeparated('Hello World'); // 'hello-world'
   ```

4. **`toUnderscoreSeparated(string $input)`**  
   Конвертирует в snake_case.  
   ```php
   Normalise::toUnderscoreSeparated('Hello World'); // 'hello_world'
   ```

5. **`toVariable(string $input)`**  
   Создает имя переменной (camelCase с маленькой буквы).  
   ```php
   Normalise::toVariable('user-name'); // 'userName'
   ```

---

# Класс `PunycodeHelper`
**Назначение:** Конвертация доменов и email между UTF-8 и Punycode (IDN).

## Основные методы:
1. **`urlToPunycode(string $uri)`**  
   Преобразует UTF-8 URL в Punycode.  
   ```php
   PunycodeHelper::urlToPunycode('https://пример.рф'); 
   // 'https://xn--e1afmkfd.xn--p1ai'
   ```

2. **`urlToUTF8(string $uri)`**  
   Восстанавливает Punycode URL в UTF-8.  
   ```php
   PunycodeHelper::urlToUTF8('https://xn--e1afmkfd.xn--p1ai');
   // 'https://пример.рф'
   ```

3. **`emailToPunycode(string $email)`**  
   Конвертирует email с UTF-8 доменом в Punycode.  
   ```php
   PunycodeHelper::emailToPunycode('user@пример.рф');
   // 'user@xn--e1afmkfd.xn--p1ai'
   ```

---

# Класс `StringHelper`
**Назначение:** UTF-8 безопасные аналоги стандартных функций PHP для работы со строками.

## Основные методы:
1. **`increment(string $string, ?string $style, int $n)`**  
   Генерирует уникальные имена через добавление суффикса.  
   ```php
   StringHelper::increment('file', 'dash'); // 'file-2'
   ```

2. **`strtolower(string $str)`**  
   Аналог `strtolower()` для UTF-8.  
   ```php
   StringHelper::strtolower('Привет'); // 'привет'
   ```

3. **`substr(string $str, int $offset, ?int $length)`**  
   Безопасная подстрока для UTF-8.  
   ```php
   StringHelper::substr('こんにちは', 2, 3); // 'にちは'
   ```

4. **`is_ascii(string $str)`**  
   Проверяет, содержит ли строка только ASCII-символы.  
   ```php
   StringHelper::is_ascii('Hello'); // true
   ```

5. **`transcode(string $source, string $fromEncoding, string $toEncoding)`**  
   Перекодирует строку между кодировками.  
   ```php
   StringHelper::transcode('Текст', 'UTF-8', 'Windows-1251');
   ```

---

# Примеры использования
## Нормализация строки
```php
$input = "user_profile";
$camelCase = Normalise::toCamelCase($input); // 'UserProfile'
$variable = Normalise::toVariable($input); // 'userProfile'
```

## Работа с IDN доменами
```php
$utf8Url = 'https://россия.рф';
$punyUrl = PunycodeHelper::urlToPunycode($utf8Url); 
// 'https://xn--h1alffa9f.xn--p1ai'
```

## Безопасная обработка UTF-8
```php
$str = '日本語';
$length = StringHelper::strlen($str); // 3 (не байтов!)
$upper = StringHelper::strtoupper($str); // '日本語' (регистр не меняется)
```

---

# Особенности пакета:
- **Локализация:** Учитывает языковые правила при работе со строками.
- **Безопасность:** Корректно обрабатывает многобайтовые символы.
- **Расширяемость:** Позволяет добавлять пользовательские правила для словоизменения.
- **Интеграция:** Совместим со стандартами PHP и библиотекой Doctrine Inflector.

Пакет идеален для проектов с интернационализацией, работающих с многобайтовыми строками и IDN доменами.