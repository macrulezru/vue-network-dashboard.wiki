# Техническое задачение
## Расширение функциональности vue-network-dashboard

---

## 1. Remote Logging + Batching

### 1.1 Назначение
Обеспечить возможность автоматической отправки логов сетевой активности на удаленный сервер для централизованного мониторинга, аналитики и отладки в production-среде.

### 1.2 Функциональные требования

#### 1.2.1 Конфигурация remote logging

```typescript
interface RemoteLoggingConfig {
  // Обязательные параметры
  url: string                           // Endpoint для отправки логов
  
  // Опциональные параметры
  enabled?: boolean                     // true по умолчанию
  method?: 'POST' | 'PUT'               // 'POST' по умолчанию
  headers?: Record<string, string>      // Дополнительные заголовки (Authorization, X-API-Key и т.д.)
  
  // Пакетная отправка
  batchSize?: number                    // Максимальное количество логов в одной отправке (по умолчанию: 50)
  flushInterval?: number                // Максимальное время между отправками в ms (по умолчанию: 5000)
  
  // Retry-механизм
  maxRetries?: number                   // Количество повторных попыток при ошибке (по умолчанию: 3)
  retryDelay?: number                   // Базовая задержка перед повторной попыткой в ms (по умолчанию: 1000)
  
  // Форматирование
  format?: 'json' | 'ndjson'            // Формат отправки (по умолчанию: 'json')
  
  // Трансформация данных
  transform?: (entry: UnifiedLogEntry) => any   // Кастомная трансформация лога перед отправкой
  filter?: (entry: UnifiedLogEntry) => boolean  // Фильтр для отправки
  
  // Обработчики событий
  onSuccess?: (response: Response, sentCount: number, batchSize: number) => void
  onError?: (error: Error, failedLogs: UnifiedLogEntry[], attempt: number) => void
  onBatch?: (logs: UnifiedLogEntry[]) => void   // Вызывается перед отправкой батча
  
  // Ограничения
  maxQueueSize?: number                 // Максимальный размер очереди (по умолчанию: 1000)
  sampleRate?: number                   // Процент отправляемых логов (0-100, по умолчанию: 100)
  
  // Безопасность
  sensitiveFields?: string[]            // Поля для маскировки перед отправкой
  includeHeaders?: boolean              // Включать ли заголовки в отправку (по умолчанию: false)
  includeBody?: boolean                 // Включать ли тело запроса в отправку (по умолчанию: false)
}
```

#### 1.2.2 Механизм пакетной отправки

1. **Накопление логов в очереди**
   - Логи добавляются в очередь после прохождения фильтров и трансформации
   - Каждый лог имеет timestamp добавления в очередь

2. **Триггеры отправки**
   - Достижение `batchSize` — немедленная отправка
   - Истечение `flushInterval` — отправка накопленных логов
   - Принудительная отправка через метод `flush()`

3. **Retry-механизм**
   - При ошибке отправки (сеть, 5xx) логи остаются в очереди
   - Увеличивается счетчик retry для каждого лога
   - При достижении `maxRetries` логи удаляются с вызовом `onError`
   - Задержка между попытками: `retryDelay * (attempt + 1)` (exponential backoff)

4. **Управление очередью**
   - При превышении `maxQueueSize` старые логи удаляются
   - Логи сортируются по времени добавления
   - FIFO (First In, First Out)

#### 1.2.3 Форматы отправки

**JSON format:**
```json
[
  { "id": "...", "url": "...", "duration": 123, ... },
  { "id": "...", "url": "...", "duration": 456, ... }
]
```

**NDJSON format:**
```json
{"id":"...","url":"...","duration":123,...}
{"id":"...","url":"...","duration":456,...}
```

#### 1.2.4 API методы

```typescript
interface RemoteLoggerAPI {
  // Принудительная отправка всех накопленных логов
  flush(): Promise<void>
  
  // Получение статуса
  getStatus(): {
    queueSize: number
    isFlushing: boolean
    lastSuccess: Date | null
    lastError: Error | null
    totalSent: number
    totalFailed: number
  }
  
  // Очистка очереди (без отправки)
  clearQueue(): void
  
  // Пауза/возобновление отправки
  pause(): void
  resume(): void
}
```

