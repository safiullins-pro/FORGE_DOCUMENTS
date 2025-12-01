
# 🏗️ PERPLEXITY BACKEND IMPLEMENTATION GUIDE
## Полный гайд создания готовых решений в облаке (Backend для облака)

---

## 📌 ЧАСТЬ 1: АРХИТЕКТУРА BACKEND'А

### Структура Edge Functions

```
supabase/
├── functions/
│   ├── auth/
│   │   ├── signup/index.ts          # Регистрация
│   │   ├── signin/index.ts          # Вход
│   │   └── refresh-token/index.ts   # Обновление токена
│   │
│   ├── crud/
│   │   ├── create-item/index.ts     # Create
│   │   ├── read-items/index.ts      # Read
│   │   ├── update-item/index.ts     # Update
│   │   └── delete-item/index.ts     # Delete
│   │
│   ├── payments/
│   │   ├── create-invoice/index.ts  # Счета
│   │   ├── process-payment/index.ts # Платежи
│   │   └── webhook/index.ts         # Webhooks
│   │
│   ├── notifications/
│   │   ├── send-email/index.ts      # Email
│   │   ├── send-sms/index.ts        # SMS
│   │   └── send-push/index.ts       # Push notifications
│   │
│   ├── analytics/
│   │   ├── track-event/index.ts     # Тракинг
│   │   ├── get-stats/index.ts       # Статистика
│   │   └── export-data/index.ts     # Экспорт
│   │
│   ├── ai/
│   │   ├── generate-content/index.ts # Контент (OpenAI)
│   │   ├── summarize/index.ts        # Суммаризация
│   │   └── translate/index.ts        # Перевод
│   │
│   └── utils/
│       ├── cors-handler/index.ts     # CORS
│       ├── error-handler/index.ts    # Ошибки
│       └── logger/index.ts           # Логирование
```

---

## 🔐 ЧАСТЬ 2: EDGE FUNCTIONS - ПОЛНЫЕ ПРИМЕРЫ

### 1. Authentication Function

```typescript
// supabase/functions/auth/signin/index.ts

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";
import { corsHeaders } from "../cors-helper.ts";

interface SignInRequest {
  email: string;
  password: string;
}

interface SignInResponse {
  user: {
    id: string;
    email: string;
  };
  session: {
    access_token: string;
    refresh_token: string;
    expires_in: number;
  };
}

serve(async (req: Request) => {
  // Handle CORS
  if (req.method === "OPTIONS") {
    return new Response("ok", { headers: corsHeaders });
  }

  try {
    const { email, password }: SignInRequest = await req.json();

    // Валидация входных данных
    if (!email || !password) {
      throw new Error("Email and password are required");
    }

    if (!email.includes("@")) {
      throw new Error("Invalid email format");
    }

    // Создаем Supabase клиент
    const supabase = createClient(
      Deno.env.get("SUPABASE_URL") || "",
      Deno.env.get("SUPABASE_ANON_KEY") || ""
    );

    // Вход пользователя
    const { data, error } = await supabase.auth.signInWithPassword({
      email,
      password,
    });

    if (error) {
      throw error;
    }

    const response: SignInResponse = {
      user: {
        id: data.user!.id,
        email: data.user!.email || "",
      },
      session: {
        access_token: data.session!.access_token,
        refresh_token: data.session!.refresh_token || "",
        expires_in: data.session!.expires_in || 3600,
      },
    };

    return new Response(JSON.stringify(response), {
      headers: { ...corsHeaders, "Content-Type": "application/json" },
      status: 200,
    });
  } catch (error) {
    console.error("Error:", error);

    return new Response(
      JSON.stringify({
        error: error instanceof Error ? error.message : "Unknown error",
      }),
      {
        headers: { ...corsHeaders, "Content-Type": "application/json" },
        status: 400,
      }
    );
  }
});
```

### 2. CRUD Create Function

```typescript
// supabase/functions/crud/create-item/index.ts

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";
import { corsHeaders } from "../cors-helper.ts";

interface CreateItemRequest {
  title: string;
  description: string;
  price: number;
  category: string;
}

serve(async (req: Request) => {
  if (req.method === "OPTIONS") {
    return new Response("ok", { headers: corsHeaders });
  }

  try {
    const authHeader = req.headers.get("Authorization");
    if (!authHeader) {
      throw new Error("Missing authorization header");
    }

    const token = authHeader.replace("Bearer ", "");
    const supabase = createClient(
      Deno.env.get("SUPABASE_URL") || "",
      Deno.env.get("SUPABASE_ANON_KEY") || "",
      {
        global: {
          headers: {
            Authorization: `Bearer ${token}`,
          },
        },
      }
    );

    // Получаем текущего пользователя
    const {
      data: { user },
      error: userError,
    } = await supabase.auth.getUser();

    if (userError || !user) {
      throw new Error("Unauthorized");
    }

    const {
      title,
      description,
      price,
      category,
    }: CreateItemRequest = await req.json();

    // Валидация
    if (!title || !description || !price || !category) {
      throw new Error("Missing required fields");
    }

    if (price < 0) {
      throw new Error("Price must be positive");
    }

    // Создаем товар
    const { data, error } = await supabase
      .from("items")
      .insert({
        user_id: user.id,
        title,
        description,
        price,
        category,
        created_at: new Date().toISOString(),
      })
      .select();

    if (error) {
      throw error;
    }

    return new Response(JSON.stringify(data[0]), {
      headers: { ...corsHeaders, "Content-Type": "application/json" },
      status: 201,
    });
  } catch (error) {
    console.error("Error:", error);

    return new Response(
      JSON.stringify({
        error: error instanceof Error ? error.message : "Unknown error",
      }),
      {
        headers: { ...corsHeaders, "Content-Type": "application/json" },
        status: error instanceof Error && error.message === "Unauthorized"
          ? 401
          : 400,
      }
    );
  }
});
```

