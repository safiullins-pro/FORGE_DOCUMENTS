# 🤖 AI INTEGRATION GUIDE
## Полное Руководство по Lovable AI Gateway

---

## 🎯 ВВЕДЕНИЕ

Lovable AI Gateway предоставляет доступ к мощным AI моделям через единый API:
- **Google Gemini 2.5/3** - Мультимодальные модели для текста и изображений
- **OpenAI GPT-5** - Продвинутые языковые модели
- **Image Generation** - Генерация изображений через Nano banana

### Ключевые Преимущества

✅ **Без настройки** - API ключ уже настроен автоматически
✅ **Единый интерфейс** - OpenAI-совместимый API для всех моделей
✅ **Безопасность** - Секреты хранятся на backend
✅ **Streaming** - Поддержка потоковой передачи
✅ **Tool Calling** - Структурированные выходные данные
✅ **Мультимодальность** - Работа с текстом, изображениями, документами

---

## 🚀 БЫСТРЫЙ СТАРТ

### Шаг 1: Активировать Lovable Cloud

Lovable AI работает только с активированным Lovable Cloud.

### Шаг 2: Создать Edge Function

```typescript
// supabase/functions/ai-chat/index.ts
import { serve } from "https://deno.land/std@0.168.0/http/server.ts";

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
};

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response(null, { headers: corsHeaders });
  }

  try {
    const { messages } = await req.json();
    const LOVABLE_API_KEY = Deno.env.get('LOVABLE_API_KEY');

    const response = await fetch('https://ai.gateway.lovable.dev/v1/chat/completions', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${LOVABLE_API_KEY}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        model: 'google/gemini-2.5-flash',
        messages: messages,
      }),
    });

    const data = await response.json();
    
    return new Response(JSON.stringify(data), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      status: 500,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }
});
```

### Шаг 3: Вызвать из Frontend

```typescript
const { data, error } = await supabase.functions.invoke('ai-chat', {
  body: {
    messages: [
      { role: 'user', content: 'Привет! Расскажи про Lovable Cloud.' }
    ]
  }
});

if (error) {
  console.error('Error:', error);
} else {
  const answer = data.choices[0].message.content;
  console.log('AI:', answer);
}
```

---

## 📊 ДОСТУПНЫЕ МОДЕЛИ

### Google Gemini

#### google/gemini-2.5-pro
- **Описание**: Топовая модель Gemini. Максимальная мощь для сложных задач
- **Когда использовать**: Сложные рассуждения, большой контекст, мультимодальность
- **Context window**: 1M tokens
- **Цена**: Высокая

#### google/gemini-3-pro-preview
- **Описание**: Следующее поколение Pro модели
- **Когда использовать**: Самые сложные задачи, когда 2.5-pro недостаточно
- **Context window**: 2M tokens
- **Цена**: Высокая

#### google/gemini-2.5-flash ⭐ РЕКОМЕНДУЕТСЯ
- **Описание**: Баланс между скоростью и качеством
- **Когда использовать**: Большинство задач (чат, анализ, генерация)
- **Context window**: 1M tokens
- **Цена**: Средняя

#### google/gemini-2.5-flash-lite
- **Описание**: Быстрая и дешевая модель
- **Когда использовать**: Простые задачи, классификация, суммаризация
- **Context window**: 1M tokens
- **Цена**: Низкая

#### google/gemini-2.5-flash-image (Nano banana)
- **Описание**: Генерация изображений
- **Когда использовать**: Создание картинок по описанию
- **Цена**: По запросу

#### google/gemini-3-pro-image-preview
- **Описание**: Следующее поколение генерации изображений
- **Когда использовать**: Высококачественная генерация изображений
- **Цена**: По запросу

### OpenAI

#### openai/gpt-5
- **Описание**: Самая мощная модель OpenAI
- **Когда использовать**: Максимальная точность, сложные рассуждения
- **Context window**: 200K tokens
- **Цена**: Очень высокая

#### openai/gpt-5-mini
- **Описание**: Баланс между GPT-5 и скоростью
- **Когда использовать**: Когда нужна мощь GPT-5 но дешевле
- **Context window**: 128K tokens
- **Цена**: Средняя

#### openai/gpt-5-nano
- **Описание**: Быстрая версия GPT-5
- **Когда использовать**: Высокая скорость для простых задач
- **Context window**: 128K tokens
- **Цена**: Низкая