### 1.3 Технические требования

- Отправка не должна блокировать основной поток (использовать `queueMicrotask` или `requestIdleCallback`)
- При закрытии страницы (beforeunload) должна быть возможность дождаться отправки
- Использовать `navigator.sendBeacon` при невозможности дождаться fetch
- Поддержка CORS и preflight запросов

---

## 2. Custom Tags & Metadata

### 2.1 Назначение
Предоставить возможность добавлять произвольные метаданные к каждому логу для связывания с бизнес-контекстом, A/B тестированием, идентификацией пользователей и другими сценариями.

### 2.2 Функциональные требования

#### 2.2.1 Структура метаданных

```typescript
interface CustomMetadata {
  // Глобальные теги (применяются ко всем логам)
  global?: {
    userId?: string
    sessionId?: string
    appVersion?: string
    environment?: 'development' | 'staging' | 'production'
    deploymentId?: string
    [key: string]: any
  }
  
  // Теги для конкретного запроса (добавляются через API)
  request?: Record<string, any>
  
  // Контекст выполнения
  context?: {
    component?: string
    route?: string
    action?: string
    [key: string]: any
  }
  
  // A/B тестирование
  experiments?: Record<string, string>
}
```

#### 2.2.2 API для работы с тегами

```typescript
interface TagsAPI {
  // Установка глобального тега (применяется ко всем будущим логам)
  setGlobalTag(key: string, value: any): void
  
  // Удаление глобального тега
  removeGlobalTag(key: string): void
  
  // Временный тег для следующего запроса
  tagNextRequest(tags: Record<string, any>): void
  
  // Добавление контекстного тега (например, для текущего компонента)
  setContext(context: Record<string, any>): void
  
  // Очистка контекста
  clearContext(): void
  
  // Получение текущих тегов
  getTags(): CustomMetadata
  
  // Сброс всех тегов (кроме userId/sessionId)
  resetTags(): void
}
```

#### 2.2.3 Интеграция с Vue компонентами

```vue
<script setup>
import { useNetworkTags } from 'vue-network-dashboard'

const { setContext, tagNextRequest } = useNetworkTags()

// Установка контекста для всех запросов в компоненте
setContext({ component: 'UserProfile', userId: props.userId })

// Добавить тег к следующему запросу
const handleSubmit = () => {
  tagNextRequest({ action: 'updateProfile' })
  await fetch('/api/profile', { method: 'POST', body: data })
}
</script>
```

#### 2.2.4 Автоматические теги

Плагин должен автоматически добавлять:

| Тег | Источник | Описание |
|-----|----------|----------|
| `timestamp` | `Date.now()` | Время запроса |
| `sessionId` | Генерируется или из cookie | Идентификатор сессии |
| `pageUrl` | `window.location.href` | Текущий URL |
| `referrer` | `document.referrer` | Источник перехода |
| `userAgent` | `navigator.userAgent` | Информация о браузере |
| `screenSize` | `window.innerWidth x window.innerHeight` | Размер экрана |
| `connectionType` | `navigator.connection?.effectiveType` | Тип соединения (4G, wifi и т.д.) |
| `isOnline` | `navigator.onLine` | Статус сети |

#### 2.2.5 Обогащение лога

```typescript
// Расширение UnifiedLogEntry
interface UnifiedLogEntry {
  // ... существующие поля ...
  
  tags?: {
    global: Record<string, any>
    request: Record<string, any>
    context: Record<string, any>
    experiments: Record<string, string>
    auto: {
      sessionId: string
      pageUrl: string
      referrer: string
      userAgent: string
      screenSize: string
      connectionType: string
      isOnline: boolean
    }
  }
}
```

### 2.3 Технические требования

- Теги должны быть частью лога при отправке в remote endpoint
- Автоматические теги не должны перезаписывать пользовательские
- sessionId должен сохраняться между перезагрузками страницы (localStorage/cookie)
- Возможность отключения сбора автоматических тегов через конфигурацию

