
# ⚙️ PERPLEXITY LIMITATIONS & OPTIMIZATION GUIDE
## Ограничения платформы и способы их обхода

---

## 🚨 КРИТИЧЕСКИЕ ОГРАНИЧЕНИЯ

### 1. Rate Limiting (Ограничение запросов)

| Тип | Лимит | Решение |
|-----|-------|---------|
| API Calls | 1000/мин на проект | Кэширование, батчинг |
| Edge Functions | 50MB payload | Компрессия данных |
| Real-time subscribers | 200 на таблицу | Фильтрация подписок |
| Storage uploads | 5GB/месяц (Free) | Оптимизация размера |

```typescript
// ❌ НЕПРАВИЛЬНО: слишком много запросов
for (let i = 0; i < 1000; i++) {
  await supabase.from('items').insert({ data: i })
}

// ✅ ПРАВИЛЬНО: батчинг
const items = Array.from({ length: 1000 }, (_, i) => ({ data: i }))
await supabase.from('items').insert(items)

// ✅ ОПТИМАЛЬНО: батчинг с кэшированием
const cache = new Map()
const batchInsert = async (items, batchSize = 100) => {
  for (let i = 0; i < items.length; i += batchSize) {
    const batch = items.slice(i, i + batchSize)
    const cacheKey = JSON.stringify(batch)
    
    if (cache.has(cacheKey)) {
      console.log('Using cached batch')
      continue
    }
    
    await supabase.from('items').insert(batch)
    cache.set(cacheKey, true)
  }
}
```

### 2. Database Size Limits

```sql
-- Free tier: 500MB
-- Pro tier: 100GB
-- Enterprise: Unlimited

-- Мониторим размер
SELECT
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size
FROM pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;

-- Архивируем старые данные
CREATE TABLE items_archive AS
SELECT * FROM items
WHERE created_at < NOW() - INTERVAL '1 year';

DELETE FROM items
WHERE created_at < NOW() - INTERVAL '1 year';
```

### 3. Real-time Connection Limits

```typescript
// ❌ ПРОБЛЕМА: слишком много подписок
const subscriptions = []
for (let i = 0; i < 100; i++) {
  subscriptions.push(
    supabase
      .channel(`items:${i}`)
      .on('postgres_changes', 
          { event: '*', schema: 'public', table: 'items' },
          (payload) => console.log(payload))
      .subscribe()
  )
}

// ✅ РЕШЕНИЕ: одна подписка с фильтром
const subscription = supabase
  .channel('items-all')
  .on('postgres_changes',
      { event: '*', schema: 'public', table: 'items' },
      (payload) => {
        // Фильтруем на клиенте
        if (payload.new.user_id === currentUserId) {
          handleUpdate(payload)
        }
      })
  .subscribe()

// ✅ ЕЩЕ ЛУЧШЕ: используем условие фильтра
const subscription = supabase
  .channel('items-user')
  .on('postgres_changes',
      {
        event: '*',
        schema: 'public',
        table: 'items',
        filter: `user_id=eq.${currentUserId}`
      },
      (payload) => handleUpdate(payload))
  .subscribe()
```

---

## 🔧 ОБХОД ОГРАНИЧЕНИЙ

### Техника 1: Database Query Optimization

```typescript
// ❌ НЕОПТИМАЛЬНО: N+1 проблема
const users = await supabase
  .from('users')
  .select('*')

for (const user of users) {
  const posts = await supabase
    .from('posts')
    .select('*')
    .eq('user_id', user.id)
  // Выполняем N+1 запросов
}

// ✅ ОПТИМАЛЬНО: используем JOIN
const { data } = await supabase
  .from('users')
  .select(`
    *,
    posts:id (id, title, content)
  `)

// ✅ ИСПОЛЬЗОВАНИЕ BATCH QUERY
const userIds = users.map(u => u.id)
const posts = await supabase
  .from('posts')
  .select('*')
  .in('user_id', userIds)
```

### Техника 2: Кэширование данных

