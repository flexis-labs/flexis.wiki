# Пакет Flexis Framework Registry

---

## **Обзор**
Пакет предоставляет систему реестра для гибкого хранения и управления данными в различных форматах (INI, JSON, XML, YAML, PHP). Реестр поддерживает древовидную структуру данных с настраиваемым разделителем путей, загрузку/сохранение из разных источников и реализует стандартные интерфейсы PHP.

---

## **Ключевые Возможности**
1. **Хранение данных**:
   - Древовидная структура с разделителем (по умолчанию `.`).
   - Поддержка вложенных объектов и массивов.
2. **Форматы данных**:
   - Поддержка INI, JSON, XML, YAML, PHP.
   - Автоматическое определение формата при загрузке.
3. **Операции**:
   - Установка/получение/удаление значений по пути.
   - Слияние реестров, извлечение подреестров.
   - Рекурсивное преобразование в массивы/объекты.
4. **Интерфейсы**:
   - `ArrayAccess`, `IteratorAggregate`, `Countable`, `JsonSerializable`.
5. **Валидация**:
   - Обработка ошибок форматов (например, невалидный JSON).

---

## **Основные Классы**

| Класс               | Описание                                                                 |
|---------------------|--------------------------------------------------------------------------|
| `Registry`          | Основной класс для работы с данными. Реализует интерфейсы доступа.      |
| `Factory`           | Фабрика для создания объектов-форматеров (INI, JSON и т.д.).            |
| `FormatInterface`   | Интерфейс для форматеров (методы `objectToString`, `stringToObject`).   |
| Форматтеры (`Ini`, `Json`, и др.) | Преобразуют данные между объектами и строковыми представлениями.      |

---

## **Примеры Использования**

### 1. Создание реестра и базовые операции
```php
use Flexis\Registry\Registry;

$registry = new Registry();
$registry->set('app.name', 'MyApp');
$registry->set('app.version', '1.0.0');
$registry->set('database.host', 'localhost');

echo $registry->get('app.name'); // MyApp
echo $registry->get('database.host'); // localhost

// Удаление значения
$registry->remove('app.version');
```

### 2. Загрузка данных из файла (JSON)
```php
$registry = new Registry();
$registry->loadFile('config.json', 'JSON');

echo $registry->get('app.name'); // Значение из JSON-файла
```

### 3. Экспорт данных в INI
```php
$iniString = $registry->toString('INI', [
    'supportArrayValues' => true,
    'processSections' => true
]);
echo $iniString;
```
**Вывод**:
```ini
[app]
name="MyApp"
version="1.0.0"

[database]
host="localhost"
```

### 4. Работа с массивами
```php
$registry->append('app.tags', 'php');
$registry->append('app.tags', 'registry');

print_r($registry->get('app.tags'));
```
**Вывод**:
```php
Array ( [0] => php [1] => registry )
```

### 5. Слияние реестров
```php
$anotherRegistry = new Registry(['app' => ['theme' => 'dark']]);
$registry->merge($anotherRegistry);

echo $registry->get('app.theme'); // dark
```

### 6. Экспорт в XML
```php
$xml = $registry->toString('XML', ['name' => 'config']);
echo $xml;
```
**Вывод**:
```xml
<?xml version="1.0"?>
<config>
  <node name="app" type="object">
    <node name="name" type="string">MyApp</node>
    <node name="theme" type="string">dark</node>
  </node>
</config>
```

### 7. Использование ArrayAccess
```php
$registry['user'] = ['name' => 'Alice'];
echo $registry['user.name']; // Alice
```

### 8. Преобразование в плоский массив
```php
$flatArray = $registry->flatten('_');
print_r($flatArray);
```
**Вывод**:
```php
Array (
    [app_name] => MyApp
    [app_theme] => dark
    [user_name] => Alice
)
```

---

## **Особенности Форматов**
| Формат | Особенности                                                                 |
|--------|-----------------------------------------------------------------------------|
| **INI**| Поддержка секций, массивов, автоматическое определение типов (булевы, числа). |
| **JSON**| Автоматический fallback на INI при ошибках.                                  |
| **XML** | Сохранение типов данных (строки, числа, массивы).                           |
| **YAML**| Требует установки `symfony/yaml`.                                           |
| **PHP** | Генерация классов для экспорта (импорт не поддерживается).                  |

---

## **Обработка Ошибок**
- При загрузке невалидного JSON:
  ```php
  try {
      $registry->loadString('{"invalid": json}', 'JSON');
  } catch (\RuntimeException $e) {
      echo $e->getMessage(); // Ошибка декодирования данных JSON...
  }
  ```
- При отсутствии класса YAML:
  ```php
  // Выбрасывает исключение, если symfony/yaml не установлен.
  ```

---

## **Заключение**
Пакет `Flexis\Registry` предоставляет универсальный инструмент для управления конфигурациями и данными с поддержкой множества форматов и операций. Гибкость настройки (разделители путей, рекурсивное слияние) делает его пригодным для сложных сценариев, а реализация стандартных интерфейсов PHP упрощает интеграцию.