### 3. Payment Processing Function

```typescript
// supabase/functions/payments/process-payment/index.ts

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

const stripe = await import("https://esm.sh/stripe@14.0.0?target=deno");

interface PaymentRequest {
  amount: number;
  currency: string;
  description: string;
  payment_method_id: string;
}

serve(async (req: Request) => {
  if (req.method === "OPTIONS") {
    return new Response("ok", {
      headers: {
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Methods": "POST, OPTIONS",
        "Access-Control-Allow-Headers": "Content-Type, Authorization",
      },
    });
  }

  try {
    const authHeader = req.headers.get("Authorization");
    if (!authHeader) throw new Error("Unauthorized");

    const token = authHeader.replace("Bearer ", "");
    const supabase = createClient(
      Deno.env.get("SUPABASE_URL") || "",
      Deno.env.get("SUPABASE_ANON_KEY") || "",
      {
        global: {
          headers: { Authorization: `Bearer ${token}` },
        },
      }
    );

    const { data: { user } } = await supabase.auth.getUser();
    if (!user) throw new Error("Unauthorized");

    const {
      amount,
      currency,
      description,
      payment_method_id,
    }: PaymentRequest = await req.json();

    // Создаем платеж в Stripe
    const stripeClient = new stripe.Stripe(
      Deno.env.get("STRIPE_SECRET_KEY") || ""
    );

    const paymentIntent = await stripeClient.paymentIntents.create({
      amount: Math.round(amount * 100), // Convert to cents
      currency: currency.toLowerCase(),
      description: description,
      payment_method: payment_method_id,
      confirm: true,
      metadata: {
        user_id: user.id,
      },
    });

    // Сохраняем транзакцию в БД
    const { data: transaction } = await supabase
      .from("transactions")
      .insert({
        user_id: user.id,
        stripe_payment_id: paymentIntent.id,
        amount,
        currency,
        status: paymentIntent.status,
        created_at: new Date().toISOString(),
      })
      .select()
      .single();

    return new Response(JSON.stringify({ transaction }), {
      headers: { "Content-Type": "application/json" },
      status: 200,
    });
  } catch (error) {
    console.error("Payment error:", error);

    return new Response(
      JSON.stringify({
        error: error instanceof Error ? error.message : "Payment failed",
      }),
      {
        headers: { "Content-Type": "application/json" },
        status: 400,
      }
    );
  }
});
```

### 4. Email Notification Function

```typescript
// supabase/functions/notifications/send-email/index.ts

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";

interface EmailRequest {
  to: string;
  subject: string;
  html: string;
  templateId?: string;
}

serve(async (req: Request) => {
  if (req.method === "OPTIONS") {
    return new Response("ok", {
      headers: {
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Methods": "POST, OPTIONS",
      },
    });
  }

  try {
    const { to, subject, html }: EmailRequest = await req.json();

    // Используем SendGrid или другой email сервис
    const emailApiKey = Deno.env.get("SENDGRID_API_KEY");

    const response = await fetch("https://api.sendgrid.com/v3/mail/send", {
      method: "POST",
      headers: {
        Authorization: `Bearer ${emailApiKey}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        personalizations: [{ to: [{ email: to }] }],
        from: { email: "noreply@example.com", name: "FORGE" },
        subject: subject,
        content: [{ type: "text/html", value: html }],
      }),
    });

    if (!response.ok) {
      throw new Error(`SendGrid error: ${response.statusText}`);
    }

    return new Response(JSON.stringify({ success: true }), {
      headers: { "Content-Type": "application/json" },
      status: 200,
    });
  } catch (error) {
    console.error("Email error:", error);

    return new Response(
      JSON.stringify({ error: "Failed to send email" }),
      { status: 400, headers: { "Content-Type": "application/json" } }
    );
  }
});
```

### 5. Analytics Tracking Function

```typescript
// supabase/functions/analytics/track-event/index.ts

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

interface TrackEventRequest {
  event_name: string;
  event_data: Record<string, any>;
  user_id?: string;
}

