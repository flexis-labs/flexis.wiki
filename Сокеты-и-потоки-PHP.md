# Flexis Http Framework

---

## 1. Обзор
Библиотека предоставляет гибкую систему HTTP-транспортов с поддержкой cURL, сокетов и потоков PHP. Все транспорты реализуют интерфейс `TransportInterface` и наследуются от `AbstractTransport`. Основной клиент `Http` автоматически выбирает доступный транспорт через фабрику `HttpFactory`.

---

## 2. Основные компоненты
**Интерфейс `TransportInterface`**:
```php
interface TransportInterface {
    public function request(...): Response;
    public static function isSupported(): bool;
}
```

**Абстрактный класс `AbstractTransport`**:
- Реализует базовую логику обработки заголовков и управления опциями.
- Методы:
  - `getOption()`: Получение параметров транспорта.
  - `processHeaders()`: Преобразует сырые заголовки в структурированный массив.

**Класс `Http`**:
- Основной HTTP-клиент, реализующий PSR-18.
- Поддерживает методы: `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`, `HEAD`, `PATCH`, `TRACE`.
- Автоматически добавляет глобальные заголовки из опций.

**Фабрика `HttpFactory`**:
- Автоматически выбирает доступный транспорт (приоритет: cURL → Socket → Stream).
- Метод `getAvailableDriver()`: Проверяет доступность транспортов.

---

## 3. Поддерживаемые транспорты

### 3.1. **cURL (`Curl`)**
**Особенности**:
- Поддержка HTTPS, редиректов, HTTP/2.
- Автоматическое использование системных SSL-сертификатов через `Composer\CaBundle`.
- Настройки через опции:
  ```php
  $options = [
      'curl.certpath' => '/path/to/cert.pem',
      'follow_location' => true, // Редиректы
      'protocolVersion' => '2.0', // HTTP/2
  ];
  ```

**Пример**:
```php
$transport = new CurlTransport($options);
$response = $transport->request('GET', new Uri('https://example.com'));
```

**Ограничения**: Требует расширение `curl`.

---

### 3.2. **Сокеты (`Socket`)**
**Особенности**:
- Прямое TCP-подключение без зависимостей.
- Поддержка Basic-аутентификации в URL.
- Управление таймаутом:
  ```php
  $options = ['timeout' => 10];
  ```

**Пример**:
```php
$transport = new SocketTransport();
$response = $transport->request(
    'POST',
    new Uri('http://api.example.com'),
    ['key' => 'value'],
    ['Content-Type' => 'application/json']
);
```

**Ограничения**: Не поддерживает HTTPS на уровне сокетов (требует `ssl://`).

---

### 3.3. **Потоки PHP (`Stream`)**
**Особенности**:
- Использует `fopen()` с контекстом потока.
- Поддержка прокси:
  ```php
  $options = [
      'proxy.enabled' => true,
      'proxy.host' => 'proxy.example.com',
      'proxy.port' => 3128,
      'proxy.user' => 'user',
      'proxy.password' => 'pass',
  ];
  ```

**Пример**:
```php
$transport = new StreamTransport($options);
$response = $transport->request('GET', new Uri('http://example.com'));
```

**Ограничения**: Требует `allow_url_fopen=On`.

---

## 4. Исключения

### 4.1. `InvalidResponseCodeException`
**Ситуация**: HTTP-статус ответа не распознан (не числовой или отсутствует).
```php
try {
    $response = $http->get('https://broken.example.com');
} catch (InvalidResponseCodeException $e) {
    echo "Ошибка: " . $e->getMessage();
}
```

### 4.2. `UnexpectedResponseException`
**Ситуация**: Получен ответ с неожиданным содержимым (например, 500 ошибка).
```php
try {
    $response = $http->post('https://api.example.com', $data);
} catch (UnexpectedResponseException $e) {
    $errorResponse = $e->getResponse();
    echo "Статус: " . $errorResponse->getStatusCode();
}
```

### 4.3. Общие исключения
- `RuntimeException`: Общие ошибки (например, таймаут подключения).
- `InvalidArgumentException`: Некорректные аргументы (например, неверный тип URI).

---

## 5. Примеры использования

**Создание клиента через фабрику**:
```php
use Flexis\Http\HttpFactory;

$factory = new HttpFactory();
$http = $factory->getHttp(
    ['timeout' => 15, 'userAgent' => 'MyApp'],
    ['curl', 'socket'] // Приоритет транспортов
);

// GET-запрос
$response = $http->get('https://jsonplaceholder.typicode.com/posts/1');
$data = json_decode($response->getBody());
```

**Ручное создание клиента**:
```php
use Flexis\Http\Http;
use Flexis\Http\Transport\Curl;

$transport = new Curl(['follow_location' => false]);
$http = new Http(['headers' => ['X-App' => 'Flexis']], $transport);

// POST-запрос с JSON
$response = $http->post(
    'https://api.example.com',
    json_encode(['title' => 'Test']),
    ['Content-Type' => 'application/json']
);
```

**Обработка ошибок**:
```php
try {
    $http->delete('https://api.example.com/resource/999');
} catch (UnexpectedResponseException $e) {
    if ($e->getResponse()->getStatusCode() === 404) {
        echo "Ресурс не найден!";
    }
} catch (RuntimeException $e) {
    echo "Сетевая ошибка: " . $e->getMessage();
}
```

