# Техническое задание (продолжение)
## Расширение функциональности vue-network-dashboard

---

## 6. Vue DevTools Integration

### 6.1 Назначение
Интеграция с Vue DevTools для предоставления специализированного интерфейса просмотра сетевых логов непосредственно в инструментах разработчика Vue. Это улучшает developer experience, позволяя анализировать сетевую активность в привычном окружении.

### 6.2 Функциональные требования

#### 6.2.1 Регистрация кастомного инспектора

```typescript
// src/devtools/index.ts

interface DevToolsIntegration {
  /**
   * Регистрация кастомного инспектора в Vue DevTools
   */
  registerInspector(): void
  
  /**
   * Обновление данных инспектора при добавлении новых логов
   */
  updateInspector(logs: UnifiedLogEntry[]): void
  
  /**
   * Отправка события в DevTools при изменении состояния
   */
  sendEvent(event: DevToolsEvent): void
}

interface DevToolsEvent {
  type: 'log-added' | 'logs-cleared' | 'filter-changed'
  payload: any
}
```

#### 6.2.2 Структура инспектора

```typescript
interface DevToolsInspector {
  id: 'vue-network-dashboard'
  label: 'Network'
  icon: '🌐'
  
  // Настройки отображения
  treeFilterPlaceholder: 'Filter requests by URL, method, status...'
  
  // Активные вкладки
  tabs: [
    { id: 'requests', label: 'Requests' },
    { id: 'statistics', label: 'Statistics' },
    { id: 'performance', label: 'Performance' }
  ]
}
```

#### 6.2.3 Формат данных для DevTools

```typescript
interface DevToolsNode {
  id: string
  label: string                    // Отображаемый текст: "GET /api/users (200, 45ms)"
  tags?: DevToolsTag[]              // Теги для фильтрации
  children?: DevToolsNode[]         // Детали запроса (заголовки, тело)
  custom?: {
    log: UnifiedLogEntry            // Полный объект лога
    expanded?: boolean              // Состояние развернутости
  }
}

interface DevToolsTag {
  label: string
  color?: 'success' | 'warning' | 'error' | 'primary' | 'info'
  tooltip?: string
}
```

#### 6.2.4 Возможности инспектора

| Функция | Описание |
|---------|----------|
| **Древовидное отображение** | Группировка запросов по временным интервалам, доменам или статусам |
| **Поиск и фильтрация** | Фильтрация по URL, методу, статусу, длительности |
| **Детальный просмотр** | Раскрытие запроса для просмотра заголовков, тела, таймингов |
| **Визуализация** | Графики длительности запросов, распределение по статусам |
| **Timeline view** | Временная шкала с наложением на performance timeline |
| **Экспорт** | Кнопка экспорта выделенных логов |

#### 6.2.5 Вкладки инспектора

**Вкладка "Requests":**
- Список запросов с цветовой индикацией статуса
- Фильтры: все/успешные/ошибки/медленные (>1s)
- Поиск по URL и методу
- Кнопка "Clear all"

**Вкладка "Statistics":**
- Общая статистика (общее количество, ошибки, avg duration)
- Распределение по методам (круговая диаграмма)
- Распределение по статусам (гистограмма)
- Самые медленные запросы (топ-10)

**Вкладка "Performance":**
- Timeline с запросами
- Core Web Vitals наложения
- Водопадная диаграмма

#### 6.2.6 Интеграция с Vue DevTools API

```typescript
// Использование глобального хука Vue DevTools
if (typeof window !== 'undefined' && (window as any).__VUE_DEVTOOLS_GLOBAL_HOOK__) {
  const devtools = (window as any).__VUE_DEVTOOLS_GLOBAL_HOOK__
  
  // Регистрация инспектора
  devtools.addInspector({
    id: 'vue-network-dashboard',
    label: 'Network',
    icon: '🌐',
    treeFilterPlaceholder: 'Filter requests...',
  })
  
  // Отправка дерева узлов
  devtools.sendInspectorTree('vue-network-dashboard', {
    rootNodes: nodes,
  })
  
  // Отправка состояния для выбранного узла
  devtools.sendInspectorState('vue-network-dashboard', {
    state: details,
  })
}
```