```typescript
// Локальное кэширование
class DataCache {
  private cache = new Map()
  private ttl = 5 * 60 * 1000 // 5 минут

  async get(key: string, fetcher: () => Promise<any>) {
    const cached = this.cache.get(key)
    
    if (cached && Date.now() - cached.time < this.ttl) {
      return cached.data
    }

    const data = await fetcher()
    this.cache.set(key, { data, time: Date.now() })
    return data
  }

  clear(key?: string) {
    if (key) {
      this.cache.delete(key)
    } else {
      this.cache.clear()
    }
  }
}

// Использование
const cache = new DataCache()
const items = await cache.get('items-all', () => 
  supabase.from('items').select('*')
)
```

### Техника 3: Pagination для больших датасетов

```typescript
// ❌ НЕПРАВИЛЬНО: загружаем 10000 строк
const { data } = await supabase
  .from('items')
  .select('*')
  .limit(10000)

// ✅ ПРАВИЛЬНО: пагинация
const PAGE_SIZE = 50

async function paginate() {
  let page = 0
  let hasMore = true

  while (hasMore) {
    const from = page * PAGE_SIZE
    const to = from + PAGE_SIZE - 1

    const { data } = await supabase
      .from('items')
      .select('*')
      .range(from, to)

    if (!data || data.length < PAGE_SIZE) {
      hasMore = false
    }

    // Обрабатываем пакет данных
    processItems(data)
    page++
  }
}
```

### Техника 4: Сжатие данных

```typescript
// Используем gzip для больших объемов
import { compress, decompress } from 'https://esm.sh/lz-string'

// При сохранении
const largeData = { /* huge object */ }
const compressed = compress(JSON.stringify(largeData))

await supabase
  .from('cache')
  .insert({ key: 'data', value: compressed })

// При загрузке
const { data } = await supabase
  .from('cache')
  .select('value')
  .eq('key', 'data')
  .single()

const largeData = JSON.parse(decompress(data.value))
```

### Техника 5: Background Processing

```typescript
// Используем Edge Functions для async обработки
const processLargeDataset = async (datasetId: string) => {
  // Запускаем функцию асинхронно
  await supabase.functions.invoke('process-dataset', {
    body: { datasetId },
    // Не ждем результат
  })

  // Возвращаем сразу
  return { status: 'processing', datasetId }
}

// Edge Function обработает в фоне
// supabase/functions/process-dataset/index.ts
serve(async (req) => {
  const { datasetId } = await req.json()

  // Долгая обработка
  const data = await fetchLargeDataset(datasetId)
  const processed = await processData(data)

  // Сохраняем результат
  await supabase
    .from('results')
    .insert({ dataset_id: datasetId, data: processed })

  return new Response(JSON.stringify({ done: true }))
})
```

---

## 📊 PERFORMANCE OPTIMIZATION

### Индексирование базы данных

```sql
-- Создаем индексы для часто используемых запросов
CREATE INDEX idx_items_user_id ON items(user_id);
CREATE INDEX idx_items_created_at ON items(created_at DESC);
CREATE INDEX idx_posts_user_id ON posts(user_id);

-- Составной индекс
CREATE INDEX idx_items_user_created 
  ON items(user_id, created_at DESC);

-- Полнотекстовый поиск индекс
CREATE INDEX idx_items_title_search 
  ON items USING GIN (to_tsvector('english', title));

-- Проверяем есть ли неиспользуемые индексы
SELECT schemaname, tablename, indexname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```

### Query Performance Monitoring

```typescript
// Логируем время выполнения запросов
async function monitoredQuery(
  name: string,
  fn: () => Promise<any>
) {
  const start = performance.now()
  
  try {
    const result = await fn()
    const duration = performance.now() - start
    
    console.log(`✅ ${name}: ${duration.toFixed(2)}ms`)
    
    if (duration > 1000) {
      console.warn(`⚠️ Slow query: ${name}`)
      // Отправляем метрику
      await trackMetric('slow_query', { name, duration })
    }
    
    return result
  } catch (error) {
    const duration = performance.now() - start
    console.error(`❌ ${name}: ${duration.toFixed(2)}ms`, error)
    throw error
  }
}

// Использование
const items = await monitoredQuery('fetch-items', () =>
  supabase.from('items').select('*')
)
```