---

## 💡 ИСПОЛЬЗОВАНИЕ

### Базовый Чат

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
      {
        role: 'system',
        content: 'Ты полезный ассистент, который отвечает кратко и по делу.'
      },
      {
        role: 'user',
        content: 'Что такое Lovable Cloud?'
      }
    ],
  }),
});

const data = await response.json();
const answer = data.choices[0].message.content;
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
    messages: messages,
    stream: true,
  }),
});

// Возвращаем stream в frontend
return new Response(response.body, {
  headers: { ...corsHeaders, 'Content-Type': 'text/event-stream' },
});
```

### Frontend: Обработка Streaming

```typescript
const CHAT_URL = `${import.meta.env.VITE_SUPABASE_URL}/functions/v1/ai-chat`;

async function streamChat(messages: Array<{role: string, content: string}>) {
  const resp = await fetch(CHAT_URL, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${import.meta.env.VITE_SUPABASE_PUBLISHABLE_KEY}`,
    },
    body: JSON.stringify({ messages }),
  });

  if (!resp.ok) throw new Error('Failed to start stream');

  const reader = resp.body!.getReader();
  const decoder = new TextDecoder();
  let buffer = '';

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    
    buffer += decoder.decode(value, { stream: true });
    
    let newlineIndex: number;
    while ((newlineIndex = buffer.indexOf('\n')) !== -1) {
      const line = buffer.slice(0, newlineIndex).trim();
      buffer = buffer.slice(newlineIndex + 1);
      
      if (!line || line.startsWith(':')) continue;
      if (!line.startsWith('data: ')) continue;
      
      const jsonStr = line.slice(6);
      if (jsonStr === '[DONE]') continue;
      
      try {
        const parsed = JSON.parse(jsonStr);
        const content = parsed.choices?.[0]?.delta?.content;
        if (content) {
          // Отобразить токен
          displayToken(content);
        }
      } catch (e) {
        console.error('Parse error:', e);
      }
    }
  }
}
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
      {
        role: 'user',
        content: 'Извлеки список задач из этого текста: Купить молоко, позвонить маме, сделать презентацию'
      }
    ],
    tools: [{
      type: "function",
      function: {
        name: "extract_tasks",
        description: "Извлекает задачи из текста",
        parameters: {
          type: "object",
          properties: {
            tasks: {
              type: "array",
              items: {
                type: "object",
                properties: {
                  title: { type: "string", description: "Название задачи" },
                  priority: {
                    type: "string",
                    enum: ["low", "medium", "high"],
                    description: "Приоритет задачи"
                  }
                },
                required: ["title", "priority"]
              }
            }
          },
          required: ["tasks"]
        }
      }
    }],
    tool_choice: {
      type: "function",
      function: { name: "extract_tasks" }
    }
  }),
});

const data = await response.json();
const toolCall = data.choices[0].message.tool_calls[0];
const tasks = JSON.parse(toolCall.function.arguments).tasks;

console.log(tasks);
// [
//   { title: "Купить молоко", priority: "medium" },
//   { title: "Позвонить маме", priority: "high" },
//   { title: "Сделать презентацию", priority: "high" }
// ]
```

### Мультимодальность (Vision)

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
      {
        role: 'user',
        content: [
          {
            type: 'text',
            text: 'Что изображено на этой картинке?'
          },
          {
            type: 'image_url',
            image_url: {
              url: 'data:image/jpeg;base64,/9j/4AAQSkZJRg...' // или https://...
            }
          }
        ]
      }
    ],
  }),
});
```

### Генерация Изображений

```typescript
const response = await fetch('https://ai.gateway.lovable.dev/v1/chat/completions', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${LOVABLE_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    model: 'google/gemini-2.5-flash-image',
    messages: [
      {
        role: 'user',
        content: 'Нарисуй красивый закат над горами в стиле акварели'
      }
    ],
    modalities: ['image', 'text']
  }),
});

const data = await response.json();
const imageBase64 = data.choices[0].message.images[0].image_url.url;