### 6.3 Технические требования

- Поддержка Vue DevTools 6.0+
- Отсутствие ошибок при отсутствии DevTools
- Асинхронная передача данных без блокировки основного потока
- Сохранение состояния фильтров между обновлениями

---

## 7. Source Map Support

### 7.1 Назначение
Обеспечить возможность расшифровки минифицированных стектрейсов ошибок с использованием source maps. Это позволяет разработчикам видеть исходные названия файлов, функций и строки кода, даже в production-сборках.

### 7.2 Функциональные требования

#### 7.2.1 Структура расшифрованного стека

```typescript
interface SourceMappedStack {
  original: StackFrame[]     // Расшифрованные фреймы
  originalRaw: string        // Отформатированная строка стека
  originalFiles: string[]    // Уникальные исходные файлы
  originalLines: number[]    // Номера строк
  isMapped: boolean          // Удалось ли расшифровать
  sourceMapUsed: string | null // URL или путь к source map
}

interface StackFrame {
  functionName: string
  fileName: string
  lineNumber: number
  columnNumber: number
  original?: StackFrame      // Исходный фрейм (если отличается)
}
```

#### 7.2.2 Механизм загрузки source maps

```typescript
interface SourceMapLoader {
  /**
   * Загрузка source map для файла
   */
  loadSourceMap(url: string): Promise<SourceMap | null>
  
  /**
   * Расшифровка позиции в файле
   */
  mapPosition(
    fileName: string,
    line: number,
    column: number
  ): Promise<MappedPosition | null>
  
  /**
   * Расшифровка полного стектрейса
   */
  mapStackTrace(stack: string): Promise<SourceMappedStack>
  
  /**
   * Кэширование source maps
   */
  clearCache(): void
}
```

#### 7.2.3 Стратегии загрузки source maps

| Стратегия | Описание |
|-----------|----------|
| **Inline** | Source map встроен в файл (sourceMappingURL комментарий) |
| **Remote** | Загрузка .map файла с сервера |
| **Local** | Использование предварительно загруженных source maps из сборки |
| **Disabled** | Source map support отключен |

#### 7.2.4 Конфигурация

```typescript
interface SourceMapConfig {
  enabled?: boolean                  // Включено ли (по умолчанию: false в production, true в development)
  
  // Режимы работы
  mode?: 'auto' | 'remote' | 'local' | 'disabled'  // 'auto' по умолчанию
  
  // Настройки загрузки
  remoteUrl?: string                 // URL для загрузки source maps (если отличается от пути файла)
  timeout?: number                   // Таймаут загрузки в ms (по умолчанию: 5000)
  
  // Кэширование
  cacheSize?: number                 // Максимальное количество кэшированных source maps (по умолчанию: 50)
  cacheTTL?: number                  // Время жизни кэша в ms (по умолчанию: 3600000)
  
  // Ограничения
  maxFileSize?: number               // Максимальный размер source map в байтах (по умолчанию: 5MB)
  
  // Безопасность
  allowedDomains?: string[]          // Разрешенные домены для загрузки source maps
  fallbackToOriginal?: boolean       // При ошибке показывать оригинальный стек (по умолчанию: true)
}
```

#### 7.2.5 Интеграция с логами ошибок

```typescript
// Расширение UnifiedLogEntry для ошибок
interface UnifiedLogEntry {
  // ... существующие поля ...
  error: {
    occurred: boolean
    message: string | null
    name: string | null
    stack: string | null
    
    // Добавляем source-mapped стек
    sourceMappedStack?: {
      original: string | null
      originalFrames: SourceMappedStack | null
      status: 'pending' | 'success' | 'failed' | 'disabled'
    }
  }
}
```

