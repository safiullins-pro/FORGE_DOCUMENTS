
# 🚀 FORGE PERPLEXITY COMPLETE FRAMEWORK
## Исчерпывающее руководство по использованию платформы Perplexity (ноябрь 2025)

---

## 📚 ОГЛАВЛЕНИЕ

1. [Архитектура платформы](#архитектура-платформы)
2. [Основные возможности](#основные-возможности)
3. [Фреймворки для разработки](#фреймворки-для-разработки)
4. [Практические примеры](#практические-примеры)
5. [Миграция из Loveable на Perplexity](#миграция-из-loveable-на-perplexity)
6. [Лучшие практики](#лучшие-практики)

---

## 🏗️ АРХИТЕКТУРА ПЛАТФОРМЫ

### 1. Четырехуровневая архитектура Perplexity

```
┌─────────────────────────────────────────────────────────────┐
│  УРОВЕНЬ 1: FRONTEND (React + TypeScript + Tailwind CSS)    │
│  - Компоненты интерфейса                                   │
│  - State management (Context API / Zustand)                 │
│  - Real-time updates                                         │
└─────────────────────────────────────────────────────────────┘
                            ↑↓ API
┌─────────────────────────────────────────────────────────────┐
│  УРОВЕНЬ 2: EDGE FUNCTIONS (Deno/TypeScript)                │
│  - API endpoints                                             │
│  - Authentication middleware                                 │
│  - Request validation                                        │
└─────────────────────────────────────────────────────────────┘
                            ↑↓ SQL
┌─────────────────────────────────────────────────────────────┐
│  УРОВЕНЬ 3: DATABASE (PostgreSQL + Supabase)               │
│  - Schema & migrations                                       │
│  - RLS (Row Level Security) policies                        │
│  - Triggers & stored procedures                             │
└─────────────────────────────────────────────────────────────┘
                            ↑↓ Files
┌─────────────────────────────────────────────────────────────┐
│  УРОВЕНЬ 4: STORAGE (S3-compatible + CDN)                   │
│  - Media files                                               │
│  - User uploads                                              │
│  - Static assets                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2. Компоненты системы

| Компонент | Назначение | Язык | Хостинг |
|-----------|-----------|------|---------|
| **Frontend** | UI/UX интерфейс | React 18.3 | Vercel/Edge |
| **API Layer** | Business logic | TypeScript + Deno | Supabase Edge Functions |
| **Database** | Data persistence | PostgreSQL 15+ | Supabase Cloud |
| **Auth** | Authentication & authorization | Supabase Auth | Supabase |
| **Storage** | File management | S3-compatible | Supabase Storage |

---

## 🎯 ОСНОВНЫЕ ВОЗМОЖНОСТИ

### 1. Система аутентификации (Authentication)

```typescript
// Поддерживаемые методы:
const authMethods = {
  email_password: "Email + пароль",
  oauth_google: "OAuth Google",
  oauth_github: "OAuth GitHub",
  oauth_microsoft: "OAuth Microsoft",
  magic_link: "Magic Link (Email only)",
  phone_sms: "SMS OTP",
  single_sign_on: "SSO (Enterprise)"
};

// ПРИМЕР: Регистрация и вход
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(url, key)

// Sign up
const { data, error } = await supabase.auth.signUp({
  email: 'user@example.com',
  password: 'secure_password_123',
  options: {
    emailRedirectTo: `${window.location.origin}/auth/callback`,
    data: {
      full_name: 'Иван Петров',
      company: 'FORGE LLC'
    }
  }
})

// Sign in
const { data, error } = await supabase.auth.signInWithPassword({
  email: 'user@example.com',
  password: 'secure_password_123'
})

// Sign out
await supabase.auth.signOut()
```

### 2. Real-time синхронизация (Real-time Subscriptions)

```typescript
// Слушаем изменения в реальном времени
const channel = supabase
  .channel('realtime:public:products')
  .on(
    'postgres_changes',
    { event: 'INSERT', schema: 'public', table: 'products' },
    (payload) => {
      console.log('Новый продукт:', payload.new)
    }
  )
  .subscribe()

// Отписка
supabase.removeChannel(channel)
```

### 3. API Functions (Edge Functions)

```typescript
// Создание Edge Function для обработки запросов
// supabase/functions/process-payment/index.ts

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  // Handle CORS
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const { amount, userId } = await req.json()

    // Инициализируем Supabase клиент
    const supabaseClient = createClient(
      Deno.env.get('SUPABASE_URL'),
      Deno.env.get('SUPABASE_ANON_KEY')
    )

    // Обработка платежа (пример с Stripe)
    const stripeResponse = await fetch('https://api.stripe.com/v1/charges', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${Deno.env.get('STRIPE_SECRET_KEY')}`,
        'Content-Type': 'application/x-www-form-urlencoded',
      },
      body: new URLSearchParams({
        amount: (amount * 100).toString(),
        currency: 'usd',
        source: 'tok_visa',
      }),
    })

    const stripeData = await stripeResponse.json()

    // Сохраняем результат в БД
    const { data, error } = await supabaseClient
      .from('transactions')
      .insert({
        user_id: userId,
        amount: amount,
        stripe_charge_id: stripeData.id,
        status: 'completed'
      })

    return new Response(
      JSON.stringify({ success: true, transaction: data }),
      { headers: { ...corsHeaders, 'Content-Type': 'application/json' } },
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: error.message }),
      { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } },
    )
  }
})
```

### 4. Row Level Security (RLS) - Защита данных

```sql
-- Создаем таблицу с RLS
CREATE TABLE user_profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  username TEXT UNIQUE NOT NULL,
  bio TEXT,
  avatar_url TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Включаем RLS
ALTER TABLE user_profiles ENABLE ROW LEVEL SECURITY;

-- POLICY: Пользователи видят все профили
CREATE POLICY "Public profiles are viewable by everyone"
  ON user_profiles
  FOR SELECT
  USING (true);

-- POLICY: Пользователи редактируют только свой профиль
CREATE POLICY "Users can update own profile"
  ON user_profiles
  FOR UPDATE
  USING (auth.uid() = id)
  WITH CHECK (auth.uid() = id);

-- POLICY: Пользователи могут удалить только свой профиль
CREATE POLICY "Users can delete own profile"
  ON user_profiles
  FOR DELETE
  USING (auth.uid() = id);
```

---

## 🛠️ ФРЕЙМВОРКИ ДЛЯ РАЗРАБОТКИ

### ФРЕЙМВОРК 1: Создание полноценного CRUD приложения

```typescript
// 📁 Структура проекта
src/
├── components/
│   ├── ItemList.tsx          # Компонент списка
│   ├── ItemForm.tsx          # Форма создания/редактирования
│   └── ItemDetail.tsx        # Детальный просмотр
├── contexts/
│   └── ItemContext.tsx       # State management
├── hooks/
│   ├── useItems.ts           # Hook для операций с items
│   ├── useAuth.ts            # Hook для аутентификации
│   └── useSupabase.ts        # Hook инициализации
├── services/
│   ├── itemService.ts        # API calls для items
│   ├── authService.ts        # API calls для auth
│   └── supabaseClient.ts     # Конфигурация
├── types/
│   └── index.ts              # TypeScript интерфейсы
└── pages/
    ├── ItemsPage.tsx         # Главная страница
    ├── ItemDetailPage.tsx    # Страница товара
    └── AdminPage.tsx         # Админ панель

// ===== IMPLEMENTATION =====

// 1️⃣ types/index.ts
export interface Item {
  id: string;
  title: string;
  description: string;
  price: number;
  user_id: string;
  created_at: string;
  updated_at: string;
}

export interface User {
  id: string;
  email: string;
  username: string;
}

// 2️⃣ services/supabaseClient.ts
import { createClient } from '@supabase/supabase-js'

export const supabase = createClient(
  process.env.REACT_APP_SUPABASE_URL || '',
  process.env.REACT_APP_SUPABASE_ANON_KEY || ''
)

// 3️⃣ services/itemService.ts
import { supabase } from './supabaseClient'
import { Item } from '../types'

export const itemService = {
  // READ - Получить все товары
  async getAll(): Promise<Item[]> {
    const { data, error } = await supabase
      .from('items')
      .select('*')
      .order('created_at', { ascending: false })

    if (error) throw error
    return data || []
  },

  // READ - Получить товар по ID
  async getById(id: string): Promise<Item | null> {
    const { data, error } = await supabase
      .from('items')
      .select('*')
      .eq('id', id)
      .single()

    if (error) throw error
    return data
  },

  // CREATE - Создать новый товар
  async create(item: Omit<Item, 'id' | 'created_at' | 'updated_at'>): Promise<Item> {
    const { data, error } = await supabase
      .from('items')
      .insert([item])
      .select()
      .single()

    if (error) throw error
    return data
  },

  // UPDATE - Обновить товар
  async update(id: string, updates: Partial<Item>): Promise<Item> {
    const { data, error } = await supabase
      .from('items')
      .update(updates)
      .eq('id', id)
      .select()
      .single()

    if (error) throw error
    return data
  },

  // DELETE - Удалить товар
  async delete(id: string): Promise<void> {
    const { error } = await supabase
      .from('items')
      .delete()
      .eq('id', id)

    if (error) throw error
  }
}

// 4️⃣ hooks/useItems.ts
import { useCallback, useState } from 'react'
import { itemService } from '../services/itemService'
import { Item } from '../types'

export const useItems = () => {
  const [items, setItems] = useState<Item[]>([])
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const fetchItems = useCallback(async () => {
    try {
      setLoading(true)
      const data = await itemService.getAll()
      setItems(data)
      setError(null)
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Unknown error')
    } finally {
      setLoading(false)
    }
  }, [])

  const addItem = useCallback(async (item: Omit<Item, 'id' | 'created_at' | 'updated_at'>) => {
    try {
      const newItem = await itemService.create(item)
      setItems(prev => [newItem, ...prev])
      return newItem
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Unknown error')
      throw err
    }
  }, [])

  const updateItem = useCallback(async (id: string, updates: Partial<Item>) => {
    try {
      const updated = await itemService.update(id, updates)
      setItems(prev => prev.map(item => item.id === id ? updated : item))
      return updated
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Unknown error')
      throw err
    }
  }, [])

  const deleteItem = useCallback(async (id: string) => {
    try {
      await itemService.delete(id)
      setItems(prev => prev.filter(item => item.id !== id))
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Unknown error')
      throw err
    }
  }, [])

  return { items, loading, error, fetchItems, addItem, updateItem, deleteItem }
}

// 5️⃣ components/ItemList.tsx
import React, { useEffect } from 'react'
import { useItems } from '../hooks/useItems'
import { Item } from '../types'

export const ItemList: React.FC = () => {
  const { items, loading, error, fetchItems, deleteItem } = useItems()

  useEffect(() => {
    fetchItems()
  }, [fetchItems])

  if (loading) return <div className="p-4">Загрузка...</div>
  if (error) return <div className="p-4 text-red-600">Ошибка: {error}</div>

  return (
    <div className="p-4">
      <h1 className="text-2xl font-bold mb-4">Товары</h1>
      <ul className="space-y-2">
        {items.map((item: Item) => (
          <li key={item.id} className="flex justify-between items-center border p-2 rounded">
            <div>
              <h3 className="font-semibold">{item.title}</h3>
              <p className="text-gray-600">{item.description}</p>
              <p className="text-lg font-bold">${item.price}</p>
            </div>
            <button
              onClick={() => deleteItem(item.id)}
              className="bg-red-500 text-white px-4 py-2 rounded hover:bg-red-600"
            >
              Удалить
            </button>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

### ФРЕЙМВОРК 2: Интеграция с платежными системами

```typescript
// Stripe integration через Edge Function

// supabase/functions/create-payment-intent/index.ts
import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import Stripe from "https://esm.sh/stripe@14.0.0?target=deno";

const stripe = new Stripe(Deno.env.get("STRIPE_SECRET_KEY") || "");

serve(async (req) => {
  if (req.method === "POST") {
    const { amount, description, userId } = await req.json();

    try {
      const paymentIntent = await stripe.paymentIntents.create({
        amount: amount * 100, // Stripe использует центы
        currency: "usd",
        description: description,
        metadata: { userId },
        automatic_payment_methods: {
          enabled: true,
        },
      });

      return new Response(
        JSON.stringify({
          clientSecret: paymentIntent.client_secret,
        }),
        { headers: { "Content-Type": "application/json" } }
      );
    } catch (error) {
      return new Response(
        JSON.stringify({ error: error.message }),
        { status: 400, headers: { "Content-Type": "application/json" } }
      );
    }
  }

  return new Response("OK");
});
```

### ФРЕЙМВОРК 3: Real-time Chat приложение

```typescript
// 📁 Real-time chat с Supabase

// Database schema
CREATE TABLE messages (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id),
  channel_id TEXT NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE channels (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

// React Component
import React, { useEffect, useState } from 'react'
import { supabase } from '../services/supabaseClient'

export const ChatRoom: React.FC<{ channelId: string }> = ({ channelId }) => {
  const [messages, setMessages] = useState<any[]>([])
  const [newMessage, setNewMessage] = useState('')
  const [user, setUser] = useState<any>(null)

  useEffect(() => {
    // Получаем текущего пользователя
    supabase.auth.getUser().then(({ data }) => {
      setUser(data.user)
    })

    // Загружаем исторические сообщения
    supabase
      .from('messages')
      .select('*')
      .eq('channel_id', channelId)
      .order('created_at', { ascending: true })
      .then(({ data }) => {
        setMessages(data || [])
      })

    // Подписываемся на новые сообщения в реальном времени
    const subscription = supabase
      .channel(`messages:${channelId}`)
      .on(
        'postgres_changes',
        { event: 'INSERT', schema: 'public', table: 'messages', filter: `channel_id=eq.${channelId}` },
        (payload) => {
          setMessages(prev => [...prev, payload.new])
        }
      )
      .subscribe()

    return () => {
      supabase.removeChannel(subscription)
    }
  }, [channelId])

  const sendMessage = async () => {
    if (!newMessage.trim() || !user) return

    const { error } = await supabase
      .from('messages')
      .insert({
        user_id: user.id,
        channel_id: channelId,
        content: newMessage
      })

    if (!error) {
      setNewMessage('')
    }
  }

  return (
    <div className="flex flex-col h-screen">
      <div className="flex-1 overflow-y-auto p-4 space-y-2">
        {messages.map((msg) => (
          <div key={msg.id} className="border rounded p-2">
            <p className="font-semibold">{msg.user_id}</p>
            <p>{msg.content}</p>
            <p className="text-sm text-gray-500">{new Date(msg.created_at).toLocaleString()}</p>
          </div>
        ))}
      </div>
      <div className="p-4 border-t">
        <div className="flex gap-2">
          <input
            type="text"
            value={newMessage}
            onChange={(e) => setNewMessage(e.target.value)}
            onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
            placeholder="Введите сообщение..."
            className="flex-1 border rounded px-3 py-2"
          />
          <button
            onClick={sendMessage}
            className="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600"
          >
            Отправить
          </button>
        </div>
      </div>
    </div>
  )
}
```

---

## 📋 ПРАКТИЧЕСКИЕ ПРИМЕРЫ

### Пример 1: Admin Dashboard

```typescript
// src/pages/AdminDashboard.tsx
import React, { useEffect, useState } from 'react'
import { supabase } from '../services/supabaseClient'

export const AdminDashboard: React.FC = () => {
  const [stats, setStats] = useState({
    totalUsers: 0,
    totalRevenue: 0,
    activeOrders: 0,
    conversionRate: 0
  })

  useEffect(() => {
    const fetchStats = async () => {
      // Получаем количество пользователей
      const { count: userCount } = await supabase
        .from('auth.users')
        .select('*', { count: 'exact', head: true })

      // Получаем сумму доходов
      const { data: revenue } = await supabase
        .from('transactions')
        .select('amount')
        .eq('status', 'completed')

      const totalRevenue = revenue?.reduce((sum, t) => sum + t.amount, 0) || 0

      // Получаем активные заказы
      const { count: activeOrders } = await supabase
        .from('orders')
        .select('*', { count: 'exact', head: true })
        .eq('status', 'active')

      setStats({
        totalUsers: userCount || 0,
        totalRevenue,
        activeOrders: activeOrders || 0,
        conversionRate: 3.5 // Пример
      })
    }

    fetchStats()
  }, [])

  return (
    <div className="p-8">
      <h1 className="text-3xl font-bold mb-8">Admin Dashboard</h1>
      <div className="grid grid-cols-4 gap-4">
        <div className="bg-blue-100 p-4 rounded">
          <p className="text-gray-600">Total Users</p>
          <p className="text-2xl font-bold">{stats.totalUsers}</p>
        </div>
        <div className="bg-green-100 p-4 rounded">
          <p className="text-gray-600">Total Revenue</p>
          <p className="text-2xl font-bold">${stats.totalRevenue.toFixed(2)}</p>
        </div>
        <div className="bg-yellow-100 p-4 rounded">
          <p className="text-gray-600">Active Orders</p>
          <p className="text-2xl font-bold">{stats.activeOrders}</p>
        </div>
        <div className="bg-purple-100 p-4 rounded">
          <p className="text-gray-600">Conversion Rate</p>
          <p className="text-2xl font-bold">{stats.conversionRate}%</p>
        </div>
      </div>
    </div>
  )
}
```

### Пример 2: Multi-tenant система

```typescript
// Database setup для multi-tenant
CREATE TABLE organizations (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  owner_id UUID REFERENCES auth.users(id),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE organization_members (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  organization_id UUID REFERENCES organizations(id),
  user_id UUID REFERENCES auth.users(id),
  role TEXT DEFAULT 'member', -- admin, member, viewer
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE organization_data (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  organization_id UUID REFERENCES organizations(id),
  data JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

-- RLS Policies
ALTER TABLE organization_data ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can see their organization's data"
  ON organization_data
  FOR SELECT
  USING (
    organization_id IN (
      SELECT organization_id FROM organization_members
      WHERE user_id = auth.uid()
    )
  );
```

---

## 🔄 МИГРАЦИЯ ИЗ LOVEABLE НА PERPLEXITY

### Step 1: Подготовка проекта

```bash
# Инициализируем Supabase проект
supabase init
supabase link --project-ref your-project-ref

# Создаем migrations
supabase migration new init_schema
```

### Step 2: Экспорт данных из Loveable

```typescript
// Если у вас уже есть Loveable приложение:
// 1. Экспортируем все данные в JSON
// 2. Преобразуем в формат Supabase
// 3. Импортируем в новую БД

import { exportAllData } from './loveable-exporter'
import { transformToSupabase } from './data-transformer'

const lovableData = await exportAllData()
const supabaseData = transformToSupabase(lovableData)
await importToSupabase(supabaseData)
```

### Step 3: Создание Edge Functions

```bash
# Создаем функцию
supabase functions new process-order

# Тестируем локально
supabase functions serve

# Деплоим
supabase functions deploy process-order
```

---

## ✅ ЛУЧШИЕ ПРАКТИКИ

### 1. Безопасность

```typescript
// ✅ ПРАВИЛЬНО: Используем RLS для защиты данных
const { data, error } = await supabase
  .from('user_posts')
  .select('*')
  // RLS автоматически фильтрует данные по auth.uid()

// ❌ НЕПРАВИЛЬНО: Фильтрация на frontend
const { data, error } = await supabase
  .from('user_posts')
  .select('*')
// Потом вручную фильтруем: data.filter(p => p.user_id === userId)
```

### 2. Производительность

```typescript
// ✅ ПРАВИЛЬНО: Используем selecte() для ограничения полей
const { data } = await supabase
  .from('users')
  .select('id,email,username')
  .limit(10)

// ❌ НЕПРАВИЛЬНО: Загружаем все данные
const { data } = await supabase
  .from('users')
  .select('*')
```

### 3. Обработка ошибок

```typescript
// ✅ ПРАВИЛЬНО: Обрабатываем все типы ошибок
try {
  const { data, error } = await supabase
    .from('items')
    .select('*')

  if (error) {
    console.error('Database error:', error)
    throw new Error('Failed to fetch items')
  }

  return data
} catch (err) {
  console.error('Unexpected error:', err)
  // Логируем в систему мониторинга
  await logError(err)
}
```

### 4. State Management с Context API

```typescript
// contexts/AppContext.tsx
import React, { createContext, useContext, useState } from 'react'

interface AppContextType {
  user: any | null
  setUser: (user: any) => void
  loading: boolean
  setLoading: (loading: boolean) => void
}

const AppContext = createContext<AppContextType | undefined>(undefined)

export const AppProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [user, setUser] = useState(null)
  const [loading, setLoading] = useState(true)

  return (
    <AppContext.Provider value={{ user, setUser, loading, setLoading }}>
      {children}
    </AppContext.Provider>
  )
}

export const useApp = () => {
  const context = useContext(AppContext)
  if (!context) throw new Error('useApp must be used within AppProvider')
  return context
}
```

---

## 🎯 QUICK START ЧЕКЛИСТ

### Для новых проектов:

- [ ] Создать Supabase проект
- [ ] Настроить аутентификацию (Email, OAuth)
- [ ] Создать таблицы с RLS policies
- [ ] Развернуть Edge Functions
- [ ] Создать React приложение
- [ ] Интегрировать Supabase клиент
- [ ] Тестировать CRUD операции
- [ ] Настроить Real-time подписки
- [ ] Добавить обработку ошибок
- [ ] Развернуть на production

---

## 📞 КОНТАКТНАЯ ИНФОРМАЦИЯ ДЛЯ ПОДДЕРЖКИ

### Perplexity Documentation
- 📖 https://perplexity.com/docs
- 💬 Telegram: @PerplexitySupport
- 🐛 Issues: github.com/perplexity/issues

### Supabase Resources
- 📚 https://supabase.com/docs
- 🔗 https://supabase.com/api
- 📧 support@supabase.com

---

**Создано для FORGE團 | Версия 1.0 | Ноябрь 2025**