---

## 3. Request Replay

### 3.1 Назначение
Предоставить возможность повторно отправлять неудачные запросы для отладки, тестирования и восстановления данных. Позволяет разработчику редактировать параметры запроса перед повтором.

### 3.2 Функциональные требования

#### 3.2.1 API для replay

```typescript
interface ReplayAPI {
  // Повторная отправка запроса
  replay(logId: string, options?: ReplayOptions): Promise<Response>
  
  // Получение запроса в редактируемом формате
  getRequestForEditing(logId: string): {
    url: string
    method: string
    headers: Record<string, string>
    body: any
    originalLog: UnifiedLogEntry
  }
  
  // Повтор с изменениями
  replayWithChanges(logId: string, modifications: RequestModifications): Promise<Response>
  
  // Пакетный повтор нескольких запросов
  replayBatch(logIds: string[], options?: ReplayOptions): Promise<ReplayBatchResult>
  
  // История повторов
  getReplayHistory(logId: string): ReplayAttempt[]
}

interface ReplayOptions {
  // Изменения перед отправкой
  modifications?: RequestModifications
  
  // Флаги
  skipIfSuccess?: boolean       // Не повторять, если запрос был успешным
  force?: boolean               // Принудительный повтор даже для успешных
  
  // Callback
  onStart?: (logId: string) => void
  onSuccess?: (logId: string, response: Response) => void
  onError?: (logId: string, error: Error) => void
}

interface RequestModifications {
  url?: string
  method?: string
  headers?: Record<string, string>
  body?: any
  removeHeaders?: string[]
}

interface ReplayAttempt {
  id: string
  timestamp: Date
  modifications: RequestModifications
  status: 'pending' | 'success' | 'failed'
  response?: Response
  error?: string
}
```

#### 3.2.2 UI компоненты

**ReplayDialog** — модальное окно для редактирования запроса перед повтором:

- Редактируемые поля: URL, метод, заголовки (JSON editor), тело запроса (JSON editor)
- Предпросмотр оригинального запроса
- Кнопки: "Отправить", "Отправить и сохранить в лог", "Отмена"

**ReplayButton** — кнопка для быстрого повтора:

- Иконка "⟳" в каждой записи лога
- Выпадающее меню: "Повторить", "Редактировать и повторить"
- Индикация состояния повтора

#### 3.2.3 Интеграция с NetworkDebugger

```vue
<template>
  <div class="log-entry">
    <!-- ... существующий код ... -->
    <div class="log-actions">
      <button @click="quickReplay(log.id)" title="Replay">
        ⟳
      </button>
      <button @click="openReplayDialog(log.id)" title="Edit & Replay">
        ✎
      </button>
    </div>
  </div>
</template>
```

### 3.3 Технические требования

- При повторном запросе новый лог также должен попадать в общий поток
- Возможность отключить replay для определенных эндпоинтов через конфигурацию
- Безопасность: предупреждение при повторе запросов с чувствительными данными
- Поддержка различных типов body (JSON, FormData, text, blob)

---

## 4. Offline Storage

### 4.1 Назначение
Обеспечить надежное сохранение логов при отсутствии сети или при закрытии страницы, с последующей автоматической отправкой после восстановления соединения.

### 4.2 Функциональные требования

#### 4.2.1 Механизм хранения

**Первичное хранилище:** IndexedDB
- Преимущества: большой объем, асинхронность, транзакции
- Структура базы данных:

```typescript
interface DB {
  name: 'vue-network-dashboard'
  version: 1
  stores: {
    logs: {
      keyPath: 'id'
      indexes: ['timestamp', 'url', 'status', 'synced']
    }
    queue: {
      keyPath: 'id'
      indexes: ['attempts', 'nextRetry']
    }
    metadata: {
      keyPath: 'key'
    }
  }
}
```

**Резервное хранилище:** localStorage (если IndexedDB недоступен)
- Лимит: до 5-10MB
- Только для самых критичных логов

#### 4.2.2 Режимы работы