serve(async (req: Request) => {
  try {
    const { event_name, event_data, user_id }: TrackEventRequest =
      await req.json();

    const supabase = createClient(
      Deno.env.get("SUPABASE_URL") || "",
      Deno.env.get("SUPABASE_SERVICE_ROLE_KEY") || ""
    );

    // Сохраняем событие в таблицу analytics
    const { error } = await supabase.from("events").insert({
      event_name,
      event_data,
      user_id,
      created_at: new Date().toISOString(),
      ip_address: req.headers.get("x-forwarded-for"),
      user_agent: req.headers.get("user-agent"),
    });

    if (error) throw error;

    return new Response(JSON.stringify({ tracked: true }), {
      headers: { "Content-Type": "application/json" },
      status: 200,
    });
  } catch (error) {
    console.error("Tracking error:", error);
    return new Response(
      JSON.stringify({ error: "Tracking failed" }),
      { status: 400, headers: { "Content-Type": "application/json" } }
    );
  }
});
```

---

## 📦 ЧАСТЬ 3: DATABASE SCHEMA

```sql
-- ===== USERS & AUTH =====
CREATE TABLE user_profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  username TEXT UNIQUE NOT NULL,
  full_name TEXT,
  avatar_url TEXT,
  bio TEXT,
  company TEXT,
  website TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- ===== PRODUCTS/ITEMS =====
CREATE TABLE items (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES auth.users(id),
  title TEXT NOT NULL,
  description TEXT NOT NULL,
  price DECIMAL(10, 2) NOT NULL,
  category TEXT,
  image_url TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- ===== TRANSACTIONS =====
CREATE TABLE transactions (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES auth.users(id),
  stripe_payment_id TEXT,
  amount DECIMAL(10, 2) NOT NULL,
  currency TEXT DEFAULT 'USD',
  status TEXT DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT NOW()
);

-- ===== EVENTS (Analytics) =====
CREATE TABLE events (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  event_name TEXT NOT NULL,
  event_data JSONB,
  user_id UUID REFERENCES auth.users(id),
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- ===== ROW LEVEL SECURITY =====
ALTER TABLE items ENABLE ROW LEVEL SECURITY;
ALTER TABLE transactions ENABLE ROW LEVEL SECURITY;

-- Policies for items
CREATE POLICY "Items visible to all" ON items FOR SELECT USING (true);
CREATE POLICY "Users can create items" ON items FOR INSERT WITH CHECK (auth.uid() = user_id);
CREATE POLICY "Users can update own items" ON items FOR UPDATE USING (auth.uid() = user_id);
CREATE POLICY "Users can delete own items" ON items FOR DELETE USING (auth.uid() = user_id);

-- Policies for transactions
CREATE POLICY "Users can view own transactions" ON transactions FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users can create transactions" ON transactions FOR INSERT WITH CHECK (auth.uid() = user_id);
```

---

## 🚀 ЧАСТЬ 4: РАЗВЕРТЫВАНИЕ (DEPLOYMENT)

### Локальное тестирование

```bash
# 1. Инициализируем Supabase
supabase init

# 2. Запускаем локальный сервер
supabase start

# 3. Тестируем functions
supabase functions serve

# 4. Деплоим функцию
supabase functions deploy create-item --project-ref your-project-ref
```

### Production развертывание

```bash
# 1. Логируемся в Supabase CLI
supabase login

# 2. Линкуем проект
supabase link --project-ref your-project-ref

# 3. Деплоим все functions
supabase functions deploy

# 4. Проверяем логи
supabase functions get-logs create-item --project-ref your-project-ref

# 5. Смотрим переменные окружения
supabase secrets list
```

---

## 📊 ЧАСТЬ 5: ИНТЕГРАЦИЯ В FRONTEND

```typescript
// src/services/api.ts

const API_BASE = import.meta.env.VITE_SUPABASE_URL + '/functions/v1'

export const apiClient = {
  // Auth
  async signIn(email: string, password: string) {
    const res = await fetch(`${API_BASE}/auth/signin`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password })
    })
    return res.json()
  },

  // CRUD
  async createItem(item: any, token: string) {
    const res = await fetch(`${API_BASE}/crud/create-item`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token}`
      },
      body: JSON.stringify(item)
    })
    return res.json()
  },

  // Payments
  async processPayment(payment: any, token: string) {
    const res = await fetch(`${API_BASE}/payments/process-payment`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token}`
      },
      body: JSON.stringify(payment)
    })
    return res.json()
  },

  // Notifications
  async sendEmail(email: any) {
    const res = await fetch(`${API_BASE}/notifications/send-email`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(email)
    })
    return res.json()
  },

  // Analytics
  async trackEvent(event: any) {
    const res = await fetch(`${API_BASE}/analytics/track-event`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(event)
    })
    return res.json()
  }
}
```

---

## ✅ ЧЕКЛИСТ BACKEND ИМПЛЕМЕНТАЦИИ

- [ ] Создан Supabase проект
- [ ] Настроены переменные окружения (.env)
- [ ] Создана database schema с RLS
- [ ] Написаны Edge Functions
- [ ] Протестированы локально
- [ ] Развернуты на production
- [ ] Настроены webhooks
- [ ] Добавлены логи и мониторинг
- [ ] Написана документация API
- [ ] Протестирована безопасность

---

**Создано для FORGE | Backend Implementation v1.0 | Ноябрь 2025**