// Отобразить изображение
// <img src="data:image/png;base64,..." />
```

---

## 🎨 ПАТТЕРНЫ И ПРИМЕРЫ

### AI Чатбот с Историей

```typescript
// Edge Function
import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
};

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response(null, { headers: corsHeaders });
  }

  try {
    const { conversationId, message } = await req.json();
    
    const supabase = createClient(
      Deno.env.get('SUPABASE_URL') ?? '',
      Deno.env.get('SUPABASE_ANON_KEY') ?? '',
      {
        global: {
          headers: { Authorization: req.headers.get('Authorization')! },
        },
      }
    );

    // Получить историю разговора
    const { data: history } = await supabase
      .from('chat_messages')
      .select('role, content')
      .eq('conversation_id', conversationId)
      .order('created_at', { ascending: true });

    // Вызвать AI
    const LOVABLE_API_KEY = Deno.env.get('LOVABLE_API_KEY');
    const aiResponse = await fetch('https://ai.gateway.lovable.dev/v1/chat/completions', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${LOVABLE_API_KEY}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        model: 'google/gemini-2.5-flash',
        messages: [
          { role: 'system', content: 'Ты дружелюбный ассистент.' },
          ...(history || []),
          { role: 'user', content: message }
        ],
      }),
    });

    const aiData = await aiResponse.json();
    const answer = aiData.choices[0].message.content;

    // Сохранить сообщения
    await supabase.from('chat_messages').insert([
      { conversation_id: conversationId, role: 'user', content: message },
      { conversation_id: conversationId, role: 'assistant', content: answer }
    ]);

    return new Response(JSON.stringify({ answer }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  } catch (error) {
    console.error('Error:', error);
    return new Response(JSON.stringify({ error: error.message }), {
      status: 500,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }
});
```

### Анализ Документов

```typescript
serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response(null, { headers: corsHeaders });
  }

  try {
    const { documentUrl, question } = await req.json();
    
    // Скачать документ
    const docResponse = await fetch(documentUrl);
    const docText = await docResponse.text();

    // Запросить AI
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
          {
            role: 'system',
            content: 'Ты ассистент, который анализирует документы и отвечает на вопросы по ним.'
          },
          {
            role: 'user',
            content: `Документ:\n\n${docText}\n\nВопрос: ${question}`
          }
        ],
      }),
    });

    const data = await response.json();
    const answer = data.choices[0].message.content;

    return new Response(JSON.stringify({ answer }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      status: 500,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }
});
```

### Sentiment Analysis с Tool Calling

```typescript
serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response(null, { headers: corsHeaders });
  }

  try {
    const { texts } = await req.json();
    
    const LOVABLE_API_KEY = Deno.env.get('LOVABLE_API_KEY');
    
    const results = await Promise.all(
      texts.map(async (text: string) => {
        const response = await fetch('https://ai.gateway.lovable.dev/v1/chat/completions', {
          method: 'POST',
          headers: {
            'Authorization': `Bearer ${LOVABLE_API_KEY}`,
            'Content-Type': 'application/json',
          },
          body: JSON.stringify({
            model: 'google/gemini-2.5-flash',
            messages: [
              { role: 'user', content: `Проанализируй тональность этого текста: "${text}"` }
            ],
            tools: [{
              type: "function",
              function: {
                name: "analyze_sentiment",
                parameters: {
                  type: "object",
                  properties: {
                    sentiment: {
                      type: "string",
                      enum: ["positive", "negative", "neutral"]
                    },
                    confidence: {
                      type: "number",
                      minimum: 0,
                      maximum: 1
                    },
                    keywords: {
                      type: "array",
                      items: { type: "string" }
                    }
                  },
                  required: ["sentiment", "confidence"]
                }
              }
            }],
            tool_choice: { type: "function", function: { name: "analyze_sentiment" } }
          }),
        });

        const data = await response.json();
        const result = JSON.parse(data.choices[0].message.tool_calls[0].function.arguments);
        
        return { text, ...result };
      })
    );

    return new Response(JSON.stringify({ results }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      status: 500,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }
});
```

---

## ⚠️ ОБРАБОТКА ОШИБОК

### Rate Limits (429)

```typescript
const response = await fetch('https://ai.gateway.lovable.dev/v1/chat/completions', {
  // ... config
});

