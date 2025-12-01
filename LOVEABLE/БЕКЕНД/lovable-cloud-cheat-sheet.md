# 🚀 LOVABLE CLOUD CHEAT SHEET
## Полное Руководство по Командам и Паттернам

---

## 📊 БАЗА ДАННЫХ (PostgreSQL)

### Основные Операции

```typescript
// SELECT - Чтение данных
const { data, error } = await supabase
  .from('table_name')
  .select('*')
  .eq('column', 'value')
  .order('created_at', { ascending: false })
  .limit(10);

// INSERT - Создание записи
const { data, error } = await supabase
  .from('table_name')
  .insert([
    { column1: 'value1', column2: 'value2' }
  ])
  .select();

// UPDATE - Обновление
const { data, error } = await supabase
  .from('table_name')
  .update({ column: 'new_value' })
  .eq('id', recordId)
  .select();

// DELETE - Удаление
const { data, error } = await supabase
  .from('table_name')
  .delete()
  .eq('id', recordId);

// UPSERT - Создание или обновление
const { data, error } = await supabase
  .from('table_name')
  .upsert({ id: 1, column: 'value' })
  .select();
```

### Фильтры и Модификаторы

```typescript
// Сравнение
.eq('column', value)        // равно
.neq('column', value)       // не равно
.gt('column', value)        // больше
.gte('column', value)       // больше или равно
.lt('column', value)        // меньше
.lte('column', value)       // меньше или равно

// Поиск
.like('column', '%pattern%')     // LIKE
.ilike('column', '%pattern%')    // ILIKE (без учета регистра)
.in('column', [1, 2, 3])         // IN
.contains('array_column', ['value'])
.textSearch('column', 'query')

// NULL проверки
.is('column', null)
.not('column', 'is', null)

// Комбинации
.or('status.eq.published,status.eq.draft')
```

### JOIN операции

```typescript
// Один ко многим
const { data } = await supabase
  .from('posts')
  .select(`
    *,
    author:users(id, name, avatar),
    comments(id, text, created_at)
  `);

// Многие ко многим
const { data } = await supabase
  .from('posts')
  .select(`
    *,
    tags:post_tags(tag_id, tags(name))
  `);
```

### Агрегация

```typescript
// Подсчет
const { count } = await supabase
  .from('table')
  .select('*', { count: 'exact', head: true });

// Группировка (через SQL функцию)
const { data } = await supabase
  .rpc('get_stats_by_category');
```

---

## 🔐 АУТЕНТИФИКАЦИЯ

### Регистрация и Вход

```typescript
// Email + Password регистрация
const { data, error } = await supabase.auth.signUp({
  email: 'user@example.com',
  password: 'secure_password',
  options: {
    emailRedirectTo: `${window.location.origin}/`,
    data: {
      username: 'john_doe',
      full_name: 'John Doe'
    }
  }
});

// Email + Password вход
const { data, error } = await supabase.auth.signInWithPassword({
  email: 'user@example.com',
  password: 'secure_password'
});

// Google OAuth
const { data, error } = await supabase.auth.signInWithOAuth({
  provider: 'google',
  options: {
    redirectTo: `${window.location.origin}/auth/callback`
  }
});

// Выход
await supabase.auth.signOut();
```

### Управление Сессией

```typescript
// Получить текущего пользователя
const { data: { user } } = await supabase.auth.getUser();

// Получить сессию
const { data: { session } } = await supabase.auth.getSession();

// Обновить токен
const { data: { session }, error } = await supabase.auth.refreshSession();

// Слушать изменения auth
supabase.auth.onAuthStateChange((event, session) => {
  console.log(event, session);
  // События: SIGNED_IN, SIGNED_OUT, TOKEN_REFRESHED, USER_UPDATED
});
```

### Управление Профилем

```typescript
// Обновить метаданные пользователя
const { data, error } = await supabase.auth.updateUser({
  data: { username: 'new_username' }
});

// Изменить email
const { data, error } = await supabase.auth.updateUser({
  email: 'new@example.com'
});

// Изменить пароль
const { data, error } = await supabase.auth.updateUser({
  password: 'new_password'
});

// Сброс пароля
const { data, error } = await supabase.auth.resetPasswordForEmail(
  'user@example.com',
  { redirectTo: `${window.location.origin}/reset-password` }
);
```

---

## ⚡ EDGE FUNCTIONS