#### 7.2.6 Автоматическое обогащение логов

```typescript
// В методе handleLog
private async handleLog(entry: UnifiedLogEntry): Promise<void> {
  // Если есть ошибка со стеком и включена поддержка source maps
  if (entry.error.occurred && entry.error.stack && this.options.sourceMap?.enabled) {
    // Асинхронное обогащение (не блокирует основной поток)
    this.enrichWithSourceMap(entry).then(enriched => {
      this.store.updateLog(entry.id, enriched)
    })
  }
  
  // ... остальная логика
}
```

### 7.3 Технические требования

- Поддержка форматов source map v3
- Работа с HTTP/HTTPS протоколами для загрузки .map файлов
- Обработка CORS для кросс-доменных source maps
- Корректная обработка ошибок загрузки без падения приложения
- Возможность отключения в production для экономии трафика

---

## 8. Core Web Vitals Integration

### 8.1 Назначение
Интеграция с метриками Core Web Vitals (LCP, FCP, CLS, INP) для корреляции сетевой активности с ключевыми показателями производительности страницы. Это позволяет выявлять сетевые запросы, негативно влияющие на пользовательский опыт.

### 8.2 Функциональные требования

#### 8.2.1 Собираемые метрики

| Метрика | Описание | API |
|---------|----------|-----|
| **LCP** (Largest Contentful Paint) | Время отрисовки самого крупного элемента | `new LargestContentfulPaint()` |
| **FCP** (First Contentful Paint) | Время первой отрисовки контента | `new PerformanceObserver('paint')` |
| **CLS** (Cumulative Layout Shift) | Накопленный сдвиг макета | `new LayoutShift()` |
| **INP** (Interaction to Next Paint) | Задержка ответа на взаимодействие | `new EventTiming()` |
| **TTFB** (Time to First Byte) | Время до первого байта ответа | `performance.getEntriesByType('navigation')` |
| **FID** (First Input Delay) | Задержка первого ввода | `new FirstInputDelay()` |

#### 8.2.2 Структура Web Vitals данных

```typescript
interface WebVitalsData {
  // Основные метрики
  lcp?: {
    value: number
    element: string | null
    url: string | null
    timestamp: number
  }
  fcp?: { value: number; timestamp: number }
  cls?: { value: number; timestamp: number; sources: LayoutShiftSource[] }
  inp?: { value: number; target: string | null; timestamp: number }
  ttfb?: { value: number; timestamp: number }
  fid?: { value: number; timestamp: number }
  
  // Моменты измерения
  measurements: {
    navigationStart: number
    pageLoad: number
    domContentLoaded: number
    firstPaint: number
    firstContentfulPaint: number
  }
  
  // Корреляция с запросами
  activeRequestsAtLCP?: UnifiedLogEntry[]
  activeRequestsAtFCP?: UnifiedLogEntry[]
  requestsBlockingINP?: UnifiedLogEntry[]
}
```

#### 8.2.3 Интеграция с сетевыми логами

```typescript
// Расширение UnifiedLogEntry
interface UnifiedLogEntry {
  // ... существующие поля ...
  
  performance?: {
    // Влияние на Core Web Vitals
    impactedLCP: boolean      // Запрос выполнялся во время LCP
    impactedFCP: boolean      // Запрос выполнялся во время FCP
    blockedINP: boolean       // Запрос заблокировал интерактивность
    
    // Временные метки относительно метрик
    startRelativeToLCP: number | null   // Разница между startTime и LCP
    endRelativeToLCP: number | null     // Разница между endTime и LCP
  }
}
```

#### 8.2.4 API для доступа к Web Vitals

