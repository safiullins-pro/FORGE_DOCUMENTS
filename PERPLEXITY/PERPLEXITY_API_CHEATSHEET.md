
# 🌀 PERPLEXITY API CHEAT SHEET
## Быстрый справочник по всем API методам Perplexity + Supabase (2025)

---

## 📡 AUTHENTICATION API

### Основные методы авторизации

```typescript
// ===== SIGN UP (Регистрация) =====
const { data, error } = await supabase.auth.signUp({
  email: 'user@example.com',
  password: 'password123',
  options: {
    data: {
      full_name: 'Иван Петров',
      username: 'ivanov',
      avatar_url: 'https://example.com/avatar.jpg'
    },
    emailRedirectTo: window.location.origin
  }
})

// ===== SIGN IN (Вход) =====
const { data, error } = await supabase.auth.signInWithPassword({
  email: 'user@example.com',
  password: 'password123'
})

// ===== SIGN OUT (Выход) =====
await supabase.auth.signOut()

// ===== OAUTH (Google, GitHub, etc.) =====
const { data, error } = await supabase.auth.signInWithOAuth({
  provider: 'google',
  options: {
    redirectTo: `${window.location.origin}/auth/callback`
  }
})

// ===== MAGIC LINK (Email) =====
const { error } = await supabase.auth.signInWithOtp({
  email: 'user@example.com',
  options: {
    emailRedirectTo: window.location.origin
  }
})

// ===== GET CURRENT USER =====
const { data: { user } } = await supabase.auth.getUser()

// ===== GET SESSION =====
const { data: { session } } = await supabase.auth.getSession()

// ===== REFRESH SESSION =====
const { data, error } = await supabase.auth.refreshSession()

// ===== UPDATE USER =====
const { data, error } = await supabase.auth.updateUser({
  email: 'newemail@example.com',
  password: 'newpassword',
  data: { username: 'newusername' }
})

// ===== RESET PASSWORD =====
const { error } = await supabase.auth.resetPasswordForEmail(
  'user@example.com',
  { redirectTo: `${window.location.origin}/reset-password` }
)

// ===== VERIFY OTP =====
const { data, error } = await supabase.auth.verifyOtp({
  email: 'user@example.com',
  token: '123456',
  type: 'email'
})

// ===== AUTH STATE LISTENER =====
supabase.auth.onAuthStateChange((event, session) => {
  console.log(event) // SIGNED_IN, SIGNED_OUT, TOKEN_REFRESHED, USER_UPDATED
  console.log(session)
})
```

---

## 🗄️ DATABASE API

### SELECT (Чтение данных)

```typescript
// ===== BASIC SELECT =====
const { data, error } = await supabase
  .from('todos')
  .select('*')

// ===== SELECT SPECIFIC COLUMNS =====
const { data } = await supabase
  .from('todos')
  .select('id,title,completed')

// ===== SELECT WITH FILTERING =====
const { data } = await supabase
  .from('todos')
  .select('*')
  .eq('user_id', userId)              // Equals
  .neq('status', 'archived')          // Not equals
  .gt('created_at', '2025-01-01')     // Greater than
  .gte('price', 100)                  // Greater or equal
  .lt('updated_at', '2025-12-31')     // Less than
  .lte('price', 1000)                 // Less or equal
  .like('title', '%shopping%')        // Pattern matching
  .ilike('title', '%SHOPPING%')       // Case-insensitive pattern
  .is('deleted_at', null)             // IS NULL
  .in('status', ['active', 'pending']) // IN array
  .contains('tags', ['urgent'])       // Array contains
  .cs('tags', ['urgent', 'work'])     // Array contained by
  .overlaps('tags', ['urgent', 'bug']) // Array overlaps

// ===== SELECT WITH ORDERING =====
const { data } = await supabase
  .from('todos')
  .select('*')
  .order('created_at', { ascending: false })
  .order('priority', { ascending: true, nullsFirst: false })

// ===== SELECT WITH LIMIT & OFFSET =====
const { data } = await supabase
  .from('todos')
  .select('*')
  .limit(10)
  .range(0, 9)

// ===== SELECT SINGLE ROW =====
const { data, error } = await supabase
  .from('todos')
  .select('*')
  .eq('id', '123')
  .single() // Will throw error if not exactly 1 row

// ===== SELECT WITH COUNT =====
const { data, count } = await supabase
  .from('todos')
  .select('*', { count: 'exact' })

// ===== FULL TEXT SEARCH =====
const { data } = await supabase
  .from('documents')
  .select('*')
  .textSearch('content', 'search query')

// ===== SELECT WITH JOINS =====
const { data } = await supabase
  .from('posts')
  .select(`
    id,
    title,
    author:author_id (id, name, email),
    comments:id (id, text, created_at)
  `)
```

### INSERT (Создание данных)