### Структура Edge Function

```typescript
import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
};

serve(async (req) => {
  // CORS preflight
  if (req.method === 'OPTIONS') {
    return new Response(null, { headers: corsHeaders });
  }

  try {
    // Получение данных
    const { param1, param2 } = await req.json();
    
    // Supabase клиент
    const supabaseClient = createClient(
      Deno.env.get('SUPABASE_URL') ?? '',
      Deno.env.get('SUPABASE_ANON_KEY') ?? '',
      {
        global: {
          headers: { Authorization: req.headers.get('Authorization')! },
        },
      }
    );

    // Бизнес-логика
    const result = await doSomething(param1, param2);

    return new Response(
      JSON.stringify({ success: true, data: result }),
      { headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    );
  } catch (error) {
    console.error('Error:', error);
    return new Response(
      JSON.stringify({ error: error.message }),
      { 
        status: 500,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' }
      }
    );
  }
});
```

### Вызов Edge Function

```typescript
// Из клиента
const { data, error } = await supabase.functions.invoke('function-name', {
  body: { param1: 'value1', param2: 'value2' }
});

// С авторизацией (автоматически)
const { data, error } = await supabase.functions.invoke('function-name', {
  body: { userId: user.id },
  headers: {
    Authorization: `Bearer ${session.access_token}`
  }
});
```

### Работа с Секретами

```bash
# В Edge Function
const apiKey = Deno.env.get('MY_API_KEY');
const stripeKey = Deno.env.get('STRIPE_SECRET_KEY');
```

---

## 🤖 LOVABLE AI GATEWAY

### Базовый Запрос

```typescript
const LOVABLE_API_KEY = Deno.env.get('LOVABLE_API_KEY');

const response = await fetch('https://ai.gateway.lovable.dev/v1/chat/completions', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${LOVABLE_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    model: 'google/gemini-2.5-flash',
    messages: [
      { role: 'system', content: 'You are a helpful assistant.' },
      { role: 'user', content: 'What is Lovable Cloud?' }
    ],
  }),
});

const data = await response.json();
const answer = data.choices[0].message.content;
```

### Доступные Модели

```typescript
// Google Gemini
'google/gemini-2.5-pro'          // Самый мощный
'google/gemini-3-pro-preview'    // Следующее поколение
'google/gemini-2.5-flash'        // Баланс (РЕКОМЕНДУЕТСЯ)
'google/gemini-2.5-flash-lite'   // Быстрый и дешевый

// OpenAI
'openai/gpt-5'                   // Самый мощный OpenAI
'openai/gpt-5-mini'              // Баланс
'openai/gpt-5-nano'              // Быстрый

// Генерация изображений
'google/gemini-2.5-flash-image'  // Nano banana
'google/gemini-3-pro-image-preview'
```

### Streaming Response

```typescript
const response = await fetch('https://ai.gateway.lovable.dev/v1/chat/completions', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${LOVABLE_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    model: 'google/gemini-2.5-flash',
    messages: [...messages],
    stream: true,
  }),
});

// Возвращаем stream напрямую
return new Response(response.body, {
  headers: { ...corsHeaders, 'Content-Type': 'text/event-stream' },
});
```

### Tool Calling (Structured Output)

```typescript
const response = await fetch('https://ai.gateway.lovable.dev/v1/chat/completions', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${LOVABLE_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    model: 'google/gemini-2.5-flash',
    messages: [
      { role: 'user', content: 'Extract tasks from this text...' }
    ],
    tools: [{
      type: "function",
      function: {
        name: "extract_tasks",
        description: "Extract tasks from text",
        parameters: {
          type: "object",
          properties: {
            tasks: {
              type: "array",
              items: {
                type: "object",
                properties: {
                  title: { type: "string" },
                  priority: { type: "string", enum: ["low", "medium", "high"] }
                }
              }
            }
          },
          required: ["tasks"]
        }
      }
    }],
    tool_choice: { type: "function", function: { name: "extract_tasks" } }
  }),
});
```

---

## 💾 STORAGE

### Загрузка Файлов

```typescript
// Загрузка файла
const { data, error } = await supabase.storage
  .from('bucket-name')
  .upload('folder/filename.png', file, {
    cacheControl: '3600',
    upsert: false
  });

// Замена файла
const { data, error } = await supabase.storage
  .from('bucket-name')
  .upload('folder/filename.png', file, {
    upsert: true
  });
```

