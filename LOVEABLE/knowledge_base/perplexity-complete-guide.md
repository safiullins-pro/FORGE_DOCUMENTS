# Perplexity API - Полный Гайд FORGE

## 🔥 Обновления 2024-2025

### Новая архитектура Search API
- **Sonar Framework** - семейство быстрых web-grounded моделей
- **100+ миллиардов веб-страниц** с real-time обновлениями
- **Sub-document retrieval** - релевантные фрагменты вместо целых страниц
- **Лучшая точность** среди всех поставщиков

### API Platform Redesign
- Единая консоль для Search API + Sonar API
- Централизованное управление API Keys, billing, usage
- **Генерация ключа:** Settings → `</>` API → "Generate API Key"

### Comet Assistant 2.0 (Ноябрь 2025)
**Улучшения на 23%:**
- 🔄 Multi-tab work
- 🧠 Longer execution (30-60+ минут)
- 🎯 Better web perception
- 🚀 More actions

## 📊 Sonar Models

| Модель | Использование | Cost | Context | Особенности |
|--------|---------------|------|---------|-------------|
| **sonar-pro** | Production AI | $$$ | 200K | Лучшая точность + цитирование |
| **sonar-reasoning** | Сложные задачи | $$ | 200K | Deep reasoning (R1 style) |
| **sonar-vision** | Image + text | $$$ | 200K | Multimodal |
| **sonar-mini** | Fast, cheap | $ | 100K | MVP, прототипы |

## 🔌 Search API - Примеры

### Базовый запрос
```bash
curl -X POST https://api.perplexity.ai/search \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "latest AI developments 2025",
    "model": "sonar-pro",
    "search_recency": "real-time",
    "region": "US"
  }'
```

### Ответ с цитированием
```json
{
  "answer": "...",
  "citations": [
    {"title": "...", "url": "...", "snippet": "..."}
  ],
  "web_search_results": [...],
  "follow_up_questions": ["..."]
}
```

## 💡 Лайффаки

### 1. Exponential Backoff для Rate Limiting
```typescript
async function callWithRetry(fn: () => Promise<any>, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (err: any) {
      if (err.status === 429) {
        const delay = Math.pow(2, i) * 1000; // 1s, 2s, 4s
        await new Promise((r) => setTimeout(r, delay));
        continue;
      }
      throw err;
    }
  }
}
```

### 2. Batch Processing
```typescript
const questions = [...];
const results = await Promise.all(
  questions.map((q) =>
    fetch(PERPLEXITY_API, {
      method: "POST",
      body: JSON.stringify({ query: q }),
    })
  )
);
```

### 3. Response Caching
```typescript
const cache = new Map<string, any>();

async function getCachedAnswer(query: string) {
  if (cache.has(query)) {
    return cache.get(query); // instant
  }
  const result = await callAPI(query);
  cache.set(query, result);
  return result;
}
```

### 4. Multi-turn Conversation с памятью
```typescript
async function maintainConversation(userId: string, newMessage: string) {
  // Получить историю
  const history = await supabase
    .from("conversations")
    .select("*")
    .eq("user_id", userId)
    .order("created_at", { ascending: true })
    .limit(10);

  // Контекст
  const messages = [
    ...history.data.map((m) => ({ role: m.role, content: m.content })),
    { role: "user", content: newMessage },
  ];

  // API call
  const response = await callAPI({ messages });

  // Сохранить
  await supabase.from("conversations").insert([
    { user_id: userId, role: "user", content: newMessage },
    { user_id: userId, role: "assistant", content: response },
  ]);

  return response;
}
```

## 🔗 App Connectors (Сентябрь 2025)

Perplexity интегрируется с:
- ✅ **Email & Calendar:** Gmail, Google Calendar, Outlook
- ✅ **Knowledge Bases:** Notion, Confluence
- ✅ **Dev Tools:** GitHub, Linear, Jira
- ✅ **Storage:** Google Drive, Dropbox, OneDrive, Box, SharePoint

## 💰 Pricing & Optimization

### Стоимость запросов
| Провайдер | Cost/request | Скорость |
|-----------|--------------|----------|
| Perplexity Sonar Mini | $0.04 | Быстро |
| Perplexity Sonar Pro | $0.15 | Средне |
| Gemini 2.5 Flash | $0.28 | Средне |

### Оптимизация затрат
1. Используйте `sonar-mini` для простых запросов
2. Кэшируйте частые запросы
3. Batch processing для множественных запросов
4. Используйте `follow_up_questions` вместо новых запросов

## 🎓 Контрольный лист

- [ ] Получить API Key Perplexity
- [ ] Настроить retry logic для 429 errors
- [ ] Добавить цитирования из Search API
- [ ] Оптимизировать стоимость (model routing)
- [ ] Включить мониторинг usage
- [ ] Настроить caching layer
- [ ] Тестирование streaming responses

---

**Источник:** FORGE Team Internal Documentation  
**Дата:** 2025-11-24  
**Статус:** ✅ Production Ready