```typescript
interface WebVitalsAPI {
  // Получение текущих метрик
  getCurrentVitals(): WebVitalsData
  
  // Подписка на изменения метрик
  onVitalChange(callback: (vital: VitalData) => void): () => void
  
  // Корреляция запроса с метриками
  correlateRequest(log: UnifiedLogEntry): {
    impactedMetrics: ('LCP' | 'FCP' | 'CLS' | 'INP')[]
    severity: 'high' | 'medium' | 'low'
    recommendation: string
  }
  
  // Получение запросов, влияющих на метрики
  getRequestsImpactingLCP(): UnifiedLogEntry[]
  getRequestsImpactingFCP(): UnifiedLogEntry[]
  getRequestsBlockingINP(): UnifiedLogEntry[]
}
```

#### 8.2.5 Визуализация в UI

```vue
<template>
  <div class="web-vitals-panel">
    <div class="metrics-grid">
      <div class="metric" :class="getLcpClass()">
        <span class="label">LCP</span>
        <span class="value">{{ formatTime(lcp) }}</span>
        <span class="status">{{ getLcpStatus() }}</span>
      </div>
      <!-- ... другие метрики ... -->
    </div>
    
    <div class="impact-list">
      <h4>Requests impacting LCP</h4>
      <div v-for="req in lcpRequests" :key="req.id" class="request-item">
        <span class="method">{{ req.method }}</span>
        <span class="url">{{ req.url }}</span>
        <span class="duration">{{ req.duration }}ms</span>
      </div>
    </div>
  </div>
</template>
```

#### 8.2.6 Конфигурация

```typescript
interface WebVitalsConfig {
  enabled?: boolean                  // Включено ли (по умолчанию: false)
  
  // Какие метрики отслеживать
  metrics?: {
    lcp?: boolean    // по умолчанию: true
    fcp?: boolean    // по умолчанию: true
    cls?: boolean    // по умолчанию: true
    inp?: boolean    // по умолчанию: true
    ttfb?: boolean   // по умолчанию: true
  }
  
  // Пороги для предупреждений
  thresholds?: {
    lcp?: { good: number; poor: number }      // по умолчанию: { good: 2500, poor: 4000 }
    fcp?: { good: number; poor: number }      // по умолчанию: { good: 1800, poor: 3000 }
    cls?: { good: number; poor: number }      // по умолчанию: { good: 0.1, poor: 0.25 }
    inp?: { good: number; poor: number }      // по умолчанию: { good: 200, poor: 500 }
  }
  
  // Автоматическая корреляция
  autoCorrelate?: boolean            // Автоматически связывать запросы с метриками (по умолчанию: true)
  
  // Отправка метрик в remote
  sendToRemote?: boolean             // Отправлять метрики вместе с логами (по умолчанию: false)
}
```

### 8.3 Технические требования

- Использование PerformanceObserver API
- Поддержка fallback для браузеров без поддержки Web Vitals
- Корректная работа в SSR/SSG (без window)
- Низкое влияние на производительность (менее 1ms на запись)

---

## 9. OpenTelemetry Support

### 9.1 Назначение
Обеспечить совместимость с OpenTelemetry — стандартом для сбора телеметрии. Это позволяет пользователям с существующей observability инфраструктурой (Jaeger, Zipkin, Tempo, Datadog, New Relic) интегрировать сетевые логи в свою экосистему.

### 9.2 Функциональные требования

#### 9.2.1 OpenTelemetry Span Structure

```typescript
interface OTelSpan {
  name: string                      // Имя спана (например, "HTTP GET /api/users")
  kind: SpanKind                    // CLIENT, SERVER, PRODUCER, CONSUMER
  traceId: string                   // 32-символьный hex ID
  spanId: string                    // 16-символьный hex ID
  parentSpanId?: string             // ID родительского спана
  startTime: number                 // Unix nano timestamp
  endTime: number                   // Unix nano timestamp
  attributes: Record<string, any>   // Атрибуты спана
  events: OTelEvent[]               // События в рамках спана
  status: OTelStatus                // Статус спана
}

interface OTelEvent {
  name: string
  timestamp: number
  attributes: Record<string, any>
}

type SpanKind = 'CLIENT' | 'SERVER' | 'PRODUCER' | 'CONSUMER' | 'INTERNAL'
```