### Скачивание и Доступ

```typescript
// Получить публичный URL
const { data } = supabase.storage
  .from('bucket-name')
  .getPublicUrl('folder/filename.png');

// Скачать файл
const { data, error } = await supabase.storage
  .from('bucket-name')
  .download('folder/filename.png');

// Создать подписанный URL (временный доступ)
const { data, error } = await supabase.storage
  .from('bucket-name')
  .createSignedUrl('folder/filename.png', 60); // 60 секунд
```

### Управление Файлами

```typescript
// Список файлов
const { data, error } = await supabase.storage
  .from('bucket-name')
  .list('folder', {
    limit: 100,
    offset: 0,
    sortBy: { column: 'name', order: 'asc' }
  });

// Удаление файла
const { data, error } = await supabase.storage
  .from('bucket-name')
  .remove(['folder/filename.png']);

// Перемещение файла
const { data, error } = await supabase.storage
  .from('bucket-name')
  .move('old/path.png', 'new/path.png');
```

---

## 🔴 REALTIME

### Подписка на Изменения БД

```typescript
// Подписка на INSERT
const channel = supabase
  .channel('schema-db-changes')
  .on(
    'postgres_changes',
    {
      event: 'INSERT',
      schema: 'public',
      table: 'messages'
    },
    (payload) => {
      console.log('New message:', payload.new);
    }
  )
  .subscribe();

// Подписка на UPDATE
supabase
  .channel('updates')
  .on(
    'postgres_changes',
    { event: 'UPDATE', schema: 'public', table: 'posts' },
    (payload) => console.log('Updated:', payload.new)
  )
  .subscribe();

// Подписка на DELETE
supabase
  .channel('deletes')
  .on(
    'postgres_changes',
    { event: 'DELETE', schema: 'public', table: 'users' },
    (payload) => console.log('Deleted:', payload.old)
  )
  .subscribe();

// Отписка
supabase.removeChannel(channel);
```

### Broadcast (Pub/Sub)

```typescript
// Отправка сообщения
const channel = supabase.channel('room-1');
await channel.send({
  type: 'broadcast',
  event: 'cursor-move',
  payload: { x: 100, y: 200 }
});

// Получение сообщений
channel.on('broadcast', { event: 'cursor-move' }, (payload) => {
  console.log('Cursor moved:', payload);
}).subscribe();
```

### Presence (Кто онлайн)

```typescript
const channel = supabase.channel('room-1');

// Присоединиться
await channel.subscribe(async (status) => {
  if (status === 'SUBSCRIBED') {
    await channel.track({
      user_id: user.id,
      username: user.username,
      online_at: new Date().toISOString()
    });
  }
});

// Слушать присутствие
channel.on('presence', { event: 'sync' }, () => {
  const state = channel.presenceState();
  console.log('Online users:', state);
});
```

---

## 🔒 ROW LEVEL SECURITY (RLS)

### Основные Политики

```sql
-- Включить RLS
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

-- SELECT: Каждый видит только свои посты
CREATE POLICY "Users can view own posts"
ON posts FOR SELECT
USING (auth.uid() = user_id);

-- INSERT: Пользователь может создавать только от своего имени
CREATE POLICY "Users can create own posts"
ON posts FOR INSERT
WITH CHECK (auth.uid() = user_id);

-- UPDATE: Пользователь может редактировать только свои посты
CREATE POLICY "Users can update own posts"
ON posts FOR UPDATE
USING (auth.uid() = user_id);

-- DELETE: Пользователь может удалять только свои посты
CREATE POLICY "Users can delete own posts"
ON posts FOR DELETE
USING (auth.uid() = user_id);

-- Публичное чтение
CREATE POLICY "Public read access"
ON posts FOR SELECT
USING (true);
```

### Продвинутые Политики

```sql
-- По ролям
CREATE POLICY "Admins can do anything"
ON posts
USING (
  EXISTS (
    SELECT 1 FROM profiles
    WHERE profiles.user_id = auth.uid()
    AND profiles.role = 'admin'
  )
);

-- По статусу
CREATE POLICY "View published posts"
ON posts FOR SELECT
USING (
  status = 'published' 
  OR auth.uid() = user_id
);

-- По организации
CREATE POLICY "Organization members only"
ON documents FOR SELECT
USING (
  organization_id IN (
    SELECT organization_id 
    FROM memberships 
    WHERE user_id = auth.uid()
  )
);
```