```php
<?php

require_once 'vendor/autoload.php';

use Flexis\Http\Transport\Curl;
use Flexis\Http\Exception\UnexpectedResponseException;
use Flexis\Http\Exception\InvalidResponseCodeException;
use Laminas\Diactoros\Response;

// 1. Настройка транспорта cURL
$options = [
    'curl.certpath' => '/etc/ssl/certs/ca-certificates.crt', // Путь к SSL-сертификатам
    'follow_location' => true, // Разрешить редиректы
    'timeout' => 10, // Таймаут 10 сек
    'userAgent' => 'MyCrawler/1.0', // Пользовательский агент
];

$transport = new Curl($options);

// 2. Отправка запроса и обработка ответа
try {
    $uri = new \Flexis\Uri\Uri('https://jsonplaceholder.typicode.com/posts/1');
    
    $response = $transport->request(
        'GET',
        $uri,
        null, // Данные (для GET не нужны)
        ['Accept' => 'application/json'] // Заголовки
    );

    // 3. Анализ ответа
    echo "======= HTTP Response Analysis =======\n";
    echo "Status Code: " . $response->getStatusCode() . "\n";
    echo "Reason Phrase: " . $response->getReasonPhrase() . "\n\n";

    // Заголовки ответа
    echo "Headers:\n";
    foreach ($response->getHeaders() as $name => $values) {
        echo "  $name: " . implode(', ', $values) . "\n";
    }

    // Тело ответа
    $body = $response->getBody()->getContents();
    echo "\nBody:\n";
    
    if (str_contains($response->getHeaderLine('Content-Type'), 'json')) {
        $data = json_decode($body, true);
        echo "Title: " . ($data['title'] ?? 'N/A') . "\n";
        echo "Body: " . substr($data['body'] ?? 'No content', 0, 50) . "...\n";
    } else {
        echo substr($body, 0, 200) . (strlen($body) > 200 ? "..." : "") . "\n";
    }

} catch (UnexpectedResponseException $e) {
    // 4. Обработка специфических исключений
    echo "Unexpected Response!\n";
    echo "Status: " . $e->getResponse()->getStatusCode() . "\n";
    echo "Body: " . $e->getResponse()->getBody()->getContents() . "\n";
    
} catch (InvalidResponseCodeException $e) {
    echo "Invalid HTTP Status: " . $e->getMessage() . "\n";
    
} catch (\RuntimeException $e) {
    echo "Network Error: " . $e->getMessage() . "\n";
}

// 5. Проверка поддержки cURL (дополнительно)
echo "\ncURL Support: " . (Curl::isSupported() ? 'YES' : 'NO');
```

---

### Результат выполнения:
```text
======= HTTP Response Analysis =======
Status Code: 200
Reason Phrase: OK

Headers:
  date: Tue, 27 Jun 2023 10:00:00 GMT
  content-type: application/json; charset=utf-8
  content-length: 292
  connection: keep-alive
  cache-control: max-age=43200
  expires: Tue, 27 Jun 2023 22:00:00 GMT
  x-powered-by: Express
  vary: Origin, Accept-Encoding
  access-control-allow-credentials: true

Body:
Title: sunt aut facere repellat provident occaecati excepturi optio reprehenderit
Body: quia et suscipit\nsuscipit recusandae consequuntur expedita et c...

cURL Support: YES
```

---

### Ключевые моменты обработки:

1. **Настройка cURL**:
   - Указание пути к SSL-сертификатам
   - Включение редиректов
   - Установка таймаута и User-Agent

2. **Анализ ответа**:
   - Статус код и пояснение (`200 OK`)
   - Итерация по заголовкам ответа
   - Автоматическая обработка JSON-тела
   - Сокращение длинного текста

3. **Обработка исключений**:
   - `UnexpectedResponseException`: Доступ к оригинальному ответу
   - `InvalidResponseCodeException`: Некорректный HTTP-статус
   - `RuntimeException`: Сетевые ошибки

4. **Проверка поддержки**:
   - Статический метод `isSupported()` проверяет доступность cURL

---

### Особенности работы cURL-транспорта:
1. **Автоматическая обработка данных**:
   - Для `multipart/form-data` данные отправляются как есть
   - Для других типов - преобразует в `application/x-www-form-urlencoded`

2. **Управление SSL**:
   - Автоматический поиск системных сертификатов через `Composer\CaBundle`
   - Ручное указание через `curl.certpath`

3. **Продвинутые настройки**:
   ```php
   $options = [
       'transport.curl' => [
           CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_2_0,
           CURLOPT_TCP_FASTOPEN => 1
       ]
   ];
   ```

4. **Поддержка HTTP/2**:
   - Автоматическое определение через `protocolVersion`
   - Поддержка `CURL_HTTP_VERSION_2` при наличии

---

### 6. Важные замечания
- **Таймауты**: Для всех транспортов используйте опцию `timeout` (секунды).
- **SSL**: 
  - cURL/Stream автоматически используют системные сертификаты.
  - Для Socket укажите `ssl://` в хосте.
- **Редиректы**: Отключите через `'follow_location' => false`.
- **Прокси**: Настроивается только в Stream-транспорте.

> Все транспорты поддерживают PSR-7 ответы (`Laminas\Diactoros\Response`).