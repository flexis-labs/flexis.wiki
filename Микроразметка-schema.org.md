# Техническая документация: Flexis Microdata Framework

## Назначение
Класс `Microdata` предоставляет инструменты для генерации семантической микроразметки данных по стандарту [Schema.org](https://schema.org). Он автоматически обрабатывает типы, свойства, вложенные структуры и форматирование HTML, упрощая интеграцию семантических данных в веб-страницы. 

**Основные возможности:**
- Автоматическая загрузка словаря Schema.org
- Валидация типов и свойств
- Поддержка вложенных объектов
- Генерация HTML-тегов (`span`, `div`, `meta`)
- Резервные значения (fallback) при отсутствии свойств
- Контроль вывода (включение/отключение)

---

# Примеры использования

## 1. Базовая разметка свойства
```php
$md = new Microdata('Product');
$md->property('name')->content('Samsung Galaxy S25 Ultra');
echo $md->display();
```
**Вывод:**  
```html
<span itemprop="name">Samsung Galaxy S25 Ultra</span>
```

---

## 2. Вложенная структура (бренд товара)
```php
$md = new Microdata('Product');
$md->property('brand')
   ->content('Samsung')
   ->fallback('Brand', 'name');
echo $md->display();
```
**Вывод:**  
```html
<span itemprop="brand" itemscope itemtype="https://schema.org/Brand">
  <span itemprop="name">Samsung</span>
</span>
```

---

## 3. Мета-данные (дата публикации)
```php
$md = new Microdata('Article');
$md->property('datePublished')
   ->content('2023-10-05', '2023-10-05');
echo $md->display();
```
**Вывод:**  
```html
<meta itemprop="datePublished" content="2023-10-05">2023-10-05
```

---

## 4. Использование резервных значений
```php
$md = new Microdata('Thing');
$md->fallback('Product', 'price')->content('$999');
echo $md->display();
```
**Вывод:**  
```html
<span itemscope itemtype="https://schema.org/Product">
  <span itemprop="price">$999</span>
</span>
```

---

## 5. Явное указание HTML-тега
```php
$md = new Microdata('Person');
$md->property('name')->content('John Doe');
echo $md->display('div');
```
**Вывод:**  
```html
<div itemprop="name">John Doe</div>
```

---

# Ключевые методы

| Метод                  | Описание                                                                 |
|------------------------|--------------------------------------------------------------------------|
| `__construct($type)`   | Инициализация с типом (по умолчанию `Thing`)                             |
| `property($name)`      | Установка свойства (автоматическая валидация)                            |
| `content($text, $machineContent)` | Контент для людей и машин (для дат, чисел)                |
| `fallback($type, $property)` | Резервный тип/свойство при отсутствии основного                     |
| `display($format)`     | Генерация HTML (`inline`, `span`, `div`, `meta`)                         |
| `displayScope()`       | Вывод атрибутов `itemscope` и `itemtype`                                 |
| `enable($flag)`        | Включение/отключение генерации разметки                                  |

---

# Правила автоматического форматирования
1. **Свойства с типом `Date`/`DateTime`**:  
   Автоматически выводятся через `<meta>` + текстовое значение.
   ```php
   $md->property('startDate')->content('2023-01-01', '2023-01-01');
   ```
   ```html
   <meta itemprop="startDate" content="2023-01-01">2023-01-01
   ```

2. **Вложенные объекты (например, `author` в `Article`):**  
   Генерируется многоуровневая структура:
   ```html
   <span itemprop="author" itemscope itemtype="https://schema.org/Person">
     <span itemprop="name">Jane Smith</span>
   </span>
   ```

3. **Резервные значения:**  
   Если свойство недоступно в текущем типе, используется fallback.

---

# Особенности
- **Автопроверка типов:** Невалидные типы заменяются на `Thing`.
- **Динамический словарь:** Данные Schema.org загружаются из `types.json`.
- **Безопасность:** Санитизация входных данных (`ucfirst`, `lcfirst`).

```php
// Пример проверки типа
if (Microdata::isTypeAvailable('LocalBusiness')) {
  $md->setType('LocalBusiness');
}
```