---

## 🎯 ПАТТЕРНЫ И ТРЮКИ

### Параллельное Выполнение

```typescript
// ❌ МЕДЛЕННО (последовательно)
const posts = await supabase.from('posts').select();
const users = await supabase.from('users').select();
const comments = await supabase.from('comments').select();

// ✅ БЫСТРО (параллельно)
const [posts, users, comments] = await Promise.all([
  supabase.from('posts').select(),
  supabase.from('users').select(),
  supabase.from('comments').select()
]);
```

### Оптимистичные Обновления

```typescript
// Сразу обновить UI
setMessages([...messages, newMessage]);

// Потом сохранить в БД
const { error } = await supabase
  .from('messages')
  .insert(newMessage);

// Откатить если ошибка
if (error) {
  setMessages(messages);
  toast.error('Failed to send message');
}
```

### Пагинация с Курсором

```typescript
// Эффективная пагинация
const PAGE_SIZE = 20;
const { data } = await supabase
  .from('posts')
  .select('*')
  .order('created_at', { ascending: false })
  .range(page * PAGE_SIZE, (page + 1) * PAGE_SIZE - 1);
```

### Debounce для Поиска

```typescript
import { useDebounce } from '@/hooks/use-debounce';

const [search, setSearch] = useState('');
const debouncedSearch = useDebounce(search, 300);

useEffect(() => {
  if (debouncedSearch) {
    searchDatabase(debouncedSearch);
  }
}, [debouncedSearch]);
```

---

## 📊 ЛИМИТЫ И КВОТЫ

### База Данных
- **Storage**: 500MB (Free), 8GB (Pro)
- **Transfer**: 2GB (Free), 50GB (Pro)
- **Connections**: 60 одновременных

### Edge Functions
- **Execution time**: 150 секунд max
- **Memory**: 512 MB
- **Invocations**: 500K/месяц (Free), 2M/месяц (Pro)

### Lovable AI
- **Rate limits**: По тарифу
- **Token limits**: Зависит от модели
- **402 Error**: Нужно пополнить баланс
- **429 Error**: Rate limit превышен

### Storage
- **Max file size**: 50 MB (Free), 5 GB (Pro)
- **Bandwidth**: 2 GB/месяц (Free), 50 GB (Pro)

---

## ⚠️ ТИПИЧНЫЕ ОШИБКИ

### 1. Забыли CORS в Edge Function
```typescript
// ❌ WRONG
return new Response(JSON.stringify(data));

// ✅ CORRECT
return new Response(JSON.stringify(data), {
  headers: { ...corsHeaders, 'Content-Type': 'application/json' }
});
```

### 2. Не проверили RLS
```typescript
// Всегда проверяйте что RLS включен
ALTER TABLE table_name ENABLE ROW LEVEL SECURITY;
```

### 3. Не обработали Ошибки
```typescript
// ❌ WRONG
const { data } = await supabase.from('posts').select();

// ✅ CORRECT
const { data, error } = await supabase.from('posts').select();
if (error) {
  console.error('Error:', error);
  toast.error('Failed to load posts');
  return;
}
```

### 4. Утечка Секретов
```typescript
// ❌ WRONG - секрет в клиентском коде
const apiKey = 'sk_live_123456';

// ✅ CORRECT - секрет в Edge Function
const apiKey = Deno.env.get('API_KEY');
```

---

## 🚀 БЫСТРЫЙ СТАРТ CHECKLIST

- [ ] Активировать Lovable Cloud
- [ ] Создать таблицы в Database UI
- [ ] Настроить RLS политики
- [ ] Добавить Authentication
- [ ] Создать Edge Functions для API
- [ ] Настроить Storage buckets
- [ ] Добавить Realtime subscriptions
- [ ] Интегрировать Lovable AI
- [ ] Тестировать локально
- [ ] Deployment на production

---

## 📚 ПОЛЕЗНЫЕ ССЫЛКИ

- [Lovable Cloud Docs](https://docs.lovable.dev/features/cloud)
- [Lovable AI Docs](https://docs.lovable.dev/features/ai)
- [Supabase JS Reference](https://supabase.com/docs/reference/javascript)
- [Deno Standard Library](https://deno.land/std)

---

**© 2025 FORGE - Объединение Свободных Личностей**
