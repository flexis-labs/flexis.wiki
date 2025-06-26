```mermaid
flowchart TD
    A[Ядро Flexis] --> B[Модульная система]
    A --> C[Управление состоянием]
    A --> D[Рендеринг]
    A --> E[Утилиты]
    
    B --> B1[Компоненты]
    B --> B2[Плагины]
    B --> B3[Хуки]
    
    C --> C1[State Management]
    C --> C2[Реактивность]
    
    D --> D1[DOM-операции]
    D --> D2[Virtual DOM]
    
    E --> E1[Хелперы]
    E --> E2[API-интерфейсы]
    
    classDef core fill:#444,stroke:#333;
    class A core;
    
    subgraph A[Ядро Flexis]
        A1[Инициализация] --> A2[Цикл обновлений]
        A2 --> A3[Обработка событий]
    end
```