if (response.status === 429) {
  return new Response(
    JSON.stringify({
      error: 'Rate limit exceeded. Please try again later.',
      code: 'RATE_LIMIT'
    }),
    {
      status: 429,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' }
    }
  );
}
```

### Payment Required (402)

```typescript
if (response.status === 402) {
  return new Response(
    JSON.stringify({
      error: 'Payment required. Please add credits to your workspace.',
      code: 'PAYMENT_REQUIRED'
    }),
    {
      status: 402,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' }
    }
  );
}
```

### Frontend: Обработка Ошибок

```typescript
const { data, error } = await supabase.functions.invoke('ai-chat', {
  body: { messages }
});

if (error) {
  if (error.message?.includes('429') || error.message?.includes('rate limit')) {
    toast.error('Too many requests. Please wait a moment.');
  } else if (error.message?.includes('402') || error.message?.includes('payment')) {
    toast.error('AI credits depleted. Please add more credits.');
  } else {
    toast.error('AI request failed. Please try again.');
  }
  return;
}
```

---

## 🎯 BEST PRACTICES

### 1. Выбор Модели

```typescript
// ❌ Неоптимально
model: 'openai/gpt-5' // Дорого для простых задач

// ✅ Оптимально
model: 'google/gemini-2.5-flash' // Баланс цены и качества
```

### 2. System Prompts

```typescript
// ❌ Плохо
messages: [
  { role: 'user', content: 'Ответь кратко' }
]

// ✅ Хорошо
messages: [
  {
    role: 'system',
    content: 'Ты профессиональный ассистент. Отвечай кратко и по делу. Используй структурированный формат.'
  },
  { role: 'user', content: '...' }
]
```

### 3. Управление Контекстом

```typescript
// Ограничить историю сообщений
const MAX_HISTORY = 20;
const recentMessages = messages.slice(-MAX_HISTORY);

const response = await fetch('https://ai.gateway.lovable.dev/v1/chat/completions', {
  body: JSON.stringify({
    model: 'google/gemini-2.5-flash',
    messages: [
      { role: 'system', content: systemPrompt },
      ...recentMessages
    ],
  }),
});
```

### 4. Streaming для UX

```typescript
// Всегда используйте streaming для чат-интерфейсов
// Пользователи видят ответ сразу, а не ждут полной генерации

const response = await fetch('...', {
  body: JSON.stringify({
    model: 'google/gemini-2.5-flash',
    messages: messages,
    stream: true, // ✅
  }),
});
```

### 5. Кэширование

```typescript
// Кэшировать частые запросы на фронтенде
const cache = new Map();

async function askAI(question: string) {
  if (cache.has(question)) {
    return cache.get(question);
  }
  
  const answer = await callAI(question);
  cache.set(question, answer);
  return answer;
}
```

---

## 📊 ЛИМИТЫ И КВОТЫ

### Rate Limits
- Зависит от тарифного плана
- **Free Plan**: Базовые лимиты
- **Pro Plan**: Повышенные лимиты
- **Business Plan**: Максимальные лимиты

### Как Увеличить Лимиты?
1. Upgrade на платный план
2. Контакт с support@lovable.dev для энтерпрайз лимитов

### Token Limits
- **Gemini 2.5 Flash**: 1M input / 8K output tokens
- **Gemini 2.5 Pro**: 1M input / 8K output tokens
- **GPT-5**: 200K input / 16K output tokens

---

## 🛠️ DEBUGGING

### Логирование Запросов

```typescript
console.log('AI Request:', {
  model: 'google/gemini-2.5-flash',
  messageCount: messages.length,
  timestamp: new Date().toISOString()
});

const response = await fetch('...', { ... });

console.log('AI Response:', {
  status: response.status,
  ok: response.ok
});
```

### Тестирование Локально

```bash
# Запустить Edge Function локально
supabase functions serve ai-chat --env-file ./supabase/.env.local

# Вызвать через curl
curl -i --location --request POST 'http://localhost:54321/functions/v1/ai-chat' \
  --header 'Content-Type: application/json' \
  --data '{"messages":[{"role":"user","content":"Hello"}]}'
```

---

## 📚 ПОЛЕЗНЫЕ РЕСУРСЫ

- [Lovable AI Docs](https://docs.lovable.dev/features/ai)
- [OpenAI API Reference](https://platform.openai.com/docs/api-reference)
- [Google Gemini Docs](https://ai.google.dev/docs)

---

**© 2025 FORGE - Объединение Свободных Личностей**