```typescript
interface OfflineStorageConfig {
  enabled?: boolean                      // true по умолчанию
  storageType?: 'indexeddb' | 'localstorage' | 'auto'  // 'auto' по умолчанию
  
  // Лимиты
  maxStorageSize?: number                // Максимальный размер в MB (по умолчанию: 10)
  maxLogs?: number                       // Максимальное количество логов (по умолчанию: 5000)
  ttl?: number                           // Время жизни лога в днях (по умолчанию: 7)
  
  // Синхронизация
  syncOnReconnect?: boolean              // Синхронизировать при восстановлении сети (по умолчанию: true)
  syncInterval?: number                  // Интервал проверки синхронизации в ms (по умолчанию: 60000)
  syncOnPageShow?: boolean               // Синхронизировать при возврате на страницу (по умолчанию: true)
  
  // Поведение
  keepFailedLogs?: boolean               // Хранить неудачно отправленные логи (по умолчанию: true)
  pruneOnSync?: boolean                  // Удалять отправленные логи после синхронизации (по умолчанию: true)
}
```

#### 4.2.3 Состояния синхронизации

```typescript
type SyncStatus = 
  | 'idle'          // Ожидание
  | 'pending'       // Ожидает отправки
  | 'syncing'       // Отправляется
  | 'completed'     // Успешно отправлено
  | 'failed'        // Ошибка при отправке
  | 'retrying'      // Повторная попытка

interface StoredLog extends UnifiedLogEntry {
  _sync: {
    status: SyncStatus
    attempts: number
    lastAttempt: Date | null
    nextRetry: Date | null
    error: string | null
  }
}
```

#### 4.2.4 API методы

```typescript
interface OfflineStorageAPI {
  // Управление хранилищем
  getStorageInfo(): Promise<{
    used: number          // Использовано в MB
    limit: number         // Лимит в MB
    logCount: number      // Количество логов
    pendingCount: number  // Количество ожидающих синхронизации
  }>
  
  // Принудительная синхронизация
  sync(): Promise<SyncResult>
  
  // Очистка старых логов
  cleanup(): Promise<number>  // Количество удаленных логов
  
  // Экспорт/импорт
  export(): Promise<Blob>
  import(data: Blob): Promise<number>  // Количество импортированных логов
  
  // Мониторинг
  onSyncStatusChange(callback: (status: SyncStatus) => void): () => void
}
```

#### 4.2.5 Стратегия синхронизации

1. **Online режим:**
   - Логи добавляются в remote queue и отправляются согласно batch-стратегии
   - При успешной отправке логи удаляются из offline storage

2. **Offline режим:**
   - Все логи сохраняются в IndexedDB
   - При восстановлении сети запускается автоматическая синхронизация

3. **Retry стратегия:**
   - Exponential backoff: 1s, 2s, 4s, 8s, 16s, 32s, 60s (макс)
   - При достижении maxRetries логи помечаются как failed

#### 4.2.6 Обработка закрытия страницы

```typescript
// Использование sendBeacon для финальной отправки
window.addEventListener('beforeunload', async () => {
  const pendingLogs = await getPendingLogs()
  if (pendingLogs.length > 0) {
    // Попытка отправить через sendBeacon
    navigator.sendBeacon(remoteUrl, JSON.stringify(pendingLogs))
    
    // Сохраняем в localStorage как резерв
    localStorage.setItem('pending-logs', JSON.stringify(pendingLogs))
  }
})

// При загрузке страницы
window.addEventListener('load', () => {
  const pending = localStorage.getItem('pending-logs')
  if (pending) {
    // Восстанавливаем в очередь
    restoreFromLocalStorage(pending)
    localStorage.removeItem('pending-logs')
  }
})
```

### 4.3 Технические требования

- IndexedDB операции должны быть транзакционными
- Обновление UI не должно блокироваться операциями с хранилищем
- Возможность работы в режиме инкогнито (где IndexedDB может быть ограничен)
- Корректная обработка ошибок квоты (quota exceeded)

---

## 5. Взаимодействие между компонентами

### 5.1 Архитектурная схема

