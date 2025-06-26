# Flexis Framework Utilities

1. **ArrayHelper:** Утилиты для работы с массивами.
2. **IpHelper:** Утилиты для работы с IP-адресами.
3. **RegEx:** Утилиты для работы с регулярными выражениями.

---

## Класс `ArrayHelper`
Утилиты для работы с массивами, включая преобразования, фильтрацию и сложные операции.

### Методы:

1. **`toInteger(array $array, int|array $default = null): array`**  
   Конвертирует значения массива в целые числа.  
   ```php
   $result = ArrayHelper::toInteger(['1', '2.5', 'a']); 
   // [1, 2, 0]
   ```

2. **`toObject(array $array, string $class = 'stdClass', bool $recursive = true): object`**  
   Преобразует массив в объект указанного класса.  
   ```php
   $obj = ArrayHelper::toObject(['name' => 'John', 'age' => 25]);
   // object(stdClass)#1 (2) { ["name"]=> "John" ["age"]=> 25 }
   ```

3. **`toString(array $array, string $innerGlue = '=', string $outerGlue = ' ', bool $keepOuterKey = false): string`**  
   Форматирует массив в строку.  
   ```php
   echo ArrayHelper::toString(['id' => 5, 'name' => 'John']); 
   // 'id="5" name="John"'
   ```

4. **`getValue(ArrayAccess|array $array, string $name, mixed $default = null, string $type = ''): mixed`**  
   Извлекает значение из массива с поддержкой вложенных ключей через точку.  
   ```php
   $value = ArrayHelper::getValue(['user' => ['name' => 'John']], 'user.name');
   // 'John'
   ```

5. **`invert(array $array): array`**  
   Инвертирует ключи и значения ассоциативного массива.  
   ```php
   $inverted = ArrayHelper::invert(['group1' => [1, 2], 'group2' => [3]]);
   // [1 => 'group1', 2 => 'group1', 3 => 'group2']
   ```

---

## Класс `IpHelper`
Утилиты для работы с IP-адресами, включая валидацию и проверку диапазонов.

### Методы:

1. **`getIp(): ?string`**  
   Возвращает IP-адрес клиента.  
   ```php
   $ip = IpHelper::getIp(); // '192.168.1.1'
   ```

2. **`IPinList(string $ip, array|string $ipTable = ''): bool`**  
   Проверяет, входит ли IP в указанный диапазон или CIDR.  
   ```php
   $isInRange = IpHelper::IPinList('192.168.1.5', '192.168.1.0/24'); 
   // true
   ```

3. **`isIPv6(string $ip): bool`**  
   Проверяет, является ли адрес IPv6.  
   ```php
   $isIPv6 = IpHelper::isIPv6('2001:db8::1'); 
   // true
   ```

---

## Класс `RegEx`
Утилиты для создания и работы с регулярными выражениями.

### Методы:

1. **`match(string $regex, string $subject): array`**  
   Извлекает именованные группы из совпадения.  
   ```php
   $result = RegEx::match('/Hello (?<name>\w+)/', 'Hello John');
   // ['name' => 'John']
   ```

2. **`capture(string $regex, string $as = null): string`**  
   Создает именованную группу захвата.  
   ```php
   $pattern = RegEx::capture('\d+', 'id');
   // '(?P<id>\d+)'
   ```

3. **`anyOf(array|string $regexList): string`**  
   Генерирует альтернативы для регулярного выражения.  
   ```php
   $pattern = RegEx::anyOf(['cat', 'dog']);
   // '(?:cat|dog)'
   ```

---

## Примеры интеграции

### Фильтрация IP-адресов
```php
$userIp = IpHelper::getIp();
$allowedIps = ['192.168.1.0/24', '10.0.0.1'];

if (!IpHelper::IPinList($userIp, $allowedIps)) {
    die('Access denied!');
}
```

### Обработка данных формы
```php
$formData = ['age' => '25', 'score' => '9.5'];
$integers = ArrayHelper::toInteger($formData);
// ['age' => 25, 'score' => 9]
```

### Парсинг логов
```php
$logLine = 'Error 404: Not found';
$pattern = '/Error (?<code>\d+): (?<message>.+)/';
$result = RegEx::match($pattern, $logLine);
// ['code' => '404', 'message' => 'Not found']
```

---

**Примечание:** Все методы статические, экземпляры классов не создаются. Для работы требуется PHP 8.0+ (используются объединенные типы и строгая типизация).