```typescript
// ===== BASIC INSERT =====
const { data, error } = await supabase
  .from('todos')
  .insert({ title: 'Buy milk', completed: false })

// ===== INSERT MULTIPLE ROWS =====
const { data, error } = await supabase
  .from('todos')
  .insert([
    { title: 'Buy milk', completed: false },
    { title: 'Cook dinner', completed: false },
    { title: 'Read book', completed: true }
  ])

// ===== INSERT WITH RETURNING DATA =====
const { data, error } = await supabase
  .from('todos')
  .insert({ title: 'Buy milk' })
  .select() // Returns the inserted row

// ===== INSERT WITH DEFAULT VALUES =====
// В database.yml указываем DEFAULT значения
const { data } = await supabase
  .from('todos')
  .insert({ title: 'Task' })
  .select()
```

### UPDATE (Обновление данных)

```typescript
// ===== BASIC UPDATE =====
const { data, error } = await supabase
  .from('todos')
  .update({ completed: true })
  .eq('id', '123')

// ===== UPDATE MULTIPLE ROWS =====
const { data } = await supabase
  .from('todos')
  .update({ status: 'archived' })
  .gt('created_at', '2025-01-01')

// ===== UPDATE WITH RETURNING DATA =====
const { data } = await supabase
  .from('todos')
  .update({ completed: true })
  .eq('id', '123')
  .select()

// ===== JSON UPDATE (PostgreSQL) =====
const { data } = await supabase
  .from('users')
  .update({ metadata: { theme: 'dark', language: 'ru' } })
  .eq('id', userId)
  .select()

// ===== INCREMENT FIELD =====
const { data } = await supabase.rpc('increment_counter', { 
  row_id: 123 
})
// CREATE FUNCTION increment_counter(row_id bigint) RETURNS void AS $$
//   UPDATE todos SET count = count + 1 WHERE id = row_id;
// $$ LANGUAGE sql;
```

### DELETE (Удаление данных)

```typescript
// ===== BASIC DELETE =====
const { error } = await supabase
  .from('todos')
  .delete()
  .eq('id', '123')

// ===== DELETE MULTIPLE ROWS =====
const { error } = await supabase
  .from('todos')
  .delete()
  .lt('created_at', '2020-01-01')

// ===== DELETE WITH CONFIRMATION =====
const { data, error } = await supabase
  .from('todos')
  .delete()
  .eq('id', '123')
  .select() // Returns deleted rows for confirmation
```

### UPSERT (Insert or Update)

```typescript
// ===== UPSERT (вставка или обновление) =====
const { data, error } = await supabase
  .from('users')
  .upsert(
    { id: 1, email: 'user@example.com', name: 'John' },
    { onConflict: 'id' } // Колонка для проверки конфликта
  )
```

---

## 🔄 REAL-TIME SUBSCRIPTIONS

```typescript
// ===== SUBSCRIBE TO CHANGES =====
const subscription = supabase
  .channel('realtime:public:todos')
  .on(
    'postgres_changes',
    { event: '*', schema: 'public', table: 'todos' },
    (payload) => {
      console.log('Change:', payload)
      // payload.eventType: INSERT, UPDATE, DELETE
      // payload.new: новые данные
      // payload.old: старые данные
    }
  )
  .subscribe()

// ===== SUBSCRIBE TO INSERT ONLY =====
const subscription = supabase
  .channel('todos-insert')
  .on(
    'postgres_changes',
    { event: 'INSERT', schema: 'public', table: 'todos' },
    (payload) => console.log('New todo:', payload.new)
  )
  .subscribe()

// ===== SUBSCRIBE TO UPDATE ONLY =====
const subscription = supabase
  .channel('todos-update')
  .on(
    'postgres_changes',
    { event: 'UPDATE', schema: 'public', table: 'todos' },
    (payload) => console.log('Updated todo:', payload.new)
  )
  .subscribe()

// ===== SUBSCRIBE TO DELETE ONLY =====
const subscription = supabase
  .channel('todos-delete')
  .on(
    'postgres_changes',
    { event: 'DELETE', schema: 'public', table: 'todos' },
    (payload) => console.log('Deleted todo:', payload.old)
  )
  .subscribe()

// ===== FILTERED SUBSCRIPTION =====
const subscription = supabase
  .channel('user-todos')
  .on(
    'postgres_changes',
    {
      event: '*',
      schema: 'public',
      table: 'todos',
      filter: `user_id=eq.${userId}`
    },
    (payload) => console.log(payload)
  )
  .subscribe()

// ===== UNSUBSCRIBE =====
supabase.removeChannel(subscription)
```

---

## 📦 STORAGE API