#### 9.2.2 Преобразование логов в OTel spans

```typescript
interface OTelConverter {
  /**
   * Преобразование HTTP лога в OTel span
   */
  httpToSpan(log: UnifiedLogEntry): OTelSpan
  
  /**
   * Преобразование WebSocket лога в OTel span
   */
  websocketToSpan(log: UnifiedLogEntry): OTelSpan
  
  /**
   * Преобразование SSE лога в OTel span
   */
  sseToSpan(log: UnifiedLogEntry): OTelSpan
  
  /**
   * Экспорт логов в формате OTLP
   */
  exportToOTLP(logs: UnifiedLogEntry[]): OTLPPayload
}
```

#### 9.2.3 Соответствие семантическим конвенциям

| HTTP лог | OTel атрибут | Пример |
|----------|--------------|--------|
| `method` | `http.request.method` | `"GET"` |
| `url` | `url.full` | `"https://api.example.com/users"` |
| `status` | `http.response.status_code` | `200` |
| `duration` | `http.request.duration` | `123` (ms) |
| `request.bodySize` | `http.request.body.size` | `1024` |
| `response.bodySize` | `http.response.body.size` | `2048` |

#### 9.2.4 Экспортеры

```typescript
interface OTelExporter {
  /**
   * Экспорт в OTLP (OpenTelemetry Protocol)
   */
  exportToOTLP(spans: OTelSpan[], endpoint: string): Promise<void>
  
  /**
   * Экспорт в формате Jaeger
   */
  exportToJaeger(spans: OTelSpan[]): string
  
  /**
   * Экспорт в формате Zipkin
   */
  exportToZipkin(spans: OTelSpan[]): string
  
  /**
   * Прямая отправка в Collector
   */
  sendToCollector(spans: OTelSpan[], collectorUrl: string): Promise<void>
}
```

#### 9.2.5 Интеграция с существующим трассированием

```typescript
interface OTelIntegration {
  /**
   * Извлечение существующего trace context из заголовков
   */
  extractTraceContext(headers: Record<string, string>): {
    traceId: string
    spanId: string
    traceFlags: number
  } | null
  
  /**
   * Добавление trace context в исходящие запросы
   */
  injectTraceContext(headers: Record<string, string>, context: TraceContext): void
  
  /**
   * Связывание лога с существующим trace
   */
  linkToTrace(log: UnifiedLogEntry, traceContext: TraceContext): UnifiedLogEntry
}
```

#### 9.2.6 Конфигурация

```typescript
interface OpenTelemetryConfig {
  enabled?: boolean                  // Включено ли (по умолчанию: false)
  
  // Режим работы
  mode?: 'export' | 'trace'          // export: только экспорт, trace: создание спанов
  
  // Экспорт
  exporter?: {
    type: 'otlp' | 'jaeger' | 'zipkin' | 'custom'
    endpoint?: string                // URL для экспорта
    headers?: Record<string, string> // Заголовки для экспорта
    batchSize?: number               // Размер батча (по умолчанию: 100)
    flushInterval?: number           // Интервал отправки в ms (по умолчанию: 5000)
  }
  
  // Настройки спанов
  span?: {
    includeRequestBody?: boolean     // Включать тело запроса (по умолчанию: false)
    includeResponseBody?: boolean    // Включать тело ответа (по умолчанию: false)
    includeHeaders?: boolean         // Включать заголовки (по умолчанию: true)
    truncateBodySize?: number        // Максимальный размер тела в байтах (по умолчанию: 1024)
  }
  
  // Идентификация сервиса
  serviceName?: string               // Имя сервиса (по умолчанию: 'vue-app')
  serviceVersion?: string            // Версия сервиса
  
  // Распределенная трассировка
  propagateTraceContext?: boolean    // Пробрасывать trace context в запросы (по умолчанию: true)
  extractTraceContext?: boolean      // Извлекать trace context из входящих запросов (по умолчанию: true)
}
```