---

## 🛡️ SECURITY & RATE LIMITING

### Защита от DDoS

```typescript
// Rate limiting на Edge Function уровне
import { RateLimiter } from 'https://esm.sh/bottleneck'

const limiter = new RateLimiter({
  minTime: 100, // минимум 100ms между запросами
  maxConcurrent: 10 // макс 10 одновременных
})

serve(async (req) => {
  try {
    // Ограничиваем по IP
    const clientIp = req.headers.get('x-forwarded-for')
    
    await limiter.schedule(() => {
      return processRequest(req, clientIp)
    })
  } catch (error) {
    return new Response('Rate limit exceeded', { status: 429 })
  }
})
```

### Query Timeout

```sql
-- Устанавливаем максимальное время выполнения запроса
ALTER ROLE postgres SET statement_timeout = '30s';

-- В приложении - прерываем зависшие функции
const timeoutPromise = (ms) => 
  new Promise((_, reject) => 
    setTimeout(() => reject(new Error('Timeout')), ms)
  )

const result = await Promise.race([
  supabase.from('large_table').select('*'),
  timeoutPromise(5000) // 5 секунд максимум
])
```

---

## 📈 SCALABILITY PATTERNS

### Vertical Sharding (для больших таблиц)

```sql
-- Если таблица растет очень быстро, разделяем по датам
CREATE TABLE events_2025_01 PARTITION OF events
  FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

CREATE TABLE events_2025_02 PARTITION OF events
  FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');

-- Запросы автоматически используют нужную партицию
SELECT * FROM events WHERE created_at >= '2025-01-15'
```

### Materialized Views (для сложных запросов)

```sql
-- Создаем материализованное представление для аналитики
CREATE MATERIALIZED VIEW user_stats AS
SELECT
  u.id,
  COUNT(p.id) as total_posts,
  COUNT(DISTINCT p.created_at::date) as days_active,
  MAX(p.created_at) as last_post_date
FROM users u
LEFT JOIN posts p ON u.id = p.user_id
GROUP BY u.id;

-- Обновляем периодически (через Edge Function)
REFRESH MATERIALIZED VIEW CONCURRENTLY user_stats;
```

---

## ✅ OPTIMIZATION CHECKLIST

- [ ] Используются индексы для часто запрашиваемых полей
- [ ] Реализовано кэширование данных
- [ ] Используется пагинация для больших датасетов
- [ ] Оптимизированы JOIN запросы
- [ ] Внедрено компрессирование данных если нужно
- [ ] Настроены лимиты запросов (rate limiting)
- [ ] Логируются медленные запросы
- [ ] Используются материализованные представления
- [ ] Реализована архивизация старых данных
- [ ] Настроены алерты на превышение лимитов

---

## 🚀 PRO TIPS

### 1. Используйте stored procedures для сложной логики
```sql
CREATE FUNCTION transfer_funds(
  from_user UUID,
  to_user UUID,
  amount DECIMAL
) RETURNS boolean AS $$
BEGIN
  UPDATE accounts SET balance = balance - amount 
  WHERE user_id = from_user;
  
  UPDATE accounts SET balance = balance + amount 
  WHERE user_id = to_user;
  
  RETURN true;
END;
$$ LANGUAGE plpgsql;
```

### 2. Batch операции вместо циклов
```typescript
// ❌ Медленно
for (const id of ids) {
  await deleteItem(id)
}

// ✅ Быстро
await supabase
  .from('items')
  .delete()
  .in('id', ids)
```

### 3. Выбирайте нужные колонки
```typescript
// ❌ Всю строку загружаем
const { data } = await supabase
  .from('items')
  .select('*')

// ✅ Только нужные поля
const { data } = await supabase
  .from('items')
  .select('id,name,price')
```

---

**Версия 1.5 | Ноябрь 2025 | FORGE Optimization Guide**