```
┌─────────────────────────────────────────────────────────────────┐
│                    NetworkDashboard Logger                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │
│  │ Interceptors│───▶│  LogStore   │───▶│   RemoteLogger      │ │
│  │ (Fetch/XHR/ │    │  (Vue ref)  │    │  - Batching         │ │
│  │  WS/SSE)    │    │             │    │  - Retry            │ │
│  └─────────────┘    └─────────────┘    │  - Transform        │ │
│         │                  │           └─────────────────────┘ │
│         │                  │                      │            │
│         ▼                  ▼                      ▼            │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │
│  │  Tags API   │    │OfflineStore │    │   Remote Endpoint   │ │
│  │             │    │ (IndexedDB) │    │                     │ │
│  └─────────────┘    └─────────────┘    └─────────────────────┘ │
│         │                  │                      │            │
│         └──────────────────┼──────────────────────┘            │
│                            ▼                                   │
│                    ┌─────────────────────┐                     │
│                    │   Request Replay    │                     │
│                    │   - Edit & Replay   │                     │
│                    │   - Batch Replay    │                     │
│                    └─────────────────────┘                     │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Конфигурация (расширенная)

```typescript
app.use(NetworkDashboard, {
  // ... существующие опции ...
  
  remote: {
    url: 'https://api.myapp.com/logs',
    batchSize: 50,
    flushInterval: 5000,
    format: 'ndjson',
    transform: (log) => ({
      id: log.id,
      url: log.url,
      method: log.method,
      status: log.http?.status,
      duration: log.duration,
      tags: log.tags,
    }),
  },
  
  tags: {
    global: {
      appVersion: '1.0.0',
      environment: 'production',
    },
    auto: {
      sessionId: true,
      pageUrl: true,
      screenSize: true,
    },
  },
  
  replay: {
    enabled: true,
    confirmOnSensitive: true,  // Предупреждение при повторе запросов с паролями
    maxReplays: 10,             // Максимальное количество повторов на запрос
  },
  
  offline: {
    enabled: true,
    maxStorageSize: 20,          // 20 MB
    ttl: 7,                      // 7 дней
    syncOnReconnect: true,
  },
})
```

---

## 6. Критерии приемки

### 6.1 Remote Logging
- ✅ Логи отправляются на указанный endpoint согласно batch-стратегии
- ✅ При ошибке сети работает retry-механизм
- ✅ При превышении лимитов очереди старые логи корректно удаляются
- ✅ Форматы JSON и NDJSON работают корректно
- ✅ beforeunload не теряет логи

### 6.2 Custom Tags & Metadata
- ✅ Глобальные теги применяются ко всем логам
- ✅ Теги для конкретного запроса работают
- ✅ Контекстные теги корректно обновляются
- ✅ Автоматические теги собираются корректно

### 6.3 Request Replay
- ✅ Повтор запроса работает с сохранением всех параметров
- ✅ Редактирование параметров перед повтором возможно
- ✅ При повторном запросе создается новый лог
- ✅ Интерфейс интеграции с NetworkDebugger работает

### 6.4 Offline Storage
- ✅ Логи сохраняются в IndexedDB при отсутствии сети
- ✅ При восстановлении сети происходит автоматическая синхронизация
- ✅ При недоступности IndexedDB используется localStorage
- ✅ Ограничения размера и TTL работают корректно

---

## 7. План реализации

| Этап | Задача | Оценка |
|------|--------|--------|
| 1 | Remote Logging — базовая отправка с batching | 3 дня |
| 2 | Remote Logging — retry, форматы, трансформация | 2 дня |
| 3 | Custom Tags — API и интеграция | 2 дня |
| 4 | Custom Tags — автоматические теги и UI | 1 день |
| 5 | Offline Storage — IndexedDB слой | 3 дня |
| 6 | Offline Storage — синхронизация и стратегии | 2 дня |
| 7 | Request Replay — API и базовая функциональность | 2 дня |
| 8 | Request Replay — UI компоненты | 1 день |
| 9 | Интеграционное тестирование | 2 дня |
| 10 | Документация и примеры | 1 день |