#### 9.2.7 API методы

```typescript
interface OpenTelemetryAPI {
  // Получение текущего trace ID
  getCurrentTraceId(): string | null
  
  // Создание пользовательского спана
  startSpan(name: string, attributes?: Record<string, any>): SpanHandle
  
  // Добавление атрибутов к текущему спану
  setAttributes(attributes: Record<string, any>): void
  
  // Запись события в текущий span
  addEvent(name: string, attributes?: Record<string, any>): void
  
  // Принудительный экспорт
  flush(): Promise<void>
}

interface SpanHandle {
  end(): void
  setAttribute(key: string, value: any): void
  addEvent(name: string, attributes?: Record<string, any>): void
  recordException(error: Error): void
}
```

#### 9.2.8 Использование в приложении

```typescript
// Инициализация
app.use(NetworkDashboard, {
  openTelemetry: {
    enabled: true,
    serviceName: 'my-vue-app',
    exporter: {
      type: 'otlp',
      endpoint: 'http://otel-collector:4318/v1/traces',
    },
  },
})

// В компоненте
const { startSpan, addEvent } = useOpenTelemetry()

const handleSubmit = async () => {
  const span = startSpan('user-submit', { userId: props.userId })
  try {
    await fetch('/api/submit', { method: 'POST', body: data })
    addEvent('submit-success')
  } catch (error) {
    span.recordException(error)
  } finally {
    span.end()
  }
}
```

### 9.3 Технические требования

- Отсутствие обязательных зависимостей (OpenTelemetry SDK подключается опционально)
- Поддержка W3C Trace Context (traceparent, tracestate заголовки)
- Возможность работы без Collector (прямая отправка в backend)
- Корректная обработка больших объемов трассировочных данных

---

## 10. Критерии приемки

### 10.1 Vue DevTools Integration
- ✅ Инспектор появляется в Vue DevTools после установки плагина
- ✅ Список запросов отображается корректно
- ✅ Фильтрация и поиск работают
- ✅ Детальный просмотр запроса доступен
- ✅ Статистика отображается корректно

### 10.2 Source Map Support
- ✅ Ошибки с стектрейсами расшифровываются при наличии source maps
- ✅ Расшифрованные стеки отображаются в UI
- ✅ Работает кэширование source maps
- ✅ Обработка ошибок загрузки не ломает приложение

### 10.3 Core Web Vitals Integration
- ✅ Метрики собираются и отображаются
- ✅ Корреляция запросов с метриками работает
- ✅ Запросы, влияющие на LCP, выделяются в UI
- ✅ Работает в браузерах с поддержкой Web Vitals API

### 10.4 OpenTelemetry Support
- ✅ Логи преобразуются в OTel spans
- ✅ Экспорт в OTLP работает
- ✅ Проброс trace context через заголовки работает
- ✅ Интеграция с существующей observability инфраструктурой возможна

---

## 11. План реализации

| Этап | Задача | Оценка |
|------|--------|--------|
| 1 | Vue DevTools — регистрация инспектора и базовая интеграция | 2 дня |
| 2 | Vue DevTools — фильтры, детальный просмотр, статистика | 2 дня |
| 3 | Source Map Support — загрузчик и парсер source maps | 2 дня |
| 4 | Source Map Support — интеграция с логами ошибок | 1 день |
| 5 | Core Web Vitals — сбор метрик | 2 дня |
| 6 | Core Web Vitals — корреляция с запросами и UI | 2 дня |
| 7 | OpenTelemetry — преобразование логов в spans | 2 дня |
| 8 | OpenTelemetry — экспортеры и интеграция | 2 дня |
| 9 | Интеграционное тестирование всех модулей | 2 дня |
| 10 | Документация и примеры | 1 день |

**Итого:** ~18 дней