```typescript
// ===== UPLOAD FILE =====
const { data, error } = await supabase.storage
  .from('avatars')
  .upload(`${userId}/avatar.jpg`, file, {
    cacheControl: '3600',
    upsert: true
  })

// ===== DOWNLOAD FILE =====
const { data, error } = await supabase.storage
  .from('avatars')
  .download('public/avatar.jpg')

// ===== GET PUBLIC URL =====
const { data } = supabase.storage
  .from('avatars')
  .getPublicUrl('public/avatar.jpg')

// ===== LIST FILES =====
const { data, error } = await supabase.storage
  .from('avatars')
  .list('public', {
    limit: 100,
    offset: 0,
    sortBy: { column: 'name', order: 'asc' }
  })

// ===== DELETE FILE =====
const { data, error } = await supabase.storage
  .from('avatars')
  .remove(['avatar1.jpg', 'avatar2.jpg'])

// ===== COPY FILE =====
const { data, error } = await supabase.storage
  .from('avatars')
  .copy('avatar.jpg', 'avatar-copy.jpg')

// ===== MOVE FILE =====
const { data, error } = await supabase.storage
  .from('avatars')
  .move('avatar.jpg', 'backup/avatar.jpg')

// ===== CREATE SIGNED URL (Временная ссылка) =====
const { data, error } = await supabase.storage
  .from('avatars')
  .createSignedUrl('avatar.jpg', 3600) // Действительна 1 час
```

---

## ⚡ EDGE FUNCTIONS

```typescript
// Развертывание функции
// supabase functions new my-function

// Вызов функции
const { data, error } = await supabase.functions.invoke('my-function', {
  body: { message: 'Hello' }
})

// С аутентификацией
const { data, error } = await supabase.functions.invoke('protected-function', {
  body: { userId: user.id },
  headers: {
    Authorization: `Bearer ${session.access_token}`
  }
})
```

---

## 🔐 SECURITY & RLS

### Row Level Security Policies

```sql
-- ===== ENABLE RLS =====
ALTER TABLE todos ENABLE ROW LEVEL SECURITY;

-- ===== PUBLIC READ =====
CREATE POLICY "Public todos are viewable by everyone"
  ON todos FOR SELECT
  USING (public = true);

-- ===== PERSONAL READ =====
CREATE POLICY "Users can view their own todos"
  ON todos FOR SELECT
  USING (auth.uid() = user_id);

-- ===== INSERT ONLY OWN =====
CREATE POLICY "Users can create their own todos"
  ON todos FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- ===== UPDATE ONLY OWN =====
CREATE POLICY "Users can update their own todos"
  ON todos FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

-- ===== DELETE ONLY OWN =====
CREATE POLICY "Users can delete their own todos"
  ON todos FOR DELETE
  USING (auth.uid() = user_id);

-- ===== ADMIN FULL ACCESS =====
CREATE POLICY "Admins have full access"
  ON todos
  USING (
    auth.uid() IN (
      SELECT user_id FROM admin_users
    )
  );
```

---

## 🛠️ UTILITY FUNCTIONS

```typescript
// ===== CUSTOM FUNCTIONS (RPCs) =====

// Create function in database
CREATE FUNCTION get_user_stats(user_id UUID)
RETURNS JSON AS $$
  SELECT json_build_object(
    'total_todos', COUNT(*),
    'completed_todos', COUNT(*) FILTER (WHERE completed = true),
    'pending_todos', COUNT(*) FILTER (WHERE completed = false)
  )
  FROM todos
  WHERE user_id = $1;
$$ LANGUAGE SQL;

// Call from TypeScript
const { data, error } = await supabase.rpc('get_user_stats', {
  user_id: userId
})
```

---

## 📋 ПОЛЕЗНЫЕ ПАТТЕРНЫ

### Pagination

```typescript
const PAGE_SIZE = 10

const getPaginatedTodos = async (page: number) => {
  const from = page * PAGE_SIZE
  const to = from + PAGE_SIZE - 1

  const { data, error } = await supabase
    .from('todos')
    .select('*')
    .range(from, to)

  return { data, error }
}
```

### Error Handling

```typescript
const handleDatabaseError = (error: any) => {
  switch (error.code) {
    case 'PGRST301':
      console.error('Not found')
      break
    case 'PGRST302':
      console.error('Ambiguous result')
      break
    case '42P01':
      console.error('Table does not exist')
      break
    default:
      console.error('Database error:', error)
  }
}

const { data, error } = await supabase
  .from('todos')
  .select('*')

if (error) handleDatabaseError(error)
```

### Transactions

```typescript
const supabase = createClient(url, key, {
  auth: {
    persistSession: true
  },
  db: {
    schema: 'public'
  }
})

// Использование RPC для транзакций
const { data, error } = await supabase.rpc('transfer_points', {
  from_user: userId1,
  to_user: userId2,
  amount: 100
})
```

---

## 🎯 QUICK TIPS

| Задача | Код |
|--------|------|
| Подсчет строк | `.select('*', { count: 'exact' })` |
| Получить только 1 | `.limit(1).single()` |
| Сортировка DESC | `.order('created_at', { ascending: false })` |
| Логический OR | `.or('status.eq.active,status.eq.pending')` |
| Null проверка | `.is('deleted_at', null)` |
| Между датами | `.gte('date', start).lte('date', end)` |

---

**Версия 2.0 | Ноябрь 2025 | FORGE Team**
